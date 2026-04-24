# 机会池

> 所有候选插件方向的结构化记录。每条记录 = 一个值得关注的产品、赛道或痛点信号。
>
> **更新方式**：每次调研后追加新行，更新状态字段。
>
> **状态流转**：待研究 → 已深挖 → 已评分 → 已决策

---

## 产品类 (P)

| ID | 名称 | 类型 | 来源 | 来源链接 | 用户痛点 | 目标用户 | 类别 | 竞品 | 初步价值 | 状态 | 备注 |
|----|------|------|------|----------|----------|----------|------|------|----------|------|------|
| P-001 | Electronic Nodes | 插件 | Fab | - | 蓝图连线混乱难读 | 所有蓝图用户 | 编辑器工具 | Flat Nodes | 高 | 待研究 | 商业模式标杆：极小功能+冲量。$12，1000+评价 |
| P-002 | Naming Convention Utility | 插件 | Fab | [链接](https://www.fab.com/listings/60aefcc0-6464-4a69-98d1-7ba02c6e06f2) | 项目命名混乱无强制执行工具 | TA / Lead / 项目负责人 | 资源管理 | Linter (Allar) | 高 | 待研究 | C++。支持CSV/JSON自定义规则、自动修复Redirector。直接竞品 |
| P-003 | Linter (Gamemakin/Allar) | 插件 | GitHub+Fab | [GitHub](https://github.com/Gamemakin) | 命名规范无法自动验证 | TA / 团队 Lead | 资源管理 | P-002 | 高 | 待研究 | 基于Allar Style Guide(3000+ Stars)。被吐槽：不灵活、不能自动修复 |
| P-004 | Advanced Assets Tool | 插件 | Fab | [链接](https://www.fab.com/es-es/listings/960a7b62-f188-4e5b-a61d-0f681420018a) | 批量资产操作缺失 | 美术/TA | 资源管理 | P-002, P-003 | 中 | 待研究 | 定位较宽，需确认功能深度 |
| P-005 | Project Cleaner / Assets Cleaner | 插件 | Fab | - | 未使用资源导致包体膨胀 | 所有UE开发者 | 资源管理 | - | 中 | 待研究 | ~$24.99。不识别软引用、有误删风险 |
| P-006 | rdTexTools | 插件 | Fab/官网 | [官网](https://recourse.nz/index.php/rdTexTools/) | 纹理批量操作繁琐 | TA / 美术 Lead | 资源管理 | BatchTools | 高 | 待研究 | 纹理批量工具标杆。LOD Bias、缩放、通道操作、VRAM报告 |
| P-007 | BatchTools | 开源工具 | GitHub | [GitHub](https://github.com/RobsonMaciel/BatchTools) | 纹理优化缺少批量工具 | TA | 资源管理 | P-006 | 中 | 待研究 | UE5.5+，免费开源。需评估完成度 |
| P-008 | Level Texture Optimizer | 插件 | Forums | [论坛](https://forums.unrealengine.com/t/craft-production-group-level-texture-optimizer-by-indiahv/2667378) | 场景纹理内存不可控 | 环境美术/TA | 资源管理 | P-006 | 中 | 待研究 | 场景级纹理自动优化角度有意思 |
| P-009 | Stylized Rendering System | 插件 | Fab | [链接](https://www.fab.com/listings/stylized-rendering-system-cel-shader) | UE卡通渲染搭建困难 | 风格化游戏开发者 | Shader | P-010, P-011 | 高 | 待研究 | 头部产品。25+描边风格，100+参数，Mobile/VR，Nanite兼容 |
| P-010 | Ultra Hybrid Toon Shader | 插件 | Fab | [链接](https://www.fab.com/listings/06aef8cc-759f-4620-998b-08a9bd5fc208) | 卡通渲染后处理方案 | 风格化游戏开发者 | Shader | P-009, P-011 | 中 | 待研究 | 后处理路线。支持Lumen/Nanite/DLSS |
| P-011 | Extended Shading Pro | 插件 | Fab | [链接](https://www.fab.com/listings/8bcbaf3f-0559-43e3-b434-95089f7d88e4) | VR/Mobile卡通渲染性能 | VR/Mobile开发者 | Shader | P-009, P-010 | 中 | 待研究 | 前向渲染零后处理开销。需HLSL知识 |
| P-012 | IMPERFECTER | 插件 | Fab | - | 真实摄影机瑕疵效果需求 | 独立游戏/恐怖游戏开发者 | Shader | DIGICAM VFX | 高 | 待研究 | Top revenue。Global Shader实现，技术壁垒高 |
| P-013 | Material Blend Functions | 资源 | Fab | - | 材质混合模式不足 | Shader美术 | Shader | - | 低 | 待研究 | 50种混合模式。太窄，天花板低 |
| P-014 | HLSL Material Expression | 插件 | Fab | - | 材质编辑器中写HLSL不便 | TA / Shader程序员 | Shader | UE原生Custom Node | 中 | 待研究 | UE5.4+原生改进后价值存疑。被引擎追赶的反面案例 |
| P-015 | Artistic Post-Process Pack | 资源 | Fab/Forums | [论坛](https://forums.unrealengine.com/t/artistic-post-process-pacl-qna-post/2212645) | 艺术风格化后处理需求 | 独立游戏开发者 | Shader | - | 中 | 待研究 | 12种风格，546参数。参数过多vs易用性问题 |
| P-016 | Gradientspace UE Toolbox | 插件 | Fab | - | Modeling Mode功能不足 | 3D美术/TA | 编辑器工具 | - | 高 | 待研究 | Epic前工程Fellow开发。重量级产品 |
| P-017 | Optimization Tools Plugin | 插件 | Fab | - | 游戏运行时性能优化 | 游戏程序员/多人游戏团队 | 性能 | - | 高 | 待研究 | 多次上榜best seller。Significance System/Actor Pool/Async |
| P-018 | EasyRain | 插件 | Fab/YouTube | - | 写实雨效果制作繁琐 | 环境美术 | VFX | - | 中 | 待研究 | William Faucher出品。"创作者→产品"案例 |
| P-019 | Asset Processor | 插件 | Fab | - | 资产属性批量设置繁琐 | TA | 资源管理 | P-002, P-004 | 中 | 待研究 | 规则驱动的批量属性编辑。与命名验证交叉 |
| P-020 | NiagaraUIRenderer | 开源工具 | GitHub | - | Niagara粒子无法在UMG中渲染 | UI美术/TA | VFX | - | 中 | 待研究 | Niagara+UI交叉方向 |
| P-021 | MIRenamer | 开源工具 | GitHub | [GitHub](https://github.com/mad-ben/MIRenamer) | Material Instance命名不规范 | 美术 | 资源管理 | - | 低 | 待研究 | 太窄。但证明MI命名是真痛点 |
| P-022 | UluTools | 开源工具 | GitHub | [GitHub](https://github.com/1011theory/UluTools) | 3D美术日常QoL操作繁琐 | 3D美术 | 编辑器工具 | - | 中 | 待研究 | 命名预设+批量重命名+性能验证 |
| P-023 | Algosyntax Enhanced UI | 插件 | Forums | [论坛](https://forums.unrealengine.com/t/algosyntax-enhanced-ui-user-interface-framework/2418281) | 编辑器级UI组件缺失 | 工具开发者 | UI | - | 中 | 待研究 | 多窗口系统/文件浏览器/3D Viewport隔离。偏重型 |
| P-024 | Brushify | 资源+工具 | Fab | - | 地形创建和材质工作流 | 环境美术 | 编辑器工具 | - | 中 | 待研究 | 资源+工具混合模式案例 |
| P-025 | Flow Graph | 插件 | Fab/GitHub | - | 事件/对话脚本系统 | 游戏设计师 | 其他 | - | 中 | 待研究 | Riot Games背书。大厂开源对插件生态影响 |
| P-026 | GAS Companion | 插件 | Fab | - | GAS系统使用门槛高 | 蓝图程序员 | 其他 | - | 中 | 待研究 | "简化引擎复杂系统"产品范式 |
| P-027 | DIGICAM VFX | 资源 | Fab | [链接](https://www.fab.com/listings/67822d25-7b7a-43e2-966f-251c7b0e961b) | 怀旧DV摄像机效果 | 独立游戏开发者 | Shader | P-012 | 低 | 待研究 | 极窄风格向。怀旧美学赛道信号 |
| P-028 | EOS Integration Kit | 插件 | Fab | - | EOS集成复杂 | 多人游戏开发者 | 其他 | - | 中 | 待研究 | $54.99。版本维护压力极高 |
| P-029 | Mixamo Retargeting V2 | 插件 | Fab | [链接](https://www.fab.com/listings/5eaf2746-1891-435a-837c-67c9f7a847f4) | Mixamo→UE骨骼重定向繁琐 | 独立开发者/美术 | 其他 | UE原生IK Retargeter | 低 | 待研究 | 被引擎追赶风险高 |
| P-030 | Content Inspector Pro | 插件 | Forums | [论坛](https://forums.unrealengine.com/t/glowline-studio-content-inspector-pro/2697791) | 资产审计缺乏一站式工具 | TA/团队Lead/QA | 资源管理 | P-002,P-003,P-006 | **高** | 待研究 | 🔴 **T-001最大新威胁**。命名验证+纹理检查+LOD审计+报告导出(CSV/JSON/HTML)+Auto-Fix。Glowline Studio出品 |
| P-031 | Rancorous Texture Tools | 插件 | Forums | [论坛](https://forums.unrealengine.com/t/rancorous-games-rancorous-texture-tools/2685744/1) | 纹理通道打包和标准化繁琐 | TA/美术Lead | 资源管理 | P-006,P-007 | **高** | 待研究 | 🔴 T-002新竞品。自动ORM通道打包+批量标准化+自定义Profile+含C++源码。UE5.7兼容 |
| P-032 | Pipeline Guardian | 开源工具 | GitHub | - | 资产命名验证缺乏自动化 | TA/团队Lead | 资源管理 | P-002,P-003,P-030 | **高** | 待研究 | 🔴 T-001开源竞品。Bliip Studio出品。通配符规则配置+异步大型资产集处理+自动修复。UE5.5+ |
| P-033 | Asset Optics | 插件 | Forums/Fab | [Fab](https://www.fab.com/pt-br/listings/d2c4b6b3-1960-4781-bde3-44db744561a2) | 资产管理缺乏AI辅助和团队协作 | 团队Lead/制作人 | 资源管理 | - | **高** | 待研究 | 🔥 **AI+MCP方向全新物种**。$275。Per-asset清单+看板+AI排优先级+Claude/Cursor MCP集成+Web仪表盘。BrahmaForge出品 |
| P-034 | SHADERSOURCE Texture Tools | 插件 | Fab | [Fab](https://www.fab.com/ru/listings/8b38f883-0507-4587-8abe-3901cefbd650) | AI纹理生成到UE集成链路断裂 | TA/美术 | Shader | P-006 | **高** | 待研究 | 🔥 ComfyUI/SD编辑器内集成+17+混合模式+法线生成+通道打包+批处理队列。AI纹理生产力工具新品类 |
| P-035 | MateriAI | 插件 | Fab | [Fab](https://www.fab.com/zh-cn/listings/90c8be1a-e487-4f35-95f7-f0e4f5eda14e) | PBR材质制作门槛高 | 美术/独立开发者 | Shader | P-034 | 中 | 待研究 | AI一键PBR生成(BaseColor/Normal/Roughness)。依赖matgenai.com后端API(风险点)。UE5.5-5.7 |
| P-036 | Duplicate Cleaner | 插件 | Fab | [Fab](https://www.fab.com/listings/8a509f95-1b2e-4678-b680-ab9f39928eb5) | 重复资产堆积 | 所有UE开发者 | 资源管理 | P-005 | 中 | 待研究 | 与Project Cleaner互补——专攻重复资产检测+合并+引用重定向。UE5.2-5.7 |
| P-037 | Asset Optimizer Pro | 插件 | Fab | [Fab](https://www.fab.com/ru/listings/76fc721e-a716-4e9e-979c-8097bb041a3e) | 纹理/材质批量优化 | TA/美术Lead | 资源管理 | P-006,P-031 | 中 | 待研究 | 纹理Resize+压缩+Mipmap+材质Atlasing+性能报告 |
| P-038 | rdMeshTools | 插件 | Fab | [Fab](https://www.fab.com/it/listings/b7725b4b-ca00-473a-b2f1-403a47e743a2) | Mesh批量操作繁琐 | 3D美术/TA | 编辑器工具 | - | 中 | 待研究 | rdTexTools同厂(Recourse Design)。v1.43(2026.3更新)。Nanite兼容+UV岛遮罩+碰撞批量编辑 |
| P-039 | SmartFolders Plugin | 开源工具 | GitHub | [GitHub](https://github.com/vicvasper/SmartFoldersPlugin_UE5.6) | 资产手动组织耗时 | 美术/TA | 资源管理 | P-002 | 中 | 待研究 | 规则驱动的自动资产分类。声称减少70%手动组织时间。开源UE5.6 |
| P-040 | Batch Material Maker | 工具 | Fab | [Fab](https://www.fab.com/zh-CN/listings/ae2b1ac9-b08a-4993-8531-74ffeab318f6) | 材质/MI批量创建繁琐 | 美术/TA | Shader | - | 中 | 待研究 | 纯Blueprint实现。批量创建MI+自动sRGB+命名前缀适配+法线旋转纠正 |
| P-041 | Blueprint Architect | 插件 | Forums | - | 蓝图操作效率低 | 蓝图程序员 | 编辑器工具 | - | 中 | 待研究 | GameDev Core出品。AI驱动蓝图自动化(56类操作)。AI+UE工具落地信号 |
| P-042 | Python Script Editor | 插件 | Fab | [Fab](https://www.fab.com/listings/85528b02-48bd-4ca1-83ea-d625953cb283) | 编辑器内Python开发不便 | TA/工具开发者 | 编辑器工具 | - | 中 | 待研究 | $7.99-9.99。多标签+语法高亮+自动补全。UE4.27-5.6。低价高粘性 |
| P-043 | Compushady | 开源工具 | GitHub | [GitHub](https://github.com/rdeioris/CompushadyUnreal) | 运行时Shader加载不便 | TA/Shader程序员 | Shader | - | 低 | 待研究 | 运行时加载HLSL/GLSL/SPIR-V。利基但独特 |
| P-044 | QuickBaker+MaterialBaker+RGBPackingTool | 开源工具集 | GitHub/Forums | [论坛](https://forums.unrealengine.com/t/kurorekishi-quickbaker-simple-material-to-texture-baker/2689906) | 材质烘焙和通道打包缺免费工具 | TA/Shader美术 | Shader | - | 低 | 待研究 | EmbarrassingMoment开发者(同MIRenamer)。构建免费工具矩阵，有Fab商业化可能 |
| P-045 | PropFlowUtilities | 开源工具 | GitHub | [GitHub](https://github.com/ZarzaNg/PropFlowUtilities) | 资产配置规则无法版本化 | TA/工具开发者 | 资源管理 | P-002,P-032 | 中 | 待研究 | 规则驱动的批量资产配置，规则做成DataAsset可版本控制。含标签驱动验证(NeedsLOD等) |
| P-046 | Prefixed | 工具 | 博客 | [链接](https://unrealistic.dev/posts/prefixed-overview) | 命名验证需加载资产太慢 | TA/团队Lead | 资源管理 | P-002,P-003 | 中 | 待研究 | .ini驱动命名规则。差异化：不加载资产即可评估命名。右键lint+创建/重命名时自动触发 |
| P-047 | AssetsManager | 开源工具 | GitHub | [GitHub](https://github.com/CaptainRex0428/AssetsManager) | 资产规范验证缺乏工具 | TA | 资源管理 | P-002 | 低 | 待研究 | 含Texture2D尺寸检查+材质实例验证+骨骼网格规范。Slate UI。功能偏底层 |

---

## 赛道类 (T)

| ID | 名称 | 类型 | 来源 | 用户痛点 | 目标用户 | 类别 | 竞品 | 初步价值 | 状态 | 备注 |
|----|------|------|------|----------|----------|------|------|----------|------|------|
| T-001 | 资产命名/验证/审计 | 赛道 | Reddit/Forums/Fab | 命名规范无执行工具、外部资源导入后混乱 | TA/团队Lead | 资源管理 | P-002,P-003,P-030,P-032,P-045,P-046 | 高 | 待研究 | ⚠️ **竞争加剧**：Content Inspector Pro+Pipeline Guardian入场。市场拥挤度↑中 |
| T-002 | 纹理批量优化 | 赛道 | Fab/GitHub/Forums | VRAM/包体优化是团队刚需 | TA/美术Lead | 资源管理 | P-006,P-007,P-008,P-031,P-034,P-037 | 高 | 待研究 | ⚠️ **竞争加剧**：Rancorous Texture Tools+SHADERSOURCE+Asset Optimizer Pro入场 |
| T-003 | 卡通/风格化渲染 | 赛道 | Fab/YouTube/Reddit | UE卡通渲染搭建门槛高 | 风格化游戏开发者 | Shader | P-009,P-010,P-011 | 高 | 待研究 | 需求大但头部已占位。技术门槛高 |
| T-004 | 后处理效果 | 赛道 | Fab | 风格化/氛围视觉效果需求 | 独立游戏开发者 | Shader | P-012,P-015,P-027 | 中 | 待研究 | 品类分散，单品天花板低 |
| T-005 | 未使用资源清理 | 赛道 | Reddit/Fab | 包体膨胀2-5倍 | 所有UE开发者 | 资源管理 | P-005 | 中 | 待研究 | 免费工具已覆盖基础需求。软引用检测是技术难关 |
| T-006 | Niagara VFX工具/资源 | 赛道 | Fab/GitHub/YouTube | VFX效果制作和复用 | VFX美术/TA | VFX | P-018,P-020 | 中 | 待研究 | 资源包竞争激烈，工具型有空间 |
| T-007 | 材质函数库/Shader工具 | 赛道 | Fab/社区 | 缺少高质量通用材质函数 | TA/Shader美术 | Shader | NicoAs MFL | 中 | 待研究 | 唯一头部MFL $40-50。冷启动难但复购好 |
| T-008 | 编辑器QoL微工具集 | 赛道 | Fab | 编辑器日常操作效率低 | 所有UE用户 | 编辑器工具 | P-001等 | 中 | 待研究 | 免费/开源竞争严重。单品天花板$5-15 |
| T-009 | PCG程序化内容生成 | 赛道 | 社区/Epic | 程序化内容创建工具链 | 环境美术/关卡设计 | 编辑器工具 | Epic原生PCG | 中 | 待研究 | 被引擎吞噬风险极高 |
| T-010 | UI/UMG工具与Widget | 赛道 | Fab/Forums | UMG开发效率低 | UI程序员/美术 | UI | P-023 | 中 | 待研究 | CommonUI时代需求增长。UI材质效果是子方向 |
| T-011 | 跨项目资产库 | 赛道 | Reddit | 无集中式资产浏览/共享方案 | 团队/多项目开发者 | 资源管理 | - | 高 | 待研究 | 需求真实但技术复杂度高 |
| T-012 | CI/CD资产验证 | 赛道 | Reddit/Forums | 构建时无自动检查 | 大团队/企业 | 资源管理 | Epic Data Validation | 中 | 待研究 | 目标用户窄。可作为命名工具高阶版 |
| T-013 | "创作者→产品"模式 | 策略 | YouTube/Twitter | 插件冷启动困难 | 个人开发者(自己) | 策略 | - | 高 | 待研究 | EasyRain案例。教程配套产品销量3-5x |
| T-014 | Substrate材质生态 | 赛道 | Fab/Epic | 下一代材质系统机会 | TA/Shader美术 | Shader | - | 中 | 待研究 | 时机不确定。太早浪费太晚失先机 |
| T-015 | AI+UE工具集成 | 赛道(新) | Fab/GitHub/GDC | AI辅助资产管理/纹理生成/编辑器操作 | TA/全体开发者 | AI工具 | P-033,P-034,P-041 | **高** | 待研究 | 🔥 2026新趋势。Asset Optics(MCP)、SHADERSOURCE(ComfyUI)、Aura AI、Blueprint Architect。GDC2026热点 |

---

## 信号类 (S)

| ID | 名称 | 类型 | 来源 | 来源链接 | 用户痛点 | 类别 | 初步价值 | 状态 | 备注 |
|----|------|------|------|----------|----------|------|----------|------|------|
| S-001 | "Final_Final_v2b 增殖" | 社区讨论 | Forums | [链接](https://forums.unrealengine.com/t/why-do-my-final-final-folders-keep-multiplying/2512267) | 10人团队命名混乱失控 | 资源管理 | 高 | 待研究 | 直接验证T-001需求 |
| S-002 | Content Browser多年没改进 | 痛点信号 | Reddit | - | 50K+资源下卡顿、搜索弱、无标签 | 资源管理 | 高 | 待研究 | 高频痛点但产品化可行性存疑 |
| S-003 | 商城资源命名不一致 | 痛点信号 | Reddit | - | 第三方资源导入后需手动重组织 | 资源管理 | 高 | 待研究 | 清晰功能点，可作差异化卖点 |
| S-004 | 断裂引用修复耗时 | 痛点信号 | Reddit | - | 重命名/移动后引用崩溃 | 资源管理 | 中 | 待研究 | 真痛点但解法复杂 |
| S-005 | 打包体膨胀2-5倍 | 痛点信号 | Reddit | - | 软引用对工具不可见 | 资源管理 | 中 | 待研究 | Project Cleaner部分覆盖 |
| S-006 | 改材质后编辑器冻结 | 痛点信号 | Reddit | - | Shader编译阻塞UX | 编辑器工具 | 中 | 待研究 | 引擎层问题，插件无法解决。非产品机会 |
| S-007 | 材质节点图变面条 | 痛点信号 | Reddit/Forums | - | 复杂材质难维护 | Shader | 中 | 待研究 | 材质管理/组织工具方向信号 |
| S-008 | 4K纹理用于UI无人检查 | 痛点信号 | Reddit | - | 纹理使用场景与分辨率不匹配 | 资源管理 | 中 | 待研究 | "按使用场景审计纹理"功能点 |
| S-009 | EUW工具无法分发 | 痛点信号 | Reddit/Forums | - | TA做的编辑器工具打包/分发无方案 | 编辑器工具 | 中 | 待研究 | 商业化路径不清晰 |
| S-010 | Fab主页不展示插件 | 市场信号 | Forums | [链接](https://forums.unrealengine.com/t/request-for-homepage-update-featuring-tools-and-unreal-engine-plugins/2104225/1) | 插件曝光度不足 | 策略 | 中 | 待研究 | 卖插件需自建流量(YouTube/Twitter/社区) |
| S-011 | 跨项目插件管理/更新 | 社区讨论 | Forums | [链接](https://forums.unrealengine.com/t/custom-plugins-management-update/2674701/1) | 多项目间管理自定义插件 | 编辑器工具 | 中 | 待研究 | 偏DevOps，目标用户窄 |
| S-012 | Substrate时机风险 | 风险信号 | 综合 | - | 下一代材质系统可能废弃现有产品 | Shader | 中 | 待研究 | 对T-003/T-007/T-014都有影响 |
| S-013 | Data Validation框架被忽视 | 技术信号 | 官方文档 | [文档](https://dev.epicgames.com/documentation/en-us/unreal-engine/data-validation-in-unreal-engine) | 内置验证框架文档极差、无人使用 | 资源管理 | 中 | 待研究 | 可作为命名验证工具的底层。也意味Epic可能改进它 |
| S-014 | AI纹理导入摩擦 | 痛点信号(新) | Reddit/行业 | - | AI生成PBR纹理导入UE需大量手动调整 | 资源管理 | **高** | 待研究 | 🔥 美术人员约40%时间用于手动调整AI纹理。ComfyTextures/ReelMind普及后新痛点 |
| S-015 | Fab被AI低质内容淹没 | 市场信号(新) | Reddit/AIBrew | - | 单用户上传38K+ AI生成资产，搜索被污染 | 策略 | 中 | 待研究 | Epic已推AI标记机制。"资产质量审计"工具方向信号 |
| S-016 | Fab编辑器集成严重不稳 | 市场信号(新) | Forums/Change.org | [论坛](https://forums.unrealengine.com/t/non-stop-cloudflare-loop/2632386) | Cloudflare循环/403/Linux不可用/高分屏UI极小 | 策略 | 中 | 待研究 | 近500签名请愿恢复旧商城。卖插件需更依赖自建流量 |
| S-017 | UE5.6插件升级破损 | 痛点信号(新) | Forums | - | 插件更新导致文件损坏/路径冲突/偏好不保留 | 编辑器工具 | 中 | 待研究 | Master Plugin Updater应运而生。跨版本兼容是持续痛点 |
| S-018 | MCP+UE成为GDC热点 | 趋势信号(新) | GDC2026/GitHub | - | Perforce P4 MCP、UnrealGenAISupport等AI+UE协议涌现 | AI工具 | **高** | 待研究 | 可将命名审计规则暴露为MCP tool。AI驱动审计新方向 |
| S-019 | EmbarrassingMoment开源矩阵 | 竞品信号(新) | GitHub | - | 同一作者构建MIRenamer+QuickBaker+MaterialBaker+RGBPackingTool免费工具链 | 资源管理 | 中 | 待研究 | 对纹理工具赛道商业化构成免费替代威胁 |
