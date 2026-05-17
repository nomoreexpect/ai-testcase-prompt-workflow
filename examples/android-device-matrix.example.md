# Android 设备矩阵示例

## 覆盖目标

覆盖 Android 主流版本、典型厂商 ROM、关键权限状态、网络状态、屏幕形态和性能分层。该矩阵用于生成 Android 差异化补充测试用例。

## 设备矩阵

| 设备ID | 品牌/型号 | Android版本 | ROM | 屏幕/形态 | 性能分层 | 重点风险 |
| --- | --- | --- | --- | --- | --- | --- |
| AND-001 | Google Pixel 8 | Android 14 | 原生 Android | 2400x1080, 120Hz | 高端 | 新系统基线、前台服务、照片选择器 |
| AND-002 | Xiaomi 13 | Android 13 | MIUI 14 | 2400x1080, 120Hz | 高端 | 通知权限、电池优化、后台限制 |
| AND-003 | OPPO Reno 8 | Android 12 | ColorOS 12 | 2400x1080, 90Hz | 中端 | 权限二次确认、自启动、相册选择 |
| AND-004 | vivo Y 系列 | Android 11 | OriginOS | 1600x720, 60Hz | 低端 | 内存压力、页面恢复、弱网 |
| AND-005 | Samsung Galaxy Z Fold | Android 14 | One UI | 折叠屏 | 高端 | 折叠/展开、多窗口、布局重排 |
| AND-006 | Huawei Mate 系列 | Android 12 兼容层 | HarmonyOS | 2700x1224 | 高端 | 推送通道、定位、后台保活 |

## 权限矩阵

| 权限 | 状态 |
| --- | --- |
| 通知 | 允许、拒绝 |
| 定位 | 精确、模糊、拒绝、仅本次允许 |
| 相机 | 允许、拒绝、不再询问 |
| 相册/媒体 | 全部允许、部分允许、拒绝 |
| 麦克风 | 允许、拒绝 |

## 系统状态矩阵

| 状态 | 取值 |
| --- | --- |
| 网络 | Wi-Fi、5G、弱网、断网、Wi-Fi 切换 5G、VPN |
| 电量 | 正常、省电模式、低电量 |
| 显示 | 浅色模式、深色模式、字体 1.0、字体 1.3、显示大小放大 |
| 应用状态 | 首次安装、覆盖安装、后台恢复、进程被杀后恢复 |

## 使用方式

将本矩阵填入 [../prompts/08-android-device-differential-testing.md](../prompts/08-android-device-differential-testing.md) 的 `{Android 设备矩阵}` 占位符，并结合业务关键链路生成差异化补充用例。
