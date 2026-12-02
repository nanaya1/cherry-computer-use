## [2026-12-02 17:20] | Task: 验证 MEA Cowork 原生权限显示名

### 🤖 Execution Context
* **Agent ID** `Codex`
* **Base Model** `GPT-6`
* **Runtime** `Codex desktop on macOS arm64`

### 📥 User Query
> 基于 Cherry Computer Use 的 fork 验证原生组件的品牌替换。

### 🛠 Changes Overview
**Scope** macOS 原生组件和本地打包脚本

- 权限诊断和 CLI 帮助读取 bundle 显示名。构建产物和无 bundle 场景默认显示 MEA Cowork 品牌。
- 使用 SDK 0.1.11 验证重建组件能连接、读取权限状态并找到计算器。Swift 测试执行 202 项，其中 1 项跳过，0 项失败。
- 将重建组件装入独立签名的 MEA Cowork macOS 测试包。授权后成功点击计算器数字 8，截图显示 78。

### 🧠 Design Intent (Why)
继续使用现有 Bundle ID 和 SDK 查找的旧文件名，允许当前宿主用原有加载规则测试新的原生文案。

### 📁 Files Modified
- `apps/OpenComputerUse/Sources/OpenComputerUse/MacOSAppAgentProxy.swift`
- `packages/OpenComputerUseKit/Sources/OpenComputerUseKit/AccessibilitySnapshot.swift`
- `packages/OpenComputerUseKit/Sources/OpenComputerUseKit/OpenComputerUseCLI.swift`
- `packages/OpenComputerUseKit/Sources/OpenComputerUseKit/Permissions.swift`
- `scripts/build-open-computer-use-app.sh`
- `docs/ARCHITECTURE.md`
