<p align="center">
  <img src="./assets/banner.png" alt="希映 · XI CINEMA - Android TV Emby / Jellyfin 客户端" width="520" />
</p>

<h1 align="center">希映 · XI CINEMA</h1>

<p align="center">
  <b>希于心，映于影。</b><br/>
  一款免费、无广告的原生 Android TV / 电视盒子 / 投影仪 <b>Emby &amp; Jellyfin</b> 影院级客户端
</p>

<p align="center">
  <a href="../../releases/latest"><img src="https://img.shields.io/github/v/release/qihua827/XiYingEmbyTV?style=flat-square&label=最新版本&color=18181B&labelColor=3F3F46" alt="Latest Release" /></a>
  <a href="../../releases"><img src="https://img.shields.io/github/downloads/qihua827/XiYingEmbyTV/total?style=flat-square&label=总下载量&color=2563EB" alt="Downloads" /></a>
  <img src="https://img.shields.io/badge/Android%20TV-6.0%2B-10B981?style=flat-square" alt="Android 6.0+" />
  <img src="https://img.shields.io/badge/双内核-Media3%20%2B%20libmpv-6366F1?style=flat-square" alt="Dual Engine" />
  <a href="https://gitee.com/qihua827/XiYingEmbyTV/releases"><img src="https://img.shields.io/badge/国内高速镜像-Gitee%20Releases-C71D23?style=flat-square" alt="Gitee Mirror" /></a>
</p>

<p align="center">
  <a href="../../releases/latest"><b>立即下载 APK (GitHub)</b></a>
  &nbsp;·&nbsp;
  <a href="https://gitee.com/qihua827/XiYingEmbyTV/releases"><b>国内加速下载 (Gitee)</b></a>
  &nbsp;·&nbsp;
  <a href="#界面预览">界面预览</a>
  &nbsp;·&nbsp;
  <a href="#功能全景">功能全景</a>
  &nbsp;·&nbsp;
  <a href="#遥控器操作指南">遥控快捷键</a>
  &nbsp;·&nbsp;
  <a href="../../issues">反馈与许愿</a>
</p>

> **English Summary**: **XI CINEMA (希映)** is a free, ad-free native **Emby & Jellyfin client for Android TV, TV Boxes, and Projectors** (Android 6.0+). Version **v0.1.0** introduces a redesigned dark-cinema UI with 5-tier motion control, persistent local playback disk caching (512 MB – 4 GB), instant keyframe resume & 0ms detail/tab prefetching, dual playback engines (**Media3 + FFmpeg** & **libmpv** with Dolby Vision / HDR tone mapping & full ASS subtitle rendering), 60fps hardware-accelerated Danmaku, dual subtitles with online search, multi-server aggregation & multi-route failover, smart intro/outro skipping & next-episode preloading, and a zero-install LAN mobile web remote.

---

## 写在前面

最初只是因为买了一台投影仪，想在客厅大屏上用自己最顺手的方式看 4K 电影、追剧、挂双字幕和刷弹幕，于是慢慢打磨出了 **希映 · XI CINEMA**。

从 `v0.1.0` 开始，应用完成了全站大屏视觉美学、设置体验、本地缓存与播放起播性能的全面升级。全免费、无广告，分享给同样在电视、盒子或投影仪上使用 Emby / Jellyfin 的朋友。

> 如果你也觉得顺手，欢迎点一颗右上角的 **Star ⭐**，你的每一次 Star 与 Issue 建议都是持续迭代的最大动力！

---

## 界面预览

<table>
  <tr>
    <td align="center">
      <img src="./assets/preview_home.jpg" width="420" alt="希映首页 - 动态大银幕舞台、继续观看与媒体库直达" /><br/>
      <sub><b>全新首页</b> · 动态大银幕舞台 / 继续观看 / 光学媒体库频道</sub>
    </td>
    <td align="center">
      <img src="./assets/preview_detail.jpg" width="420" alt="希映影片详情页 - 宽银幕剧照、ClearLogo 与演职员" /><br/>
      <sub><b>杂志级详情页</b> · 宽银幕剧照 / 规格徽章 / 0ms 瞬开</sub>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="./assets/preview_movies.jpg" width="420" alt="希映电影片库 - 多维筛选与海报墙" /><br/>
      <sub><b>电影片库</b> · 多维筛选 / 视图切换 / 固定首页栏目</sub>
    </td>
    <td align="center">
      <img src="./assets/preview_shows.jpg" width="420" alt="希映剧集片库 - 未看集数角标与高清海报墙" /><br/>
      <sub><b>剧集片库</b> · 未看集数角标 / 追剧状态筛选</sub>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="./assets/preview_player.jpg" width="420" alt="希映影院播放界面 - 4K 画面、本地缓存进度条与无边界 OSD" /><br/>
      <sub><b>无边界播放界面</b> · 本地缓存进度可视化 / 章节段落 / 极简控制栏</sub>
    </td>
    <td align="center">
      <img src="./assets/preview_settings.jpg" width="420" alt="希映设置中心 - 七大清晰分类与手机扫码配置" /><br/>
      <sub><b>七大分类设置中心</b> · 智能条件折叠 / 精简步进微调 / 手机扫码配置</sub>
    </td>
  </tr>
</table>

<table>
  <tr>
    <td align="center">
      <img src="./assets/preview_remote.jpg" width="260" alt="希映手机扫码遥控 - 宽银幕播控、拖拽音量与 8 项中控台" /><br/>
      <sub><b>手机扫码遥控 · 播放全控</b><br/>拖拽进度与音量 / 倍速 / 字幕 / 音轨 / 换核 / 定时</sub>
    </td>
    <td align="center">
      <img src="./assets/preview_remote_idle.jpg" width="260" alt="希映手机扫码遥控 - 待机继续观看一键唤醒电视续播" /><br/>
      <sub><b>手机扫码遥控 · 待机续播</b><br/>继续观看一键唤醒电视开播 / 历史搜片</sub>
    </td>
  </tr>
</table>

---

## 功能全景

### 1. 影院级大屏视觉与流畅动效
- **极简光学暗黑美学**：纯黑曜石影院画布搭配通透无框悬浮顶栏、动态大银幕首页舞台、宽银幕详情页与高辨识度纯白聚焦态，专为电视与投影仪大屏观感打造。
- **五档界面动画效果**：支持 **自动 / 全开动画 / 少量动画 / 精简动画 / 关闭动画**，自动档按设备架构、内存与系统动画设置智能匹配，老旧电视也能丝滑流畅。
- **零等待全站秒开架构**：详情页第 0 帧瞬时铺开剧照与片名，顶栏切换电影/剧集/媒体库命中缓存免转圈秒出，支持详情页与首页继续观看后台静默预热元数据与 302 网盘直链。

### 2. 双播放内核与本地持久化缓存
- **Media3 + FFmpeg & libmpv 旗舰双内核**：Media3 默认硬解起播快、低内存占用；libmpv 原生完整支持 **杜比视界（Dolby Vision）/ HDR 色调映射**、**ASS/SSA 特效字幕**与 60GB+ 高码率 4K Remux 原盘。支持杜比视界/ASS 自动切核、解码异常熔断自动回退与单影片内核记忆。
- **本地持久化播放缓存（512 MB – 4 GB）**：视频、字幕与弹幕共享可配置磁盘空间并自动 LRU 淘汰，进度条实时展示本地缓存覆盖段与已缓存体积；自动优先落盘索引区并启用双内核关键帧秒开，已缓存大片重开与拖动回看几乎瞬时出画。
- **精细化影音体验**：支持 Android 11+ 视频帧率自动匹配、Emby 进度缩略图预览（自动回退章节图）、多版本影片默认画质偏好，以及按剧集自动记忆画面比例、播放倍速、音轨与主副字幕。

### 3. Emby & Jellyfin 双协议、多服聚合与 302 网盘专优
- **多服务器聚合 & 跨服选源**：同时支持 Emby 与 Jellyfin（含无密码账号），支持多服务器合并首页与跨服聚合搜片，同片智能聚合、跨服切换片源清晰可控。
- **多线路并发测速与自动容灾**：单服务器支持配置多条备用线路并一键并发测速优选；播放遭遇网络故障时自动验证可用备用线路并临时切换恢复，不覆盖默认配置。
- **302 网盘直链 & 分流代理**：内置 HTTP / SOCKS5 分流代理（支持「仅元数据走代理」，海报与接口走代理而视频直链走本地宽带跑满速率）、302 直链缓存与 HTTP/1.1 抗断连开关。
- **高度自由的片库与首页定制**：片库支持海报墙/紧凑列表切换与排序/状态/类型/年份/仅看 4K 多维筛选，可将任意筛选条件固定为首页专属栏目，并自由隐藏或调整首页栏目顺序。

### 4. 沉浸式追剧管家
- **多来源智能跳过片头片尾**：按「手动校正 → 服务端段落标记 → 内封章节 → IntroDB」优先级融合识别，支持自动跳过或一键确认跳过，跳过片尾精准保留彩蛋与下集预告。
- **下一集提前预加载与灵活连播**：临近片尾提前静默预热下一集；支持「自动连播（可调倒计时）/ 播完暂停 / 单集循环」三选一、连续多集防挂机确认「还在看吗？」、播放中睡眠定时与断点智能回退。
- **统一观看历史、新集提示与防剧透**：汇聚本机与各服务器近期观看历史（按今天/昨天/更早分组，支持按服筛选）；剧集库与收藏夹智能提示新增集数；未看剧集支持隐藏标题简介或剧照防剧透。

### 5. 60fps 硬件加速弹幕 & 主副双语字幕中心
- **60fps 硬件直绘弹幕引擎**：高帧率低开销渲染，支持配置最多 5 个兼容弹弹play API 的自建/公开弹幕源（兼容 `danmu_api` / `misaka_danmu_server` 等），自动匹配并记住同剧弹幕来源；支持屏蔽词、重复去重、纯数字/纯白/顶部/底部过滤及字号透明度微调。
- **主副双字幕 & 多渠道在线字幕**：支持内封/外挂字幕与 **主副双字幕同时显示**；内置 Emby 远端字幕、免费免 Key 迅雷字幕及可选 ASSRT 在线搜字幕；支持 HDR 防刺眼柔白亮度、Android 10+ 字幕简繁转换、时间偏移与精简 4 键步进字号调节。

### 6. 免安装手机扫码遥控 & 局域网配置
- 局域网内用手机微信或浏览器扫码即可连接（无需安装额外 App），与电视端同源的影院暗黑质感与悬浮毛玻璃底栏。
- **沉浸观影全控**：宽银幕剧照实时呈现正在播放与预计播完时间，支持 **手指直接拖拽调节进度与电视音量**（同时保留静音与单格微调），手机底部弹层一键直选倍速、字幕、音轨、画面比例、切换播放内核与睡眠定时。
- **待机直达续播 & 搜片配置**：电视空闲时手机直接展示继续观看列表一键唤醒开播；支持历史搜片胶囊、手机高速打字按季/集推送播放，以及服务器多线路、弹幕源、代理规则与全量配置 JSON 备份恢复。

---

## 希映 v0.1.1｜播放、续播与弹幕优化

本次重点改善重复打开影片、快进快退和弹幕同步。适用于 **Android 6.0 及以上的 ARM64 系统**，可覆盖安装原版 ARM64 v0.1.0，无需卸载或清除缓存。32 位系统请继续使用 v0.1.0 的 armeabi-v7a 包。

### 缓存与起播
- 开启播放缓存后，符合条件的静态片源在正常退出后保留 90 秒快速重开信息，减少长时间观看后重复获取详情和播放信息的等待。不延长临时直链有效期。
- 续播只检查文件头和断点附近的缓存窗口，修正大文件靠前位置误判为已缓存的问题。实际起播速度仍取决于缓存命中、网络和解码设备。
- 根据码率、倍速和缓冲余量调整预读。缓冲不足时暂停后台预读与下集预加载，优先保障当前播放。

### 断点与遥控操作
- 退出时优先保存内核确认的位置，避免把尚未执行的预览写入观看历史。连按快进快退期间，可按返回取消尚未提交的跳转。
- 切换内核、版本或线路时尽量延续已提交的跳转；定位期间清理旧画面的弹幕与字幕。
- 按账号区分近期进度，按线路区分片源信息。已获取的跨端进度按时间协调，手动标记已看或未看后清理相关旧断点。改善智能回退及短暂网络连接失败时的保存逻辑。

### 画面与弹幕
- 优化首帧等待、解码异常和画面停滞时的恢复，在允许自动回退时尝试备用内核。
- 调整弹幕渲染、字形复用和帧调度，减少重复绘制；跳转后限制弹幕提前滚动，改善快进快退后的同步。
- 密集弹幕短暂排队，长句暂时放不下时允许有安全间距的短句先显示，跳转时清空旧队列。

### 电视与手机遥控
- 统一睡眠定时选项，明确“本集后再播”的集数，切集后同步更新剩余选择。
- 保持 Android 6 / 7 使用 Media3，Android 8.0 及以上可选双内核。未提高最低系统要求。

**安装包**：`app-arm64-v8a-release-v0.1.1.apk`
**SHA-256**：`BCF28A120696A7FF0AED2F9C9CA9F87CAC8B3586E31DF5C0867274466AB776BC`

---

## 下载安装

前往 **[GitHub Releases](../../releases/latest)** 或国内高速镜像 **[Gitee Releases](https://gitee.com/qihua827/XiYingEmbyTV/releases)** 下载对应架构的最新 APK（兼容 Android 6.0 及以上；Android 6 / 7 自动使用 Media3 + FFmpeg 内核，Android 8.0 及以上启用完整双内核）：

| 安装包文件名 | 适用设备 |
| :--- | :--- |
| `app-arm64-v8a-release-v*.apk` | **64 位设备**（较新的电视盒子、Shield TV、外贸盒子、现代投影仪等优先选此包） |
| `app-armeabi-v7a-release-v*.apk` | **32 位系统**（请在历史发行版中下载 v0.1.0） |

> **选包小贴士**：不确定设备位数时，建议先装 `arm64-v8a`，若系统仅支持 32 位，请选择 v0.1.0 的 `armeabi-v7a`。安装后可在 **设置 → 关于与更新** 直接一键检测并覆盖升级（优先国内 Gitee 镜像）。

---

## 遥控器操作指南

### 浏览界面
- **顶部导航栏**：左右键丝滑切换「首页 / 电影 / 剧集 / 媒体库 / 搜索 / 服务器 / 设置」，按 **下键** 或再次按 **OK 键** 进入页面内容区。
- **快捷操作菜单**：在任意影片、剧集或媒体库卡片上 **长按 OK 键** 或按 **菜单键（三横键）**，直达切换已看、移出继续观看、隐藏媒体库或从服务器删除（含二次确认）。
- **分级返回**：滚入列表深处按 **返回键** 优先平滑回顶，首页再 **双击返回键** 安全退出应用。

### 观影界面
| 遥控按键 | 对应功能 |
| :--- | :--- |
| **短按 OK 键** | 播放 / 暂停（片头跳过提示亮起时，一键直跳片头） |
| **长按 OK 键** | 临时高倍速快进（松手立即恢复原速，可在设置自定义 1.5x–3.0x） |
| **左 / 右键** | 极速防抖快退 / 快进（长按渐进加速，松手即落关键帧） |
| **下键** | 直达选季选集 / 章节段落面板 |
| **上键** | 呼出完整无边界控制栏与进度条 |
| **菜单键** | 直达播放侧边设置抽屉 |
| **双击返回键** | 2.2 秒内连按两次安全退出播放器，防止误触 |

---

## 常见问题（FAQ）

<details>
<summary><b>Q：如何配置弹幕？应用自带弹幕源吗？</b></summary>

应用内置 60fps 原生弹幕渲染引擎，默认不内置私人弹幕服务器。前往 **设置 → 弹幕设置**（或手机扫码配置页）添加任意兼容弹弹play v2 接口的自建或公开服务（如 `danmu_api`、`misaka_danmu_server` 等，最多支持 5 个源并行匹配）即可自动匹配弹幕。
</details>

<details>
<summary><b>Q：播放杜比视界偏色或 ASS 动画字幕特效不显示怎么办？</b></summary>

观影中按 **菜单键** 或 **上键 → 设置** 切换到 **libmpv** 内核即可原生渲染 ASS/SSA 完整特效字幕与杜比视界 / HDR 色调映射；也可在 **设置 → 播放与解码** 中开启「杜比视界影片自动切 libmpv」与「ASS/SSA 特效字幕自动切 libmpv」。
</details>

<details>
<summary><b>Q：使用 302 网盘服或公益服怎么配置代理体验最好？</b></summary>

前往 **设置 → 网络与缓存 → 代理分流模式**，推荐设为 **「仅元数据走代理」**：海报、片库浏览和 302 跳转入口走代理，拿到真实网盘直链后视频流直接走本地宽带直连，既省代理流量又能跑满宽带，配合本地播放缓存体验最佳。
</details>

<details>
<summary><b>Q：老电视或低内存投影仪觉得动效偏重怎么办？</b></summary>

前往 **设置 → 界面与动效 → 界面动画效果**，默认「自动」已按硬件智能分级，你也可以手动切换为 **「少量动画」「精简动画」** 或 **「关闭动画」**，同时在「播放前过渡画面」中选择「直接黑屏」获得最干脆的响应速度。
</details>

---

## 反馈与许愿

遇到 Bug、电视/盒子适配问题，或者有很想要的新功能，欢迎随时提 **[Issue](../../issues)**！  
也可以给心仪的功能建议点个 👍，或者顺手点一颗 **Star ⭐** 支持持续更新。

---

## 请作者喝杯咖啡

如果希映让你的客厅观影更愉快，欢迎请作者喝杯咖啡 ☕：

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
