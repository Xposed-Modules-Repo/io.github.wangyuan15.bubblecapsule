# 气泡胶囊 · BubbleCapsule

把 Flyme / HyperOS 那种「顶部胶囊」形态做进通知、音乐、下载、通话和消息场景的 LSPosed 模块。支持 SystemUI 宿主注入、公开 API 承载与 App 自绘兜底，不依赖单一 Flyme 官方实况协议。

## 功能

- **通知收纳**：按应用归组入队，收纳花朵上显示未读数，点花轮播；点击胶囊按通知 PendingIntent 跳回原应用。
- **统一大面板**：单条消息、多行消息、音乐、下载和通话共用同一套面板几何、停留计时、补位与收起逻辑；新消息可直接追加到已展开面板。
- **音乐胶囊**：MediaSession 全局监听，展示封面、标题、副标题和播放控制；支持下滑收起、滑动切歌、点花展开播放器，并对会话丢失和退场动画竞态做了兜底。
- **下载 / 通话常驻行**：下载进度与通话计时同步；通话行置顶，接听/挂断为矢量听筒图标，接通后可在听筒与免提之间切换。
- **小面板与应用行**：支持应用图标、联系人头像、多行消息分组、拆窗动画和 4 大 + 4 小同拍布局。
- **材质与背景**：宿主行窗和 App 行窗统一磨砂/玻璃材质；非 root 场景可使用桌面壁纸作为折射来源，横屏采用背景层 30%、内容层 70% 的分层透明度。
- **横屏与全屏守护**：游戏、视频和全屏场景自动调整落位与显隐；root 或 Shizuku 可用时，下拉状态栏可临时唤出胶囊盒约 5 秒。
- **胶囊盒设置**：一级分组卡片进入二级设置页，滑杆、开关、位置调整和诊断弹窗均为应用内自绘。
- **诊断与测试台**：记录通知监听、宿主注入、跨进程 ACK、窗口几何、动画帧率、root/Shizuku 和测试行为；测试台可一键复位测试胶囊与测试数据。

## 运行要求

- Android 8.0（API 26）及以上，targetSdk 34；
- LSPosed 或兼容框架，需支持 **libxposed API 102**（现代 API）；
- 已在 Flyme 12 / MEIZU 20 Pro 上重点实测，其他 ROM 的宿主注入与状态栏行为可能不同。

## 安装

1. 安装 APK；
2. 在 LSPosed 中启用「气泡胶囊」；
3. 作用域勾选 **系统框架（android）** 与 **系统界面（com.android.systemui）**，两项缺一不可；
4. 重启手机或重启对应作用域；
5. 打开模块应用，授予「通知使用权」和「悬浮窗」权限，并按需选择接管应用。

## 已知限制

- 宿主注入、公开 API 与 App 自绘会按可用性自动回落；个别 ROM、SystemUI 版本或全屏场景仍可能进入兜底画法。
- 系统级背景模糊依赖 `setBackgroundBlurRadius` 等系统能力，不可用时会退回快照磨砂或半透明材质。
- 横屏/全屏守护中的临时唤出依赖 root 或 Shizuku 特权通道；无特权时保持默认隐藏策略。
- 高德导航等应用的转向图标依赖界面探测，命中率会随目标应用版本变化。
- HyperOS 桌面启动器、部分第三方 ROM 和定制状态栏上的触摸、落位或桌面折射仍可能存在兼容问题。
- 免提切换优先使用通话通知 Action，其次走系统音频接口；个别 ROM 可能拦截音频路由切换。

## 版本

当前 **1.06.08（vc608）**。包名 `io.github.wangyuan15.bubblecapsule`，minSdk 26 / targetSdk 34，APK 约 1.60 MB，使用 APK Signature Scheme v2/v3 签名。

> 从旧包名 `com.example.dynamicislandxposed` 升级需要先卸载旧版：包名变化后属于另一个应用，设置不会保留，LSPosed 作用域也需要重新启用。

## 链接

- 源码与更新日志：https://github.com/wangyuan15/BubbleCapsule-Flyme
- 1.06.08 Release：https://github.com/wangyuan15/BubbleCapsule-Flyme/releases/tag/v1.06.08
- 问题反馈：https://github.com/wangyuan15/BubbleCapsule-Flyme/issues
