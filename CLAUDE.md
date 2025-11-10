# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 用中文回复用户的所有内容！

## 项目概述

这是一个基于HTML的AI智能贪吃蛇游戏，具有先进的智能寻路功能。整个项目包含在单个HTML文件（`snake-game.html`）中，包括：

- **AI贪吃蛇游戏**: 具有AI控制和玩家控制两种模式的智能贪吃蛇游戏
- **先进AI**: 使用广度优先搜索（BFS）寻路算法实现自主蛇的移动
- **安全策略**: 实现区域可访问性计算以避免被困
- **现代UI**: 玻璃态设计与动画和响应式布局

## 架构

### 核心组件

- **AISnakeGame类** (`snake-game.html:279-858`): 主要游戏逻辑控制器
  - 游戏状态管理（运行、暂停、游戏结束）
  - 蛇的移动和碰撞检测
  - 使用BFS算法的AI寻路
  - 渲染和动画系统

- **AI系统** (`snake-game.html:503-661`):
  - `calculateAIMove()`: 主要AI决策制定
  - `findShortestPath()`: BFS最优路径搜索实现
  - `useSafetyStrategy()`: 当找不到食物路径时的备用策略
  - `calculateAreaAccessibility()`: 评估空间可用性以避免陷阱

- **渲染系统** (`snake-game.html:690-821`):
  - 基于Canvas的2D渲染，具有彩虹渐变效果
  - 网格叠加和视觉反馈
  - 具有动态眼睛定位的动画蛇
  - 苹果样式的食物渲染

### 主要特性

- **双控制模式**: AI控制和玩家控制（键盘/WASD）
- **智能AI**: 避免墙壁、自身碰撞，使用最优路径搜索
- **安全机制**: 评估可访问区域以防止被困
- **视觉美化**: 彩虹渐变、动画、玻璃态UI
- **游戏状态**: 开始、暂停、重置、游戏结束，包含高分跟踪

## 开发

### 运行游戏
只需在现代浏览器中打开`snake-game.html`。无需构建过程或依赖项。

### 游戏控制
- **玩家模式**: 方向键或WASD进行移动
- **AI模式**: 使用寻路算法自动控制
- **UI控制**: 开始/暂停/重置按钮、模式切换、网格大小和速度调整

### 文件结构
```
/
├── snake-game.html    # 完整游戏实现（HTML/CSS/JavaScript）
└── CLAUDE.md         # 本文档文件
```

### 关键算法
- **BFS寻路**: 寻找从蛇头到食物的最短路径
- **碰撞检测**: 墙壁和自身碰撞检查
- **区域可访问性**: 洪水填充算法计算可用空间
- **安全策略**: 选择最大化未来选项的移动

### 技术细节
- 纯原生JavaScript（无外部依赖）
- Canvas 2D渲染API
- LocalStorage用于高分持久化
- 响应式CSS与玻璃态设计
- 键盘和UI控制的事件驱动架构