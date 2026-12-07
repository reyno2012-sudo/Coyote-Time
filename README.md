# Coyote Time · 69 个产品与工程词汇交互示例合集
<img width="1998" height="1656" alt="image" src="https://github.com/user-attachments/assets/2dd92d5f-d1c1-4187-a6ba-9107996728cb" />

按 8 个核心主题系统整理的可交互产品与工程词汇实验室（单文件零依赖，支持 GitHub Pages / Vercel 开箱即部署）。

一个零依赖、单文件可运行的产品与工程交互词汇实验室。项目按 **8 个核心主题** 系统整理了 **69 个高频产品设计、交互手感与系统工程概念**（灵感源自 `@poteto` 与 `@chenchengpro` 的经典词汇整理），每个词条都配有可实时操作的对照演示，以及可直接复制给团队或 AI 的「提需求话术」。
<img width="2007" height="1941" alt="image" src="https://github.com/user-attachments/assets/823a8b2c-4baf-423e-81b5-217a28055364" />

## 核心功能

- **69 个实时可交互对照演示**：每个词条左侧均为独立沙盒，支持通过模式切换（如 `ON / OFF`、反例 vs 正例、参数滑块、拖拽或连续点击）直观感受体验差异，不再只靠抽象文字理解概念。
- **8 大主题分类体系**：
  1. **响应速度与感知快感（8 词）**：感知延迟、Nielsen 三阈值、多尔蒂阈值 (400ms)、乐观 UI、骨架屏、SWR、意图预取、动画化结果而非等待。
  2. **动效、手感与微交互（9 词）**：Coyote Time（土狼时间）、Impact Frame（冲击帧）、频次门控动效、缓出 vs 缓入、可打断弹簧动画、空间连续性、橡皮筋阻尼回弹、减少动态效果、顿帧与果汁感。
  3. **信息架构与导航（10 词）**：渐进式披露、信息气味、可供性与意符、识别优于回忆、希克定律、菲茨定律、雅各布定律、心智模型、空状态设计、命令面板。
  4. **容错性与用户信任（8 词）**：撤销优于确认弹窗、防呆设计、防错与优雅恢复、全状态覆盖、优雅降级、幂等性、自动保存、本地优先架构。
  5. **视觉一致性与稳定性（8 词）**：累积布局偏移 (CLS)、稳定标识 Key、视觉层级、设计令牌、视觉对齐、同心圆角、等宽数字、信息密度。
  6. **界面文案与微文案（5 词）**：微文案、动词前置标签、一动一词、用布局自解释、核心信息前置。
  7. **产品判断与打磨（11 词）**：JTBD、首次价值时间 (TTV)、成功之坑、明智默认值、逃生舱、低门槛高上限、微小割手体验、摩擦日志、卡诺模型、峰终定律、Dogfooding。
  8. **系统底层与形式化正确性（10 词）**：竞态与最后写入胜出、防抖与节流、尾延迟 (P99)、冷启动、背压、最终一致性、活性 (Liveness)、无死锁性、线性一致性、空真陷阱。
- **「提需求时的说法」一键复制**：每张卡片右下角均附有可直接复用的产品/工程沟通话术，点击 `复制` 即可粘贴进 PRD、Issue 或 AI 提示词。
- **高阶词「应用 UI 交互映射」**：针对 Coyote Time、Impact Frame、Liveness、Deadlock Freedom、Linearizability、Vacuously True 等跨领域概念，额外提供从游戏/形式化方法到前端 UI 状态机的落地映射说明。
- **全键盘与无障碍体验**：支持 `Ctrl+K` / `⌘K` 全局模糊搜索跳转、`j / k` 逐卡精读、浅色/深色主题记忆，以及一键开启减弱动效模式。
<img width="1995" height="1776" alt="image" src="https://github.com/user-attachments/assets/a217f004-54a5-43c3-874d-2c9759f6a048" />

## 技术详情

- **极简架构（零外部依赖）**：全站打包为单个静态 `index.html` 文件（约 206 KB），纯原生 HTML5 + CSS3 + Vanilla JavaScript 实现，无需打包构建、无需 Node.js 运行时，离线双击即可运行。
- **视觉与主题系统**：基于 CSS Custom Properties 定义完整的语义化设计令牌（Design Tokens），支持 `data-theme="light" / "dark"` 无缝切换与 `localStorage` 状态持久化，采用响应式双栏卡片网格（桌面端左交互沙盒 + 右概念解析，移动端自动垂直堆叠）。
- <img width="1956" height="1839" alt="image" src="https://github.com/user-attachments/assets/681a12ab-778d-473f-aa18-e93bf36c35a1" />

- **交互与物理实现**：
  - 使用 `requestAnimationFrame` 实现弹簧可打断插值、物理曲面滚落与时间轴计时。
  - 使用指针事件（Pointer Events）与非线性衰减公式模拟橡皮筋越界阻尼回弹。
  - 内置 SVG 动态矢量图用于展示卡诺曲线退化、峰终折线、低门槛高上限坐标系与视觉重心对齐。
  - 统一生命周期管理：切换分类或重绘时自动清理定时器与动画句柄，避免内存泄漏；剪贴板复制内置 `navigator.clipboard` 与 `execCommand` 双重回退。
- **仓库文件结构**：
  ```text
  Coyote-Time/
  ├── index.html      # 完整的单文件交互应用（含全部 69 个演示与样式逻辑）
  ├── .nojekyll       # 禁用 GitHub Pages 的 Jekyll 处理，确保静态资源原样发布
  └── README.md       # 项目说明文档
## 特性
- **69 个完整可操作演示**：覆盖响应速度、动效手感（含 Coyote Time、Impact Frame）、信息架构、容错信任、视觉稳定性、界面文案、产品判断、系统底层与形式化正确性。
- **高效阅读体验**：支持顶部 8 分类筛选、`Ctrl+K` 全局模糊搜索、`j / k` 逐卡切换、浅色/深色主题、减弱动效开关，以及每张卡片一键复制「提需求时的说法」。
<img width="2007" height="840" alt="image" src="https://github.com/user-attachments/assets/4e693ca2-3fb8-48e0-8215-db54c0db1a59" />

## 部署方式
- **GitHub Pages**：推送至 `main` 分支后，在仓库 `Settings → Pages` 中将 Source 设为 `Deploy from a branch` (`main` / `/ (root)`) 即可上线。
- **Vercel**：在 Vercel 导入本仓库，Framework Preset 选 `Other` 直接部署即可。
