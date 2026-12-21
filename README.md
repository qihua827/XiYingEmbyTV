<p align="center">
  <img src="./assets/logo.png" alt="希映 · XI CINEMA" width="84" />
</p>

<h1 align="center">希映 · XI CINEMA</h1>

<p align="center">
  <b>希于心，映于影。</b><br/>
  免费、无广告的 Android TV / 电视盒子 / 投影仪 <b>Emby &amp; Jellyfin</b> 原生客户端
</p>

<p align="center">
  Media3 &amp; libmpv 双内核 · 手机私密听声 · 弹幕与高能波形 · 本地播放缓存 · 手机扫码遥控
</p>

<p align="center">
  <a href="https://github.com/qihua827/XiYingEmbyTV/releases/latest"><img src="https://img.shields.io/github/v/release/qihua827/XiYingEmbyTV?style=flat&label=%E6%9C%80%E6%96%B0%E7%89%88&color=18181B&labelColor=3F3F46" alt="最新版本" /></a>
  <a href="https://github.com/qihua827/XiYingEmbyTV/releases"><img src="https://img.shields.io/github/downloads/qihua827/XiYingEmbyTV/total?style=flat&label=%E6%80%BB%E4%B8%8B%E8%BD%BD&color=2563EB" alt="总下载" /></a>
  <a href="https://github.com/qihua827/XiYingEmbyTV/stargazers"><img src="https://img.shields.io/github/stars/qihua827/XiYingEmbyTV?style=flat&label=Stars&color=EAB308" alt="Stars" /></a>
  <a href="https://github.com/qihua827/XiYingEmbyTV/issues"><img src="https://img.shields.io/github/issues/qihua827/XiYingEmbyTV?style=flat&label=Issues&color=64748B" alt="Issues" /></a>
  <img src="https://img.shields.io/badge/Android%20TV-6.0%2B-10B981?style=flat" alt="Android 6.0+" />
  <a href="https://gitee.com/qihua827/XiYingEmbyTV/releases"><img src="https://img.shields.io/badge/%E5%9B%BD%E5%86%85%E9%95%9C%E5%83%8F-Gitee-C71D23?style=flat" alt="Gitee 国内镜像" /></a>
</p>

<p align="center">
  <a href="https://github.com/qihua827/XiYingEmbyTV/releases/latest"><b>下载 APK (GitHub)</b></a>
  &nbsp;·&nbsp;
  <a href="https://gitee.com/qihua827/XiYingEmbyTV/releases"><b>国内下载 (Gitee)</b></a>
  &nbsp;·&nbsp;
  <a href="#主要功能">主要功能</a>
  &nbsp;·&nbsp;
  <a href="#遥控器操作">遥控器操作</a>
  &nbsp;·&nbsp;
  <a href="#常见问题">常见问题</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/qihua827/XiYingEmbyTV/issues">反馈与建议</a>
</p>

<p align="center">
  <img src="./assets/screen_player.jpg" alt="希映播放界面：弹幕高能波形、本地缓存进度条与控制栏" width="900" />
</p>
<p align="center"><sub>播放界面 · 弹幕高能波形、本地缓存进度条与底部控制栏</sub></p>

---

## 主要功能

### 1. 首页、片库与详情

- **首页与片库**：首页展示精选剧照轮播（聚焦按钮时自动暂停切换）、继续观看与媒体库入口，支持调整或隐藏栏目；片库支持海报墙 / 列表切换，以及排序、观看状态、类型、年份、仅看 4K 等筛选，并可将筛选结果固定到首页。
- **详情与追剧**：支持 ClearLogo、规格标签、跨季横向选集与长剧分段跳转；支持多服务器（Emby / Jellyfin，含无密码账号）聚合浏览、跨服搜片与切源；内置多来源跳过片头片尾、下集预加载、统一观看历史、新集提醒与未看防剧透。

<p align="center">
  <img src="./assets/screen_home.jpg" alt="希映首页" width="900" />
</p>
<p align="center"><sub>首页 · 精选轮播与继续观看</sub></p>

<p align="center">
  <img src="./assets/screen_detail.jpg" alt="希映详情页与选季选集" width="49%" />
  &nbsp;
  <img src="./assets/screen_shows.jpg" alt="希映剧集片库" width="49%" />
</p>
<p align="center"><sub>详情页与横向选集 · 剧集海报墙与筛选</sub></p>

---

### 2. 播放内核、缓存、弹幕与字幕

- **双播放内核**：内置 **Media3 + FFmpeg** 与 **libmpv**。Media3 启动快、内存占用低；libmpv 支持杜比视界 / HDR 色调映射与 ASS/SSA 特效字幕。支持按影片自动切核、解码失败自动回退及 24-bit / 32-bit PCM 音频兼容。
- **本地播放缓存**：支持设置 512 MB – 4 GB 磁盘缓存，播放、快进、后退或暂停时持续向后缓存，空间满时按滑动窗口自动回收早期已播片段，并为小容量设备预留磁盘安全余量；进度条按可变码率校准显示已缓存位置。
- **弹幕与高能波形**：硬件绘制弹幕，支持自动匹配、两级手动选剧选集、当前剧换集、同季集数偏移自动顺延、一键校时与屏蔽词实时过滤；进度条上方显示弹幕热度波形（可在设置关闭），支持最多 5 个自定义兼容弹弹play 接口源。
- **主副双字幕与在线搜字幕**：支持内封 / 外挂字幕与主副双语同时显示，支持服务端远端字幕、内置在线字幕与可选 ASSRT 搜索，可调 HDR 字幕亮度、简繁转换、时间偏移与字号。
- **网络与代理**：支持单服务器多线路并发测速与故障切换、302 直链缓存、HTTP / SOCKS5 分流代理（可仅代理封面与接口信息，视频流直连本地宽带）。

---

### 3. 手机私密听声、音量均衡与扫码遥控

同一局域网下用手机浏览器或微信扫码即可连接，无需安装额外 App：

- **手机私密听声**：播放时打开电视端「音轨」扫码，手机点「开启手机听声」即可通过手机耳机收听电视音频，电视自动静音；支持多台手机同时收听、兼容 iOS 静音键、支持音画延迟微调；全部手机意外断开时电视自动暂停并保持静音。
- **智能音量均衡**：提供原声、标准、强力、夜间四档，夜间模式可减小对白与大场面之间的音量差。
- **遥控与配置**：手机端可直接拖动进度与电视音量，选择倍速、字幕、音轨、画面比例、切换内核与定时关闭；电视空闲时可从继续观看一键唤醒续播，也支持手机打字搜片、配置服务器线路、弹幕源、代理与 JSON 备份恢复。

<p align="center">
  <img src="./assets/screen_audio.jpg" alt="电视端音轨面板：私密听声二维码与四档音量均衡" width="900" />
</p>
<p align="center"><sub>音轨与音量面板 · 私密听声扫码与四档智能音量均衡</sub></p>

<p align="center">
  <img src="./assets/screen_remote_playing.jpg" alt="手机扫码遥控播放中界面" width="320" />
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="./assets/screen_remote_idle.jpg" alt="手机扫码遥控待机续播界面" width="320" />
</p>
<p align="center"><sub>手机遥控 · 播放控制与私密听声（左） / 待机一键续播（右）</sub></p>

---

### 4. 设置中心与性能分级

- 提供七大分类设置与右侧扫码配置入口，支持五档界面动画调节（默认自动按设备内存和架构分级，老旧电视和盒子可切精简或关闭动画）；应用内更新弹窗支持遥控器上下翻阅完整更新日志。

<p align="center">
  <img src="./assets/screen_settings.jpg" alt="希映设置中心" width="900" />
</p>
<p align="center"><sub>设置中心 · 七大分类与手机扫码配置</sub></p>

---

## 下载安装

前往 **[GitHub Releases](https://github.com/qihua827/XiYingEmbyTV/releases/latest)** 或 **[Gitee Releases](https://gitee.com/qihua827/XiYingEmbyTV/releases)** 下载对应架构的 APK（支持 Android 6.0 及以上；Android 6 / 7 使用 Media3 + FFmpeg，Android 8.0 及以上支持完整双内核）：

| 安装包文件名 | 适用设备 |
| :--- | :--- |
| `app-arm64-v8a-release-v*.apk` | **64 位 ARM 系统**（64 位安卓电视、盒子、投影仪） |
| `app-armeabi-v7a-release-v*.apk` | **32 位 ARM 系统**（32 位老设备，或运行 32 位安卓系统的 64 位芯片设备） |

> 已安装旧版的用户进入 **设置 → 关于与更新 → 检查更新**，会自动匹配对应架构并优先使用 Gitee 镜像覆盖升级，无需卸载。

---

## 遥控器操作

| 按键 | 功能 |
| :--- | :--- |
| **短按 OK** | 播放 / 暂停（片头跳过提示出现时直接跳过） |
| **长按 OK** | 临时倍速快进，松手恢复原速（设置中可调 1.5x–3.0x） |
| **左 / 右键** | 快退 / 快进，长按加速 |
| **下键** | 观影中打开选季选集 / 章节面板 |
| **上键** | 观影中呼出控制栏与进度条 |
| **菜单键** | 观影中打开播放设置；浏览页长按 OK 或按菜单键打开卡片菜单 |
| **返回键** | 列表深处按返回优先回顶；播放中与首页双击返回退出 |

---

## 常见问题

<details>
<summary><b>Q：弹幕自动匹配不对怎么换？</b></summary>

开启弹幕后起播会自动匹配加载。遇到合集或分季集数偏差，在弹幕面板点「当前剧换集」或「手动搜索（先选作品再选集）」选一次即可，同季后续集数会自动按偏移顺延。也可在设置中添加最多 5 个兼容弹弹play v2 接口的自定义源。
</details>

<details>
<summary><b>Q：杜比视界偏色或 ASS 特效字幕不显示怎么办？</b></summary>

播放时按菜单键切到 **libmpv** 内核，或在 **设置 → 播放与解码** 开启「杜比视界影片自动切 libmpv」和「特效字幕自动切 libmpv」。
</details>

<details>
<summary><b>Q：iPhone 开启私密听声没声音怎么办？</b></summary>

如在微信内置浏览器中被拦截，点右上角改用 **Safari** 打开同一链接即可（已适配静音键状态直接出声），并确认手机与电视连接在同一局域网。
</details>

<details>
<summary><b>Q：302 网盘服怎么配代理比较好？</b></summary>

在 **设置 → 网络与缓存 → 代理分流模式** 选择「仅代理封面和信息」：封面、片库和 302 跳转走代理，真实视频流走本地宽带直连。
</details>

<details>
<summary><b>Q：低配电视或盒子觉得动画偏重怎么办？</b></summary>

在 **设置 → 界面与动效 → 界面动画效果** 选择「少量动画」「精简动画」或「关闭动画」，并按剩余存储空间调整播放缓存上限。
</details>

<details>
<summary><b>English Summary</b></summary>

**XI CINEMA (希映)** is a free, ad-free native **Emby & Jellyfin** client for Android TV, TV boxes, and projectors (Android 6.0+). Features include Media3 + FFmpeg and libmpv dual playback engines (Dolby Vision / HDR tone mapping & ASS/SSA subtitles), LAN mobile private listening & 4-level volume leveling, hardware-rendered Danmaku with heatmap waveform and two-step episode picker, sliding-window local disk cache (512 MB – 4 GB), dual subtitles with online search, multi-server aggregation, multi-route failover, split proxy, and a web remote.
</details>

---

## 反馈与建议

遇到问题或有功能建议，欢迎提 **[Issue](https://github.com/qihua827/XiYingEmbyTV/issues)**。觉得好用也欢迎点一颗 **Star**。

---

## 请作者喝杯咖啡

<p align="center">
  <img src="./assets/donate_wechat.jpg" width="220" alt="微信支付" />
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="./assets/donate_alipay.jpg" width="220" alt="支付宝" />
</p>
