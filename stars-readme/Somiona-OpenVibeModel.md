<div align="center">

# OpenVibeModel

**让 AI Coding Agent 在 Blender 里用原生可控工作流共创真正可编辑、好看的 3D 模型**

<sub>19 个按职责正交拆分的工作流技能 · 单活体前台共创 · 审美与技术双轨验收 · 兼容 Claude Code / Codex / Cursor / Antigravity / Astra 6.3 · 支持 <code>npx skills</code> 一键安装</sub>

<br />

[![Code & Skills: MIT](https://img.shields.io/badge/Code%20%26%20Skills-MIT-2563eb?style=flat-square)](LICENSE)
[![Examples: CC BY-NC-SA 4.0](https://img.shields.io/badge/Examples-CC%20BY--NC--SA%204.0-64748b?style=flat-square)](examples/LICENSE)
[![npx skills](https://img.shields.io/badge/npx%20skills-19%20skills-10b981?style=flat-square)](#快速开始)
[![CI](https://img.shields.io/github/actions/workflow/status/Somiona/OpenVibeModel/check.yml?style=flat-square&label=CI)](https://github.com/Somiona/OpenVibeModel/actions/workflows/check.yml)

<br />

**简体中文** &nbsp;·&nbsp; [English](docs/i18n/README.en.md) &nbsp;·&nbsp; [日本語](docs/i18n/README.ja.md) &nbsp;·&nbsp; [Русский](docs/i18n/README.ru.md) &nbsp;·&nbsp; [Français](docs/i18n/README.fr.md)

<br />

[快速开始](#快速开始) &nbsp;·&nbsp; [工作流与技能](#19-个工作流技能) &nbsp;·&nbsp; [常用插件](BLENDER_ADDONS.md) &nbsp;·&nbsp; [Snow 案例](examples/snow/README.md) &nbsp;·&nbsp; [Snow 的诞生日记](#snow-的诞生日记) &nbsp;·&nbsp; [踩坑复盘](docs/lessons.md) &nbsp;·&nbsp; [参与贡献](CONTRIBUTING.md)

</div>

<br />

<table>
  <tr>
    <td width="47%" align="center">
      <a href="examples/snow/input/concept.webp"><img src="examples/snow/input/concept.webp" alt="Snow 设定表" width="100%" /></a><br />
      <sub><b>输入</b> · 2D 角色设定图</sub>
    </td>
    <td width="23%" align="center">
      <a href="examples/snow/output/Full.webp"><img src="examples/snow/output/Full.webp" alt="Blender 插袋全身" width="100%" /></a><br />
      <sub><b>输出</b> · 原生全身网格</sub>
    </td>
    <td width="30%" align="center">
      <a href="examples/snow/output/Portrait.webp"><img src="examples/snow/output/Portrait.webp" alt="Blender 面部近景" width="100%" /></a><br />
      <sub><b>输出</b> · 眼神与短吻近景</sub>
    </td>
  </tr>
</table>

<table>
  <tr>
    <td align="center">
      <a href="examples/snow/output/Topology.webp"><img src="examples/snow/output/Topology.webp" alt="Snow 头部四边面布线，上排为正面、斜侧和侧面，下排为耳根、眼睑和口周特写" width="100%" /></a><br />
      <sub><b>原生四边面头部拓扑</b> · 蓝线标出眼睑与眼眶，橙线标出唇缘与吻部；下排为耳根、眼睑与口周特写 · <a href="examples/snow/output/Topology.webp">查看高清大图</a></sub>
    </td>
  </tr>
</table>

<p align="center">
  <sub>示例「<b>Snow</b>」由 <b>Astra 6.3</b> 配合多轮人工反馈制作（© Gelercatty · <a href="examples/LICENSE">CC BY-NC-SA 4.0</a>），仅作方法展示，不作为新角色底模。</sub>
</p>

<details>
<summary><b>展开查看更多实拍：去毛净头三视图 &amp; 表情动态范围</b></summary>
<br />

| 完整外观与净头对比（正 / 斜 / 侧） |
| :---: |
| [![完整外观与净头对比](examples/snow/output/Face.webp)](examples/snow/output/Face.webp) |

| 视线、歪头与口型表情范围 |
| :---: |
| [![表情动态范围](examples/snow/output/Expressions.webp)](examples/snow/output/Expressions.webp) |

完整拆解见 [Snow 案例页](examples/snow/README.md) 与 [踩坑复盘](docs/lessons.md)。

</details>

## Snow 的诞生日记！

Snow 是怎么从设定图里走出来的？我们把每天给 Snow 改过的细节、试过又推翻的想法，连同建模时最有用的几张图，都记在这里。

**[2026-12-19 · Snow，把琴抱近一点](proj/snow/2026-12-19/README.md)**

手腕低、肘抬高，肩线怎么保住？把镜头转到侧面，卫衣前袋和琴背之间还有将近两厘米。

[12-18 · 试穿日常装](proj/snow/2026-12-18/README.md) · [顺着一根弦做一把琴](proj/snow/2026-12-18/README.md#顺着一根弦做一把琴) · [从站姿到演奏](docs/lessons.md#从站姿到演奏)

[翻阅全部日记 →](proj/snow/README.md)

<br />

> [!IMPORTANT]
> **🤖 如果你是 Coding Agent（Claude Code / Codex / Cursor / Antigravity / Astra 6.3 等），请先读这里**
>
> 接到用户的 3D 建模、风格改模、局部修形、绑骨材质或网格体检请求后，请按以下 4 步执行：
>
> 1. **装技能或直读总控**：运行 `npx skills add Somiona/OpenVibeModel` 安装全部 19 个平级工作流技能；若已在本仓库目录内，先读 [`AGENTS.md`](AGENTS.md) 与 [`skills/ovm-core/SKILL.md`](skills/ovm-core/SKILL.md)（其余技能按意图组合加载；手动带练 [`ovm-teach`](skills/ovm-teach/SKILL.md) 仅在用户主动提出学习时切入）。
> 2. **先做开工前 Setup Chore 再动模型**：先摸排用户现有项目结构并登记最小地图（不擅自重排目录），运行 `blender --version`（推荐 5.1+），按 [`environment-and-mcp.md`](skills/ovm-core/references/environment-and-mcp.md) 主动询问并协助配好双 MCP（**官方 `9876` / `blender-official`** + **社区 `9877` / `blender-community`**）与按任务表提议整套配套免费开源插件（凡已装插件更简单干净时优先调用插件），切勿未经询问直接静默退化到后台脚本；读齐参考图并按需启动 [`ovm-board`](skills/ovm-board/SKILL.md)（只把本地 URL 输出到对话，不自动强弹浏览器）。
> 3. **单活体前台画布协作，严守原生可控底线**：3D 建模不是 Git worktree——以用户前台打开的 `.blend` 为唯一活体工作现场，通过 MCP + `bpy`/`bmesh` 结合 `ed.undo_push` 原生可撤销地实时修改，看到 `is_dirty == True` 时把它视为用户的最新基底而非借口到处另存副本（后台仅用于只读审计、渲染或多方案并行探索后的显式收敛）。按造型意图混用雕刻/体素起形、原生四边面、硬表面/CAD，**禁止**导入第三方成品模型、调用一键 AI 生成 3D 或拿体素重构/饰品遮挡裂缝。
> 4. **审美与技术双轨闭环验收**：造型与观感必须经 [`ovm-review-aesthetic`](skills/ovm-review-aesthetic/SKILL.md) 多角度实拍（支持无建模上下文的独立子 Agent 挑刺并持续「审 → 改 → 审」收敛，动态优先用原生视频、否则拼联系表矩阵），拓扑与动态经 [`ovm-review-tech`](skills/ovm-review-tech/SKILL.md) 分域脚本（[`check_quad_mesh.py`](skills/ovm-review-tech/scripts/check_quad_mesh.py)、[`pose_audit.py`](skills/ovm-review-tech/scripts/pose_audit.py) 等）实测，绝不拿「脚本无报错」代替「人眼看着好看」。

---

## 快速开始

确保本地已安装 **Blender**（推荐 **5.1+**，命令行能跑 `blender` 或告知 Agent 安装路径），然后一行安装全部技能：

```sh
npx skills add Somiona/OpenVibeModel
# Windows PowerShell 5.1 默认执行策略会拦截 npx.ps1，改用：
npx.cmd skills add Somiona/OpenVibeModel
```

这会安装 **19 个按职责正交拆分的平级技能**。每个技能只保留「道」与边界，通过清晰的 YAML `description` 按用户当前意图自由组合加载——无论是风格采风、参考补图、从零起形、精修五官/口腔/发型/服装、硬表面/CAD、NPR/Live3D 渲染、绑骨演戏、3D 打印与缝纫打版，还是 Live2D / Blockbench(YSM) 伴生资产或独立审美/技术双轨验收，都不会把整套参考文档硬塞进上下文。

<details>
<summary><b>推荐联动：配置 Blender 双 MCP（官方 <code>9876</code> + 社区 <code>9877</code>，单活体前台画布实时共创）</b></summary>
<br />

在 Blender 中同时开启两个插件并错开端口，Agent 就能直接连上你前台打开的 `.blend` 窗口，用 MCP 结合 `bpy` / `bmesh` 原生可撤销地实时编辑模型、查 Blender Python API 文档并多角度截屏（完整安装、撤销契约与 Claude Code / Codex 配置见 [environment-and-mcp.md](skills/ovm-core/references/environment-and-mcp.md)）：

- **官方 MCP（Blender 5.1+）**：安装 Blender Lab 官方 `MCP` 扩展，端口设为 **`9876`**，MCP 配置名 **`blender-official`**。
- **社区 MCP（Blender 3.0+）**：运行 `uvx mcp-for-blender install-addon` 安装并在 3D 视口 `N` 面板将端口改为 **`9877`**，MCP 配置名 **`blender-community`**。

```json
{
  "mcpServers": {
    "blender-official": {
      "command": "uvx",
      "args": ["--from", "git+https://projects.blender.org/lab/blender_mcp.git#subdirectory=mcp", "blender-mcp"],
      "env": { "BLENDER_MCP_HOST": "localhost", "BLENDER_MCP_PORT": "9876" }
    },
    "blender-community": {
      "command": "uvx",
      "args": ["mcp-for-blender", "--port", "9877"],
      "env": { "BLENDER_HOST": "localhost", "BLENDER_PORT": "9877" }
    }
  }
}
```

> 也可以直接对 Agent 说：“按 OpenVibeModel 的 `environment-and-mcp.md` 帮我配置好 `blender-official`（9876）和 `blender-community`（9877）。”

</details>

<details>
<summary>更多安装方式（单技能安装 / <code>git clone</code> / 离线导出包）</summary>
<br />

```sh
# 只安装审美复核与技术体检技能（可当作通用 Blender 模型双轨质检工具）
npx skills add Somiona/OpenVibeModel --skill ovm-review-aesthetic --skill ovm-review-tech

# 不用 npx：直接克隆仓库，把路径告诉 Agent
git clone https://github.com/Somiona/OpenVibeModel.git

# 或导出干净的 19 个技能目录（纯 Python 3.9+ 标准库，无任何外部依赖；Windows 下用 py -3 或 python）
python3 tools/export.py dist/
# Windows PowerShell:
py -3 tools/export.py dist/
```

</details>

### 选一句直接发给 Agent（附上你的参考图或现有工程）

**从零建角色 / 建头部**

```text
看我附的参考图，按 OpenVibeModel 的 ovm-core 工作流，先帮我核对环境和 Blender 双 MCP，再在前台 Blender 里建一个可编辑的头部模型（如做全身就改为“全身模型”）。先把参考图里的神韵和剪影立住，看不见的背面先写成可修改的假设，跑完审美与技术双轨验收给我看对比图。
```

**跨风格改模或风格采风对齐**

```text
我想把当前 character.blend 改成偏清透二游质感、留住原角色神韵但换成兽耳短吻造型，但说不清具体想要哪种感觉——先用 ovm-visual-research 帮我找几组对标案例拼图对齐方向，再直接在前台 Blender 里迭代。
```

**在已有 `.blend` 上精准修形**

```text
连接我前台开着的 character.blend，对照我附的参考图/批注，只修耳根接缝和后脑轮廓，锁住眼口和视线不要动；每次操作留好原生撤销步，改完给我同机位对比和质检报告。
```

**只对现有模型做双轨体检（审美 + 技术）**

```text
对 model.blend 分别做一次审美复核（ovm-review-aesthetic）和技术体检（ovm-review-tech）：先从多角度白模和渲染里挑出视觉别扭之处，再列出开边、非流形、翻面、权重与细分求值差异。
```

**想自己学手动建模或角色设计（导师带练模式）**

```text
我想自己学手动拉眼眶环线和耳根接缝，别直接帮我改主工程——用 ovm-teach 从当前 character.blend 复制一个安全练习副本，出个 15 分钟的小练习，我手改完再帮我批改。
```

---

## 为什么不用 AI 一键生成 3D？

Tripo、Meshy 这类一键 3D 生成工具适合快速看概念草模，但输出通常是密密麻麻、难以二次编辑的三角面，而且很难按审美直觉定点微调。**OpenVibeModel 走的是另一条路**——把视觉审美判断、多种造型范式（雕刻/体素起形、原生四边面、硬表面/CAD）、角色与物理工艺、以及分域质检脚本封装成离线 Agent Skills，让 Coding Agent 直接在前台 Blender 里与你共创真正可编辑的原生资产：

| 对比项 | AI 一键生成 3D | OpenVibeModel（Agent + Blender 原生共创） |
| :--- | :--- | :--- |
| **网格质量** | 密集三角面或体素重构，后期难改 | **按需混用雕刻起形、干净四边面底笼与精准硬表面/CAD**，随时回到任意一步调点 |
| **协作方式** | 黑盒等待出图，难介入修改 | **单活体前台画布共创**：实时连前台 Blender、每步可原生 `Ctrl/Cmd+Z` 撤销 |
| **审美与局部精修** | “抽卡式”重生成，调眼神容易毁整张脸 | **独立审美挑刺 + 锁保护区定点精修**（如只修耳根或发流，不动眼神与轮廓） |
| **问题定位** | 看不出穿模、夹痕或绑定崩坏原因 | 附带 [`check_quad_mesh.py`](skills/ovm-review-tech/scripts/check_quad_mesh.py)、[`pose_audit.py`](skills/ovm-review-tech/scripts/pose_audit.py) 等分域脚本与多角度视角清单 |
| **运行方式** | 依赖云端 GPU 或付费 API | **核心全离线**，只需本地 Blender + 任意 Coding Agent（外网采风仅按需启用） |

---

## 19 个工作流技能

19 个平级技能按**前置采风与工作台 → 总控与三维造型范式 → 角色域 / LookDev / 绑定 / 制造 → 审美与技术双轨验收 → 伴生格式 / 教学 / 上游贡献**正交拆分，Agent 按任务意图自动组合加载（`ovm-teach` 为用户主动调用）：

```mermaid
flowchart LR
    subgraph Pre["前置采风 · 补图 · 工作台"]
        VR["ovm-visual-research · 风格采风"]
        RS["ovm-refsheet · 三视图与白模反哺"]
        IG["ovm-imgen · 生图提示词"]
        BD["ovm-board · 交互视觉看板"]
    end

    C["ovm-core · 总控 · 环境MCP · 词表 · 前台共创"]

    subgraph Craft["造型范式与制作工艺"]
        SC["ovm-blockout-sculpt · 雕刻与体素起形"]
        PT["ovm-poly-topology · 原生四边面与重拓扑"]
        HS["ovm-hardsurface · 硬表面与CAD"]
        HF["ovm-head-face · 头面五官口腔发艺"]
        BW["ovm-body-wardrobe · 躯干爪尾与服装"]
        LD["ovm-lookdev · 材质渲染与NPR"]
        RP["ovm-rig-perform · 绑骨权重与表情演出"]
        FB["ovm-fabricate · 3D打印与缝纫打版"]
    end

    subgraph Loop["双轨验收 · 伴生 · 教学 · 贡献"]
        RA["ovm-review-aesthetic · 审美审查与闭环"]
        RT["ovm-review-tech · 分域技术体检"]
        L2["ovm-live2d / ovm-blockbench · 伴生管线"]
        TC["ovm-teach · 手动带练导师"]
        CT["ovm-contribute · 脱敏回馈仓库"]
    end

    Pre --> C
    IG -. 提示词编译 .-> RS
    C --> Craft
    Craft --> RA
    Craft --> RT
    RA -. 持续审改收敛 .-> Craft
    BD -. 全周期对照与批注 .-> RA
    C -. 跨介质管线 .-> L2
    TC -. 安全副本批改 .-> RT
    RA -. 经验沉淀 .-> CT
```

### 总控、采风、补图与交互工作台

| 技能 | 触发与定位 | 核心内容与脚本 |
| :--- | :--- | :--- |
| [**`ovm-core`**](skills/ovm-core/SKILL.md) | **总控入口**：Setup Chore、单活体前台共创、跨技能路由与 Token 效能 | [环境与双 MCP（含撤销实测）](skills/ovm-core/references/environment-and-mcp.md)、[读图解码](skills/ovm-core/references/reference-reading.md)、[开放视觉词表](skills/ovm-core/references/visual-lexicon.md)、[意图→工具编排](skills/ovm-core/references/intent-to-tooling.md)、[`scene_probe.py`](skills/ovm-core/scripts/scene_probe.py) |
| [**`ovm-visual-research`**](skills/ovm-visual-research/SKILL.md) | 需求模糊、找风格对标、生态扫描与分级采风档案 | [生态扫描与符号学](skills/ovm-visual-research/references/ecosystem-scouting-and-semiotics.md)、[视觉策展与分级归档（L0/L1/L2）](skills/ovm-visual-research/references/visual-curation-and-benchmarking.md) |
| [**`ovm-board`**](skills/ovm-board/SKILL.md) | 全周期本地增量视觉看板、资产库、标尺叠图、红标涂鸦与卡片编辑 | 兼容现有目录的 `init --minimal`、唯一 `workspace.json` + `board.py patch` 热刷新、CoW `409` 防冲突写回、[board-schema.md](skills/ovm-board/references/board-schema.md)、[`board.py`](skills/ovm-board/scripts/board.py) |
| [**`ovm-refsheet`**](skills/ovm-refsheet/SKILL.md) | 单张立绘补齐正/侧/背工程视图、跨头身比转译与 3D 白模反哺 Paint-Over | [白模混合路径](skills/ovm-refsheet/references/blockout-hybrid.md)、[风格比例与服饰词表](skills/ovm-refsheet/references/style-and-proportion-lexicon.md)、[三视图提示词](skills/ovm-refsheet/references/turnaround-prompts.md) |
| [**`ovm-imgen`**](skills/ovm-imgen/SKILL.md) | 底层通用生图 / 改图提示词编译（GPT-Image 与 Nano Banana） | [GPT-Image](skills/ovm-imgen/references/gpt-image.md)、[Nano Banana](skills/ovm-imgen/references/nano-banana.md)、[局部改图与多轮一致性](skills/ovm-imgen/references/editing-and-consistency.md) |

### 造型范式与三维制作工艺

| 技能 | 触发与定位 | 核心内容与脚本 |
| :--- | :--- | :--- |
| [**`ovm-blockout-sculpt`**](skills/ovm-blockout-sculpt/SKILL.md) | 早期大形体积探索、体素/SDF 块面、多精度雕刻与重拓扑交接 | [雕刻起形工作流](skills/ovm-blockout-sculpt/references/sculpt-blockout-workflow.md)、[体素/SDF 体积块面](skills/ovm-blockout-sculpt/references/voxel-sdf-and-volumetric-massing.md)、[重拓扑交接](skills/ovm-blockout-sculpt/references/retopo-handoff-and-cage-bridge.md) |
| [**`ovm-poly-topology`**](skills/ovm-poly-topology/SKILL.md) | 原生点边面控制笼、BMesh 编程铺面、环线算术与洁净重拓扑 | [原生网格与 cage.py](skills/ovm-poly-topology/references/native-mesh-and-cage.md)、[拓扑算术与重拓扑](skills/ovm-poly-topology/references/topology-arithmetic-and-retopo.md)、[`cage.py`](skills/ovm-poly-topology/scripts/cage.py) |
| [**`ovm-hardsurface`**](skills/ovm-hardsurface/SKILL.md) | 机甲肌甲、武器道具、风格化巴洛克浮雕与参数化 CAD 桥接 | [曲面肌甲与布尔](skills/ovm-hardsurface/references/carapace-and-booleans.md)、[风格化与浮雕](skills/ovm-hardsurface/references/stylized-and-ornate-relief.md)、[build123d CAD 桥接](skills/ovm-hardsurface/references/cad-build123d-bridge.md)、[`hardsurface_ops.py`](skills/ovm-hardsurface/scripts/hardsurface_ops.py) |
| [**`ovm-head-face`**](skills/ovm-head-face/SKILL.md) | 头部全谱系：颅面、比较解剖与艺术 Remix、五官眼口、口腔鼻腔、耳座与发艺 | 15 份精细参考：[头颈解剖与 Remix](skills/ovm-head-face/references/head-neck-anatomy.md) / [写实解剖图谱](skills/ovm-head-face/references/realistic-head-neck-anatomy.md)、[眼部工艺](skills/ovm-head-face/references/eye-craft.md)、[口腔与鼻腔](skills/ovm-head-face/references/oral-and-nasal-cavities.md)、[短吻](skills/ovm-head-face/references/muzzle-short.md) / [长吻](skills/ovm-head-face/references/muzzle-long.md) / [非人类特种面构](skills/ovm-head-face/references/nonhuman-facial-structures.md) / [人面](skills/ovm-head-face/references/anime-and-realistic-human.md) / [Q 版](skills/ovm-head-face/references/chibi-toy-and-mascot.md)、[毛束发艺心法](skills/ovm-head-face/references/hair-craft.md) / [7 条发艺产线](skills/ovm-head-face/references/hair-pipelines.md)、[俯视后脑](skills/ovm-head-face/references/rear-profile.md) |
| [**`ovm-body-wardrobe`**](skills/ovm-body-wardrobe/SKILL.md) | 躯体四肢解剖与 Remix、关节接口、手足爪肉球尾巴与分层服装 | [躯体解剖与 Remix](skills/ovm-body-wardrobe/references/body-limb-anatomy-and-remix.md)、[双足躯干与关节](skills/ovm-body-wardrobe/references/body-and-joints.md)、[桥接接缝](skills/ovm-body-wardrobe/references/bridges-and-seams.md)、[手足爪尾与肉球](skills/ovm-body-wardrobe/references/hands-feet-paws-tail.md)、[分层服装](skills/ovm-body-wardrobe/references/wardrobe-and-folds.md)、[接触配饰](skills/ovm-body-wardrobe/references/contacts-and-accessories.md) |
| [**`ovm-lookdev`**](skills/ovm-lookdev/SKILL.md) | UV/贴图、NPR×PBR 混合材质、三渲二 / Live3D 观感与 Blender 5 渲染 | [NPR×PBR 混合](skills/ovm-lookdev/references/lookdev-npr-pbr-hybrid.md)、[NPR/Live3D 与 2D 观感](skills/ovm-lookdev/references/npr-live3d-and-2d-feel.md)、[毛皮触感与色值极值](skills/ovm-lookdev/references/fur-skin-and-color-extremes.md)、[UV 与 Blender 5 渲染](skills/ovm-lookdev/references/uv-textures-and-blender5-render.md) |
| [**`ovm-rig-perform`**](skills/ovm-rig-perform/SKILL.md) | 关节布线、骨骼、权重、PSD 修正键、刚体机械约束与双轨表情演出 | [关节布线（含 4 张 SVG）](skills/ovm-rig-perform/references/joint-topology.md)、[形变与 PSD](skills/ovm-rig-perform/references/deformation-and-psd.md)、[辅助骨与异形生物](skills/ovm-rig-perform/references/helper-bones-and-creatures.md)、[机械无环约束](skills/ovm-rig-perform/references/mechanical-rigid-rigs.md)、[表情演出](skills/ovm-rig-perform/references/expressions-and-acting.md)、5 套辅助脚本（[`rig_helpers.py`](skills/ovm-rig-perform/scripts/rig_helpers.py) / [`weight_hygiene.py`](skills/ovm-rig-perform/scripts/weight_hygiene.py) / [`avatar_prep.py`](skills/ovm-rig-perform/scripts/avatar_prep.py) 等） |
| [**`ovm-fabricate`**](skills/ovm-fabricate/SKILL.md) | 面向实体制造：3D 打印壳体 / BJD 关节与 3D→2D 缝纫/兽装打版 | [3D 打印壳体与 BJD](skills/ovm-fabricate/references/3d-print-shells-and-bjd.md)、[3D→2D 缝纫打版](skills/ovm-fabricate/references/3d-to-2d-sewing-patterning.md) |

### 双轨验收、伴生管线、教学与社区回馈

| 技能 | 触发与定位 | 核心内容与脚本 |
| :--- | :--- | :--- |
| [**`ovm-review-aesthetic`**](skills/ovm-review-aesthetic/SKILL.md) | **审美轨道**：多角度实拍、独立无上下文挑刺、持续「审 → 改 → 审」收敛 | [审美批评与品位](skills/ovm-review-aesthetic/references/aesthetic-critique-and-taste.md)、[造型判断与收敛停机](skills/ovm-review-aesthetic/references/judgment-and-stopping.md)、[视觉复查与批注回映射](skills/ovm-review-aesthetic/references/visual-review.md)、[`view_studio.py`](skills/ovm-review-aesthetic/scripts/view_studio.py) |
| [**`ovm-review-tech`**](skills/ovm-review-tech/SKILL.md) | **技术轨道**：按资产范式分域审计四边面/硬表面/打印/打版/贴图/动态绑骨 | [网格体检与审计](skills/ovm-review-tech/references/mesh-check-and-audit.md)、[系统级绑定与线框审计](skills/ovm-review-tech/references/systemic-rig-and-wireframe-audit.md)、[`check_quad_mesh.py`](skills/ovm-review-tech/scripts/check_quad_mesh.py)、[`test_quad_mesh.py`](skills/ovm-review-tech/scripts/test_quad_mesh.py)、[`pose_audit.py`](skills/ovm-review-tech/scripts/pose_audit.py)、[`check_hardsurface.py`](skills/ovm-review-tech/scripts/check_hardsurface.py)、[`check_print_mesh.py`](skills/ovm-review-tech/scripts/check_print_mesh.py)、[`check_pattern_mesh.py`](skills/ovm-review-tech/scripts/check_pattern_mesh.py)、[`check_maps.py`](skills/ovm-review-tech/scripts/check_maps.py)、[`rear_profile.py`](skills/ovm-review-tech/scripts/rear_profile.py) |
| [**`ovm-live2d`**](skills/ovm-live2d/SKILL.md) | **伴生管线**：Live2D 拆件分层、网格与参数绑定、程序化链路与 VTS 检查 | [拆件与绑定工艺](skills/ovm-live2d/references/part-splitting-and-rig-craft.md)、[程序化链路与 VTS](skills/ovm-live2d/references/programmatic-routes-and-vts.md)、[`check_live2d_pack.py`](skills/ovm-live2d/scripts/check_live2d_pack.py) |
| [**`ovm-blockbench`**](skills/ovm-blockbench/SKILL.md) | **伴生管线**：Minecraft Bedrock / `.bbmodel` 与 Yes Steve Model (YSM) | [Bedrock 与 `.bbmodel` 工艺](skills/ovm-blockbench/references/bedrock-and-bbmodel-craft.md)、[YSM 与 Molang 工艺](skills/ovm-blockbench/references/ysm-and-molang-craft.md)、[`check_bb_ysm.py`](skills/ovm-blockbench/scripts/check_bb_ysm.py) |
| [**`ovm-teach`**](skills/ovm-teach/SKILL.md) | **手动带练导师**（用户显式调用）：在独立学习区用安全副本陪练与批改 | 独立 `MISSION.md` / 学习记录 / 术语表、主工程安全练习副本与微型 `.blend` 练习场、角色设计课程地图 |
| [**`ovm-contribute`**](skills/ovm-contribute/SKILL.md) | **上游经验回馈**：经用户明确许可后脱敏沉淀真实踩坑与审美突破为 Issue/PR | [脱敏与隐私红线](skills/ovm-contribute/references/research-and-sanitization.md)、[Issue/PR 剧本](skills/ovm-contribute/references/issue-and-pr-playbook.md) |

> [!NOTE]
> **当前覆盖范围**：一线深度实测经验来自双足猫科兽人（Snow 案例由 **Astra 6.3** 在 Blender 5.4.0 Alpha 下迭代打磨）、[S561 实拍建模与演奏试摆](proj/snow/2026-12-19/README.md)以及多轮实时前台改模 / 发型 / 跨风格实测；其余跨物种、精密 CAD、物理制造与伴生管线综合了一手行业公开资料与开源生态验证，欢迎用更多真实项目持续校验和回馈。脚本只依赖标准 `bpy`/`bmesh` 与 Python 标准库，仓库本身不包含任何模型推理服务。

---

## Blender 角色建模常用插件精选

> 本栏为面向人类建模师与前台人机协作整理的免费 / 开源插件精选，**不属于 Agent Skill**（运行 OpenVibeModel 技能本身不强制安装这些插件）。在开工前的 Setup Chore 阶段，Agent 会先检查本机已装扩展，再对照 `ovm-core` 插件表把当前任务用得上的整套插件征询你是否安装；装好后优先调用插件能力加速共创，未装或拒绝时无缝回退原生 `bpy`。

| 环节 | 精选组合（⭐⭐⭐ 核心推荐） |
| :--- | :--- |
| **角色建模与重拓扑** | `PolyTailor` / `PolyQuilt` + `EdgeFlow` + `LoopTools` |
| **风格化发艺与毛簇** | `HairMesh` *(5.1+)* + `Mio3 UV` |
| **绑骨、权重与关节形变** | `Rigify` + `EasyWeight` + `Pose Shape Keys` + `Mio3 Copy Weight` + `Robust Weight Transfer` |
| **UV 与材质** | `Mio3 UV` + `Texel Density Checker` + `Node Wrangler` |
| **ARKit 面捕与 Avatar** | `Shape Key Helper` + `ARKit Blendshape Helper` + `VRM Add-on` + `MMD Tools` |
| **装备硬表面与 CAD** | `ND` + `Bool Tool` + `CAD Sketcher` + `STEPper Reborn` + `3D Print Toolbox` |

完整分类、推荐等级、VRChat Unity 配套工具与安装说明见 👉 [**Blender 角色建模常用插件推荐清单（BLENDER_ADDONS.md）**](BLENDER_ADDONS.md)。

---

## 我们的初心

我们相信**人机协作**——让工具分担枯燥的重复劳动，把更多时间留给观察、审美、想象和创作。

我们尊重并支持每一位人类艺术家。一个眼神怎么留住、一条布线为什么在这里转弯，这些判断值得被清晰地看见、理解和传递。如果你在建模里发现一处别扭的转折，或想到一种更巧的接法，欢迎一起来改——哪怕只补一段话，也能帮下一个人少走弯路。

> **Respect all the fantasy works.**

---

## 延伸阅读 · 贡献 · 许可

| 栏目 | 入口与说明 |
| :--- | :--- |
| **常用插件清单** | [BLENDER_ADDONS.md](BLENDER_ADDONS.md) — Blender 角色建模免费/开源常用插件推荐（非 Skill，供人工精修参考） |
| **建模手记** | [Snow 的耳朵已经焊好了，为什么还像贴上去的？](proj/snow/2026-12-15/README.md) · 用同机位看耳根、短吻、颈肩和后脑发束。 |
| **踩坑复盘** | [docs/lessons.md](docs/lessons.md) — Snow 项目真实踩坑记录与[最期待补充的对照案例](docs/lessons.md#下一批最有用的对照) |
| **参考索引** | [docs/sources.md](docs/sources.md) — 制作期间查阅的公开资料出处（日常使用技能完全离线） |
| **参与贡献** | [CONTRIBUTING.md](CONTRIBUTING.md) 或直接 [提交 Issue](https://github.com/Somiona/OpenVibeModel/issues/new/choose) |
| **代码与技能许可** | [MIT License](LICENSE)（覆盖 `skills/`、`tools/`、`tests/` 与仓库文档） |
| **示例素材许可** | [CC BY-NC-SA 4.0](examples/LICENSE)（覆盖 `examples/` 和 [Snow 的诞生日记](proj/snow/README.md)的配图，Snow 角色与图像版权归 **Gelercatty** 所有） |
