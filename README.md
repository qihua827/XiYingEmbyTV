<p align="center">
  <img src="./assets/banner.png" alt="希映 · XI CINEMA" width="520" />
</p>

<h1 align="center">希映 · XiYingEmbyTV</h1>

<p align="center">
  一款给 Android TV 与投影仪做的 Emby / Jellyfin 客户端
</p>

---

## 为什么做这个

原因很简单：最近 AI Token 额度比较充裕，加上自己买了个投影仪在家看片，总有些奇奇怪怪的小想法想按自己的习惯来，干脆顺手攒了一个更合自己脾气的客户端。

目前肯定还有不少 Bug，不过我自己每天在投影仪上正常看电影、追剧、挂字幕刷弹幕已经完全没问题了，发出来给有同样需求的朋友一起用。

## 界面预览

<table>
  <tr>
    <td align="center">
      <img src="./assets/preview_home.jpg" width="420" alt="首页" /><br/>
      <sub>首页 · 继续观看与媒体库直达</sub>
    </td>
    <td align="center">
      <img src="./assets/preview_movies.jpg" width="420" alt="电影片库" /><br/>
      <sub>电影片库 · 多维筛选海报墙</sub>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="./assets/preview_shows.jpg" width="420" alt="剧集片库" /><br/>
      <sub>剧集片库 · 追剧角标与状态筛选</sub>
    </td>
    <td align="center">
      <img src="./assets/preview_player.jpg" width="420" alt="播放界面" /><br/>
      <sub>播放界面 · 选集 / 片头片尾 / 字幕 / 弹幕</sub>
    </td>
  </tr>
</table>

<p align="center">
  <img src="./assets/preview_remote.jpg" width="260" alt="手机扫码遥控" /><br/>
  <sub>手机扫码遥控 · 实时进度拖动 / 倍速 / 弹幕 / 电视音量</sub>
</p>

## 主要功能

1. **大屏遥控体验**：专为电视与投影仪遥控器优化操作，首页直达继续观看与媒体库分类。
2. **多服务器与多线路**：同时支持 Emby / Jellyfin，支持多服合并展示、单服多线路测速切换。
3. **双内核播放**：内置双播放内核，支持自由切换，兼容杜比视界与 ASS 特效字幕。
4. **字幕支持**：支持内封与外挂字幕、在线字幕搜索、主副双字幕，支持自由调整字号、亮度与位置。
5. **弹幕支持**：支持弹幕播放，可自行配置最多 5 个兼容弹弹play 的弹幕源（遥控器或手机扫码均可编辑）。
6. **跳过片头片尾**：支持自动/手动跳过片头与片尾、一键按当前时间标记并应用整部剧，支持自动连播下一集。
7. **手机扫码遥控**：局域网内扫码直连，支持手机搜片按剧集选季选集点播、拖动播放进度、调节电视音量、切倍速与配置服务器。
8. **网络代理与备份**：支持 HTTP / SOCKS5 分流代理，支持配置导出与导入。

## 下载安装

前往 **[Releases](../../releases/latest)** 下载最新版本 APK（支持 Android 6.0 及以上；Android 6 / 7 自动使用 Media3 + FFmpeg 内核，Android 8.0 及以上支持完整双内核）：

| 安装包 | 适用设备 |
| :--- | :--- |
| `app-armeabi-v7a-release-v*.apk` | 32 位设备（大部分电视、投影仪优先选这个） |
| `app-arm64-v8a-release-v*.apk` | 64 位设备（较新的高端盒子、Shield TV 等） |

> 不确定设备架构的话，先装 `arm64-v8a`，装不上再装 `armeabi-v7a` 即可。

## 使用说明

1. 安装 APK 到电视或投影仪；
2. 打开 **希映**，使用遥控器或手机扫码添加 Emby / Jellyfin 服务器即可开始看片；
3. 需要弹幕或代理的，可在设置页用遥控器直接填写，或扫码用手机编辑。

## 反馈与许愿

遇到 Bug 或者有想要的功能，欢迎直接提 **[Issue](../../issues)**。  
**如果提同一个功能的人很多，一定会认真考虑加上的！**（也可以给已有 Issue 点个 👍。）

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
