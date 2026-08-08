# Office Tab Manager

> A Windows desktop application that brings browser-style tab management to Microsoft Office documents (Word, Excel, PowerPoint).

---

## English Version

### Overview

**Office Tab Manager** unifies all open Office documents into a single tab bar. Instead of juggling overlapping Office windows, users can switch, arrange, and control every document from one place.

### Core Features

#### 1. Tab-based Document Management
- Automatically detects each open Office document and displays it as a tab with a colored app badge (W / E / P)
- Click a tab to switch to that document
- Double-click a tab to maximize its window
- Right-click a tab for a context menu
- Close individual documents from the tab's close button

#### 2. Document Operations
- Create new **Word** / **Excel** / **PowerPoint** documents via toolbar buttons
- Open existing Office files through a file dialog
- **Recent Files** list with one-click reopen and remove
- **Open Containing Folder** — locates the file in Windows Explorer
- **Close All (Save First)** — sequentially saves and closes every open document

#### 3. Window Arrangement
- Tile all Office windows on screen
- Maximize all documents at once
- Per-tab actions:
  - Switch
  - Restore
  - Maximize
  - Minimize
  - Minimize Others
  - Close

#### 4. UI & User Experience
- Modern dark theme
- Compact mode (tab bar only) / Full mode toggle
- Window pinning (always on top)
- Auto-refresh toggle to keep the tab list in sync with Office
- System tray integration:
  - Minimize to tray
  - "Close to tray" setting
  - One-time tray notification
- Multilingual interface: Simplified Chinese & English
- Keyboard shortcuts:

| Shortcut | Action |
|---|---|
| `Ctrl+W` | New Word |
| `Ctrl+E` | New Excel |
| `Ctrl+P` | New PowerPoint |
| `Ctrl+O` | Open File |
| `Ctrl+R` | Recent Files |
| `Ctrl+Shift+W` | Close All (Save First) |
| `Ctrl+Shift+M` | Maximize All |
| `F5` | Refresh |

#### 5. Persistence & Packaging
- User preferences saved to `config.json`:
  - Language
  - Close-to-tray setting
  - Recent files
  - Notification state
- Packaged as standalone `OfficeTabManager.exe`
- Also available as MSIX package

---

## 中文版

### 概述

**Office Tab Manager** 将所有打开的 Office 文档统一到一个标签栏中。用户无需在重叠的 Office 窗口间来回切换，而是集中管理所有文档的切换、排列与控制。

### 核心功能

#### 1. 标签页式文档管理
- 自动检测每一个打开的 Office 文档，并显示为带应用标识（W / E / P 彩色徽章）的标签页
- 单击标签切换到对应文档
- 双击标签最大化该窗口
- 右键标签弹出上下文菜单
- 通过标签页关闭按钮直接关闭单个文档

#### 2. 文档操作
- 通过工具栏按钮新建 **Word** / **Excel** / **PowerPoint** 文档
- 通过文件对话框打开已有的 Office 文件
- **最近打开**列表，支持一键重开与移除
- **打开所在文件夹** —— 在资源管理器中定位并选中该文件
- **全部关闭（先保存）** —— 依次保存并关闭所有打开的文档

#### 3. 窗口排列
- 平铺排列所有 Office 窗口
- 一键最大化所有文档
- 单标签操作：
  - 切换
  - 向下还原
  - 最大化
  - 最小化
  - 最小化其他文档
  - 关闭

#### 4. 界面与体验
- 现代深色主题
- 紧凑模式（仅显示标签栏）/ 完整模式切换
- 窗口置顶（始终在前）
- 自动刷新开关，保持标签列表与 Office 状态同步
- 系统托盘集成：
  - 最小化到托盘
  - "关闭时最小化到托盘"设置
  - 首次托盘提示仅显示一次
- 多语言界面：简体中文与英文
- 丰富的快捷键：

| 快捷键 | 功能 |
|---|---|
| `Ctrl+W` | 新建 Word |
| `Ctrl+E` | 新建 Excel |
| `Ctrl+P` | 新建 PowerPoint |
| `Ctrl+O` | 打开文件 |
| `Ctrl+R` | 最近打开 |
| `Ctrl+Shift+W` | 全部关闭（先保存） |
| `Ctrl+Shift+M` | 全部最大化 |
| `F5` | 刷新 |

#### 5. 持久化与打包
- 用户偏好保存于 `config.json`：
  - 语言
  - 关闭到托盘设置
  - 最近文件
  - 提示状态
- 可打包为独立可执行文件 `OfficeTabManager.exe`
- 同时提供 MSIX 安装包
