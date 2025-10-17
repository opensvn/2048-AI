# 2048-AI Architecture

## 项目概述
2048-AI 是一个基于浏览器的 2048 益智游戏实现，融合了自动求解算法。项目在原版 2048 前端的基础上，增加了提示与自动运行能力，通过迭代加深的 Alpha-Beta 搜索算法自动寻找最优移动策略。该仓库完全静态，无需后端服务即可在本地或静态托管平台运行。

## 技术栈
- **HTML5**：页面结构与容器布局。
- **CSS3 / SCSS**：界面样式，包含主要样式（`main.scss`/`main.css`）与 AI 控件样式（`ai.css`）。
- **原生 JavaScript (ES5)**：实现游戏逻辑、渲染、输入处理与 AI 搜索。
- **第三方库**：
  - [`hammer.js`](https://hammerjs.github.io/)：处理移动端滑动手势。
  - `requestAnimationFrame` polyfill：兼容旧版浏览器。
  - Twitter Widgets 与 Google Analytics（在页面尾部脚本中引入）。

## 目录结构
```
├── index.html              # 游戏入口页面
├── js/                     # 核心逻辑与 AI 脚本
│   ├── ai.js               # AI 搜索与启发函数
│   ├── animframe_polyfill.js
│   ├── application.js      # 应用入口，启动 GameManager
│   ├── game_manager.js     # 游戏主循环与状态管理
│   ├── grid.js             # 网格数据结构与评估函数
│   ├── html_actuator.js    # DOM 渲染器
│   ├── keyboard_input_manager.js
│   └── tile.js             # Tile 数据结构
├── style/                  # 样式与字体资源
│   ├── ai.css              # AI 控件样式
│   ├── main.css / main.scss
│   ├── helpers.scss        # SCSS mixin 与工具函数
│   └── fonts/
├── img/                    # UI 资源（如加载指示器）
├── meta/                   # 社交分享所需媒体资源
├── README.md
└── ARCHITECTURE.md         # 架构说明（本文）
```

## 核心模块与职责
```mermaid
flowchart LR
  subgraph UI
    Index[index.html]
    Actuator[HTMLActuator]
    Styles[CSS / SCSS]
  end
  subgraph Input
    Keyboard[KeyboardInputManager]
    Hammer[hammer.js]
  end
  subgraph GameCore
    Manager[GameManager]
    Grid[Grid]
    Tile[Tile]
  end
  subgraph AI
    AI[AI]
  end

  Keyboard -- 键盘/按钮事件 --> Manager
  Hammer -- 触摸手势 --> Manager
  Manager -- 指令 --> Grid
  Manager -- 状态 --> Actuator
  Manager -- 搜索请求 --> AI
  AI -- 最优移动 --> Manager
  Grid -- 状态快照/评估 --> AI
  Actuator -- DOM 更新 --> Index
  Styles -- 样式 --> Index
```

- **`index.html`**：定义页面骨架、控制按钮（“Get Hint”、“Auto-run”）以及游戏网格容器，依次加载所有脚本。
- **`application.js`**：初始化全局参数（`animationDelay`、`minSearchTime`），在浏览器绘制循环中创建 `GameManager` 实例。
- **`GameManager`** (`game_manager.js`):
  - 构建 `Grid` 与 `AI` 实例，维护分数、胜负状态与自动运行标记。
  - 响应输入事件（移动、重启、求解、自动运行），协调 AI 决策与玩家移动。
  - 更新状态后调用 `HTMLActuator` 进行渲染。
- **`Grid`** (`grid.js`):
  - 管理 4×4 矩阵数据，封装格子检索、移动、合并与随机生成逻辑。
  - 提供评估函数（平滑度、单调性、孤岛数、最大值等）供 AI 使用。
  - 支撑搜索所需的克隆、胜利判定、移动可行性检查等。
- **`Tile`** (`tile.js`): 简单的值对象，记录位置、数值以及合并历史，并提供克隆能力。
- **`AI`** (`ai.js`):
  - 采用迭代加深的极大极小搜索（Alpha-Beta 剪枝）。
  - 玩家回合尝试四个方向的移动；电脑回合通过启发式选择最“干扰”玩家的候选随机块再搜索。
  - 使用 `Grid` 的启发式评估函数，根据平滑度、单调性、空格数与最大值打分。
- **`HTMLActuator`** (`html_actuator.js`): 将 `Grid` 状态渲染到 DOM，显示成绩、提示箭头、游戏结束/胜利信息，并管理自动运行按钮文案。
- **`KeyboardInputManager`** (`keyboard_input_manager.js`): 订阅键盘、按钮与触摸事件，统一向 `GameManager` 发出动作指令。
- **`ai.css` / `main.css`**：分别补充 AI 控件与整体界面样式；`main.scss`/`helpers.scss` 提供 SCSS 源码，包含色彩、网格与动画定义。

## 核心功能流程
1. **初始化**：`application.js` 在浏览器下一帧中实例化 `GameManager`，`GameManager` 构造 `Grid` 并放置初始方块。
2. **输入监听**：`KeyboardInputManager` 捕获键盘、按钮与触摸事件，触发 `move`、`think`、`run`、`restart` 事件回调。
3. **玩家回合**：`GameManager.move` 调用 `Grid.move` 执行滑动与合并，累加分数，并在移动发生后让 `Grid.computerMove` 生成新方块。
4. **AI 决策**：
   - `Get Hint`：调用 `AI.getBest`，向 `HTMLActuator.showHint` 输出箭头提示。
   - `Auto-run`：循环调用 `getBest` 并执行返回的移动，直至胜利或失败。
5. **渲染更新**：每个回合后将最新 `Grid` 与元数据传给 `HTMLActuator.actuate`，完成 DOM 更新。

## 关键算法与实现细节
- **迭代加深 + Alpha-Beta 搜索**：
  - `AI.iterativeDeep` 持续提升搜索深度，直至消耗 `minSearchTime` 指定的时间预算。
  - 玩家节点（最大层）尝试四个方向的移动；若 `Grid.move` 返回赢局则启发式高分。
  - 电脑节点（最小层）遍历所有空格，针对放置 2 与 4 计算 “干扰度” 分数（平滑度惩罚 + 孤岛数量），只对最高分候选继续扩展，降低分支数。
- **启发式评估 (`AI.eval`)**：
  - `smoothness`：惩罚相邻方块的数值跳变，鼓励高值集中。
  - `monotonicity2`：衡量行列的递增/递减趋势，鼓励单调排列。
  - `availableCells`：空格越多评分越高，鼓励留出空间。
  - `maxValue`：以对数形式累加高值方块权重。
- **网格操作**：
  - `Grid.move` 使用预计算的方向向量与遍历顺序控制滑动与合并流程。
  - 合并后的方块记录 `mergedFrom` 以便渲染合并动画。
  - 工具函数如 `clone`、`islands`、`monotonicity` 等为搜索或评估服务。

## 使用说明
- **本地运行**：
  1. 克隆仓库：`git clone https://github.com/ovolve/2048-AI.git`
  2. 直接在浏览器中打开 `index.html`，或使用任意静态服务器托管。
- **操作方式**：
  - 通过键盘方向键或触摸滑动操作游戏。
  - 点击 **Get Hint** 获取当前局面下的最佳方向提示。
  - 点击 **Auto-run** 启用/暂停 AI 自动运行；可通过 `animationDelay`（毫秒）控制每步间隔，通过 `minSearchTime` 控制每次搜索的最小思考时间。
- **自定义与扩展**：
  - 修改 `ai.js` 中启发式权重以调整 AI 风格。
  - 借助 `grid.js` 的评估函数可尝试新增启发式或统计数据。
  - `style/` 目录提供 SCSS 源码，可重新编译以定制主题。

## 后续改进方向（可选）
- 将 AI 参数配置化，提供界面滑块或输入框。
- 引入现代模块化构建（例如 Vite / Webpack + ES6 模块）以便扩展。
- 增加单元测试或基准测试以验证不同启发式的效果。
