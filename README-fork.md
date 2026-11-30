# MicMask 普通模式版（Fork）

> 基于 [Taocrypt/MicMask](https://github.com/Taocrypt/MicMask)（GPL-3.0）的裁剪版：
> **去掉 Shizuku / ROOT / 系统权限模式，只保留普通模式（录播 + 外放），仅用基础权限。**

## 和上游的区别

| 项目 | 上游 MicMask | 本 fork |
|---|---|---|
| 麦克风注入（实时接管目标 App） | ✅ Shizuku / ROOT | ❌ 移除 |
| 普通模式（录一句再放 / 外放） | ✅ | ✅ 唯一模式 |
| 需要 ROOT | 不需要但 Shizuku 需安装 | ❌ 完全不需要 |
| 需要的权限 | RECORD_AUDIO + Shizuku 授权 | RECORD_AUDIO、前台服务等基础权限 |
| 虚拟声卡 | ✅（需 Shizuku） | ❌ 移除 |
| 文件变声 / TTS / 音效包 | ✅ | ✅ 保留 |

## 仍在的功能（全部走普通模式）

- AI 实时变声（录播形式：按住录一句，松手转换并从扬声器播放）—— 普通变声
- 文件变声（整段音频转换，可导出）
- 文字转语音（GPT-SoVITS）
- 音效包 / 虚拟声卡面板保留但禁用注入

## 构建

### 本地

```bash
# JDK 17 + Android SDK（compileSdk 37）+ NDK 28.2
./gradlew :app:assembleDebug
```

### GitHub Actions（远程编译）

推送到 GitHub 后自动构建，产物在 Actions 页 Artifacts 下载：

```yaml
# .github/workflows/build-apk.yml 已配置
on:
  push:
    branches: [ main, master ]
  workflow_dispatch:  # 手动触发
```

产物：`app/build/outputs/apk/debug/app-debug.apk`

调试包自带 debug 签名，安装即用（不需要配置任何签名密钥）。

## 许可证

GPL-3.0。继承上游 MicMask 的许可证与声明（见 `LICENSE`、`NOTICE.md`）。

> 注意：本 fork 移除 Shizuku 依赖是基于 GPL-3.0 的合法修改与再分发；上游版权与声明保留。

## 致谢

- [Taocrypt/MicMask](https://github.com/Taocrypt/MicMask)（GPL-3.0）
- [compose-miuix-ui/miuix](https://github.com/compose-miuix-ui/miuix)（Apache-2.0）
- [Kyant0/AndroidLiquidGlass](https://github.com/Kyant0/AndroidLiquidGlass)（Apache-2.0）
- [feice11/mochi-compose](https://github.com/feice11/mochi-compose)（Apache-2.0）
- [enaium/webrtc-aec3](https://github.com/enaium/webrtc-aec3)
- ONNX Runtime、Shizuku（上游声明见 NOTICE.md）