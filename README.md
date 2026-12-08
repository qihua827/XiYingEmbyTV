<p align="center">
  <img src="./assets/banner.png" alt="希映 · XI CINEMA - Android TV Emby / Jellyfin 客户端" width="520" />
</p>

<h1 align="center">希映 · XI CINEMA（Android TV / 电视盒子 / 投影仪 Emby &amp; Jellyfin 客户端）</h1>

<p align="center">
  <b>希于心，映于影。</b>一款免费、无广告的原生 Android TV / 电视盒子 / 投影仪 <b>Emby &amp; Jellyfin</b> 影院级播放器客户端
</p>

<p align="center">
  <a href="../../releases/latest"><img src="https://img.shields.io/github/v/release/qihua827/XiYingEmbyTV?style=flat-square&label=最新版本&color=E5B55B" alt="Latest Release" /></a>
  <a href="../../releases"><img src="https://img.shields.io/github/downloads/qihua827/XiYingEmbyTV/total?style=flat-square&label=总下载量&color=3B82F6" alt="Downloads" /></a>
  <img src="https://img.shields.io/badge/Android%20TV-6.0%2B-34D399?style=flat-square" alt="Android 6.0+" />
  <img src="https://img.shields.io/badge/内核-Media3%20%2B%20libmpv-8B5CF6?style=flat-square" alt="Dual Engine" />
  <a href="https://gitee.com/qihua827/XiYingEmbyTV/releases"><img src="https://img.shields.io/badge/国内高速镜像-Gitee%20Releases-C71D23?style=flat-square" alt="Gitee Mirror" /></a>
</p>

<p align="center">
  <a href="../../releases/latest"><b>立即下载 APK (GitHub)</b></a>
  &nbsp;·&nbsp;
  <a href="https://gitee.com/qihua827/XiYingEmbyTV/releases"><b>国内加速下载 (Gitee)</b></a>
  &nbsp;·&nbsp;
  <a href="#界面预览">界面预览</a>
  &nbsp;·&nbsp;
  <a href="#核心功能亮点">核心亮点</a>
  &nbsp;·&nbsp;
  <a href="../../issues">反馈与许愿</a>
</p>

> **English Summary**: **XI CINEMA (希映)** is a free, ad-free native **Emby & Jellyfin client for Android TV, TV Boxes, and Projectors** (Android 6.0+). Features dual playback engines (**Media3 + FFmpeg** & **libmpv** with Dolby Vision / HDR tone mapping & full ASS subtitle rendering), 60fps hardware-accelerated Danmaku (bullet comments), multi-server aggregation & multi-route latency probing, 302 cloud-drive direct stream optimization, dual subtitles, intro/outro skipping, and a zero-install LAN mobile web remote (scan QR to search, seek, control TV volume & manage servers).

---

## 为什么做这个

原因很简单：最近 AI Token 额度比较充裕，加上自己买了个投影仪在家看片，总有些奇奇怪怪的小想法想按自己的习惯来，干脆顺手攒了一个更合自己脾气的 **Android TV / 投影仪 Emby & Jellyfin 客户端**。

目前一定还有可以继续打磨的地方，不过我自己每天在投影仪上正常看 4K 电影、追剧、挂双字幕、刷弹幕、用手机扫码搜片已经非常顺手了，发出来给有同样需求的朋友一起免费用。

> 如果你也觉得好用，欢迎顺手在右上角点一颗 **Star ⭐**，你的每一次 Star 和 Issue 反馈都是继续更新的最大动力！

---

## 核心功能亮点

- **免费无广告，原生大屏体验**：专为电视盒子与投影仪遥控器深度优化（方向键防跑焦、长按 / 菜单键直达操作、首页直达继续观看与媒体库分类），兼容 Android 6.0 及以上新旧电视与投影仪。
- **Media3 + FFmpeg & libmpv 双播放内核**：默认硬解秒开 + 高级内核无缝切换 / 异常自动回退；完整支持 **杜比视界（Dolby Vision）/ HDR 色调映射**、**ASS/SSA 特效字幕**、多音轨与高码率 4K Remux 原盘。
- **302 网盘直链 & 多服多线路**：同时支持 **Emby / Jellyfin**，支持多服务器聚合展示、单服多线路一键并发测速优选；针对 302 网盘直链做跳转缓存与抗断流优化，并支持同账号跨端观看进度 / 继续观看 / 已看状态实时同步。
- **丝滑 60fps 原生弹幕**：自研硬件加速弹幕渲染，支持最多配置 5 个兼容 **弹弹play** API 的弹幕源（兼容 `danmu_api` / `misaka_danmu_server` 等自建服务），支持自动匹配与手动搜索，遥控器或手机扫码均可配置。
- **全能字幕中心 & 主副双语字幕**：支持内封/外挂字幕、在线字幕搜索下载（支持 Emby 远端字幕、免费免 Key 迅雷字幕与可选 ASSRT）、**主副双字幕同时显示**，自由调节字号、HDR 防刺眼柔白亮度、底部位置与时间偏移。
- **智能跳过片头片尾 & 追剧连播**：兼容 Emby / Jellyfin 章节与段落标记，支持自动或一键确认跳过片头/片尾、按当前时间快速标记整部剧、自动倒计时连播下一集。
- **手机微信/浏览器扫码秒变遥控器**：局域网内扫码即连（无需手机装 App），支持 **手机打字搜片并按季/集推送播放**、实时拖动进度条、调节电视音量、切倍速、跳片头、开关弹幕、添加服务器与配置备份导入导出。
- **分流代理 & 内置更新**：支持 HTTP / SOCKS5 分流代理（元数据/图片走代理，视频 302 直链直连跑满带宽），支持应用内一键检查与下载更新（优先国内 Gitee 镜像）。

---

## 界面预览

<table>
  <tr>
    <td align="center">
      <img src="./assets/preview_home.jpg" width="420" alt="希映首页 - 继续观看与媒体库直达" /><br/>
      <sub>首页 · 继续观看与媒体库直达</sub>
    </td>
    <td align="center">
      <img src="./assets/preview_movies.jpg" width="420" alt="希映电影片库 - 多维筛选海报墙" /><br/>
      <sub>电影片库 · 多维筛选海报墙</sub>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="./assets/preview_shows.jpg" width="420" alt="希映剧集片库 - 追剧角标与状态筛选" /><br/>
      <sub>剧集片库 · 追剧角标与状态筛选</sub>
    </td>
    <td align="center">
      <img src="./assets/preview_player.jpg" width="420" alt="希映播放界面 - 选集、片头片尾、字幕与弹幕" /><br/>
      <sub>播放界面 · 选集 / 片头片尾 / 字幕 / 弹幕</sub>
    </td>
  </tr>
</table>

<p align="center">
  <img src="./assets/preview_remote.jpg" width="260" alt="希映手机扫码遥控 - 搜片点播与实时进度控制" /><br/>
  <sub>手机扫码遥控 · 搜片选集点播 / 实时进度拖动 / 倍速 / 弹幕 / 电视音量</sub>
</p>

---

## 下载安装

前往 **[GitHub Releases](../../releases/latest)** 或国内高速镜像 **[Gitee Releases](https://gitee.com/qihua827/XiYingEmbyTV/releases)** 下载最新版 APK（支持 Android 6.0 及以上；Android 6 / 7 自动使用 Media3 + FFmpeg 内核，Android 8.0 及以上支持完整双内核）：

| 安装包 | 适用设备 |
| :--- | :--- |
| `app-armeabi-v7a-release-v*.apk` | 32 位设备（大部分电视、投影仪优先选这个） |
| `app-arm64-v8a-release-v*.apk` | 64 位设备（较新的高端盒子、Shield TV、外贸盒子等） |

> 不确定设备架构的话，先装 `arm64-v8a`，提示不兼容再装 `armeabi-v7a` 即可。后续版本可在 App 设置页直接一键检测并覆盖升级。

---

## 快速上手

1. 将对应架构的 APK 安装到电视、电视盒子或投影仪；
2. 打开 **希映**，用遥控器或直接手机扫码添加你的 **Emby / Jellyfin** 服务器（支持备用多线路与无密码账号）；
3. 观影时常用遥控快捷键：
   - **短按 OK**：播放 / 暂停；**长按 OK**：临时高倍速快进；
   - **左右键**：防抖快进 / 快退（长按渐进加速）；
   - **下键**：直达选季选集 / 段落章节；**上键**：呼出完整控制栏；**菜单键**：直达播放设置；
4. 需要弹幕或网络代理的，在设置页用遥控器或手机扫码填写即可生效。

---

## 常见问题（FAQ）

<details>
<summary><b>Q：如何配置弹幕？自带弹幕源吗？</b></summary>

应用内置 60fps 弹幕渲染引擎，但默认不包含私人弹幕源地址。你可以在设置页（或手机扫码控制台）填写任意兼容弹弹play v2 接口的自建或公开弹幕服务（如 `danmu_api`、`misaka_danmu_server` 等，最多支持 5 个源并行匹配）。
</details>

<details>
<summary><b>Q：播放杜比视界偏色或 ASS 字幕特效不显示怎么办？</b></summary>

在播放界面按「菜单键」或「上键 → 切换内核」切到 **libmpv** 即可完整渲染 ASS 特效字幕与杜比视界/HDR 色调映射，也可在设置里开启「杜比视界自动切至 libmpv」。
</details>

<details>
<summary><b>Q：使用公益服或 302 网盘服时怎么配置代理速度最快？</b></summary>

在设置页将代理模式设为 **「仅元数据走代理（METADATA_ONLY）」**：海报、片库和 302 入口走代理，拿到网盘直链后视频流直接走本地宽带直连，不消耗代理流量且能跑满带宽。
</details>

---

## 反馈与许愿

遇到 Bug、设备适配问题或者有想要的新功能，欢迎直接提 **[Issue](../../issues)**！  
**如果提同一个功能的人很多，一定会认真考虑加上的！**（也可以给已有 Issue 点个 👍，或者点颗 **Star ⭐** 支持一下。）

---

## 请作者喝杯咖啡

觉得好用的话，欢迎请作者喝杯咖啡：

<table>
  <tr>
    <td align="center">
      <img src="./assets/donate_wechat.jpg" width="240" alt="微信支付" />
    </td>
    <td align="center">
      <img src="./assets/donate_alipay.jpg" width="240" alt="支付宝" />
    </td>
  </tr>
</table>
