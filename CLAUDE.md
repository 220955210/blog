# GalaxyTimer 项目开发指南

## 1. 项目概述

GalaxyTimer 是一个基于 Python 和 PySide6 开发的桌面计时器软件。该项目采用模块化架构设计，实现了计时器核心逻辑、输入处理、语音播报和事件系统等核心功能。

- **项目类型**: 桌面应用程序
- **主要语言**: Python
- **UI框架**: PySide6
- **语音合成**: pyttsx3
- **打包工具**: PyInstaller

## 2. 技术栈详情

### 核心依赖
- Python 3.8+
- PySide6 (Qt for Python)
- pyttsx3
- time (标准库)
- os (标准库)
- sys (标准库)

### 开发工具
- PyInstaller (打包)
- Git (版本控制)

## 3. 目录结构规范

```
GalaxyTimer/
├── .idea/                          # PyCharm IDE 配置（不提交）
├── .claude/                        # Claude Code 配置（新添加）
├── pyscript/                       # 主要源代码
│   ├── core/                       # 核心系统模块
│   │   ├── core_input.py           # 输入处理
│   │   ├── core_timer.py           # 计时器核心
│   │   ├── core_voice.py           # 语音合成
│   │   └── core_event.py           # 事件系统
│   ├── logic/                      # 业务逻辑
│   │   ├── main_window.py          # 主窗口逻辑
│   │   ├── helper/                 # 辅助工具
│   │   ├── munu/                   # 菜单逻辑
│   │   └── timer/                  # 计时器逻辑
│   ├── widgets/                    # UI 组件
│   │   ├── button.py               # 按钮组件
│   │   ├── combo_box.py            # 组合框
│   │   ├── label.py                # 标签
│   │   ├── line_edit.py            # 行编辑
│   │   ├── menu.py                 # 菜单
│   │   ├── scroll_bar.py           # 滚动条
│   │   ├── slider.py               # 滑块
│   │   ├── switch_button.py        # 开关按钮
│   │   ├── common/                 # 通用组件
│   │   ├── component/              # 自定义组件
│   │   └── _rc/                    # 资源编译文件
│   └── galaxytimer.py              # 主程序入口
├── resources/                      # 全局资源
│   ├── config/                     # 配置文件
│   ├── icon/                       # 应用图标
│   ├── pet/                        # 宠物资源
│   └── timer_icon/                 # 计时器图标
├── pack.bat                        # 打包脚本（单文件）
├── pack2.bat                       # 打包脚本（非单文件）
├── .gitignore                      # Git 忽略配置
└── CLAUDE.md                       # 本文档
```

## 4. 核心模块说明

### 主程序 (galaxytimer.py)
- **入口文件**: `pyscript/galaxytimer.py`
- **功能**: 初始化核心模块、创建主窗口、启动主循环
- **关键函数**: `Loop()` - 主循环函数

### 核心模块 (core/)
| 模块 | 文件名 | 功能 |
|------|--------|------|
| 输入处理 | `core_input.py` | 处理用户输入，键盘、鼠标等 |
| 计时器 | `core_timer.py` | 计时器核心逻辑，暂停、继续、重置 |
| 语音合成 | `core_voice.py` | 使用 pyttsx3 进行语音播报 |
| 事件系统 | `core_event.py` | 事件发布订阅系统 |

### 业务逻辑 (logic/)
- **主窗口**: `main_window.py` - 继承自 QMainWindow
- **菜单**: `munu/` - 菜单逻辑
- **计时器**: `timer/` - 计时器业务逻辑
- **辅助工具**: `helper/` - 通用辅助函数

### UI 组件 (widgets/)
继承自 PySide6 原生组件的自定义组件，都在 `widgets/` 目录下。

## 5. 编码规范

### 5.1 通用规范
- 使用 Python 3.8+ 语法
- 变量和函数使用 snake_case 命名
- 类名使用 PascalCase
- 常量使用 UPPER_SNAKE_CASE
- 每个文件不超过 300 行代码
- 每个函数不超过 50 行代码

### 5.2 PySide6 规范
- 使用信号槽机制进行组件通信
- UI 组件继承自相应的 PySide6 基类
- 优先使用布局管理器而不是绝对定位
- 事件处理使用 event 方法

### 5.3 导入规范
```python
# 标准库导入
import os
import sys
import time

# 第三方库导入
from PySide6.QtCore import *
from PySide6.QtWidgets import *

# 项目内部导入
from core import core_input
from core import core_timer
from logic.main_window import MainWindow
```

## 6. 开发命令

### 运行项目
```bash
cd pyscript
python galaxytimer.py
```

### 打包项目（单文件）
```bash
pack.bat
```

### 打包项目（非单文件）
```bash
pack2.bat
```

## 7. Git 规范
- 提交信息使用中文
- 分支命名：`feature/xxx`、`bugfix/xxx`、`hotfix/xxx`
- `.gitignore` 已包含 `.idea/`、`.claude/settings.local.json` 等

## 8. Claude 行为准则

### 8.1 必须遵守
- 严格遵循上述所有编码规范
- 所有代码更改必须包含清晰的注释
- 不要修改配置文件除非明确要求
- 不要执行危险的系统命令（如 rm -rf、sudo 等）
- 使用中文回复和注释

### 8.2 优先选择
- 优先使用项目中已有的工具函数和组件
- 优先遵循现有代码风格
- 优先使用 PySide6 提供的标准功能

### 8.3 禁止行为
- 禁止引入不必要的新依赖
- 禁止修改 `pyscript/widgets/_rc/` 下的资源文件（这些是编译生成的）
- 禁止删除或重命名核心模块文件
