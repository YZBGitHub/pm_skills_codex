# PM Skills Usage Guide

这份文档用于说明当前目录下这套产品经理需求设计与原型设计 skills 的使用方式、推荐顺序和维护原则。

## 快速理解这个项目

如果你是第一次看这个仓库，先看这张介绍图：

- [项目介绍图](./docs/project-overview.md)

## 使用前约定

- 当准备进入新的工作阶段时，需要先询问并获得确认
- 当准备开始一个新的独立任务时，需要先询问并获得确认
- 前端实现默认使用 `Vite + React`
- 如果因为需求原因要改成其他框架或构建方式，也需要先确认

## 目录结构

当前采用对大多数 skill 扫描器更友好的扁平结构：

```text
skills/
  pm-workflow-orchestrator/
  requirements-analyst/
  prd-writer/
  requirements-reviewer/
  uiux-prototype-designer/
  prototype-implementer/
  threejs-prototype-builder/
  delivery-manager/
  code-reviewer/
  deploy-operator/
  workflow-optimizer/
```

每个 skill 目录默认包含：

- `SKILL.md`：skill 的触发条件、工作流、输出要求
- `agents/openai.yaml`：UI 元数据
- `references/`：模板、清单、辅助说明

## 这套 Skills 是做什么的

这是一套面向产品经理工作流的技能体系，重点覆盖：

- 需求分析
- PRD 撰写
- 需求评审
- 原型结构设计
- 原型实现
- 3D 原型展示
- 研发交付规划

另外补充了 5 个扩展型 skill：

- `prototype-implementer`
- `threejs-prototype-builder`
- `code-reviewer`
- `deploy-operator`
- `workflow-optimizer`

## 推荐使用方式

### 方式一：直接用总控 Skill

如果需求还比较模糊，或者你希望让 agent 自动决定下一步，优先使用：

- `$pm-workflow-orchestrator`

适合场景：

- 只有一个想法，还没拆清楚
- 想从需求一路走到 PRD、原型、交付
- 不确定当前应该调用哪个专用 skill

### 方式二：按阶段手动调用

如果你已经知道当前处于哪个阶段，建议直接调用对应 skill。

推荐顺序：

1. `$requirements-analyst`
2. `$prd-writer`
3. `$requirements-reviewer`
4. `$uiux-prototype-designer`
5. `$prototype-implementer`
6. `$threejs-prototype-builder`
7. `$delivery-manager`

每次从上一个阶段进入下一个阶段前，都应先做一次确认，不直接跳转。

## 使用步骤

下面是一套推荐的实际使用步骤。默认从一个模糊需求开始，如果你已经有较完整的 PRD 或原型草稿，可以从中间步骤直接进入。

### 步骤 1：整理输入材料

先准备你手头已有的信息，常见输入包括：

- 一句话需求
- 会议纪要
- 业务方聊天记录
- 竞品截图
- 旧版 PRD
- 草图或原型链接

目标是先把原始信息集中起来，不要求一开始就很完整。

### 步骤 2：做需求分析

调用：

```text
Use $requirements-analyst to turn this rough idea into a structured requirement brief.
```

这一步要完成的事情：

- 明确业务目标
- 识别目标用户
- 拆出核心场景
- 区分已确认信息和待确认问题
- 初步划定范围

这一步的输出通常是：

- 需求简报
- 问题清单
- 风险与依赖
- 推荐下一步

进入步骤 3 之前：

- 先确认是否进入 PRD 撰写阶段

### 步骤 3：生成 PRD

当需求简报已经基本清楚后，调用：

```text
Use $prd-writer to turn this requirement brief into a review-ready PRD.md.
```

这一步要完成的事情：

- 补齐背景和目标
- 写清功能范围
- 写出功能需求
- 补充用户故事
- 增加验收标准
- 记录边界场景和未决问题

这一步的输出通常是：

- 一份结构化的 `PRD.md`

进入步骤 4 之前：

- 先确认是否进入需求评审阶段

### 步骤 4：做需求评审

PRD 初稿出来后，不建议直接进入设计或开发，先调用：

```text
Use $requirements-reviewer to review this PRD and identify blocking issues, gaps, and hidden risks.
```

这一步要完成的事情：

- 检查逻辑是否自洽
- 检查边界情况是否遗漏
- 检查验收标准是否可测试
- 检查是否存在隐藏依赖和上线风险

这一步的输出通常是：

- 阻塞问题
- 重要缺口
- 优化建议
- 是否可以进入下一阶段的判断

进入步骤 5 之前：

- 先确认是否进入原型设计阶段

### 步骤 5：输出原型结构

如果需求已经稳定，就可以继续调用：

```text
Use $uiux-prototype-designer to convert this PRD into user flow, page structure, and low-fidelity prototype notes.
```

这一步要完成的事情：

- 设计用户流程
- 拆页面结构
- 拆模块层级
- 说明关键交互
- 补齐空状态、错误状态、成功状态

这一步的输出通常是：

- 用户流程
- 页面清单
- 页面模块说明
- 原型注释文本

进入步骤 6 或步骤 7 之前：

- 先确认是进入普通前端原型实现，还是进入 3D 原型实现

### 可选步骤 6：把原型转成前端实现

如果你不只是要原型说明，而是希望进一步得到 HTML 或 React 页面，可以调用：

```text
Use $prototype-implementer to convert this PRD or prototype note into an implementation-ready HTML or React prototype.
```

这一步要完成的事情：

- 把页面结构转成组件或区块
- 实现核心页面和主流程
- 补齐关键交互和状态
- 对缺失需求做最小必要假设
- 输出可继续迭代的前端原型代码

这一步的输出通常是：

- HTML 原型
- React 原型
- 组件拆分建议
- 实现假设说明

实现默认约定：

- 默认使用 `Vite + React`
- 如果要改成其他技术栈，先确认再开始

### 可选步骤 7：加入 3D 展示能力

如果原型中需要 3D 模型展示、three.js 场景、视角切换或产品讲解型交互，可以调用：

```text
Use $threejs-prototype-builder to turn this prototype idea into a three.js based 3D demo or interactive product scene.
```

这一步要完成的事情：

- 定义 3D 展示目标
- 明确模型、贴图和交互输入
- 设计场景、相机、灯光和控制器
- 实现核心展示路径
- 评估性能和兼容性风险

这一步的输出通常是：

- 3D 原型方案
- three.js 页面或组件代码
- 资源依赖清单
- 性能说明

3D 实现默认约定：

- 默认使用 `Vite + React + three.js`
- 如果要改成纯 HTML、其他框架或其他构建方式，先确认再开始

### 步骤 8：输出交付计划

当需求和原型都相对稳定后，调用：

```text
Use $delivery-manager to create a delivery plan with milestones, dependencies, and release risks.
```

这一步要完成的事情：

- 拆交付阶段
- 识别依赖
- 标注风险
- 形成里程碑
- 规划发布策略

这一步的输出通常是：

- 交付计划
- 里程碑
- 风险清单
- 发布建议

进入这一步之前：

- 先确认是否进入交付规划阶段

### 可选步骤 9：代码评审

如果已经进入开发并产出了代码，可以追加使用：

```text
Use $code-reviewer to review this implementation for regressions, requirement mismatch, and missing tests.
```

适用时机：

- 开发完成后
- 提测前
- 上线前

### 可选步骤 10：部署发布

如果需要补齐上线动作，可以使用：

```text
Use $deploy-operator to prepare a lightweight deployment and rollout checklist for this release.
```

适用时机：

- 准备上线时
- 需要整理发布步骤时
- 需要回滚和验证清单时

### 可选步骤 11：复盘并优化这套 Skill

当你使用这套体系一段时间后，可以调用：

```text
Use $workflow-optimizer to review this PM skill system and suggest concrete workflow and template improvements.
```

适用时机：

- 发现某些输出经常要手改
- 角色边界不清
- 模板不够贴合业务
- 想继续沉淀自己的 PM 方法论

## 各 Skill 的职责

### 1. `pm-workflow-orchestrator`

总控 skill，用来串联整条产品工作流，负责判断当前应该进入哪个阶段。

### 2. `requirements-analyst`

用于需求分析和需求澄清。适合从模糊想法、业务诉求、访谈记录中整理出结构化需求简报。

### 3. `prd-writer`

用于输出正式 PRD。用户故事默认并入 PRD，不单独拆成重型 skill。

### 4. `requirements-reviewer`

用于评审 PRD 或需求文档，重点发现逻辑漏洞、边界缺失、验收标准不清、上线风险等问题。

### 5. `uiux-prototype-designer`

用于把需求转成页面结构、用户流程、模块划分和低保真原型说明。

### 6. `prototype-implementer`

用于把 PRD、原型说明或页面结构转成 HTML/React 原型实现，是设计到代码之间的桥接型 skill。

### 7. `threejs-prototype-builder`

用于在原型开发中补充 three.js 3D 展示能力，适合模型查看、空间场景、热点讲解和产品演示型页面。

### 8. `delivery-manager`

用于把已明确的需求转成交付计划，包括里程碑、依赖、风险和发布策略。

### 9. `code-reviewer`

扩展型 skill。适合开发完成后，用于检查实现和需求是否一致、是否存在回归风险。

### 10. `deploy-operator`

扩展型 skill。适合部署和发布阶段，后续可以继续贴合你的 Netlify 或其他平台流程。

### 11. `workflow-optimizer`

扩展型 skill。适合在使用一段时间后复盘这套 skill 体系，优化模板、提示词和角色边界。

## 常见调用示例

### 从一个模糊需求开始

```text
Use $requirements-analyst to turn this rough idea into a structured requirement brief.
```

### 把需求简报转成 PRD

```text
Use $prd-writer to turn this requirement brief into a review-ready PRD.md.
```

### 对 PRD 做评审

```text
Use $requirements-reviewer to review this PRD and identify blocking issues, gaps, and hidden risks.
```

### 输出原型结构

```text
Use $uiux-prototype-designer to convert this PRD into user flow, page structure, and low-fidelity prototype notes.
```

### 把原型转成 HTML 或 React

```text
Use $prototype-implementer to convert this PRD or prototype note into an implementation-ready HTML or React prototype.
```

### 加入 three.js 3D 展示

```text
Use $threejs-prototype-builder to turn this prototype idea into a three.js based 3D demo or interactive product scene.
```

### 输出交付计划

```text
Use $delivery-manager to create a delivery plan with milestones, dependencies, and release risks.
```

### 从头到尾串起来

```text
Use $pm-workflow-orchestrator to run the full PM workflow from requirement discovery through PRD, review, prototype, and delivery planning.
```

## 推荐工作流

### 需求还很模糊时

先用 `requirements-analyst`，不要急着直接写 PRD。

### PRD 已初步明确时

用 `prd-writer` 先成稿，再用 `requirements-reviewer` 做质量检查。

### 需要出原型时

优先基于 PRD 或需求简报调用 `uiux-prototype-designer`，避免原型和需求脱节。

### 需要推进研发落地时

在需求和原型相对稳定后，再进入 `delivery-manager`。

### 需要直接输出页面代码时

在 `uiux-prototype-designer` 之后进入 `prototype-implementer`，把结构化原型说明转成前端原型。

### 需要 3D 模型或空间展示时

在 `prototype-implementer` 之后，或者直接基于原型说明进入 `threejs-prototype-builder`，补充 three.js 场景和交互能力。

### 阶段切换时

不要默认连续往下执行，进入新阶段前先询问用户是否继续。

## 维护建议

- 新增 skill 时，优先保持 `skills/<skill-name>/SKILL.md` 的扁平结构
- 不要为了分类再加 `core/`、`extensions/` 这类二级目录，避免影响 IDE 扫描兼容性
- 分类信息更适合写在 skill 名称、描述和本 README 中
- 共用模板优先放到各自 skill 的 `references/` 中
- 如果多个 skill 真的共享同一份模板，再考虑抽共用目录
- `prototype-implementer` 这类偏实现型 skill，要明确输入来自 PRD 或原型说明，避免职责和 `uiux-prototype-designer` 混淆
- `threejs-prototype-builder` 应聚焦 3D 展示与场景交互，不要替代普通页面结构设计
- 所有进入新阶段或开始新任务的动作，都要保留确认步骤
- 所有前端实现型 skill，都默认以 `Vite + React` 为起点，改栈前先确认

## 后续可扩展方向

- 按行业扩展一套细分模板，例如医疗、保险、企业服务
- 为 `threejs-prototype-builder` 补充模型资源规范和 three.js 最佳实践
- 为 `deploy-operator` 补齐 Netlify 的具体发布检查清单
- 为 `workflow-optimizer` 增加复盘模板
