# 项目介绍图

下面这张图用于帮助第一次接触仓库的人快速理解：这个项目不是单一业务应用，而是一套围绕产品经理工作流组织的 `Codex skills` 能力包。

```mermaid
flowchart TD
    A["用户带着一个模糊想法进入仓库<br/>一句话需求 / 会议纪要 / 聊天记录 / 草图"] --> B["pm-workflow-orchestrator<br/>总控 skill：判断当前该进入哪个阶段"]

    subgraph C["核心目标"]
        C1["把模糊需求整理成可交付成果"]
        C2["让 PM 工作流按阶段推进，而不是一上来就写代码"]
        C3["在每个阶段保留目标、假设、风险和待确认项"]
    end

    B --> C

    B --> D["requirements-analyst<br/>需求分析<br/>输出：需求简报、范围、风险、待确认问题"]
    D --> E["prd-writer<br/>PRD 撰写<br/>输出：结构化 PRD、用户故事、验收标准"]
    E --> F["requirements-reviewer<br/>需求评审<br/>输出：阻塞问题、缺口、上线风险"]
    F --> G["uiux-prototype-designer<br/>原型设计<br/>输出：用户流程、页面结构、交互说明"]
    G --> H["prototype-implementer<br/>原型实现<br/>输出：Vite + React 原型代码"]
    G --> I["threejs-prototype-builder<br/>3D 原型扩展<br/>输出：three.js 展示与交互原型"]
    F --> J["delivery-manager<br/>交付规划<br/>输出：里程碑、依赖、风险、发布策略"]

    subgraph K["扩展能力"]
        K1["code-reviewer<br/>补充代码评审能力"]
        K2["deploy-operator<br/>补充部署与发布操作"]
        K3["workflow-optimizer<br/>持续优化整套工作流"]
    end

    H --> K
    I --> K
    J --> K

    subgraph L["第一次看这个项目时应该知道的事"]
        L1["它是一个 PM workflow skills 仓库"]
        L2["重点是把需求 -> PRD -> 评审 -> 原型 -> 实现 -> 交付串起来"]
        L3["推荐入口是先用 pm-workflow-orchestrator"]
        L4["默认前端实现技术栈是 Vite + React"]
    end

    B --> L
```

## 一句话理解

这套仓库的作用，是把产品经理从“模糊需求”推进到“可评审、可演示、可交付成果”的全过程拆成一组可被 Codex 调用的专业 skills，并用一个总控 skill 负责串联和路由。
