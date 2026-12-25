# 05 模拟器 + mitmproxy 抓包：能做什么，不能做什么

实测时间：2026-12-18。路线：Android 模拟器（root）+ mitmproxy 系统 CA，用于看清 App / WebView 的流量与接口。**只做自己的会话抓包与接口发现，不绕过 SSL Pinning、验证码、登录墙、风控。**

## 1. 实测环境与配方

- Android 模拟器（root），把 mitmproxy CA 证书装进系统 CA 库：
  - `/system/etc/security/cacerts/`，文件名用证书 hash（如 `<hash>.0`）。
- 模拟器全局代理指向宿主机：`adb shell settings put global http_proxy 10.0.2.2:8888`；
  - 模拟器里 `10.0.2.2` 是宿主机回环，不走外部网络；
  - 用完清掉：`adb shell settings put global http_proxy :0`。
- mitmdump 监听本机：`-p 8888 --listen-host 127.0.0.1 --set confdir=<conf> --set block_global=false -w <flows>.mitm`。
- 流量分析：用 `mitmproxy.io.FlowReader` 读 `.mitm`，先汇总 host / path / status，再挑目标接口细看。
- **证书私钥、CA、flow 文件、日志全部只留在本机**，绝不提交到仓库；分析完优先导出“接口清单”（域名、路径、方法、请求头、参数样例），不留一堆原始 flow。

## 2. 实测结果

| 目标 | 结果 |
|---|---|
| Chrome 打开 HTTPS 页面 | 正常解密，能看到完整 URL / 状态码，说明浏览器信任系统 CA |
| 某视频 App（未 root 绕过、未 hook） | HTTPS 流量直接解密，多个 `api.*` 域名 200；但大量接口是 gRPC / protobuf 二进制，解析成本比 JSON 高 |
| 某电商 App | 启动后停在欢迎页，观察窗口内没产生业务请求，未继续测 |
| 得物 | Web 详情页已要求扫码转 App；未签名接口被拒；App 端 pinning / 风控硬，且破解有刑事判例 |

## 3. 能抓什么

- 浏览器 / WebView 里的 HTTPS（信任系统 CA 的场景）。
- 不对 CA 做 pinning、不做 emulator / root 检测、不强制设备证明的普通 App。
- 用途以**接口发现**为主：知道请求域名、路径、请求头、参数后，评估能否改写成直接 HTTP，或者是否能用浏览器方案拿到同样数据。

## 4. 抓不到 / 抓了也没用

- **SSL Pinning / network-security-config / 证书透明度**：不解 pinning 只能看到 CONNECT 隧道；解 pinning 属于绕过保护，有法律风险（见 `04-得物.md`）。
- **请求签名（sign / HMAC / 时间戳 / nonce）、加密 body、风控 SDK**：抓到也无法重放；逆向签名算法同样越界。
- **模拟器 / root / 多开检测、Play Integrity、设备指纹**：返回假数据或直接拒绝。
- **gRPC / protobuf、WebSocket 二进制、QUIC / HTTP3**：mitmproxy 能抓但需要 proto 定义或降级，解码成本高。
- **登录态、验证码**：遇到就停，不绕过。

## 5. 适用性判断

作为**调研 / 发现工具**合理：

- 想弄清一个只有 App 的平台，数据从哪里来、接口长什么样，这是标准手段；
- 环境一次搭好可反复用于接口调研。

作为**通用生产爬取链路**不合理：

1. **重**：模拟器 + Android 镜像吃 CPU / 内存，UI 自动化慢且脆，难并行、难定时规模化。
2. **脆**：App 更新就变接口 / 签名 / 风控；模拟器版本、CA 安装方式也会变。
3. **不通用**：只拿到原始流量，不会自动变结构化数据；每个 App 手工分析，遇 pinning / 签名就断。
4. **风险**：流量里可能包含登录态、个人信息；绕过保护有条款与法律风险。

## 6. 如果真的要抓 App，最小流程

1. 确认该平台没有公开 Web / 官方 API 可替代。
2. 打开模拟器 + 系统代理 + mitmdump，只抓自己的会话。
3. 打开目标页面 / 操作，记录是否出现明文 JSON 的新 host 与请求。
4. 能解密、且无签名 / 登录要求 → 评估直连重放；否则记录“不可行”。
5. 抓完立刻总结接口清单，清理 flow 与登录态；不保留、不提交任何原始流量。

## 7. 隐私与合规提醒

- 抓包会顺带捕获同一设备上的其他流量，只分析目标域名，不保存无关流量。
- flow、CA 私钥、Cookie、Token、设备标识都不要离开本机；公开分享只写“方法与结论”。
- 遇到登录态、验证码、pinning、签名，结论就是“不做”，把替代路线交回需求方。
