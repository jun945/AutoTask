# AutoTask（自动任务）版本归档记录

本仓库 Fork 自原作者 [xjunz/AutoTask](https://github.com/xjunz/AutoTask)（Apache-2.0）。上游公开源码停留在 `v1.1.3r04`（commit `50efc67`），且原 README 中的第三方下载链接已失效；本分支补充归档官方正式版安装包（原版签名，未做任何修改），便于直接下载与长期留存。

## 版本表

| 版本 | versionCode | 包名 | 产物 | 体积 | 签名 | 状态 |
| --- | --- | --- | --- | --- | --- | --- |
| **v1.4.7r56** | **56** | `top.xjunz.tasker` | `release/AutoTask-v1.4.7r56.apk` | 5,831,058 B (5.56 MiB) | 原作者官方签名（`CN=XJUNZ, ST=ZJ, C=CN`） | **当前归档版** |
| v1.1.3r04 | 17 | `top.xjunz.tasker` | 仓库源码 | — | — | 上游最后开源版本 |

## v1.4.7r56 校验信息

- **文件**：`release/AutoTask-v1.4.7r56.apk`
- **包名**：`top.xjunz.tasker`
- **版本**：`versionName = 1.4.7r56` / `versionCode = 56`
- **SDK 要求**：`minSdkVersion = 24`（Android 7.0+），`targetSdkVersion = 34`（Android 14）
- **APK SHA-256**：`34ee7e9f8b16fe7e9310f8af1aa23747d50de2464d784459e665814967df71b5`
- **签名证书验证**（`apksigner verify --print-certs`）：
  - Subject DN：`CN=XJUNZ, ST=ZJ, C=CN`
  - Cert SHA-256：`9417aaeaaff83f3fe0af310f784ddc32d1a1f3e6b9693973540a05e1085ca54c`
  - Cert SHA-1：`32b0bbd80683c470e4ca3943e96440a88f9e9d5f`

## 常见安装与使用注意（Android 13 / 14 / ColorOS）

1. **录制手势或启动悬浮助手提示「启动悬浮助手失败」**
   - 浏览器侧载安装的应用在 Android 13+ / ColorOS 上会触发受限设置（ECM），导致无障碍服务 `A11yAutomatorService` 被系统策略拦截。
   - **系统界面解法**：设置 → 应用管理 → 自动任务 → 右上角 `⋮` → **允许受限设置**，同时确认已开启悬浮窗权限。
   - **ADB / Shizuku 解法**：
     ```sh
     pm grant top.xjunz.tasker android.permission.SYSTEM_ALERT_WINDOW
     appops set top.xjunz.tasker ACCESS_RESTRICTED_SETTINGS allow
     ```
2. **定时常驻任务在锁屏后未触发**
   - 请为「自动任务」和「Shizuku」开启完全允许后台运行、自启动、无电池优化，并在系统设置中关闭应用速冻。
