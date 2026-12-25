# 03 中关村在线（ZOL）：免登录 SSR 直抓

实测时间：2026-12-18。结论：普通 `requests` + 桌面 UA、约 1.5 秒间隔即可拿到完整 SSR HTML（多为 GBK）。PC 首页、手机频道、商品详情、参数对比、列表、搜索页均 200，无需登录，未遇到验证码 / 403 / 429。低频下未见风控；**未做高频压测，不代表可以高并发**。

## 1. robots 边界

`detail.zol.com.cn/robots.txt` 禁止：

- `/review/`
- `/*/*/comments.shtml`
- `/*/*/dealer.shtml`
- `/0/`
- `/manu_`
- `/*/subcate_`（Baiduspider）

本爬虫约定：

- 不抓评论 / 点评正文、经销商页面。
- 列表分页链接为 `subcate*_list_*` 这种官方分页入口，`User-agent: *` 未禁止该路径；仅用于分页导航，不抓被禁内容。
- 商品详情 / 列表 / 参数路径均在允许范围。
- bbs、news 等频道另有更严规则；只抓需要的商品库频道。

## 2. 内容质量与频道优先级

按“值得抓取”排序：

1. **产品库详情**：`detail.zol.com.cn/<cat>/index<id>.shtml`
   - 有标题、报价、评分、图片、参数入口；产品 id 即 `index` 后面的数字。
   - 参数页：优先从详情页里取真实的 `param.shtml` 链接；不要长期依赖固定拼接的 `ProductComp_param_<id>.html`（见下文）。
2. **排行榜**：`top.zol.com.cn/compositor/<slug>.html`
   - 排名、名称、参考价、详情链接。
   - `compositor/subcateAll.html` 有约 771 个分类入口，可用来发现 slug。
3. **评测 / 导购**：产品页 `article.shtml` 关联评测；文章正文完整，有作者 / 来源 / 日期（实测样例 82 段正文、152 张图）。
4. **新闻**：`news.zol.com.cn/`，首页约 128 条链接，正文完整，有作者 / 来源 / 日期。
5. **SoC 天梯图**：`mobile.zol.com.cn/soc/`，约 40 个 table / 188 行，含排名、综合成绩、推荐机型。
   - 页面标注更新时间很旧（实测为 2021-01-21），疑似未维护，**慎用于新鲜度要求高的场景**。

质量较低 / 不建议优先：

- `price.zol.com.cn`：经销商行情软文、电话广告多。
- `ask.zol.com.cn`：疑似 SEO / AI 问答，不适合当权威来源。
- `bbs.zol.com.cn`：UGC 质量参差，且 robots 更严。
- 视频 / 下载 / 汽车等次要频道。

## 3. URL 与解析经验

- 页面为 GBK 编码：按响应声明解码，失败回退 GBK。
- 列表页每页约 64–75 个商品，**不是固定 75**。
- 部分商品列表无参考价，`reference_price` 为 `None` 属正常。
- 分页解析要兼容 `small-page-next` 等结构，不能只认一种“下一页”链接。
- 参数页：
  - `ProductComp_param_<id>.html` 不可靠，实际项目里出现过“参数抓取几乎全失败”。
  - 正确做法：**从详情页解析真实参数链接（`param.shtml`）**；失败再回退到分类路径下的 `param.shtml`。
  - 改完要回填历史数据，并补测试防止回归。
  - 解析参数表时过滤噪声行（例如配置状况里的 `produce-pic` 行、空 `th`）。
- 参数页样例约 95 个 `tr`，覆盖屏幕、摄像头、电池等分组参数。

## 4. 多模板兼容（实测第二批品类）

第二批扩展品类（数码 / 家电 / 办公）的模板和第一批不一致，解析器必须兼容：

- **详情路径大小写**：`/GPSwatch/`、`/ActionCamera/` 这类大写路径；解析器大小写不敏感匹配，`detail_url` 保留链接原样（ZOL 对大小写不敏感路径会 301）。
- **slug 含连字符**：例如 `air-condition`，详情链接正则要允许 `-`。
- **列表容器不同**：`tablepc` / `projector` / `server` / `router` / `printer` 主列表用 `div.list-item`（不是 `<li>`）；评分在 `div.grade b`（不是 `.score`）。解析器两者都兼容。
- **子分类混排**：`printer` / `speaker` / `keyboards_mouse` 列表混排子分类商品，解析器按子分类白名单接受，`detail_url` 保留子分类路径。
- **色块参数**：手机等品类的“机身颜色”参数没有文本，取链接的 `title` 拼接。

## 5. 失败处理与恢复

- 默认串行延迟约 1.2 秒（0.5–5 秒可调），重试 3 次。
- 遇 403 / 429：**不重试**，把 URL、kind、status、message 记入 `crawl_errors`，停止该品类，不绕过。
- 列表单页失败：跳过该页继续下一页；断点机制记录失败页，下一轮补抓。
- 个别列表第 2 页持续 502（CDN 上实测 `aerialinstrument`）：记录失败、继续其余页面，后续轮次再补。
- 失败页不能算“抓完”；统计中要区分“成功页 / 失败页”。

## 6. 存储模型

SQLite：

- `products`：`product_id` 主键、category / slug、标题、品牌、参考价、评分、封面图、详情 / 参数 URL、来源组、页码、是否抓过详情 / 参数、抓取时间。
- `product_params`：`product_id + param_name` 唯一，含 group、value、排序。
- `product_details`：`product_id` 主键，正文、图片 JSON、原始快照路径、抓取时间。
- `crawl_runs` / `crawl_pages` / `crawl_errors`：运行、页级断点、错误。

流程：

- 先把列表里全部 `product_id` UPSERT 入库，再抓详情与参数。
- 中断后重跑：自动跳过已抓页面、已抓详情、已抓参数（支持 `--no-resume` 强制重抓）。
- 批量 runner 按固定品类顺序串行；子进程异常退出码（Windows 下实测出现 `0xC0000142` / `3221225794`）要捕获并重建子进程重试，不能整批直接崩掉。
