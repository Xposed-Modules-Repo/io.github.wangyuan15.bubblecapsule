# 气泡胶囊 · BubbleCapsule

把 Flyme / HyperOS 那种「顶部胶囊」形态做进通知、音乐、下载和通话里的 LSPosed 模块。模块自绘窗口，注入 SystemUI 后用系统窗口类型压住状态栏，不依赖 Flyme 官方实况协议。

## 功能

- **通知收纳**：按应用归组入队，收纳花朵上显示未读数，点花轮播；点击胶囊按通知 PendingIntent 跳回原应用。
- **音乐胶囊**：MediaSession 全局监听，封面 / 标题 / 副标题 / 播放控制，可下滑收起、横滑切歌，收起后收进花朵。
- **下载 / 通话常驻行**：下载进度与通话计时同步；通话未挂断时始终常驻，不参与自动回缩。
- **通话胶囊**：来电/通话中作为大胶囊第一行，接听/挂断为矢量听筒图标；接通后可切「听筒 ⇄ 免提」（优先点通话通知自带的免提 Action，其次由系统上下文调 `AudioSystem.setForceUse`，最后退回 `AudioManager`）。
- **统一大面板**：单条消息和多行内容走同一块大面板；新消息追加行，不再因为只有一条就另开宿主单条窗。大胶囊、小面板和花共用同一套落位、停留计时与收起入口。
- **花统一管理**：App 花窗、岛窗花、状态栏注入花和设置页预览花共用一张承载表；有消息或在播时显示，全部收空后统一收起。
- **胶囊盒（设置）**：一级分组卡片 → 二级页整页横幅推移，滑杆 / 开关 / 诊断弹窗全部自绘；位置、尺寸、宽度、停留时长均可调。
- **诊断**：通知监听状态、胶囊归属应用（名字 + 包名 + 分身 user）、窗口树、事件链路、顶部结构抓帧。

## 运行要求

- Android 8.0（API 26）及以上，targetSdk 34；
- LSPosed 或兼容框架，需支持 **libxposed API 102**（现代 API）；
- 已在 Flyme 12 / MEIZU 20 Pro 实测；HyperOS 桌面胶囊盒存在已知问题，见「已知限制」。

## 安装

1. 安装 APK；
2. 在 LSPosed 里启用「气泡胶囊」；
3. 作用域勾选 **系统框架（android）** 与 **系统界面（com.android.systemui）**，两项缺一不可；
4. 重启手机（或重启作用域）；
5. 打开模块应用，授予「通知使用权」与「悬浮窗」，按需勾选要接管的 App。

## 已知限制

- 大胶囊仍以 App 自绘的公开 API 为主；SystemUI 注入侧继续负责单条消息和收纳小面板，四行大胶囊的完整注入尚未并入本版。
- 胶囊真背景模糊走系统 `setBackgroundBlurRadius`：Flyme 12 实测可用，其它 ROM 未逐一验证；不可用时自动退回快照磨砂。
- 高德导航转向图标靠命中探测，命中率因版本而异；导航信息优先推 Flyme 实况；
- HyperOS 桌面（启动器）上胶囊盒可能点不动、音乐在播时花瓣消失后别处重冒，尚未适配；
- 免提走系统侧 `AudioSystem.setForceUse`，个别 ROM 会拦截，此时按钮状态会变但路由不一定跟着变（诊断里有读回值）。

## 版本

当前 1.04.10（vc375）。包名 `io.github.wangyuan15.bubblecapsule`，minSdk 26 / targetSdk 34，APK 约 1.47 MB（R8 只收缩第三方库、模块自身整包保留，且关闭了代码优化）。

> 从旧包名 `com.example.dynamicislandxposed` 升级需要先卸载旧版：包名变了就是另一个应用，设置不会保留，LSPosed 里也要重新启用。

## 链接

- 源码与更新日志：https://github.com/wangyuan15/BubbleCapsule-Flyme
- 问题反馈：https://github.com/wangyuan15/BubbleCapsule-Flyme/issues
