# GalaxyTimer Code Wiki

## 1. 项目概述

### 1.1 项目简介

**GalaxyTimer** 是一个基于 Python 和 PySide6 开发的桌面计时器软件。该项目采用模块化架构设计，实现了计时器核心逻辑、输入处理、语音播报和事件系统等核心功能。

### 1.2 基本信息

| 属性 | 说明 |
|------|------|
| **项目名称** | GalaxyTimer |
| **编程语言** | Python 100% |
| **GUI框架** | PySide6 (Qt for Python) |
| **打包工具** | PyInstaller |
| **语音合成** | pyttsx3 |
| **许可证** | MIT (推测) |

### 1.3 项目用途

GalaxyTimer 主要用于提供精确的计时功能，适用于以下场景：

- 倒计时计时
- 活动/比赛计时
- 任务时间管理
- 语音提醒

---

## 2. 项目架构

### 2.1 目录结构

```
GalaxyTimer/
├── .idea/                      # PyCharm IDE 配置目录
├── pyscript/                   # 主要源代码目录
│   ├── core/                   # 核心系统模块
│   │   ├── __init__.py
│   │   ├── core_input.py       # 输入处理模块
│   │   ├── core_timer.py       # 计时器核心模块
│   │   ├── core_voice.py       # 语音合成模块
│   │   └── core_event.py       # 事件系统模块
│   ├── logic/                  # 业务逻辑模块
│   │   ├── __init__.py
│   │   ├── main_window.py      # 主窗口逻辑
│   │   ├── helper/             # 辅助工具
│   │   ├── munu/               # 菜单逻辑
│   │   └── timer/              # 计时器相关逻辑
│   ├── widgets/                # UI 组件模块
│   │   ├── __init__.py
│   │   ├── button.py           # 按钮组件
│   │   ├── combo_box.py        # 组合框组件
│   │   ├── label.py            # 标签组件
│   │   ├── line_edit.py        # 行编辑组件
│   │   ├── menu.py             # 菜单组件
│   │   ├── scroll_bar.py       # 滚动条组件
│   │   ├── slider.py           # 滑块组件
│   │   ├── switch_button.py    # 开关按钮组件
│   │   ├── common/             # 通用组件
│   │   ├── component/          # 自定义组件
│   │   └── _rc/                # 资源编译文件
│   ├── resources/              # 资源子目录
│   │   └── config/             # 配置文件夹
│   └── galaxytimer.py          # 主程序入口
├── resources/                   # 全局资源目录
│   ├── config/                 # 配置文件
│   ├── icon/                   # 应用图标
│   ├── pet/                    # 宠物资源
│   └── timer_icon/             # 计时器图标
├── pack.bat                     # 打包脚本 (单文件模式)
├── pack2.bat                    # 打包脚本 (非单文件模式)
└── .gitignore                   # Git 忽略配置
```

### 2.2 模块依赖关系图

```
┌─────────────────────────────────────────────────────────────────┐
│                        galaxytimer.py                          │
│                         (主程序入口)                              │
└─────────────────────────┬───────────────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────────────┐
│                     Application (QApplication)                  │
│                     主应用程序实例                                │
└─────────────────────────┬───────────────────────────────────────┘
                          │
          ┌───────────────┼───────────────┐
          ▼               ▼               ▼
    ┌──────────┐    ┌──────────┐    ┌──────────┐
    │Core Input│    │Core Timer│    │Core Voice│
    └────┬─────┘    └────┬─────┘    └────┬─────┘
         │               │               │
         └───────────────┼───────────────┘
                         │
                         ▼
    ┌──────────────────────────────────────────────────────┐
    │              MainWindow (主窗口)                      │
    │              - 计时器显示                              │
    │              - 控制按钮                               │
    │              - 菜单栏                                 │
    └──────────────────────────────────────────────────────┘
                         │
          ┌──────────────┼──────────────┐
          ▼              ▼              ▼
    ┌──────────┐    ┌──────────┐    ┌──────────┐
    │ Widgets  │    │  Logic   │    │ Resources│
    │  组件层   │    │  业务逻辑 │    │  资源加载 │
    └──────────┘    └──────────┘    └──────────┘
```

---

## 3. 核心模块详解

### 3.1 主程序入口 (galaxytimer.py)

**文件路径**: `pyscript/galaxytimer.py`

**功能描述**: 应用程序的主入口点，负责初始化各核心模块、创建主窗口和启动主循环。

**关键组件**:

| 组件名称 | 类型 | 说明 |
|----------|------|------|
| `app` | QApplication | Qt 应用程序实例 |
| `main_window` | MainWindow | 主窗口对象 |
| `updateTimer` | QTimer | 帧循环定时器 (16ms ≈ 60FPS) |
| `g_TimeMs` | float | 全局时间戳 (毫秒) |

**核心流程**:

1. **路径设置**: 将 `pyscript` 和 `resources` 目录添加到 Python 路径
2. **模块初始化**: 依次初始化 core_input、core_timer、core_voice、core_event
3. **资源加载**: 加载 Qt 资源文件 (icons, stylesheets等)
4. **窗口创建**: 创建并显示主窗口
5. **主循环启动**: 启动 16ms 周期的定时器，进入 Qt 事件循环

**主要函数**:

| 函数名 | 参数 | 返回值 | 说明 |
|--------|------|--------|------|
| `Loop()` | 无 | 无 | 主循环函数，处理输入更新和计时器更新 |

### 3.2 核心输入模块 (core_input)

**文件路径**: `pyscript/core/core_input.py`

**功能描述**: 处理用户输入事件，包括键盘、鼠标等输入设备的交互。

**导出函数**:

| 函数名 | 参数 | 返回值 | 说明 |
|--------|------|--------|------|
| `Initialize()` | 无 | 无 | 初始化输入系统 |
| `Update()` | 无 | 无 | 更新输入状态，每帧调用 |

**使用方式**:

```python
from core import core_input

# 初始化
core_input.Initialize()

# 在主循环中更新
core_input.Update()
```

### 3.3 核心计时器模块 (core_timer)

**文件路径**: `pyscript/core/core_timer.py`

**功能描述**: 计时器的核心逻辑实现，负责计时、倒计时等功能。

**导出函数**:

| 函数名 | 参数 | 返回值 | 说明 |
|--------|------|--------|------|
| `Initialize()` | 无 | 无 | 初始化计时器系统 |
| `UpdateTimer(deltaMs)` | deltaMs: float | 无 | 更新计时器状态 |

**核心逻辑**:

- `deltaMs`: 自上一帧以来的时间增量（毫秒）
- 计时精度: 毫秒级
- 支持暂停、继续、重置等操作

**使用方式**:

```python
from core import core_timer

# 初始化
core_timer.Initialize()

# 在主循环中更新 (传入时间增量)
core_timer.UpdateTimer(deltaMs)
```

### 3.4 核心语音模块 (core_voice)

**文件路径**: `pyscript/core/core_voice.py`

**功能描述**: 使用 pyttsx3 实现文本转语音功能，提供语音播报服务。

**导出函数**:

| 函数名 | 参数 | 返回值 | 说明 |
|--------|------|--------|------|
| `Initialize()` | 无 | 无 | 初始化语音引擎 |
| `Speak(text)` | text: str | 无 | 播报指定文本 |

**依赖库**: `pyttsx3` - Python 文本转语音库

### 3.5 核心事件模块 (core_event)

**文件路径**: `pyscript/core/core_event.py`

**功能描述**: 实现事件系统，用于组件间的通信和解耦。

**导出函数**:

| 函数名 | 参数 | 返回值 | 说明 |
|--------|------|--------|------|
| `Initialize()` | 无 | 无 | 初始化事件系统 |

---

## 4. 业务逻辑模块 (logic)

### 4.1 主窗口逻辑 (main_window.py)

**文件路径**: `pyscript/logic/main_window.py`

**类名**: `MainWindow`

**功能描述**: 实现应用程序的主窗口界面，包含计时器显示、控制按钮和菜单栏。

**继承关系**: `QMainWindow`

**主要职责**:

- 创建和管理主界面布局
- 管理计时器的启动、暂停、停止
- 处理用户交互事件
- 显示计时结果

### 4.2 计时器逻辑 (timer/)

**目录路径**: `pyscript/logic/timer/`

**功能描述**: 计时器相关的业务逻辑封装。

**子模块**:

| 模块名 | 说明 |
|--------|------|
| `__init__.py` | 模块初始化 |
| 其他计时器相关模块 | 具体的计时器功能实现 |

### 4.3 菜单逻辑 (munu/)

**目录路径**: `pyscript/logic/munu/`

**功能描述**: 菜单相关的业务逻辑实现。

### 4.4 辅助工具 (helper/)

**目录路径**: `pyscript/logic/helper/`

**功能描述**: 通用辅助函数和工具类。

---

## 5. UI 组件模块 (widgets)

### 5.1 组件概览

widgets 模块提供了一套自定义的 Qt 组件，继承自 PySide6 原生组件并进行了样式定制。

### 5.2 组件列表

| 组件名 | 文件 | 基类 | 说明 |
|--------|------|------|------|
| 按钮 | `button.py` | QPushButton | 自定义样式按钮 |
| 组合框 | `combo_box.py` | QComboBox | 下拉选择框 |
| 标签 | `label.py` | QLabel | 文本显示标签 |
| 行编辑 | `line_edit.py` | QLineEdit | 单行文本输入 |
| 菜单 | `menu.py` | QMenu | 弹出菜单 |
| 滚动条 | `scroll_bar.py` | QScrollBar | 滚动条组件 |
| 滑块 | `slider.py` | QSlider | 滑动条组件 |
| 开关按钮 | `switch_button.py` | QAbstractButton | 切换开关 |

### 5.3 组件目录

| 目录名 | 说明 |
|--------|------|
| `common/` | 通用组件库 |
| `component/` | 复合组件/自定义组件 |
| `_rc/` | Qt 资源编译器输出目录 (包含 icons, stylesheets 等) |

---

## 6. 资源系统

### 6.1 资源目录结构

```
resources/
├── config/              # 配置文件 (JSON/YAML/INI)
├── icon/               # 应用图标 (.ico)
├── pet/                # 宠物/角色资源
└── timer_icon/         # 计时器专用图标

pyscript/resources/
└── config/             # 脚本内配置
```

### 6.2 资源加载方式

资源通过 Qt 的资源系统 (Qt Resource System) 管理，位于 `widgets/_rc/` 目录下的编译后资源文件。

```python
from widgets._rc import resource  # noqa - 加载预编译资源
```

### 6.3 图标资源

- **应用图标**: `resources/icon/icon.ico` - 打包时使用
- **计时器图标**: `resources/timer_icon/` - 计时器界面元素

---

## 7. 构建与打包

### 7.1 打包脚本

#### pack.bat (单文件模式)

```batch
@echo off
del .\GalaxyTimer.exe
pyinstaller -w -F --hidden-import=pyttsx3 ./pyscript/galaxytimer.py -i Resources/icon/icon.ico
move .\dist\galaxytimer.exe .\GalaxyTimer.exe
rd /s /q .\dist
rd /s /q .\build
del .\galaxytimer.spec
pause
```

**参数说明**:

| 参数 | 说明 |
|------|------|
| `-w` | Windows 窗口模式 (不显示控制台) |
| `-F` | 打包为单个可执行文件 |
| `--hidden-import=pyttsx3` | 强制包含语音模块 |
| `-i Resources/icon/icon.ico` | 设置应用图标 |
| `./pyscript/galaxytimer.py` | 主程序入口 |

#### pack2.bat (非单文件模式)

```batch
@echo off
del .\GalaxyTimer.exe
pyinstaller -w --hidden-import=pyttsx3 ./pyscript/galaxytimer.py -i Resources/icon/icon.ico
pause
```

**特点**: 不使用 `-F` 参数，生成目录形式的应用。

### 7.2 PyInstaller 配置要点

1. **隐藏导入**: 必须包含 `--hidden-import=pyttsx3`，因为 pyttsx3 是动态导入
2. **图标文件**: 需要提供 `.ico` 格式的 Windows 图标
3. **工作目录**: 运行时需确保资源目录可访问

---

## 8. 依赖关系

### 8.1 Python 依赖

| 包名 | 版本 | 用途 |
|------|------|------|
| PySide6 | 最新 | Qt for Python，GUI 框架 |
| pyttsx3 | 最新 | 文本转语音 |

### 8.2 标准库依赖

| 模块名 | 用途 |
|--------|------|
| `os` | 路径处理 |
| `sys` | 系统参数 |
| `time` | 时间相关功能 |

### 8.3 依赖安装

```bash
pip install PySide6 pyttsx3
```

---

## 9. 运行方式

### 9.1 开发模式运行

```bash
# 直接运行 Python 脚本
cd pyscript
python galaxytimer.py

# 或从项目根目录运行
python ./pyscript/galaxytimer.py
```

### 9.2 打包后运行

```bash
# 运行打包后的可执行文件
./GalaxyTimer.exe
```

### 9.3 主循环帧率

- **帧率**: 约 60 FPS (16ms/帧)
- **更新间隔**: `updateTimer.start(16)`

---

## 10. 代码规范与约定

### 10.1 模块导入顺序

```python
import os
import sys
import time

from PySide6.QtCore import *
from PySide6.QtWidgets import *

from logic.main_window import MainWindow
```

### 10.2 核心模块导入

```python
from core import core_input
from core import core_timer
from core import core_voice
from core import core_event
```

### 10.3 命名约定

| 类型 | 约定 | 示例 |
|------|------|------|
| 模块 | 小写下划线 | `core_input.py` |
| 类名 | 大驼峰 | `MainWindow`, `QTimer` |
| 函数 | 小写下划线 | `UpdateTimer()`, `Initialize()` |
| 全局变量 | 小写下划线前缀 g_ | `g_TimeMs` |

### 10.4 注释使用

- 模块级文档字符串: 使用中文
- 函数说明: 中文注释
- 关键逻辑: 行内注释说明

---

## 11. 扩展指南

### 11.1 添加新的 UI 组件

1. 在 `pyscript/widgets/` 目录创建新的 Python 文件
2. 继承相应的 Qt 基类
3. 在 `__init__.py` 中导出
4. 配置样式和资源

### 11.2 添加新的核心功能

1. 在 `pyscript/core/` 目录创建新模块
2. 实现 `Initialize()` 初始化函数
3. 在 `galaxytimer.py` 中导入并调用初始化
4. 在主循环 `Loop()` 中添加更新逻辑

### 11.3 添加新的计时器模式

1. 在 `pyscript/logic/timer/` 中创建新模块
2. 实现计时器逻辑
3. 在 `main_window.py` 中集成新模式

---

## 12. 常见问题

### 12.1 打包后资源找不到

**原因**: PyInstaller 打包后工作目录改变

**解决方案**: 使用 `os.path.dirname(os.path.abspath(__file__))` 获取正确路径

### 12.2 pyttsx3 语音不工作

**原因**: pyttsx3 可能需要额外的运行时引擎

**解决方案**: 确保系统已安装语音引擎 (Windows SAPI)

### 12.3 帧率不稳定

**原因**: 主循环阻塞或系统负载过高

**解决方案**: 优化 Update 函数执行时间，避免阻塞操作

---

## 13. 更新日志

### v1.0.0 (最新)

- 初始版本发布
- 基础计时器功能
- 语音播报支持
- 模块化架构

---

## 14. 贡献指南

### 14.1 开发环境要求

- Python 3.8+
- PyCharm / VS Code
- PySide6
- pyttsx3
- PyInstaller (用于打包)

### 14.2 开发流程

1. Fork 项目仓库
2. 创建功能分支
3. 进行开发调试
4. 提交 Pull Request
5. 代码审查后合并

---

*本文档由 GalaxyTimer 项目自动生成，最后更新于 2025年*
