# 中国长征路线为什么这么走 · 两折口播同步版

一个单页地图动画：用「两折」的叙事结构解释长征路线的走向，**动画严格跟随口播时间戳**。

在线观看：**https://resularbird-lgtm.github.io/changzheng-route/**

## 文件

- `index.html` —— 页面本体：地图 SVG、动画时间轴、字幕、脚本（原文件名 `demo-v4-长征两折口播同步版.html`）。
- `voice.mp3` —— 逐词对齐的口播音频，157.97s，48kbps 单声道（原为 96kbps 内嵌，现拆出以加快首屏加载）。
- `gsap.min.js` —— GSAP 3.12.5（GreenSock 标准许可，https://gsap.com/standard-license ），页面本地引用，
  不需要联网。

## 怎么用

打开页面点「点击开始播放」，全程约 2 分 41 秒；下方有进度条、字幕开关、静音、重播。
建议用 Chrome / Safari / Edge 桌面浏览器，全屏观看。

## 说明

- 只有 `gsap.min.js` 和 `voice.mp3` 是外部文件，其余素材（4 张照片、字幕、地图）全部内嵌在 HTML 里。
- 没有引入任何第三方 CDN（不依赖 jsDelivr / unpkg / Google Fonts），Pages 挂掉时本地双击也能跑。
- 页面里「档案摘录」卡片带「出处待补」占位，是原 demo 的状态，未改动。
