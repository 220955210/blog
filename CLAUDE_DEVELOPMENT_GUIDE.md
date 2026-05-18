# GalaxyTimer 二次开发快速指南

## 安装 Claude Code

### Windows（PowerShell）
```powershell
irm https://claude.ai/install.ps1 | iex
```

### macOS / Linux / WSL
```bash
curl -fsSL https://claude.ai/install.sh | bash
```

验证安装：
```bash
claude --version
```

## 开始使用

### 1. 进入项目目录
```bash
cd /path/to/GalaxyTimer
```

### 2. 启动 Claude Code
```bash
claude
```

### 3. 登录（首次使用）
在 Claude Code 中输入 `/login`，然后在浏览器中完成认证。

## 常用功能

### 运行应用
使用 `/run-app` 命令快速启动 GalaxyTimer：
```
/run-app
```

### 打包应用
使用 `/pack-app` 命令打包成可执行文件：
```
/pack-app
```

### 添加新功能
使用 `/add-feature` 命令添加新功能：
```
/add-feature 新功能名称 功能描述
```

### 修复 bug
使用 `/fix-bug` 命令修复问题：
```
/fix-bug bug描述
```

## 典型开发场景示例

### 场景 1：添加新的计时器功能

在 Claude Code 中输入：
```
请帮我添加一个番茄钟（Pomodoro Timer）功能，要求：
1. 默认工作 25 分钟，休息 5 分钟
2. 有工作和休息状态的视觉区分
3. 完成后有语音提示
```

### 场景 2：修改 UI 组件

在 Claude Code 中输入：
```
请帮我修改按钮组件的样式，让它更符合现代设计风格，使用渐变色。
```

### 场景 3：添加新的语音功能

在 Claude Code 中输入：
```
请帮我在 core_voice.py 中添加一个倒计时报数功能，每10秒播报一次剩余时间。
```

### 场景 4：修复问题

在 Claude Code 中输入：
```
/fix-bug 计时器在暂停后重新开始时，时间显示不正确
```

## 项目结构回顾

- **主入口**: `pyscript/galaxytimer.py`
- **核心模块**: `pyscript/core/`
- **业务逻辑**: `pyscript/logic/`
- **UI 组件**: `pyscript/widgets/`
- **资源文件**: `resources/`

## 注意事项

1. 不要修改 `pyscript/widgets/_rc/` 下的文件，这些是编译生成的
2. 遵循现有代码风格
3. 测试后再提交
4. 使用中文交流
