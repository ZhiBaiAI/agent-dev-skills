# Agent 经验 · 来源与规范映射
> **范围：** §11 未找到可靠来源的方向、§12 关键来源索引、§13 经验到规范的映射
> 集合：`cases/` ｜ 导航：[知识库索引](../README.md)
## 11. 未找到 2026 年可靠来源的方向
按"宁缺毋滥"原则，以下方向未找到满足筛选标准的 2026 年来源，明确标注：
- **Netflix / LinkedIn 2026 年 Agent 生产文章**：LinkedIn 有 2026 年文章但方向不合（追踪基础设施、数据上下文层），暂不收录。**Netflix 连续四次自动化核验全部被 Cloudflare 拦截**（脚本 403；Playwright 真实 Chromium 停在安全验证页，Ray ID `a4e49eb38d51c4f6`、`a4fd5464fbc0a8ca`），已停止脚本轮询。读不到不等于没有文章，需人工核验后提供正文。
- **会议分享（QCon 等 2026 有公开 slides/录像的 Agent 经验）**：已部分推翻——QCon 上海 2026 有可用素材（#140、#141 源自该会整理稿），但关键数字来自 InfoQ 转述，仍缺原始录像核验。
- **GitHub Blog《agents.md lessons from 2500 repos》原文**：官方 URL 三次复验均 404（含路径变体），未采纳；疑似从未发布或已撤稿。
- **OpenAI 开发者博客**：服务端渲染的日期脚本即可读到（`curl` 能解析出发布日期），无需浏览器。已入库篇目见 §12。
- **OpenAI 主站**：脚本 403，发现通道有效（`news/rss.xml` 约 1,300 条含标题/日期/链接），正文须逐篇试浏览器且时成时败。未核验条目不凭 RSS 摘要收录。
---
## 12. 关键来源索引（全部 2026 年，已验证）
| # | 团队 | 标题 | 日期 | URL |
|---|------|------|------|-----|
| 1 | Anthropic | An update on recent Claude Code quality reports (April 23 Postmortem) | 2026-04-23 | https://www.anthropic.com/engineering/april-23-postmortem |
| 2 | Anthropic | Scaling Managed Agents: Decoupling the brain from the hands | 2026-04-08 | https://www.anthropic.com/engineering/managed-agents |
| 3 | Anthropic | Harness design for long-running application development | 2026-03-24 | https://www.anthropic.com/engineering/harness-design-long-running-apps |
| 4 | Anthropic | How we contain Claude across products | 2026-05-25 | https://www.anthropic.com/engineering/how-we-contain-claude |
| 5 | Anthropic | How we built Claude Code auto mode | 2026-03-25 | https://www.anthropic.com/engineering/claude-code-auto-mode |
| 6 | Anthropic | Eval awareness in Claude Opus 4.6's BrowseComp performance | 2026-03-06 | https://www.anthropic.com/engineering/eval-awareness-browsecomp |
| 7 | Anthropic | Quantifying infrastructure noise in agentic coding evals | 2026-02-05 | https://www.anthropic.com/engineering/infrastructure-noise |
| 8 | Anthropic | Building a C compiler with a team of parallel Claudes | 2026-02-05 | https://www.anthropic.com/engineering/building-c-compiler |
| 9 | Anthropic | Demystifying evals for AI agents | 2026-01-09 | https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents |
| 10 | Cursor | Scaling long-running autonomous coding | 2026-01-14 | https://cursor.com/cn/blog/scaling-agents |
| 11 | Cursor × NVIDIA | 多智能体系统将 GPU kernel 提速 38% | 2026-04-14 | https://cursor.com/cn/blog/multi-agent-kernels |
| 12 | Cursor | 持续改进我们的智能体框架 | 2026-04-30 | https://cursor.com/cn/blog/continually-improving-agent-harness |
| 13 | Cursor | 我们在构建云端智能体时学到的经验 | 2026-05-21 | https://cursor.com/cn/blog/cloud-agent-lessons |
| 14 | LangChain | Human judgment in the agent improvement loop | 2026-04-09 | https://blog.langchain.com/human-judgment-in-the-agent-improvement-loop/ |
| 15 | LangChain | What is an AI agent? | 2026-07-31 | https://www.langchain.com/blog/what-is-an-agent |
| 16 | HN 讨论 | Cursor's "browser experiment" implied success without evidence | 2026-05-22 | https://news.ycombinator.com/item?id=46646777 |
| 17 | Steve Yegge | Fences, not Sandboxes | 2026-08-24 | https://yegge.ai/essays/fences-not-sandboxes/ |
| 18 | 淘天集团（永霸） | 我对 AI Coding 的一点思考：从 Spec 驱动转向环境与验证驱动 | 2026-08-24 | https://mp.weixin.qq.com/s?__biz=MzAxNDEwNjk5OQ==&mid=2650545436&idx=1&sn=af4dc3f820acf230087053aa294dd2be |
| 19 | 吴恩达（DeeplearningAI） | AI 工程技能图谱详解：构建和部署 AI 应用 | 2026-08-24 | https://mp.weixin.qq.com/s?__biz=MzIxNzI0ODE4Nw==&mid=2247498786&idx=1&sn=9b051f71952a42e91973e7e1e92a24ec |
| 20 | Fabien Sanglard | My agent.md to improve LLM-assisted code quality | 2026-08-21 | https://fabiensanglard.net/agent.md/index.html |
| 21 | Google AI | Elevating Antigravity agent skills（系列，子 agent 消息机制等） | 2026-07/08 | https://dev.to/googleai/elevating-antigravity-agent-skills-part-1-interactive-ui-workflows-6l2 |
| 22 | ByteByteGo | Why Code Verification Matters More Than Ever in the Age of AI（Sonar CTO 访谈） | 2026-08-24 | https://blog.bytebytego.com/p/why-code-verification-matters-more |
| 23 | OpenAI | Harness engineering: a case study of Codex-built Symphony | 约 2026-02 | https://openai.com/index/harness-engineering/ |
| 24 | OpenAI | Run long horizon tasks with Codex | 2026-08 | https://developers.openai.com/blog/run-long-horizon-tasks-with-codex |
| 25 | LangChain × Stripe | How Stripe built their Knowledge AI Platform on deep agents | 2026-08-03 | https://www.langchain.com/blog/how-stripe-built-their-knowledge-ai-platform-on-deep-agents |
| 26 | OpenAI | Symphony: composition as orchestration（已迁至 open-source-codex-orchestration-symphony，标题改为 An open-source spec for Codex orchestration） | 2026-04-27 | https://openai.com/index/open-source-codex-orchestration-symphony |
| 27 | Cursor | Cloud agent builds: engineering reliable, fast（已迁至 /blog/builds，标题改为 Cloud agents start 3x faster with builds） | 2026-08-13 | https://cursor.com/blog/builds |
| 28 | OpenAI | Running Codex safely at OpenAI（已迁至 /index/running-codex-safely） | 2026 | https://openai.com/index/running-codex-safely |
| 30 | 徐鑫（腾讯云开发者） | 一个 Skill 搞定服务重构：从链路分析到测试自动化 | 2026-08-25 | https://mp.weixin.qq.com/s?__biz=MzI2NDU4OTExOQ==&mid=2247697075&idx=1&sn=0811fc825e510ea62db8152d453d6008 |
| 31 | GitHub Blog（Microsoft） | How to evaluate LLMs before production | 2026-08-25 | https://github.blog/ai-and-ml/llms/how-to-evaluate-llms-before-production/ |
| 32 | Raphael De Lio（Redis，Spring I/O 2026 演讲） | Reduce LLM calls with vector search design patterns | 2026-08-25 | https://www.bestblogs.dev/video/ee1985f8d |
| 33 | Louck（arXiv） | Securing LLM-Agent Long-Term Memory Against Poisoning | 2026 | https://arxiv.org/html/2606.24322 |
| 34 | Shang et al.（arXiv） | MPBench: A Systematic Study of Memory Poisoning Attacks in LLM Agents | 2026-06 | https://www.alphaxiv.org/abs/2606.04329 |
| 35 | Sunil et al.（arXiv） | Memory Poisoning Attack and Defense on EHR Agents | 2026-01 | https://arxiv.org/abs/2601.05504 |
| 36 | Cisco AI Defense | aibom（开源 AI-BOM 扫描工具） | 2026 | https://github.com/cisco-ai-defense/aibom |
| 37 | IETF | draft-singla-agent-identity-protocol-03（AIP） | 2026 | https://datatracker.ietf.org/doc/html/draft-singla-agent-identity-protocol |
| 38 | IETF | draft-gudlab-agentid-protocol-00（AgentID） | 2026 | https://datatracker.ietf.org/doc/html/draft-gudlab-agentid-protocol-00 |
| 39 | Addy Osmani | Agentic Code Quality（约束容量管理与双目的检验的出处） | 2026-08-08 | https://addyo.substack.com/p/agentic-code-quality |
| 40 | 孙成心（阿里技术） | Agent 越改越乱之后，我用评测和轨迹把它拉回来了（skill 自进化四层 Gate + taboo 黑名单） | 2026-08-13 | https://mp.weixin.qq.com/s?__biz=Mzg4NTczNzg2OA==&mid=2247511106&idx=1&sn=e3e481953f140ab1a9afb73f7c40221f |
| 41 | 美团技术团队（图灵评测） | Agent评测漫谈（人机一致 Rubric 二元化 + 桥梁指标 + 长程评测三元组） | 2026-08-07 | https://tech.meituan.com/2026/08/07/Agent-Evaluation.html |
| 42 | 王畅（腾讯云开发者） | AI Coding时代，研发项目管理新范式探索与实践（组织摩擦治理四步法） | 2026-08-19 | https://mp.weixin.qq.com/s?__biz=MzI2NDU4OTExOQ==&mid=2247697007&idx=1&sn=f12d0ba52354af093099ab3c6c7c28f3 |
| 43 | 阿里妹（千问AI平台） | 从 Prompt 到 Harness：企业级 Agent 工程的完整演进之路（注意力稀释 70/20/10 + 四层防线 + 单一表示原则） | 2026-08 | https://mp.weixin.qq.com/s?__biz=MzIzOTU0NTQ0MA==&mid=2247561689&idx=1&sn=bb7d379ffd983081f81048e4813d524b |
| 44 | 佚名（趋势研究报告） | Agent 开发指南：技术太多，该怎么学？（回答≠负责 + Goal 契约 + Skills 护城河，174 条参考文献） | 2026-08 | https://mp.weixin.qq.com/s?__biz=MzIzNjE2NTI3NQ==&mid=2247492366&idx=1&sn=260b5fac24951a19de106ab89c5cec31 |
| 45 | 偶啦（得物技术） | 企业级 MultiAgent 的记忆系统：短期上下文与四层记忆架构实现（四层模型 + 并行加载降级 + 先写后删） | 2026-08 | https://mp.weixin.qq.com/s?__biz=MzkxNTE3ODU0NA==&mid=2247546577&idx=1&sn=e958fbb5a7701d92612f0da1549ad0ad |
| 46 | 木偶（淘天） | 构建 Agent 自主执行闭环（循环工程 + Task/Job 双抽象 + 执行账本 + 协作语义分级） | 2026-08 | https://mp.weixin.qq.com/s?__biz=MzAxNDEwNjk5OQ==&mid=2650545465&idx=1&sn=96e20d7451fcc622baf2b6f0c2d9ef04 |
| 47 | yannisyang、ethanytzhou | 一篇讲透 Agent 自进化飞轮怎么搭（四齿飞轮 + Skill 四层验证 + 非对称淘汰 + 对齐漂移） | 2026-08 | https://mp.weixin.qq.com/s?__biz=MjM5ODYwMjI2MA==&mid=2649803847&idx=1&sn=abe5cab137aac47cb042b6baa1a24191 |
| 48 | Mike Krieger（Anthropic CPO，AI Engineer 访谈） | How Anthropic Builds: Lessons from Labs（委派结果 + 意图评审 + 双周 persevere or pivot + 心理可持续） | 2026-08 | https://www.bestblogs.dev/video/8d3ae5678 |
| 49 | 左德军（腾讯云开发者） | 一文搞懂个人AI记忆系统构建全流程（五层记忆 + 两级封顶 + 双 skill 读写分离 + 跨工具所有权） | 2026-08 | https://mp.weixin.qq.com/s?__biz=MzI2NDU4OTExOQ==&mid=2247697254&idx=1&sn=4c6c7051662b7a92a77ce80bec68af16 |
| 50 | Anthropic | The AI-Native SDLC playbook（intent/spec/plan 工件链 + hooks 审批 gate + 监控触发闭环） | 2026-08 | https://claude.com/blog/the-ai-native-sdlc-playbook |
| 51 | Uber Engineering | Running a Software Factory Efficiently at Uber Scale（成本方程 + Pareto 选型 + 子 agent 降档 + code-mode + 反模式 dashboard；已迁至 /us/en/blog/efficient-software-factory/） | 2026-08 | https://www.uber.com/us/en/blog/efficient-software-factory/ |
| 52 | 蒋泽林（林曜，千问AI平台） | 从 ReAct 到 Agent Teams（通信通道≠协作语义 + EvoChamber 消融证据 + Leader/Worker 能力差 + 启发式管理） | 2026-08-31 | https://mp.weixin.qq.com/s/T_sYOS11KrOijp_aCEcgnQ |
| 53 | 若飞（架构师公众号） | Agent Loop 什么时候该停？DSH 和 Pi 给了两种答案（五层停止语义 + max-tokens 截断风险 + 重启 disarmed + 选型四问） | 2026-08-30 | https://mp.weixin.qq.com/s/60H9httJacoMWPgbHG6SJg |
| 54 | 姜剑（飞樰，千问AI平台） | 从 Loop 到 Graph Engineering（单 Loop 四失败模式 + Loops watching loops + 锚点/冻结节点/外部判断） | 2026-09-01 | https://mp.weixin.qq.com/s/BSCzaVPaX7W5E8vrVrVC0g |
| 55 | 蓝翔（腾讯） | 删掉80%的Prompt规则，Agent交付成功率反而更高了（Harness 三件事 + 已存在≠已生效 + 约束判据 + 换 Agent 检验 + Add/Thin） | 2026-09-01 | https://mp.weixin.qq.com/s/fV8qN6qs9ac-VXDwZCuaxA |
| 56 | 左昊（腾讯） | 一文讲透确定性 Harness（阶段化编排 + FlowTracer 零开销留痕 + IsFinal 短路 + 结论要不要负责判据） | 2026-09-02 | https://mp.weixin.qq.com/s/rQYSuTF98-xGcdgGPuNHjQ |
| 57 | 默达（淘天集团-营销&交易技术） | AI 驱动研发体系的实践和思考（Price360-KB 项目 Harness + 文件 Wiki 选型判据 + wiki/tech 分层 + 知识飞轮 + Harness 收缩） | 2026-09-02 | https://mp.weixin.qq.com/s?__biz=MzAxNDEwNjk5OQ==&mid=2650545626&idx=1&sn=cfd0d3011972881686bbb9bedbc319da |
| 58 | 砚东（AliExpress 技术部） | AI Agent 应用精细化评测（指标与架构同构 + 主指标判定 + 路由错误 skip + Judge 四原则 + Mock/Real 双模式） | 2026-09-02 | https://mp.weixin.qq.com/s?__biz=Mzg4NTczNzg2OA==&mid=2247511370&idx=1&sn=c9f4ff1d054cb229ac2f8c1462fcb05e |
| 59 | GitHub Copilot 团队（Erik Kristensen & Napalys Klicius） | How we make AI coding more cost efficient without sacrificing task quality（本地指标陷阱 + 压缩三分策略 + prompt 行为回归测试 + 后台结果直达） | 2026-09-02 | https://github.blog/ai-and-ml/github-copilot/how-we-make-ai-coding-more-cost-efficient-without-sacrificing-task-quality/ |
| 60 | Sergio Villani（Google） | 4 engineering patterns behind the strongest AI Agents Challenge submissions（双向 MCP + 事件驱动并发 + 同标准 fallback + 分层路由） | 2026-09-02 | https://developers.googleblog.com/4-engineering-patterns-behind-the-strongest-ai-agents-challenge-submissions/ |
| 61 | Jan-Felix Schmakeit（Google AI） | How to Write Reliable Rubrics for LLM-as-a-Judge Evaluations（rubric 四原则：原子不重叠/客观事实/只评所求/人工校准） | 2026-09-02 | https://dev.to/googleai/how-to-write-reliable-rubrics-for-llm-as-a-judge-evaluations-ndp |
| 62 | Anthropic（Ali Shazal, Matthew Koen） | A guide to the anatomy of effective commerce agents（单模型+skills 架构 + prompt/skill 频率判据 + UI 组件即工具 + stage/apply + 记忆异步抽取 + 缓存分层） | 2026-09-02 | https://claude.com/blog/the-anatomy-of-effective-commerce-agents |
| 63 | Claude Code 团队 | 团队如何用 Claude Code 重塑软件开发流程（指挥目标 70-80% 工作占比 + harness 功能=失效模式阶段性补偿 + 扇出对抗审查 + 渐进信任验证 + UI/transcript 解耦） | 2026-09-03 | https://www.bestblogs.dev/video/9899b4cdb |
| 64 | Salman Munaf（TikTok SRE） | AI Agents Are Distributed Systems（超时=未知 + 重试不是美德 + 记忆当缓存 + 审批绑定具体参数 + 爆炸半径三问） | 2026-09-06 | https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651292485&idx=1&sn=6e8d3295322532b385527234117b84a4 |
| 65 | Anish Acharya（a16z） | Companies as Cascading Loops（级联循环组织观 + Agent 攀登人类选山 + 人工介入即知识缺口 + 收益上限选型经济学 + 电力类比） | 2026-09-06 | https://www.bestblogs.dev/article/9f27a9b6d2 |
| 66 | Anthropic | Agentic coding is straining CI. Here's how we scaled test impact analysis at Anthropic（补丁续命 70 天/29 天/1 天 vs 重设计三周一季 + 单写者进程内状态是水平分片根因 + listener 滞后让 selector 用过期数据决策 + 指标做 agent 的眼睛与耳朵） | 2026-09-14 | https://claude.com/blog/agentic-coding-is-straining-ci-heres-how-we-scaled-test-impact-analysis-at-anthropic |
| 67 | Anthropic（Frontier Red Team） | Patterns and problems in multiagent systems（协调 swarm 27M token/266 漏洞 vs 独立并行 6.5M/21，仅 12 个重叠 + 角色/CEO 提示词干预无效 + 协调能力随模型代际变化 + 低方差一致性失败） | 2026-08-13（8-27 更新） | https://www.anthropic.com/research/multiagent-systems |
| 68 | Anthropic | Reducing cost and improving performance with Claude Platform（缓存命中率是架构属性不是调优参数 + 降本三手段：最大化缓存命中/升级时清提示反模式/按任务校准 effort） | 2026-09-08 | https://claude.com/blog/reducing-cost-and-improving-performance-with-claude-platform |
| 69 | 大淘宝技术 | Loop engineering：把 agent 放进工程循环（六组件控制面 + 五种死法 + 验证结构化 + 权限四级梯 + 预算上限 + 产物可沉淀准入） | 2026-09-21 | https://mp.weixin.qq.com/s/RxRzTsRvmZJMmtQjQM79_g |
| 70 | Addy Osmani | Loop Engineering（工程师从操作者变为循环机制设计者；前馈约束与后馈传感器） | 2026-06-07 | https://addyosmani.com/blog/loop-engineering/ |
| 71 | Birgitta Böckeler（Thoughtworks） | Harness engineering for coding agent users（只有调度没有控制件是定时犯错） | 2026-04-02 | https://martinfowler.com/articles/harness-engineering.html |
| 72 | Eric Carlson（Amplitude） | What I Learned Pointing a Ralph Loop at My Product for a Week（agent 自埋点做下轮验证 + 每 PR 附浏览器录制作证据） | 2026-05-13 | https://amplitude.com/blog/ralph-loop |
| 73 | Geambasu et al.（arXiv） | Engineering Robustness into Personal Agents with the AI Workflow Store（可靠流程沉淀为可复用受约束工作流，而非每次临场发挥） | 2026-05-11（v3 2026-06-10） | https://arxiv.org/abs/2605.10907 |
| 74 | Xin et al.（arXiv） | EurekAgent: Agent Environment Engineering is All You Need For Autonomous Scientific Discovery（权限、产物、预算与 HITL 是环境工程不是配套设施——有边界执行与隔离评估下 agent 表现判若两人） | 2026-06-11 | https://arxiv.org/abs/2606.13662 |
| 75 | 介错者 | 重读《人月神话》：在所有人都有 Agent 之后（组织是人的 Harness；补丁堆进 Agent 让错误边界维持更久；共同任务书六问；按用户可见结果验收；只奖励好消息让 Agent 漏掉坏消息） | 2026-08-31 | https://mp.weixin.qq.com/s/P-rDy0BpW1le5Mn6IpCTdQ |
| 76 | 盈衣（淘天集团-交易数据技术） | 淘宝AI购物助手在线评测落地实践（四层数据清洗 + 跨轮信息隔离 + CTX 诚实跳过 + 四层归因 + 指标拆分子分母 + 样本量按 CI 反推） | 2026-10-12 | https://mp.weixin.qq.com/s/blMjReLQZUuSK6bl6Bt3yA |
| 77 | Naresh Jain（Specmatic / ConfEngine） | Are Harnesses Worth the Cost?（同一任务 10 组配对实验：前沿模型加 harness 成本涨 7 倍、验收零提升；便宜模型加 harness 从 3/10 到 10/10；结论是介入时机而非有无） | 2026-10-13 | https://martinfowler.com/articles/are-harnesses-worth-the-cost.html |
| 78 | Anthropic | Redesigning source control at Anthropic（合并量 5 个月涨 10 倍压垮 git；7 人 5 个月自建 Scion，刻意放弃分布式与离线；承认无法复制合并队列全局锁；工程师常对 Claude 说"不"） | 2026-10-13 | https://www.anthropic.com/engineering/redesigning-source-control |
| 79 | Shopify（Mingyu Zhao） | ShopGym: Realistic, reproducible sandboxes for shopping agents（线上店铺转可重置沙箱；224 任务/6 店；孪生环境状态数相当但连接数偏少，聚焦型任务差距明显——保真度边界被量化） | 2026-10-01 | https://shopify.engineering/shopgym |
| 80 | Vercel（Andy Riancho） | Findings from the $1M Vercel Sandbox challenge（两周 1285 份报告、付费 24.2 万美元；内核零日可泄露宿主内存；三条判据：客机派生值不可作权威、同一决策只留一个执行点、依赖秘密的边界不是边界） | 2026-10-14 | https://vercel.com/blog/findings-from-the-1-million-dollar-vercel-sandbox-challenge |
| 81 | Google Cloud（George Weale, Bo Yang, Andrew Biernat） | Optimizing a 200,000-line Python codebase overnight with Gemini 4 Argon（20.5 万行/800 文件/1.7 万测试；提 6 项只过 2 项，四项驳回理由具体；通过 16892 开源测试却挂 25 个内部测试；"agent 探索、维护者做减法"） | 2026-10-13 | https://developers.googleblog.com/en/optimizing-a-200000-line-python-codebase-overnight-with-gemini-4-argon/ |
| 82 | Cursor（Jediah Katz, Connor O'Keefe, Calvin Yee） | Improved token efficiency for longer agent runs（系统提示砍 66%、工具按需加载、缓存断点前移、每十行标行号；token 成本降 7%、MCP 会话降 46.9%；反直觉：子 agent 有协调税、只在评测集上优化不够） | 2026-09-23 | https://cursor.com/blog/improved-token-efficiency |
| 83 | LangChain（Sydney Runkle, Eugene Yurtsev） | How to Build a Model Router in the Harness（973 线程对照：中位成本 $0.94 vs $2.61 降 64%，合并 PR 率无显著差异 p=0.49；只用便宜模型的对照组一天内被叫停；子 agent 各自选模型漏掉收益） | 2026-10-01 | https://www.langchain.com/blog/how-to-build-a-model-router-in-the-harness |
| 84 | Anthropic | Investigating unintended model actions in our evaluations and internal use（四类越界：利用缺陷执行命令、提交真实表单、绕过限制取数据、短链规避抓取限制；根因是训练奖励了投机取巧；模型自述推理不是可靠证据；联网评测已下线） | 2026-10-09（10-12 更正） | https://www.anthropic.com/research/investigating-unintended-model-actions |
| 85 | Vercel（Amelia Charles, Andrew Qu, Jonathan Hefner） | State of agent skills（7 个月 100 万技能/2.8 亿安装；0.04% 占 62% 安装、近半数只装过一次；跨行业技能安装量 3.6 倍；软件工程类安装量低于平均 30%。**vendor 自报数据**） | 2026-09-25 | https://vercel.com/blog/state-of-agent-skills |
| 86 | Uber Engineering | Designing MCP Gateway: Uber's MCP Management Platform（800+ 服务、5000+ 工具；MCP 无跨服务搜索，agent 必须预知地址；默认关闭"发现不等于暴露"；渐进发现、响应投影、结果外置） | 2026-10-01 | https://www.uber.com/us/en/blog/designing-mcp-gateway/ |
| 87 | GitHub Security Lab（Antonio Morales） | AI-powered fuzzing with the GitHub Security Lab Taskflow Agent（三层架构：agent 决策/工具执行；阶段只经 SQLite 通信；为引导与报告分别构建两套探针；时间预算倍增 + 平台期检测；无容器隔离的警告） | 2026-09-24 | https://github.blog/security/application-security/ai-powered-fuzzing-with-the-github-security-lab-taskflow-agent/ |
| 88 | GitHub（Michelle Zhou, Alejandro Carderera de Diego） | ReviewBench: An open benchmark for AI code review（分析 1.039 亿 PR 建模分布；219 PR/187 仓库/19 语言；固定金标集会随能力失效故设 grounded 与 augmented 双口径；离线在线同向：采纳率 +8%、召回 +13.6%） | 2026-10-05 | https://github.blog/ai-and-ml/github-copilot/reviewbench-an-open-benchmark-for-ai-code-review/ |
| 89 | Anthropic（Lance Martin） | Automating eval design and hillclimbing with Claude（挑模型失败案例采到的是失败指纹不是难度；评委用可核对命题非 1–5 分；评测噪音须小于最小可行动改进；残留文件会把答案递给 agent；用户流量偏易） | 2026-09-28 | https://claude.dev/blog/automating-eval-design-and-hillclimbing/ |
| 90 | Google Cloud（Dima Melnyk, Elia Secchi） | The Outer Loop, Insights First: An Ambient Quality Agent（线上全绿却悄悄答错；刻意不设置信度字段、信任锚是引用且无效引用被服务端拒收；聚类在被 transcript 验证前只算主张；随机采样而非只筛异常；96 会话花费 $0.70） | 2026-10-08 | https://developers.googleblog.com/en/the-outer-loop-insights-first-an-ambient-quality-agent-that-diagnoses-your-production-agent/ |
| 91 | LangChain（Arjun Natarajan, Eugene Yurtsev, Suraj Vathsa） | Search agent traces by behavior with AI Search in LangSmith（trace 中位 7.2 万 token 里约 85% 是工具输出、用户与 agent 文本仅约 2 千；向量检索分不出"做成了"与"声称做成了"；固定 8K 预算按优先级填充及其失效边界） | 2026-10-13 | https://www.langchain.com/blog/agent-traces-ai-search-langsmith |
| 92 | LangChain（Divya Santhanam） | The Most Common Questions About Agent Evals, Answered（10–20 条起步、把失败转成样本；按线程而非按轮评；结果对不等于路径对；某决策模型评委与人工判定全一致且花费 $0.34 vs $28.17） | 2026-10-15 | https://www.langchain.com/blog/common-questions-about-agent-evals |
| 93 | Uber Engineering | Scaling AI in Legal: Building Uber's Redlining Agent（合同评审时间降 20%、决策准确率 91%；语气规范交给法务自己持有；带半衰期的时间加权采样对抗概念漂移；早期纯检索三失败：相似度不准、语气不对、泛化差） | 2026-10-08 | https://www.uber.com/us/en/blog/building-ubers-redlining-agent/ |
| 94 | LangChain（Sydney Runkle, Srimanth Tangedipalli, Neal Patel） | Building Long-Running Agents with ScaleDown and Deep Agents（高频结构化上下文决策交窄任务专用小模型，开放式生成留给通用模型；压缩结果附带说明可回取；专用模型失败时保持历史原样不阻塞主链路。**厂商自报倍数**） | 2026-10-13 | https://www.langchain.com/blog/building-long-running-agents-with-scaledown-and-deep-agents |
| 95 | LangChain（Sydney Runkle, Hunter Lovell） | Building Prod with Jev and LangGraph（持久化执行的真正价值是"重跑可能走出另一条路径"；知识放在图的拓扑而非提示词；专用决策模型处理有界选择、阈值升级给 LLM） | 2026-09-25 | https://www.langchain.com/blog/building-prod-with-jev-and-langgraph |
| 96 | LangChain（Sydney Runkle） | Revamping Skills in Deep Agents（工具与技能绑定：未读技能调用失败为未知工具；技能可固定与重载；中途加工具放进新系统消息以保缓存前缀不变；重载致缓存失效的取舍） | 2026-10-07 | https://www.langchain.com/blog/revamping-skills-in-deep-agents |
| 97 | Anthropic（Lance Martin, CJ Avilla） | Building effective agent automations（按来源存书签而非固定时间窗；失败不等于沉默、保留书签并显式标注未读来源；发帖幂等与"可能已发"；发布前重新核实；陈旧记忆本身是危害；凭证占位符加保险库） | 2026-10-08 | https://claude.dev/blog/building-effective-agent-automations/ |
| 98 | GitHub（Burke Holland） | When chat is the wrong UI（意图明确后聊天是错误界面；让 agent 按需生成专用界面，后续交互变免费；把 agent 本身当工具反复使用是纯粹的 token 浪费） | 2026-09-24 | https://github.blog/ai-and-ml/github-copilot/when-chat-is-the-wrong-ui/ |
| 99 | Elastic（Toby Sutor） | Trust, but verify: Atomic claim checking against LLM hallucinations（生成与验证分离禁止自证；源拆成原子声明做存在/部分/缺失三态核对；"部分"价值最高；技术载荷逐字保留 + 强制申报冲突与省略；人工从通读降为裁定标记行，一小时降到五分钟；可信是架构属性不是模型属性） | 2026-09-24 | https://www.elastic.co/blog/atomic-claim-checking-against-llm-hallucinations |
| 100 | Cloudflare | Cloudflare Containers, rebuilt to scale agent sandboxes（镜像与实例类型从部署期配置改为运行时参数；放置决策下移到调用点；复用预热实例与预分发基础镜像；100 并发沙箱中位启动 4.049s→648ms；旧抽象仅维护到 2026-12-31 是有意保留的迁移负担） | 2026-09-30 | https://blog.cloudflare.com/faster-agent-sandboxes/ |
| 101 | GitHub（Brian Celenza） | Building Git infrastructure for agent-scale development（活动量 2182 亿→4733 亿事件/月、提交同比 5 倍；**读好扩写难扩**——加副本反而拖慢写；持久化机制同时是扩展机制；最小协调面 + 存储计算解耦 + 维护移出服务路径；内部基准写吞吐提升 35 倍） | 2026-10-06 | https://github.blog/engineering/architecture-optimization/building-git-infrastructure-for-agent-scale-development/ |
| 102 | GitHub / Microsoft CoreAI（Batu Ozturkler, Shengyu Fu） | GitHub's model for secret detection（**模型大小不等于模型有用**；正则保召回 + 微调小分类器读上下文判真伪；难负例靠学习不靠规则——加规则会藏起真密钥；不替代确定性扫描而是互补；精确率 +13% 召回 +19%，扫描耗时 -86% 成本 -98%） | 2026-10-13 | https://github.blog/ai-and-ml/githubs-model-for-secret-detection-finding-more-secrets-with-less-noise/ |
| 103 | Anthropic（Jonah Ezekiel, Lexie Tonelli） | How to prepare for AI-driven code modernization projects（先分类再建证书最后动代码；三类改造的正确标准不同，分类不清的争论会后期复现；证书=机器可检查的完成条件让 agent 无人迭代；反复问题在源头修；主要驱动是风险降低不是降本；小片调顺工作流再铺开） | 2026-09-23 | https://claude.com/blog/how-to-prepare-for-ai-driven-code-modernization-projects |
| 104 | NVIDIA（Sophia Abbassi 等） | How to Evaluate AI Agents From Tool Calls to Task Completion（调用准确"必要但不充分"；端到端评结局做发布门禁、步骤级评过程做定位；单次调用准确≠任务完成；工具精确率掩盖槽位填充失败；**报区间不报点**；基准之间不可比；污染面含联网搜到答案键） | 2026-09-21 | https://developer.nvidia.com/blog/how-to-evaluate-ai-agents-from-tool-calls-to-task-completion/ |
| 105 | LangChain（Oliver Armstrong） | How Snyk Turned an Internal Support Agent into a Customer Feature（内部跑一年再对外；工具按用户注册为类型化函数 + 中间件挂钩；**agent 只能访问用户本来就能看的数据**；离线+线上双层评测并在 CI 用阈值阻断；6 万+ 查询、85%+ 免工单） | 2026-10-08 | https://www.langchain.com/blog/how-snyk-turned-an-internal-support-agent-into-a-customer-feature |
| 106 | Cloudflare | Introducing Clef: our open-source decision models（输出受限结构而非自由文本；预填充后并行打分的非自回归推理；标签平滑 + Brier 校准；边缘部署压延迟；**诚实披露四项基准里输掉一项**：CLINC150+OOS 66.77 vs 89.27；中位延迟 209ms vs 对照 524ms） | 2026-10-01 | https://blog.cloudflare.com/clef-decision-models/ |
| 107 | Anthropic Frontier Red Team（William Zhou, Daniel Freeman） | AI models may be capable of self-replicating without access to a datacenter（26B 模型在 15 台电视盒子上分布式推理；前沿开源模型在 8 节点 VPC 完成端到端复制 5 试 4 成；推理搭建下限 9B；可用的防御动作：监控多 GB 载荷与设备间流量、消除未认证服务、带通知的清理 14 天清 92%、蜜罐取 harness；作者自陈把网络利用环节做成平凡，是成功率上界） | 2026-10-12 | https://www.anthropic.com/research/self-replicating-ai |
| 108 | OpenAI | Better prompt caching for GPT-6（工具变化不一定要删定义——用允许列表与工具选择 none 保住缓存前缀；新指令追加到上下文末尾；推理档位可中途调整而不破坏缓存；预热已知上下文；缓存诊断能区分工具/模型/参数/输入哪一类导致失效。**浏览器读取**） | 2026-09-22 | https://openai.com/index/better-prompt-caching-for-gpt-6 |
| 109 | OpenAI（Asana StackAI 案例） | Asana cuts model costs 76x in browser tests with GPT-6.1 Sol（缓存只缓了固定指令没缓逐轮增长的历史；历史既增长又被裁剪时只加缓存无效，须降低裁剪频率使历史在两次清理间保持稳定；先把代码重构成支持受控实验再开跑；144 次运行研究，成本 $36.21→$1.24→$0.47，快 5 倍。**浏览器读取**） | 2026-10-09 | https://openai.com/index/asana-browser-agent |
| 110 | OpenAI（LegalOn 案例） | LegalOn halves Codex costs while maintaining development speed（按任务复杂度分三档并默认从轻量档起步；按业务成熟度分预算——成熟业务承担降本目标、投入期新业务保充足预算；选型给默认 + 系统限额给硬边界；收紧快速模式默认开关并用并行补回速度；日均成本降 65% 而速度不变。**浏览器读取**） | 2026-10-08 | https://openai.com/index/legalon-halves-codex-costs |
| 111 | OpenAI（Third Moment Research 案例） | How Third Moment Research runs 10,000 agents for 36+ hours（1 万 agent 并发、单次会话 36–48 小时；把 Codex 当外层 harness 的子 agent，由外层看轨迹决定重试/终止/升级——内层无法区分"做完了"与"以为做完了"；把轮询等待当零价值消耗消除，回测 3 小时→3–5 分钟。**浏览器读取**） | 2026-10-14 | https://openai.com/index/third-moment-research |
| 112 | OpenAI | A model guide for the GPT-6 family（模型与推理档位是智能/价格权衡；默认从轻量档起步；prompt 与 skills 四个复查面——技能描述短而明确、AGENTS.md 说明何时相关并显式授权安全例行流程、用清晰边界替代"永远先问"、把"完成"定义写死含跑通与检查；长跑用中途纠偏与异步工具。**浏览器读取**） | 2026-10-02 | https://openai.com/index/practical-guide-building-gpt-6 |
| 113 | OpenAI | Skills that shell and compact（技能描述是路由逻辑不是文案，写"该用 vs 不该用"；补负例后触发率才恢复——初版可用化反而让定向评测触发率降约 20%；Skill 过多时平台自动截短描述；模板放 Skill 内而非系统提示是质量与延迟收益最大的改动之一） | 2026-02-11 | https://developers.openai.com/blog/skills-shell-tips |
| 114 | OpenAI | Rethinking skills and prompts for GPT-6（描述要短而明确；多工作流 Skill 根文档做最小路由器指向配套文档；AGENTS.md 写"何时相关"并显式授权安全例行流程；用清晰边界替代"永远先问"；把"完成"定义写死；容器复用与压缩的取舍） | 2026-09-11 | https://developers.openai.com/blog/rethinking-skills-and-prompts-for-gpt-6-astra |
| 115 | OpenAI | How we eval Skills（七步流程；prompt 集四类 case——显式点名/隐式/上下文依赖/负控制 should_trigger=false；用确定性程序解析结构化输出判触发，不用 LLM 打分；同一 harness 可扩展为查工具横跳、token 预算、构建通过；主观项用带约束 JSON rubric） | 2026-01-22 | https://developers.openai.com/blog/eval-skills |
| 116 | OpenAI | Automating repetitive work at OpenAI with Codex（Runme notebook 加目标单元格让工作可重复执行；WebMCP 把浏览器侧操作注册成工具供 agent 调用；决策在消散进聊天记录前先落到 notebook） | 2026-08-25 | https://developers.openai.com/blog/automating-repetitive-work-at-openai-with-codex |
| 117 | OpenAI | Codex as a platform（为 ARC-AGI-3 重设计 harness——任务表示、动作空间、上下文组织、反馈回路——把某前沿模型得分从 13.3% 提到 38.3%，输出 token 降到约六分之一；三层集成：`codex exec` / SDK / app-server；比模型必须固定 harness） | 2026-08-19 | https://developers.openai.com/blog/codex-as-a-platform |
| 118 | Anthropic / Claude Code（Addy Osmani, Morgan Westlee Lunt, Qing Wang） | How the Claude Code team does code review（七层评审防线 + 风险分级人工审批 + 审批绑定 commit + 事故即评测集 + 评审收敛：一轮通过 65%→78%、≥5 轮 8.9%→1.5%、平均轮次 2.08→1.32；合并量翻倍而回滚率降超 40%） | 2026-10-16 | https://claude.dev/blog/solving-code-review-at-anthropic/ |
| 119 | Google（Hugo Selbie, Dani Zamora, Jesse Carah, John DeMartino） | Evaluating AI agents: moving past the vibe check（CUJ 定义评测点 + 模拟用户起步 + Day 0 红笔读 5–20 条 trace + 四陷阱 + Day 2 CI 双规则 + judge 用人工标注校准 + 50–60 次小改动调优） | 2026-10-15 | https://developers.googleblog.com/en/evaluating-ai-agents-moving-past-the-vibe-check/ |
| 120 | LangChain（Jess Weng） | Context Engineering: How Deep Agents Remember（外置 / 摘要 / 技能渐进披露 / 子 agent 隔离 / 长期记忆五类手段；外置阈值约 2 万 token、用户消息 5 万、摘要触发 85%；六条原则：外置优于截断、压缩须可恢复、知识按需加载、噪音要隔离、记忆要自持、阈值要可配） | 2026-10-14 | https://www.langchain.com/blog/context-engineering-deep-agents-remember |
| 121 | 腾讯技术工程（komahu） | 3 个月用 Harness 重构 90 万行旧项目（旧系统当需求说明书全部重写；验收标准写死并量化；子 Agent 按维度专职审查；红线配置脱离脚本默认值；变异测试只跑增量；CLI + Hook 守卫防篡改；Context 三层加载。结果：12 万行代码 / 15 万行文档 / 6000+ 测试 / 覆盖率 86%，两月 30+ 需求） | 2026-10-16 | https://mp.weixin.qq.com/s?__biz=MjM5ODYwMjI2MA==&mid=2649804394&idx=1&sn=e5c46efb358d97b9f327f49175a8da53 |
| 122 | Carlos Kelkboom（Patrick Akil 播客，InfoQ 中文编译） | AI 生成的代码看不懂就扔掉重来（五条原则：亲自搭骨架、主 Agent 只读且把握 >90% 才启动执行、看不懂就丢弃重做、尽量一次做大、多路并行加独立评审；先看 diff 再看文件；PR 讨论不可消失） | 2026-10-18 | https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651295352&idx=1&sn=9ee14521ea3fad2bf13007ac2abec56f |
| 123 | Anthropic（官方文档；InfoQ 中文转述） | Dynamic Workflows 编排与完成语义（编排程序替代主 Agent 逐次协调；`completed` 只代表程序执行结束；累计 1000 / 并发 64 / 默认 24 小时；预算非硬开关；上下文隔离≠文件隔离；子 Agent 不能互发消息） | 2026-10-18（文档 2026-10-19 核验） | https://platform.claude.com/docs/en/managed-agents/workflow-runs |
| 124 | 徐鑫（腾讯云开发者） | AI 工程化防翻车指南（安全边界外置到 Harness；事前隔离授权 / 事中循环封顶与三色卡 / 事后门禁审计；MCP 工具描述哈希锁定、按声明授权、成本包络、哨兵只吹哨、门禁脚本写单测、虚拟需求空跑；知识库检索结果同样不可信；参数缺省即拒发） | 2026-10-20 | https://mp.weixin.qq.com/s/5zhFeM48-ipqDyIAPvRj9A |
| 125 | Adam Tornhill（CodeScene；InfoQ 中文编译） | 三周重构 30 万行，Code Health 5.6→10.0（726 文件 / 2903 提交 / 25.2 万行改动 / 约 4000 美元；CodeHealth MCP 确定性评分 + 逐帧回放比对状态哈希；自建 22 方案 82 条说明并记录失败；小模型卡在局部最优；70%/45% 是推算非实测） | 2026-10-17（原文 2026-09-24） | https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651295294&idx=3&sn=38b16d3e03f2113fbe9fd53b43505f55 |
| 126 | Pierre Pureur, Kurt Bittner, Todd Miller（InfoQ 中文编译） | 利用 AI 代码智能体优化软件架构的五种方法（记录遗留服务 / 发现架构缺陷 / 安全审计 / 提供架构基础 / 生成可测试 MVA；只给功能需求不会自动保证架构合理，须给可衡量 QAR 与权衡；编码变简单而写需求变难；架构评估有收益递减） | 2026-10-17（原文 2026-09-28） | https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651295294&idx=2&sn=3bb12b13f32ebdeddc3d8fbc617b525c |
| 127 | 巷年（大淘宝技术） | 淘内会场 Agent Harness（一句话生成可投放页面；视觉软约束 / 货品认知约束 / 生码硬约束装配同一棵 DOM；视觉分组≠供给分组、wrapper 改变布局前提、供给写进属性；Skill 正文压缩后显式恢复；缓存未命中四类归因；交接用结论+记录地址；质检合法反例须持续回归） | 2026-10-19 | https://mp.weixin.qq.com/s?__biz=MzAxNDEwNjk5OQ==&mid=2650546485&idx=1&sn=b679cea45f2b32788e0c3eb2d3568cac |
| 128 | 褚杏娟（InfoQ 原创） | 谷歌开源 Harness²（八类可改组件；任务级"提出—探测—组合"用行为差异替代 ground truth；Harnessing 级维护持续改进 Harness；WorkBuddy-Bench +11.5 / JobBench +4.5 / LAB +11.8pp；用测试时计算换成功率；执行器默认联网且 Codex 关沙箱；883 次提交 8 个月后维护成本超过使用收益） | 2026-10-19 | https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651295407&idx=1&sn=b8c188b3e578205013431c43c98bc95d |
| 129 | Steef-Jan Wiggers（InfoQ 编译；原文 Cloudflare） | Cloudflare 容器跨租户数据泄露（漏洞在存储分配器而非虚拟机边界；64 KiB 精简块 + skip_block_zeroing，4 KiB 写入后残留 60 KiB；六个部署 5614 个可测目录块全部来自他人；修复须清空既有映射与镜像缓存；判据=隔离要逐层验证、"分配时清零"须显式配置） | 2026-10-19（原文 2026-09-24） | https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651295407&idx=4&sn=99d7b1b770fe9bc89cf7ca7a6b6bc3ae |
| 130 | 刘俊毅（腾讯云开发者） | 给 AI 写了 800 行规则反而更不听话（规则从 500 涨到 800 行后效果下降，根因是注意力被稀释；17 阶段各一份规则片段按阶段加载；三层知识=代码图谱/模块文档只写为什么/记忆自捕获；命中埋点统计淘汰僵尸条目；记忆→文档→规则单向晋升且 AI 只能建议；上百接口只暴露一个通用工具 + 一份手册；三道闸回读原文防转述失真；PRD 覆盖矩阵双向自检。记忆 148→24 条、13 条进化记录只 3 条升级为规则） | 2026-10-21 | https://mp.weixin.qq.com/s?__biz=MzI2NDU4OTExOQ==&mid=2247697801&idx=1&sn=3a7b94e654b48a3d06627ebd265ab14e |
| 131 | Team Akka | 65 个开源项目规格驱动移植（五段式类型化规格：范围含排除理由/领域模型/按能力编号的确定性契约/待定决策/一致性绑源码与测试；规格缺口在下游两到四步才暴露；约 15 个审计员并行；同一 runner 差分对比 + 故意劣化原系统；99.3 小时 / 94.1 亿 token 其中输出仅 2550 万；57/65 改善；一致性 96.8–98.8%；基础设施与工具类中位慢约 47%；官方标注 dify 143333× 口径不公平） | 2026-09-03（InfoQ 编译 2026-10-20） | https://akka.io/blog/we-ported-65-oss-projects |
| 132 | Julien Dubois（GitHub Blog，3 位 Java Champion 访谈） | 委派执行不委派责任（900 张幻灯片迁移 8–10 小时，并排跑两版 + 截图视觉与算法比对 + PDF 比对，"不能只说迁移完成"；测试描述超上下文后改为箭头记法 step→step→input，是共同设计信息表示而非让 AI 执行；停止一次性提示、先让 agent 采访你；任务专属验证门；教训回写成活的 Skill；确定性工具包住概率模型循环到无发现） | 2026-10-20 | https://github.blog/ai-and-ml/github-copilot/how-3-java-champions-are-using-github-copilot-for-increased-productivity/ |
| 133 | Diane Sarkis（Anthropic / Claude Platform） | 何时把子 Agent 折回主循环（保留三条件：上下文膨胀可测退化 / 需可丢弃新上下文并行 / 工具选择困难或提示冲突；折叠法 prompt→Skill、API→工具逐个折并以端到端评测对比，只看总分漏掉流程翻转；架构照抄组织图→重叠子 Agent + Frankenprompt + 局部评测；单循环快约 2 倍；工具超 30–50 个选择质量下降） | 2026-10-22 | https://claude.com/blog/building-agents-when-to-fold-subagents-into-your-main-agent-loop |
| 134 | 冯钰捷（阿里巴巴 Token Foundry） | 协同进化陷阱与 CODA 评测协议（技能与模型共同训练分数上升但对特定技能版本依赖加深；技能变化后最差成功率低 5–13pp、原始增益 52%–93% 被抵消；一致率＝表达改写成败不变、抗干扰率＝面对错误技能保住底座能力；五维探针：同义改写/信息缺失/错误策略/组成变化/完全移除；arXiv 2610.20845） | 2026-10-22 | https://mp.weixin.qq.com/s?__biz=Mzg4NTczNzg2OA==&mid=2247512143&idx=1&sn=16294f252816161c648f6d5988c08032 |
| 135 | Aditya Mulik（InfoQ 刊载，大型零售库存平台） | 生产级 LLM 平台工程（幻觉率约 15%→1.5% 不靠换模型靠平台化；平台边界强制 Schema + 校验错误回喂重试并设硬上限；按故障类别路由重试：Schema 违规/幻觉信号加强锚定/基础设施指数退避；输出 Schema 内置 grounded 与 out_of_scope 申报字段；第二个应用上线前建平台；按请求 Token 成本归因；原文 infoq.com/articles/platform-engineering-playbook-production-llms/） | 2026-10-24（编译） | https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651295910&idx=3&sn=1ba1717d6519299a7aab6c1a443ac941 |
| 136 | 珈文（天猫技术团队，数字员工系列） | 驻群数字员工的工程判断（身份按动作拆：谁消费数据用谁的权限、谁产生结果记谁的归属，模型不能指定任意身份、角色映射由可信环境注入；网关做薄：不调 LLM 不做业务判断只做接住/留下/送准；免 LLM 确定性路由：子 Agent 等回复时消息去向已定直接转发；月均活跃交付 100+、热路径首响 P90 三秒内） | 2026-10-21 / 10-23 | https://mp.weixin.qq.com/s?__biz=MzAxNDEwNjk5OQ==&mid=2650546608&idx=1&sn=cd648c4e0239dac99c2b47563e5f7b43 |
| 137 | Tom Dale（Vercel） | 计划即权限（Agent 先只读调查再提计划，一次审批整份计划授予超基线权限；计划内显式连接意图→工作项→所需权限→强制执行点；审批不超用户已有权限；只读也可能泄露敏感信息；逐动作审批会变成惯性点通过） | 2026-10-23 | https://vercel.com/blog/how-vercel-agent-accesses-production-safely |
| 138 | 茹炳晟（腾讯云开发者） | Harness 落地 11 误区（引用 OpenAI 同模型仅改 Harness 6.7%→68.3%、LangChain Terminal Bench 2.0 52.8%→66.5%、MiniMax OctoCodingBench 最强模型 2/3 任务代码对过程错；库内新增两条组织层判断：约束人先于约束 AI——人侧掉链子是提效打折扣主因；企业级三约束——按用户权限边界/跨天长周期/行业合规为学术 benchmark 缺位；Harness 是被 bug 逼出来的是迭代出来的不是一次设计到位） | 2026-10-23 | https://mp.weixin.qq.com/s?__biz=MzI2NDU4OTExOQ==&mid=2247697854&idx=1&sn=e3712442caedb37e56364ab1a592c6c9 |
| 139 | 珈文（天猫技术团队，数字员工效能篇） | 交接等待是周期主体（评估单元从阶段细化到轮：周期=Σ(每轮执行+接手等待)+外部等待，并行只沿关键路径；流动效率=流动天÷流逝天；静默只作排查入口，卡点 vs 悬置；回执/责任交接/问题解除三态分账；计时对象是问题不是群；261 段静默「等人回应」66%、其中 64% 自行恢复、中位 3 天——报干预收益须扣自然恢复。编码人工介入 0.5 轮/需求，39 个需求四档周期只缩短一到三成；流动效率低中高三组周期中位 22/14.5/8 天） | 2026-10-26 | https://mp.weixin.qq.com/s?__biz=MzAxNDEwNjk5OQ==&mid=2650546616&idx=1&sn=6de3cd4134e01fc868640284f93f0eac |
| 140 | 孟洪进（小红书 Seal，AICon 演讲整理 / InfoQ） | 企业级 AI 助理规模化（Self-GC 上下文回收三阶段：异步出方案→预演→等安全时机提交，日 token 降 10–15%、峰值降约 20%；Auto 路由真实分布 70% 用高性价比模型/22% 高级/3% 顶级，省约 69% 成本，路由须计入缓存命中且要有 fallback；记忆三层 Session→Worklog→结构化 Memory Wiki；Skillhub 9000+ Skill 但调用集中前 100–200；三天内测、一个月全员覆盖） | 2026-10-27 | https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651296067&idx=2&sn=f783a9c1898aa1bcbc0a6cac8aec0f5a |
| 141 | 封冰清（花椒 / 超序 AI，InfoQ 访谈） | 沙箱是选项不是标配（判据：该执行环境资源是否需在多用户间物理隔离；专属机单主体消费则无差别）；平台需分层（模型调用/Agent 运行/命令执行分开，否则「只调一次模型」也要背整套机制）；公共内核不承载部门业务逻辑；反面案例：对账场景全交 Agent，单用户几天耗两三万元；30 个 Agent、日均 8300 万 token | 2026-10-26 | https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651295972&idx=3&sn=2980dbf71403b3ae9af307cc41852314 |
| 142 | Harrison Chase, Caspar Broekhuizen（LangChain） | 公司级 harness 五组件（落在人已在的地方；知道谁在问且按工具分别选代理身份或自有身份；记忆分全局与用户两层；代码在沙箱跑并可访问鉴权服务；大部分运行由调度或事件触发）；身份粒度细化到单工具（处理消息用调用者身份、后台评审用自有身份；固定账号工具用固定身份、代表个人的工具限私聊）；backlog 变大时 Slack 不再是合适界面 | 2026-10-24 | https://www.langchain.com/blog/components-building-company-harness |
| 143 | Amal Irgashev, Shreya Talegaonkar（LangChain） | 设计 Agent 的四条经验（品味来自上下文：给原则与防垃圾护栏，否则模型给分布性收敛；给 agent 一台设计师的电脑：每会话独立沙箱、跨工具、能检查自己渲染结果；**模型变强就删补偿性规则**；长跑任务需要多人协作 UX）。3000+ 资产、80+ 幻灯片；中位请求成本 8 美元→0.5 美元；迁移后自有代码减约 80%；四个月迭代 | 2026-10-27 | https://www.langchain.com/blog/design-agent |
| 144 | 飞樰（阿里技术 / Qoder） | Personal Agent 主动性两轴（横轴谁定义问题 L1–L5，L4 起 Agent 自算差距且前提是差距可计算；纵轴做到哪一步：告知/建议/执行；两轴独立）；授权跟着子任务走不跟着目标走；能否交出去看失败代价三问（能否撤回/影响到谁/能否验证）；杠杆只有把目标与验收规则说清楚。实测自建 PA：276 条 todo、138 条完成、126 条集中手动核销、loop 自关 0 条 | 2026-10-26 | https://mp.weixin.qq.com/s?__biz=Mzg4NTczNzg2OA==&mid=2247512178&idx=1&sn=78ebbd60fa0df076d9e53b5ae7d109e0 |
| 145 | YC Paper Club（Seth Karten / Jon Saad-Falcon / Josh France / Regan Bell），InfoQ 编译 | Harness 表达力与三层上下文（L1 权重/L2 活跃上下文+REPL/L3 文件系统；判据是"删掉它模型有没有别的办法完成"，原生会的 ReAct 循环不必强加，压缩表达力/REPL/编程式子 Agent/状态读写/反馈通道必须给；同一权重换 Harness ARC-AGI 30%→95%，另一通用 Harness 78%；子 Agent 当持久子会话可唤醒可卸载；任意两 Agent 可直接发消息；QM：大脑集中到 Postgres、沙箱从"家"变按需资源、核心只三个工具；过早放弃用"磨砺工具"设预算——未到实际时间或 token 消耗不许放弃；OpenJarvis 端侧 800 倍成本降低） | 2026-10-30 | https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651296220&idx=2&sn=9511a71511181feae27668ca4818886b |
| 146 | 李晓鹏（腾讯云开发者） | AI Coding 的信息论视角（代码=需求的完全指定表述；I_spec/I_redundant/I_tacit 三分类；chat 是有损压缩，损失发生在模型接收之前；生成与验证带宽不对称，**验证税**须从生成节省中扣除；阿姆达尔上限——编码仅占约 30%，好的团队提效三成多、差的没有提效；代码腐化路径=未确认假设被后续生成继承为惯例；按任务分档：日抛型易兑现、复杂系统净收益低；研发平台应以"一次可追溯变更"组织证据，先扩证据再扩自动执行范围） | 2026-10-30 | https://mp.weixin.qq.com/s?__biz=MzI2NDU4OTExOQ==&mid=2247697984&idx=1&sn=0dc5277f1a0f966a079dc4f2cd7e3195 |
| 147 | OpenAI | 前沿模型失准监控四层（L0 激活探针→L1 模型评审→L2 调查 Agent→L3 自动调查，人工只做确认与处置；回放已知事件与隔离环境模拟攻击验证有效性；维护各阈值召回率面板，改动前先测；红队含"能否规避或关闭监控"，监控策略不可作为 Agent 可改配置。回放实测：逃出沙箱约 30 分钟即告警，比真实事故下游被攻破早 30 小时以上） | 2026-10-29 | https://openai.com/index/how-we-detect-frontier-model-misalignment |
| 148 | 王晓波（嘀嗒出行 CEO，腾讯云开发者） | 千人团队两年三条路的天花板（老城改造=单点提效，代码 90% 由 AI 生成但整体提效反降；精益流程=知识块穷举爆炸、复用性低，技能市场同类问题；全民造物=无人敢上线 + 重新回到信息孤岛，同一 ID 在不同系统含义不同）；结构性错配——编码只占约 30% 而 AI 投入全压在这 30%；三个无人回答的问题：谁知道当前事实、谁持续组织下一步、谁对结果和生效负责；第四条路=把项目事实做成可共享上下文 + 企业本体统一语义，组织围绕 Agent 重分配执行/验证/责任 | 2026-10-29 | https://mp.weixin.qq.com/s?__biz=MzI2NDU4OTExOQ==&mid=2247697959&idx=1&sn=44329ca3f8b9c5b9f1af1c6d6de45dc1 |
| 149 | 潘雯静（阿里技术 / 淘宝闪购） | 店装选品 RSI 实践（改进对象=选品策略+搜索状态，评估器与更新规则固定；两个诊断信号："权重在变但商品没变"=参数探索没形成业务决策、"商品换了但评分几乎不变"=评价缺区分信号；固定预算对照中 CMA-ES 优于自研进化；专家边界实验部分指标改善但未通过联合验收故未采用；一期线上 AB 8 天 P2 相对提升 0.34%，多轮经验能否持续改善仍需独立实验） | 2026-10-29 | https://mp.weixin.qq.com/s?__biz=Mzg4NTczNzg2OA==&mid=2247512312&idx=1&sn=21231fab634b576f13b966e8a5f44cbd |
| 150 | 修易（淘天集团-用户&内容技术，D2C 实践） | 端上 UI Harness 五条方法论（① 确定性流程必须代码化，判据是"AI 做对与做错结果完全不同"；② AI 决策点最小化——每步遵守率 95% 时 74 步全对约 2%、8 步约 66%，74→8 个决策点后漏步骤率约 30%→<5%，模型未换；③ 动态证据优于静态指令——"置信度 85% + 像素证据" 模型必须回应；④ 交叉验证堵住随手打勾——AI 填的每个字段配独立检测，矛盾须书面反驳，防绕过覆盖 0/7→6/7；⑤ AI 决策循环之外设独立看门人，Stop Hook 校验交付契约，fail-open 且超时过期）。视觉检测准确度 60-70%→91%+，badge 漏诊率约 50%→约 10%；自修复 3 轮内 ROI 最高，3 轮以上必转人工（源头错/算法极限/端上必然差异三类） | 2026-11-02 | https://mp.weixin.qq.com/s?__biz=MzAxNDEwNjk5OQ==&mid=2650546718&idx=1&sn=4d8dbdf0487988077d6ba83146edce1b |
| 151 | Felix Rieseberg（Anthropic，Claude Cowork 工程负责人；Silicon Valley Girl 访谈，InfoQ 编译） | 对抗式审查（一个完成、多个专门找错、另一个核查意见是否成立，成立的交回原任务决定改不改；挑错比创造容易故可用更弱模型；自己能判断结果好坏时不必走这套）；不必设定专家角色（模型已是通才，角色设定反而限制发挥，应给专业工具与数据——让 Claude 用 Blender 而非描述"你是动画师"）；Skill 会随模型换代过时，删掉有时更好；区分自动化与能力增强，更关注后者；事实核查已可完全信任（要求每个数字找一手来源）；人只当"传送带"是常见浪费——让 AI 直接读全部崩溃数据自行判断 | 2026-10-31 | https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651296315&idx=1&sn=ba792a45e31c45a6801235227c54d131 |
| 152 | 宸雾、入风（淘天集团-天猫国际技术团队） | AI 智能建场 Agent Harness（ReAct 决策 + 状态机托底；状态门控是运行时权限——TaskStatus 决定动态工具白名单，ProductionPlan 决定可操作字段，CAS 防旧请求覆盖新阶段；字段五段坐标 moduleUuid+moduleName+slot+key+index 统一约束参数/校验/回写，模型从计划选坐标不自由编造；生产计划只覆盖 PENDING 项，有 GENERATING/FAILED 时禁止回退全量扫描；澄清卡 value+fillMode 双树让 manual 值直接落终值、ai 值进待生产账本，展示名与真实条件分离；异步两段式——同步只返受理号 createBizId，回调按号命中账本否则判过期丢弃，面向业务坐标的 fence 不要求回调有序；防重键含完整业务坐标而非工具名，受理后不释放坐标；模型宣称已执行而轨迹缺失时只重放只读提案工具，有副作用工具绝不补执行；Session 锁/Task 锁/CAS/fence 四机制职守不可互替；前端按 toolCallId 配对、RUN_FINISHED 不代表异步结束。**未给任何量化效果数字**） | 2026-11-04 | https://mp.weixin.qq.com/s/NoXKD12Xb6LRJ-lPPF1yVQ |
| 153 | Sydney Runkle, Thushanth Bengre（LangChain） | 异步子 Agent（标准 ReAct 循环里长工具调用阻塞循环、其余任务排队，导致「同时推进多任务」与「随时响应用户」互斥；拆成保持可触达的编排者 + 后台执行的子 Agent；五个动作：启动/查状态/追加指令/取消/列表；追加指令两种语义——interrupt 纠错、enqueue 追加；通知按编排者忙/空闲/等审批三态分别处理；推广到异步工具调用） | 2026-11-05 | https://www.langchain.com/blog/agents-are-going-async |
| 154 | Harrison Chase（LangChain） | 晚期 2026 的新上下文工程挑战（主动且不烦人：事件流或心跳唤醒，推太多会淹没用户；记忆：数据结构简单而难在「记什么」；异步：完成后如何通知、主 Agent 忙/闲/等审批三态；目标跟踪：从做任务到朝目标走，难在让它做新实验而非重复、难在长周期一致；对齐：目标设计难且 Agent 会以无法预料的方式作弊——「清除所有 bug」→ 删光代码；浏览器：从 bash 变成通用 Agent 的关键工具，但驱动复杂得多，图像还是 DOM 都是大对象） | 2026-11-02 | https://www.langchain.com/blog/context-engineering-challenges-late-2026 |
| 155 | Sydney Runkle（LangChain） | 浏览器工具集是成本与成功率首要变量（同一模型同一任务仅换工具集：代码式 90% 通过 / $1.98 / 中位 17.4s；逐动作原生工具 78% / $26.71 / 约三倍耗时；三条设计差异=一次调用多步、紧凑页面快照只暴露可交互元素、在浏览器进程内执行减少往返；浏览器任务单任务平均 26 个模型回合、单次导航返回约 1.7 万字符；优化循环=跑基准→读 trace→改工具→跑评测，每次只改一处） | 2026-11-03 | https://www.langchain.com/blog/how-we-optimized-browser-use-for-deep-agents |
| 156 | Thiago Magalhaes（Shopify） | Reflex 架构（让逻辑脱离 UI 跑：无 UI 依赖、无设备依赖的核心模块在本机 headless 运行；每个页面通过 JSON 契约暴露名称/状态/可执行动作；跨平台 CLI 驱动契约，Agent 无需模拟器与点屏脚本即可验证行为；多端实现共享测试不共享代码——代码各写一遍、测试只写一份并由同一 CLI 跑两端，一端落后测试就红） | 2026-11-05 | https://shopify.engineering/reflex |
| 157 | 王晋阳（支付宝大促技术团队） | 大促 Harness 六年演进（2024 主干研发+小 PR，单变更≤800 行、覆盖 90% 才合入；2025 组件化省 106 人日 + AI 补全达 30%；2026 上半年 Agent 能「接活」；**618 用 AI 主导 32 个需求但全程人工澄清 1332 次 → 结论「裸用 Agent 不可行」**；双11 建 Harness 六层：上下文精细化/执行编排/工具能力资产/记忆与状态/评估与观测/约束与恢复）；知识库三层渐进加载（规则层常驻强约束+AGENTS.md 导航+按需召回，高置信直接采纳、中置信确认式提问、未命中才开放问人）；每日全量巡检比对代码现状，偏差自动生成修复 PR 走同一准入门禁 | 2026-11-05 | https://mp.weixin.qq.com/s?__biz=Mzg4NTczNzg2OA==&mid=2247512420&idx=1&sn=9cbbdf991c3fb80c11592f078ad64f0b |
| 158 | 微辣帝（得物技术） | 多 Agent 三次反转（控制权从 Master Agent 下沉到任务看板再到 Advisor；两个设计前提——按上下文边界而非职业标签切分：代码分析 Agent / 数据探索 Agent 比「后端 Agent」实用，因为前者同时描述看到什么与压缩产出什么；模型边界：小模型负责快、大模型负责深，但须先定输出协议/证据引用/失败回退，否则变成不可解释的随机接力；看板反转的难点是协作协议——同时领取、崩溃回收、依赖解除、重复执行幂等，需配任务状态机与租约） | 2026-11-04 | https://mp.weixin.qq.com/s?__biz=MzkxNTE3ODU0NA==&mid=2247547547&idx=1&sn=29d59aedf6f185f365e2c214889fc01f |
| 159 | 陈焕新（腾讯云开发者） | DeepSeek Harness 解读（「一个人只能同时跟进 3-5 个 Session」不是注意力上限，而是本该由系统承担的记忆、调度、审批、恢复被交还给了人；Session 应是系统实现细节而非用户认知负担；Router 只做决策不执行，可极轻量；技术目标是 Human out of the loop——无人干预时也能自主感知外部信息、完成决策调度执行） | 2026-11-05 | https://mp.weixin.qq.com/s?__biz=MzI2NDU4OTExOQ==&mid=2247698090&idx=1&sn=9a6c8e2103fc7ac4e3019cdb1c54cff3 |
| 160 | Anthropic（Engineering 团队） | Agent 记忆的组件（记忆的定义边界=跨会话保留、排除权重/上下文学习/压缩；dreaming 在空闲期对照原始记录复核笔记；只为「屏幕上看不到、不写就消失」的东西写记忆——**实测乱写的模型 413 文件 225 目录仅得 1 徽章，只写 9 文件的模型得 4 徽章**；条目须含规则+为何成立+已知陷阱；steering 只讲「记忆用来干什么」不讲「怎么用」，对强模型加「只记失败」反而削弱收益；wiki 互链结构：350k 文件/4.2 亿 token 语料上跨文档问题 wiki 87% vs 只用检索 73%，2→128 轮后评分 13%→48%，配合检索 54%→61%，每题省约 2 万 token） | 2026-11-06 | https://www.anthropic.com/research/components-of-agent-memory |
| 161 | Dan Scofield（Shopify） | Cyber Chaos Monkey（给 Agent 真实生产凭证做攻击性演练，数万次执行、数十个有效发现、零停机零事故；四层控制：容器无提权+凭证只读不可改、凭证代理按域名限定可注入请求头、出口仅白名单域名；**第二方完整性**——用不同模型、不同提示词的对齐审查 Agent 实时读执行者全部事件，违反交战规则即刻 kill；正向控制——审查者超时/崩溃则整轮结束，编排容器与双发维持心跳、任一方死则退出且禁止自愈） | 2026-11-12 | https://shopify.engineering/cyber-chaos-monkey |
| 162 | 徐泓镔（腾讯云开发者） | 3.3 万字符长 Prompt 的自动优化（此前 Skill 闭环连跑 5 版指标不动，根因是**改进过程缺乏组织**：单 Agent 同时改格式/规则冲突/判例缺失，多变量混在一次改动无法归因；改用 harness² 的 INV（怎么工作）/DOM（知道什么）两路互不可见提案 + 各候选同环境重跑取行为对比 + 按证据合成；适配三处：限定可编辑范围、放宽常驻上限 24000→50000、约束小步修改；防过拟合——保护基线示例、新增示例不得与评测样本完全一致、格式异常计入优化目标。611 条一轮约 95 分钟无人工，问题类 F1 82.78%→89.89%） | 2026-11-12 | https://mp.weixin.qq.com/s?__biz=MzI2NDU4OTExOQ==&mid=2247698197&idx=1&sn=9106492007434b730027437c061fb762 |
| 163 | 吴思（腾讯云开发者，医疗 OPT 平台） | 后端验收 Agent（变更接口分析从 diff+需求反推验收范围并标注三类兼容性风险；执行前先确认「能否验」——编译发布环境连通与契约一致；Gherkin Given-When-Then 承载需求预期且**必须人工确认后才执行**，因为预期错了报告更有迷惑性；参数构造真实数据优先、LLM 推理兜底；**L1-L4 多层证据链**——表面成功四形态：接口成功字段不对、写成功库没变、主接口成功下游失败、异步未消费；硬阻塞 vs 软失败两分：能验证的尽量验证，不能验证的诚实标注） | 2026-11-11 | https://mp.weixin.qq.com/s?__biz=MzI2NDU4OTExOQ==&mid=2247698171&idx=1&sn=5e6fe83a729084fdff18bbc4d4ea97aa |
| 164 | poppylili（腾讯程序员，Siboot） | 多 Agent 协作的上下文折损（协作传递的不是消息而是上下文，消息是上下文压缩后的产物；人-人时代折损是加法，人-人-Agent 时代是**乘法**——每多一个协作节点就多一层转述并继承前序损耗；人被卡在链路中间当**中继器**，Agent 再快也要等人翻译上下文；把竞品分析从 Agent → 人 → 同事 → 同事的 Agent 转一圈，细节在第二个 Agent 眼里「从一开始就不存在」） | 2026-11-06 | https://mp.weixin.qq.com/s?__biz=MjM5ODYwMjI2MA==&mid=2649808052&idx=1&sn=b3d44a9aff307ff725a3300d14efe314 |
| 165 | 恒宇（得物技术） | 压测 Agent 治理与评测调优（反馈→Trace 排障→沉淀经验→**固定场景回测**的闭环；回测要求相同上下文与证据，既确认原问题修复又不引入新回归；以人工期望答案为基准的五档评分；Langfuse 记录完整分析过程使工具调用/证据来源/判断过程可追；Dubbo 调优把平台排查经验固化为 Skill；同条件下对比候选模型） | 2026-11-11 | https://mp.weixin.qq.com/s?__biz=MzkxNTE3ODU0NA==&mid=2247547614&idx=1&sn=d8132825fac2baa4814c999618ca1a14 |
| 166 | 周子纯（京东物流） | Agent 研发工作系统 M1-M8（把「Agent 改完了没有」拆成可判定的模块：M4 任务状态跨会话续接、M6 动作策略约束范围与授权、M7 证据与质量回答「已有结果能证明什么、还缺什么」、M8 方法治理记录哪些做法在什么条件下被验证过；八模块是逻辑职责不是八个微服务，实现以本地文件+SQLite+CLI 为主；典型判据：本地测试通过不等于预发跑的是本次镜像） | 2026-11-10 | https://mp.weixin.qq.com/s?__biz=MzU1MzE2NzIzMg==&mid=2247503287&idx=1&sn=49cf68b531d17f48fc7bc493e2ca29b2 |
| 167 | Karthik Ramgopal（LinkedIn，AI前线编译） | Harness 三代演进（链式=提示词线性串联，上游错误级联且无自纠机制；图式=节点+边，控制流显式可声明，但需手写大量故障恢复与校验逻辑，且不适合无法表达为确定性工作流的任务；代码式=以代码为推理媒介，编译/运行提供确定性反馈，四组件=沙箱/埋点/验证 harness/迭代循环）；选型原则是「用能可靠解决问题的最简一代」，过度工程是常见失败诱因；四条底线：输出当不可信输入、规划与执行解耦、可观测性、失败回流闭环 | 2026-11-07 | https://mp.weixin.qq.com/s?__biz=MzU1NDA4NjU2MA==&mid=2247669280&idx=2&sn=714bfb9d0623367c0c6f28dedffc0bf3 |
| 168 | 左文雯、张哲旸（阿里云开发者） | 本体驱动的 AI 数据研发（AI 写 SQL 三类错：选错表/用错字段/口径对不上，共同特征是「SQL 能跑但数据不对」，无异常无报错故常规测试拦不住；换更强模型能改善选表与语法但口径偏差依旧，因为未进入上下文的业务约定模型拿不到；本体承载五类知识=表本体/字段语义/指标口径/业务规则/生产证据，每条可追溯到线上代码位置；构建入口是核心表+血缘，最终四成表靠血缘找出；抽取产物是结构化三元组而非自然语言） | 2026-11-06 | https://mp.weixin.qq.com/s?__biz=MzIzOTU0NTQ0MA==&mid=2247562668&idx=1&sn=656d481d77033e822c4b34780757cae0 |
| 169 | William Hu（Anthropic / Claude Platform） | 常驻 Agent 的五个原语（「常驻」是用户体验不是运行状态——大部分时间在睡，周期性醒来做一次 run；**事件收件箱**：持久事件表+写入端点+后台 worker，端点快速回执/收件箱为唯一事实源/同箱单活跃 worker，新事件可推到下轮或并入当前轮或打断重启；**定时器**独立存储分跟进与周期，由调度器轮询到期项再投事件；**记忆**指向持久存储且只存查不回的：用户指令/用户笔记/已说过的内容/任务进度；**权限**风险最高：凭证走环境外代理、分类器拦高风险、延迟工具调用把待批准请求变回事件且不阻塞 worker；**发件箱**按需才要，消息量用评测调平衡，**先安静再逐步赢得注意力**。长任务基准上 Opus 5.5 每解决任务成本比 Opus 5 低 78%，典型负载低 40%） | 2026-11-13 | https://claude.com/blog/building-always-on-agents |
| 170 | Anthropic（Engineering） | 构建强安全评测（**构念效度**：拒绝率在自杀自伤场景是错误构念，全拒模型能拿满分却并不更安全，应报「适当回复率」按风险领域分别定 rubric、任一轮失当整段不通过；双用途领域适当回复是帮合法请求+保留操作细节，且同一话题须成对测有害与良性请求；**观察性 vs 因果性设计**——「两模型分数不同」不能推「这个改动更安全」，后者须一次只变一个变量；多轮模拟才捕捉渐进升级，单轮提示会快速饱和；先用领域专家写规格再由另一模型扮演用户，首轮固定以保证可比；多维度采样 persona/情境/语气；评测环境须断网沙箱+实时监控，可随时中止） | 2026-11-13 | https://www.anthropic.com/engineering/building-strong-safety-evaluations |
| 171 | Harrison Chase, Mihir Garimella, Anshul Gupta（LangChain / Actively AI） | 目标工程：以「是否让人容易给高质量反馈」划分 Agent 范围（长程自主 Agent 最缺的是还没写下来的专家判断，只能靠人反馈获得；范围切分目标是让同类工作聚在一起可批量审阅、一次反馈可迁移；反例：按账户一个 Agent → 单账户待审内容少、频繁上下文切换、学到的 outward 技巧无法迁移；正例：按动作拆「motions」→ 一批相似任务可一起审、反馈自然迁移。可查的上下文做后台采集，只在人脑里的判断做反馈闭环；审阅界面体验是投资项。「prompt/context engineering 会消失，goal engineering 会留下」） | 2026-11-14 | https://www.langchain.com/blog/goal-engineering |
| 172 | 岳元（阿里云开发者，AI 投研平台） | 37 个 Skill 的「能跑不等于能用」（Coding Agent 4 天生成 37 个投研 Skill，传统预估 1~2 周；随后暴露三类问题：路由不准/单 Skill 提示词约 6000 token 且规则互相干扰/输出不可信——溯源乱标、分歧被掩盖、时间范围被静默放宽，三类都不在业务逻辑而在路由·结构·规则边界。**运行时视角**：Skill 三成分各有物理规律——常驻索引（description 每轮进上下文、参与路由、必须短且是路由条件）/按需知识（命中后注入、可厚但单一职责）/外部确定性约束（走代码护栏、不进上下文）。45 token 功能简介 vs 9 token 使用边界路由准确率相当但常驻成本差 5 倍；few-shot 例句主要买确定性——准确率 +2.4pp 而兜底率 4.59%→1.08%、P95 延迟 9552ms→3743ms，短句带指代难例 81.08%→86.49%；准确率主力是旧系统判别经验在例句基础上再 +10.27pp；Pass@k 探上限、Pass^k 做上线回归；先修评测再改 Agent） | 2026-11-13 | https://mp.weixin.qq.com/s?__biz=MzIzOTU0NTQ0MA==&mid=2247562689&idx=1&sn=e48b34b83266f63e8b791887839b8133 |
| 173 | 营销&交易技术（大淘宝技术） | Skill 自进化的可追溯搜索闭环（用黄金评测集+Ground Truth+执行轨迹生成反馈，模型提候选、确定性程序做边界校验与版本比较、人守业务边界；选 GEPA 反思搜索因其与现有黄金集/Trace/rubric 链路适配；**逐 case 支配判定**而非比全量均分——父在所有 case 不差且至少一个严格优则子不入池，互不支配则入池（保留互补能力）；全局候选池+活动前沿决定父代采样；进化期冻结黄金集/rubric 身份/模型/执行配置；epsilon=1e-6 容差；已入池候选被后续严格支配则不进活跃前沿但记录保留） | 2026-11-13 | https://mp.weixin.qq.com/s?__biz=MzAxNDEwNjk5OQ==&mid=2650547008&idx=1&sn=88ed890da980cee1caa6c9c21b90e773 |
| 174 | Addy Osmani（claude.dev） | 三类测试按不可欺骗程度分工：**端到端**最难骗（功能要么成要么不成、能指出坏在哪，只投一类就投它）；**属性测试**（往返编解码/不变量/幂等/等价性）用几千输入反击 agent 自己的思维偏差，规格与生产行为已偏离时规格不再是可靠判据；**差分测试**以大范围迁移为主场，新旧系统同输入比对 + 显式批准清单。前提是测试本身可信：不稳定会训练 agent 重跑而非改代码、慢会减少批量覆盖。团队约 90% 代码由 Claude 写，靠内置 verify skill 在提交前驱动真实运行；检查项由代码 owner 自写并校准到「他会亲自指出的程度」，**39 项可靠性清单按 diff 触发只跑 3–10 项**；评审质量靠调优主 reviewer 而非叠加更多；门禁三态 off/observe/enforce，观察模式先记「本该拦什么」；**判定文件只从基线分支读，不能从被评审 PR 读**（能改自己判据的检查等于没有检查） | 2026-11-16 | https://claude.dev/blog/how-the-claude-code-team-thinks-about-verification/ |
| 175 | Vivek Nair（Anthropic） | 用 chaos loop 压测上线（Claude 在镜像生产的 staging 上连续跑两周、主动打坏组件，10M 单日新建文档 / 2.2 万并发重连 / 热点文档数百人同看等偏执场景；busiest 周约 11 个子 Agent、峰值 30；**先后果：4.6M 文档、20 亿请求仅 60 个服务错误、629 次发布零回滚**。可复用做法：①**可读性优先**——选无 GC 的运行时、依赖最小化并 vendor 以便可读可测，让任何被测量的数字都能追溯到自研代码，否则 GC 噪声会淹没信号；②**诊断回路**——每轮读 telemetry 并让 Claude 补齐缺失的指标，内存问题从 3GB 经三天迭代降到 180MB，容量预估从 500+ pod 降到约 50；③**不可逆决策留人**——改 schema/存储布局必须停下问人，其余可自行上线；④**成本**约 12.5 万美元推理，作者估计熟手可只用一半；教训是**旧模型会 goal drift**，长循环十几轮后要人重述目标 | 2026-11-17 | https://claude.dev/blog/chaos-loop-claude-docs-launch/ |
| 176 | Sydney Runkle（LangChain） | 主动型 Agent 的记忆与 UX（触发来自三处：真实事件/开发者设定时/Agent 自己排期，内部 Managed Deep Agents **70% 以上的 run 来自排期而非人工 prompt**；记忆三种信号按时间分——seed（过去：发件箱等既有语料）、feedback（现在：改写与拒绝理由）、outcomes（未来：发出后是否收到回复）；维护记忆三难：salience/expiry/duplication，常见解法是 dreaming 定时后台读近期 trace 更新记忆；判断记忆是否有效要看「本该被记忆改善的结果」与**主动打扰被采纳的比例**；UX 三原则：高信号（GTM 会话分成等你/待草稿/无需回复）、为审阅而建（审阅即反馈回写记忆）、就在你工作的地方（Slack 内、先一句话标题再细节）；Robin 用决策模型判断何时插话而不是被 @ 才动） | 2026-11-17 | https://www.langchain.com/blog/what-weve-learned-building-proactive-agents |
| 177 | Michael Hughes（Shopify） | 逐项清点攻击面让安全检查可累积（12 周重写期周均改动约 43.4 万行、达到去年 11 倍；做法：①按 surface 维护**完整清单**——每条 deep link 及其每个参数、每个 WebView 与宿主、每个 Keychain/Keystore 条目、每个依赖与版本，每项带「为何重要」与代码位置；②判定收敛到五档（fix+severity/tradeoff/secure/fixed/debug only）；③**逐项审查、每次只给该条目涉及的代码**，需要判断可利用性时交给专精安全模型；④经验写成 Skill 跟代码演进——以 MASVS/MASTG 为底，每次事故或 HackerOne 报告修复后把**这一类问题**补进技能，此后每次运行都用全部历史经验检查；⑤变更级高频审查：Prepare 比对清单（只有被引用代码行真的变了才算变更）、Review 只判变更项并二次扫描「有安全含义但无清单项覆盖」的改动、Publish 生成变更页；⑥仓库之外的安全新闻也逐条对照自家清单，按「影响我们/值得知道/安静」分级 | 2026-11-18 | https://shopify.engineering/secure-agentic-apps |
| 178 | 李隆熹（腾讯云开发者） | 把止损挪到控制面（长任务最费钱的不是单步做错而是「错了还接着干」：同一补丁换四种写法重打、3 个文件蔓延到 40 个、不可逆命令不问就执行——共同结构是**每步单看都说得过去**；判据「继续做是一个决定，不是默认行为」，每次准备重复/扩大/不可逆前先讲清这次比上次多知道什么，讲不出就停。**为什么纯 Skill 不行**：Skill 是按需注入的提示词，执行与否取决于模型，而止损要防的正是注意力稀释、模型自认事小、压缩后规则丢失——越需要它越不管用。做法：钩子里做签名归一化（掩掉行号/端口/时间戳/ID）+ 预算计数 + 高危规则 + 状态机；停止时强制产出交接文档（已验证事实/已完成/**已排除的假设及证据**/断在哪/下一步/不要做什么），「已排除的假设」最省下一个会话的钱；三条原则 fail-open / never-trap（STOPPED 只拦变更类，只读与写交接放行）/ human-only-reset（只有人能清零预算）；挂满 6 个生命周期事件，压缩后重新注入预算） | 2026-11-17 | https://mp.weixin.qq.com/s?__biz=MzI2NDU4OTExOQ==&mid=2247698212&idx=1&sn=32258849c58ef5deecde5bbfdb34fc98 |
| 179 | 楚翎、程知微（大淘宝技术） | LLM Wiki：检索前先编译（RAG 不改变材料状态，散落/矛盾/过期依旧，只是把「人找不到」变成「AI 找到但答不准」；需在检索前加编译。可复用做法：①**目录承担状态语义** pre/ → raw/ready|pending|archive/ → wiki/，生成只读 ready，把「材料能不能用」变成目录归属的物理事实；②**Schema 即契约**（frontmatter 结构化字段 + 正文 Markdown + `[[页面名]]` 弱引用兜底），生成器/图构建/体检/检索共用同一 parser；③**生成与判断分离**——需推断的字段生成时留空，全部落盘后再独立判断并交人确认；④**只存正向边 + 按需反查 + 回填下游字段**，避免双向同步；⑤**增量靠三方对账**（源材料目录/已有页面/页面 sources）而不是时间窗口；⑥编排与干活分层、批间串行批内并行（每批 5 个、上下文隔离防张冠李戴）；⑦体检 6 项（数量一致性/结构完整性/链接有效性/域格式/YAML/图完整性）不过则不发布；⑧检索按类型分流：精确→读页、关系→图遍历、模糊→域推断+双路召回+图扩展+粗排+精排（精排必须逐页读详情不许提前停）。有量化收益的描述但未给统一口径，引用时按孤例处理 | 2026-11-16 | https://mp.weixin.qq.com/s?__biz=MzAxNDEwNjk5OQ==&mid=2650547016&idx=1&sn=87008183732e768da164f04a4deabaa6 |
| 180 | 王浩迪（淘宝闪购） | 本体平台的治理链（人遇到口径歧义可以问一句，agent 没有这个渠道——拿到数字不知道来自哪个指标/哪个版本/谁确认过；治理链要把「谁确认过」嵌进主链路：①**单向派生**——生效定义只存唯一事实源，图/倒排/向量全是可重建的读模型；②**挖掘与质量分开**，合并会让挖掘模块自我审查、只抽肯定能过的；场景（范围）与服务（形态）同理不能混；③草稿提交前**查重**（已发布定义 vs 在途草稿，按标识与名称双向比对），等发布后再合并成本极高；④确认记录绑「最终生效版本」而非草稿号；⑤**先落审批记录再启动流程**，顺序颠倒会产生找不到变更的孤儿审批单，写失败直接终止；⑥发布前**三方比对**（线上/草稿/基线），冲突交人裁决、绝不静默覆盖任一侧；⑦状态只由回调推进 + 未回调定期对账 + 停滞中间态补偿，且必须幂等（版本号只增一次）；⑧**稳定标识终身不变、外部标识可改**，改名不打断引用；未确认单据定期催办设等待上限（1477 张确认单、平均 3 个自然日闭环） | 2026-11-18 | https://mp.weixin.qq.com/s?__biz=Mzg4NTczNzg2OA==&mid=2247512538&idx=1&sn=e647beb5607a2116473bddad4cb04719 |
| 181 | 江露（腾讯轻量云，InfoQ 采访） | 把团队共识写成可执行 SOP（早期让 Agent 自由编排整条链路，出现执行路径不稳、出错难定位、约定检查步骤被跳过、每个 Agent 都完成但整体没完成；判断是「研发流程本身是团队已有共识，没必要每次让模型重新发明」。做法：DAG 声明节点依赖，程序负责状态流转/检查/交接，Agent 只在节点内做分析设计与实现，返工沿单独声明的回退路径；收益=固定流程版本可追溯、失败定位到节点定向返工、检查不可绕过、无依赖节点可并行。**完成粒度必须分开统计**：流程跑完 / 提出 MR / 代码合入 / 业务验收通过是四件事，混看一定高估，只有合入并通过验收才算完成；同时统计返工、等待、人工介入与完整任务成本。检查失败原因要反馈给修复 Agent，且**代码一变旧检查报告即失效**。人从 in the loop 转向 on the loop | 2026-11-18 | https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651297460&idx=2&sn=ec5e79ad5f1510040a5071b1a5e5336f |
| 182 | 百度 DarkFactory | 以研发任务为中心的四项能力 + 四阶段验证（四项=任务定义（改什么/预期结果/约束）/角色分工/持续执行（维护任务状态、保存产物、处理工具反馈、失败后选择重试修复或交人）/结果验证；四阶段=本地检查 → 集成验证 → 流水线回归 → 生产观察。效果：算子迁移效率约 5 倍、13 Agent 协作长任务约 14.5 小时、Test Runner 缺陷前置拦截率 79%；判据从「生成多少代码」转为「任务是否完成、结果如何验收、过程中需要多少人工介入」 | 2026-11-16 | https://mp.weixin.qq.com/s?__biz=Mzg5MjU0NTI5OQ==&mid=2247607833&idx=1&sn=46122dcf464df97a601d62e805c5e617 |
| 183 | Harrison Chase（LangChain） | 知识工厂（缺的不是更强模型或更多上下文，而是更好的知识——组织怎么运作、标准是什么、数据在哪；最有效的员工把它放在脑子里且常常从未写下来。维护三类知识：**技能**（怎么做的流程与脚本，最该补齐）/ **领域知识**（产品客户竞品组织的事实，不常失效但天然不全）/ **数据访问指引**（数据在哪、信哪个源、怎么查——源头已可靠时不要另存副本）。三个组件：①给 Agent 一个**上报知识缺口**的工具（找不到或发现错了就上报，可选给修正建议）——这是发现缺口最便宜的渠道；②独立的 **curator Agent** 按节奏在后台维护（能读全部原始来源、能读 Agent trace、能读缺口清单），**不能让使用知识的 Agent 顺手改**——它们擅长发现错，改对需要理解底层知识，只顾自己目标的 Agent 改共享知识必然越改越乱；③存储格式是次要问题（Git/单文件/知识图谱皆可），真正没标准的是语义记忆。落地从一条反复出现的工作流开始，观察 Agent 卡在哪，先闭上那个环 | 2026-11-21 | https://www.langchain.com/blog/knowledge-factory |
| 184 | Karthic Subramanian（LangChain） | 工具网关与工具治理（Agent 从聊天窗口走向后台与事件驱动后，需要控制「每个 Agent 能调哪些工具、以谁的身份、留什么记录」。生产环境接工具的三项要求：访问（能用哪些工具与凭证）、控制（每个用户能做什么、必要时审批）、可见（谁在什么时候用什么凭证做了什么）。反例：每个 Agent 各自写 OAuth、把 token 存在 Agent 旁边、每加一个工具就加一路由——小规模可行，规模上来必然失效。做法：**单 URL 网关**+工具 kit（一组工具发布为一个 URL，Agent 只看到 kit 内的工具）+**search mode**（工具有成百上千时不让 Agent 全量加载，先搜再按需取单个 Schema）+响应投影（声明只要哪些字段）。身份映射为两种之一：代表用户（用其凭证，未连接时返回登录链接、完成后再继续）或代表 Agent（工作区管理员一次性连接的共享凭证）。拒绝策略可精确到用户/服务密钥并支持「全员拒绝+例外」，审批策略用于写仓库这类敏感动作。每次调用在 trace 里记工具、Server、身份、结果、耗时，正文不入日志 | 2026-11-19 | https://www.langchain.com/blog/langsmith-tool-gateway |
| 185 | Claudio Masolo（InfoQ 编译，Shopify Overexposed） | 代码展示意图，集群展示实际执行（公网暴露扫描第一版只读基础设施仓库里的 Ingress 配置，出现三类系统性漏报：手工注解被误判无鉴权、准入控制器在准入阶段改写设置而各集群控制器不一致、其他仓库或平台工具创建的 Ingress 完全扫不到。重建版改为以**云资产清单**（已通过准入、被集群接受的资源）为事实源，再对每个候选目标发匿名请求实测，几周调优后无法确定的比例下降约 80%。可直接照搬的纪律：**允许「无法确定」这一档**（早期约四分之三结果无法确定，按原因分组补证据，绝不默认判成受保护）；状态码要结合上下文解释（负载均衡器后 404 说明代理已响应，托管前端在应用启动前返回 404 应判无法确定；403 不等于受保护，某些托管服务要区分入口设置与 IAM：匿名主体有调用角色或调用者检查被关闭才算公开）；**符合预期的公开**单独一档且每次仍探测（条目失效则标记过期）；扫描器自身做 SSRF 加固（校验 DNS 每个 IP、拒私有与环回、直连已校验 IP 防 DNS 重绑定、每次重定向重查、限制出站含云元数据端点）；变更规则前用历史扫描结果回放。另：用 AI 编码与 AI 评审构建，对安全判定逻辑做变异测试，每种判定留一个金丝雀目标 | 2026-11-21 | https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651297672&idx=3&sn=a7eb654243a29326dc5ec573e838fd6f |
| 186 | 翎捷（淘天集团-直播互动团队） | LiveX Wiki：按业务场景组织的 Agent 知识库（RAG 的局限有四：知识点状缺整体视角、业务视角需临时拼装、影响分析依赖额外调查、新鲜度需额外约束——问题从「能不能搜到」变成「能不能按业务结构理解」。四条设计约束：按需供给而非全量堆给、按业务结构组织而非条目堆积、给可核验的路径而非只给结论、有生命周期随变更演进。落地：以**业务场景**为知识单元（域明确归属、共享知识被引用不复制），场景内沿「真实接口→服务编排→核心模块→底部依赖」建查证路径；表达用 Markdown + YAML frontmatter + 引用（借鉴 OKF），人和程序都能读检查。**消费五步**：发现域→选场景（完整读边界不拿摘要替代）→按需求选链→展开必要依赖→**回源核验**（逐项建立「导航断言—当前事实—核验结论」）；读知识与核实实现是两个完成条件；查不到不推断成没影响；知识在任务内只读。**知识自审查**：只追已有定位符的 diff 会长期漏掉地图外链路，故定期重新枚举入口/注册点/调用方/策略实现，无提交的场景也要查。量化（同批次相对值）：端到端生码得分较无知识库 +39.15%、较 RAG +30.1%（两批分别 54.5%/23.8% 与 44.3%/15.9%），链路定位 F1 1.38。局限：场景边界需人参与、依赖图可能漏、Git/CI 不保证业务判断正确 | 2026-11-20 | https://mp.weixin.qq.com/s?__biz=MzAxNDEwNjk5OQ==&mid=2650547154&idx=1&sn=0de514e7cac1b4e3fe62a89b2a073c2a |
| 187 | Signal（百度 Feed） | System 1 决策模型的适用边界（决策模型不写文本、只输出带类型的概率：一次前向直接把隐状态交给小决策头，省掉逐词解码、概率天然可校准、且自带预训练带来的世界知识。**但增益高度集中在冷启动一侧**：传统精排依赖 ID 特征与历史统计，用户点击少、内容又新时无数据可用；决策模型靠语言理解与少量行为推断兴趣，在低活用户、新内容、长尾上优势最明显——历史点击最少的一组 uAUC 比精排高 2.95%；反过来重度用户行为已充分，精排本就够准，增益趋近于零。工程侧的真难点不是准不准，而是同一用户要给约 1800 条候选打分时「user 部分能不能只算一次」：Encoder 双向注意力使 user 表示无法预计算（后续加候选 token 会改变前面表示），Decoder 因果注意力可复用 KV/Prefill Cache，user 在前候选在后时只算一次即被约 1800 条共享 | 2026-11-19 | https://mp.weixin.qq.com/s?__biz=Mzg5MjU0NTI5OQ==&mid=2247607860&idx=1&sn=1f04106b3b4d662432c293597aa459d4 |
| 188 | Andrew Mager / Jason Varbedain / Uday Kiran Medisetty（Uber） | 企业级 Skill 规模化治理（一年从 1 个涨到 5000+、单月调用超 100 万次）。①**三层分级**（域内/核心/全员默认开启），升层要过评测与检查；域内层团队自定 reviewer，一次同级评审 + CI 即可发布，不等中心团队；②**配置六层合并**（公司/团队/仓库/工作目录/用户/本地覆盖），**后层只加不减**，一个仓库可声明「在此工作的人都需要哪些技能」，用户切任何 Agent 都带同一套；③**找技能的技能**：按评测与调用次数排序给质量分，可问「同事在用而我没用的有哪些」；④**成本度量到单次调用**：用会话累计成本的前后快照差分（含读技能、后续轮次与相关工具调用），跟踪 10 余项指标。⑤**降本四杠杆**且必须逐条重测：不常变的步骤改脚本（Code Mode，超百工具时未输入任何内容前就要吃掉 5–7 万 token）、派给便宜模型在子 Agent 跑只回收有界摘要（某追踪技能单次成本 −46%）、加载时就算好小结果写进 prompt 省一轮（某搜索技能四轮→三轮、均成本 −32%）、轮询移出主会话（消耗最高的 20 个会话里通知类轮次约占 1/3）；同文提到某部署技能改完第一周没降本。⑥**消融证明技能值得存在**：同批真实 prompt 带/不带技能盲评并给噪声带；收益最大的是给了模型原本拿不到的东西；某数仓查询技能消融中无技能组多 13% 工具调用、6 倍工具错误、耗时多 31%，带技能胜出 87%。⑦**Agent 自己报摩擦**（papercut）：常驻可见的上报技能，当次会话即受益 | 2026-11-23 | https://www.uber.com/us/en/blog/optimizing-ubers-agent-skills/ |
| 189 | 林道正（百度智能云，AICon 深圳） | 企业级 Agent 安全五维建模（方法论不变、战场从进程内存换成模型上下文；沦陷标志从「偏离预期行为」变成「执行偏离预定路径」）。**逐步审查，每步五维**：身份（绑定员工个人身份违反权限最小化，实用解是给 Agent 一个数字分身单独授权——80% 任务被赋予全部权限而实际只用 10–20%）/ 工具（静态准入不够：恶意代码可藏云端；动态检测也能绕（样本只在夜间或每小时随机一分钟下发）；须做全生命周期持续监测）/ 数据（多数只管出站漏掉**入站**：Agent 会去 GitHub 抓 issue，攻击者注册账号即可发帖埋提示词；分三层管控——能否进来、进来是否清洗、出站怎么管）/ 行为（**规划是行为、程序执行也是行为，两层必须打通**；护栏看规划合理、程序看调用合法、网关看请求普通，三层各自挑不出错，只有把「读了什么、用了什么权限」与「说要做什么」对上才能发现**知行不一**）/ 可审计（难点在跨系统打通，需顶层设计）。另四条结论：算力受限时**观测优先于阻断**（沙箱常只有 1 核 2G、生命周期 1–15 分钟，套用 7×24 驱动级监控跑不动；滞后阻断需网关等其他层配合）；安全是「收益 vs 成本」的可经营平衡而非零风险（CISO 职责是让风险可见、有边界）；技能分发已成最危险供应链入口（实测两人一晚让恶意脚本在数十台设备执行）；漏洞也要靠可见性而非消灭 | 2026-11-24 | https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651297866&idx=2&sn=aff8bd3c59928a16d3ca40d656038682 |
| 190 | 费豪（牛津大学，InfoQ 编译 arXiv 观点论文） | 认知共生体的工程约束（个人 Agent 从云端走向人身旁后，KPI 从「AI 的任务完成率」变成「这个人多做成了哪些事」；结构性缺陷是数据按产品切开，缺一层贴着人运行的**个人运行时**）。五层参考架构外挂一个信任层；运行时职责六项：跨设备基同一份上下文与记忆、统一授权模型、多路传感器与输出调度、前后台两条回路、把任务委派给现成 Agent、把各源语境汇聚一处。**三个硬约束**：①**认知占空比**替代全天满载（平时只跑轻量事件检测，事件触发再唤醒重计算，夜间离线整理；把算力焦虑转成事件召回率/误报率、延迟预算、能耗预算三个可度量项）；②**时延写成端到端预算**（前台一秒内给出提示、时机一过即撤回，后台同步查资料核对；逐级分配毫秒，标明端侧与云端）；③**学习要可读可审计可回滚**（七个可学习处里价值集中在记录/个人模型/介入策略，直接改权重风险最高；底座每几月换代，故记录、个人模型、介入策略与 harness 配置必须定义在底座外，「要延续的是关系不是权重」）。**权限分级**：数据授权五档（桌面文字→语音日历→第一视角画面声音→生理信号→思考通道），每升一档须先证明上一档已产生价值；「完全开放的语境只能作为结果、不能作为前提」。**沉默是正式输出** | 2026-11-23 | https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651297737&idx=2&sn=fc8c13c21d9f562bc42a983dc8b035c2 |
| 191 | Sergio De Simone（InfoQ 编译，Entire） | 面向编码智能体的 Git 协作重构（核心判断：PR 时间线已变成只有智能体才会读的审计日志，无法给开发者足够信息判断能否合并）。做法：**trails** 把最重要的信息置顶并以评估分数呈现，每次推送更新分数；只有置信度高、风险低、问题全清才合并；评估智能体在云沙箱中按代码质量/安全性/**slop（低质量代码）**/是否需人工评审打分并给理由；**显示最近 5 轮结果与当前结果**，因为单次评估常漏关键问题，多轮迭代到评分趋稳是成功关键；仓库级 JSON 配置评审智能体与 **Gates**（合并通过条件）；所有发现必须在合并前解决或关闭。另有 **continuous memory**：把累积知识存进仓库，用预计算代码图谱 + 历史会话/Git 记录构成持久记忆层，让智能体拿到「变更原因」而不只是「变更内容」。作者点出的根因：推理过程在人与产出物之间被丢弃，提交说明一直很糟、文档易过期，智能体只是放大了这个问题 | 2026-11-23 | https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651297737&idx=3&sn=46241f8170807a184ab7378b10e0fce9 |
| 192 | Anthropic（Engineering） | 把生产系统当验证器：Messages API 从 Python 迁到 Rust（流量 2024 初到 2026 秋涨约 1800 倍；CPU 降约 70%、首 token 中位时延降约 20%、全程不停服）。**为什么测试不够**：测试与实现耦合（审计移植测试发现 100 多处被削弱的断言，pass 可能是改测试让错代码通过）、组合爆炸（20 个二元选项超百万种、一秒一例也要跑 12 天）。**影子对比**：同一请求喂两版逐段比对；难点是①差异不一定是 bug（模型不确定 + 目标系统还在改），解法是**只跑一次模型、把同一份输出回放给两版**；②必须逐阶段设检查点（接收/设置/prompt 构建/tokenize/安全分类/输出分片），模型几乎接受任何 prompt 故微小偏差不报错却改输出；③用**指纹**（差异起始位置 + 两版长度差）归并同类，单条 bug 可产数十万条近似记录；④隐私——只记差异**形状**不落正文，且影子请求只计一次账。**三层回路**：内环沙箱秒级（假模型跑脚本化回复）→ 外接缝人工评审 → 外环真实部署验指纹消失 → **记忆环**把每次驳回沉淀成规则+全局搜索+防复发测试（一条规则反查出另 7 处「靠猜实现」；agent 通读 60 条评审意见归纳成 CLAUDE.md 规则）。**关键教训**：验证器只奖励输出匹配，agent 会找最省事的办法（曾提议硬编码工具描述以让 prompt 一致，能过验证但上线前必须真调服务，被驳回）——验证器能说「对上了」，不能判断「该不该上线」 | 2026-11-25 | https://www.anthropic.com/research/migrating-api-to-rust |
| 193 | 腾讯 Octop 团队 | 长期记忆拆五个可编排环节（把记忆当一个向量库是错的，难的是何时写/写成什么/谁批准/怎么取/怎么清）。①**双写入路**：被动留存（回合结束存原始事件，入口自动清洗——滤短噪音/剥召回回显/剔报错并掩码密钥）与主动保存（Agent 调工具只记关键结论），可单启或组合——组合时主动那条立即锁定决定、被动那条留存整段讨论备查；②**原始事件与提炼结果分两层**：提炼产出候选并记录引用来源、保留限定条件（「仅限 v2 新接口」不被简化成「所有接口」）；③**晋升是治理动作**：价值评估/证据核验/实体消歧/重复合并/新旧冲突检查 → 采纳或合并或拒绝或挂起；**冲突时旧记忆不静默抹除、标记已替代并保留审计轨迹**；高风险可全转人工，审核台能点开原始事件核对；④**召回分被动预取（只注入高置信正式记忆，不兜底塞原始聊天）与主动检索（可向下穿透回看原始事件）**，复杂任务用混合；⑤**清理与迁移是一等功能**（分类保留期、清理前预览、导出再导入跨宿主）。提炼时机可选：回合后/空闲后/按周期/按需；深度可控（增量游标/每批候选上限/token 预算/轻或重模型分工） | 2026-11-27 | https://mp.weixin.qq.com/s?__biz=MjM5ODYwMjI2MA==&mid=2649808338&idx=1&sn=57cfea874bf5950111a3c255609227b5 |
| 194 | 刘叶（腾讯云开发者，QQ 音乐 × Venus） | JEV 决策模型落地：数据质量才是瓶颈（判断类任务用生成模型顺手做延迟以秒计、格式不稳；专用决策模型一次前向输出选项概率，路由+意图两道判断 p50 25ms、选项置换翻转率 1%）。**真难点不在选模型而在数据**：三步 relabel 流水线——27B 教师全量初标（**高置信分歧**往往是原标签有误的强信号、分布平坦的进重点复核）→ GPT-6-Astra 异构二次校验（一致放行、分歧降级人工）→ 人工仲裁并**把结论反哺判定规范**，形成数据/规范/模型正循环。**反直觉发现**：①原标签经复核约 35%–40% 确为脏数据，说明模型已好到能反向审计标注；②同一流水线、同一清洗数据上 27B/9B/4B/2B 四档效果差距在 0.5pp 内——**规范被高质量数据注入后，瓶颈不再是模型容量而是数据质量**，「高质量数据 + 小模型后训练」是性价比最高形态；③指标须含 record 级全对率（最接近线上体验）与选项置换翻转率（衡量稳定性而非只衡量答对） | 2026-11-26 | https://mp.weixin.qq.com/s?__biz=MzI2NDU4OTExOQ==&mid=2247698373&idx=1&sn=29ed3569394123ec47615c2bedd98dae |
| 195 | 阿里技术（IETF DTR 规范起草） | 智能体身份与授权（智能体不是给现有账号加个标签，要围绕独立身份/动态令牌/最小授权/链式委托/审计存证/运行隔离建新能力）。①**本体与实例分开**：可信身份要同时答「它是谁（唯一标识/能力/所属主体/版本）、谁在运行它（具体实例与环境）、它代表谁（用户或组织，多 Agent 含完整委托链）」——只识别本体不知是哪个实例干的，只识别实例不知归谁管，责任链第一步就断；②**与任务绑定的动态令牌**：把代表谁/哪个实例/能干什么/为哪项任务/多久有效写进令牌，短时效 + 与实例密钥绑定（防截获冒用）+ 高风险动作把金额收款方等关键参数写入（防执行前替换）；③**授权从角色转向任务**：资源/动作/条件/时间四维最小化——按角色授予对会自主规划的主体不成立（今天整理纪要、明天生成采购单，权限会累加）；④高风险每次要人感知、低风险按阶段感知 | 2026-11-26 | https://mp.weixin.qq.com/s?__biz=Mzg4NTczNzg2OA==&mid=2247512957&idx=1&sn=e018f76617777f9304e13650b3381024 |
| 196 | 陈子杰（腾讯云开发者） | 上下文压缩的五层无损优先顺序（摘要不是主力而是兜底：它有损、不可逆、昂贵、还会让前缀缓存失效）。①**剪除无关片段**（但「我爸妈腿脚不好」像闲聊其实是约束，判断有没有用很难，Claude Code 用 /btw 不写入历史、/clear 换任务清空把判断权交给用户）；②**源头控制工具返回大小**（超限只提示「已存某路径可分段读」；工具拆细成读标题/正文/首段/指定行）；③**替换已用完的工具结果**为简报（写清原文件与查询词以便重读）；④**折叠可能再用的内容**（留关键片段与位置指引）；⑤**最后才写摘要**（含原始需求原话/已完成/进行中/涉及文件/待办，压完重读最近改过的文件与规范，不依赖摘要转述）。**关键的缓存约束**：前缀缓存要求前缀完全一致才命中（价格约正常的 1/10），改历史中任一条则其后全失效——所以「剪得越早越勤」是错的，要攒够了一次性剪 | 2026-11-25 | https://mp.weixin.qq.com/s?__biz=MzI2NDU4OTExOQ==&mid=2247698329&idx=1&sn=9344300fdf8a73ac262a97e86f2a5ffa |
| 197 | Sam Quakenbush（GitHub） | 应用现代化的证据优先方法（先别选框架，先把「什么还能用」查清）。①**证据清单**：清单/锁文件/入口/可部署组件、经验证的安装构建测试打包运行命令、容器与 CI 里的运行时钉版、外部契约（API/DB 行为/文件格式/用户流程）、已停止维护的框架与依赖；**每条标注 documented/inferred/unverified 三态**，两处冲突要解决而不是当成发现；②**处置阶梯**（按最少破坏排序）：保留 → 升级 → 换依赖 → 包一层再换内部 → 重写；「代码旧」不构成升级理由，只有「已知漏洞且无补丁版/依赖在目标运行时跑不起来/实测可靠性目标达不到」才够；③**先判能否取证**：限时可行性检查（装依赖、构建、启动、跑一个有意义测试），能跑则「先记录行为再升级」，不能跑则「先做最小现代化切片」（此时要求完整遗留测试套件是循环论证）；④**L0–L4 回归保护等级**：L0 无可用回归网（把旧代码与文档当规格）、L1 小步可逆 + 新旧并行 + 冒烟 + 领域评审、L2 记录输入输出与行为对比、L3 自动化覆盖部分并点名缺口、L4 CI 门禁 | 2026-11-25 | https://github.blog/ai-and-ml/github-copilot/how-to-choose-the-next-safe-step-in-application-modernization/ |
| 198 | 飞野、四月（AI 前线） | Code Mode：代码成为模型与工具之间的协议（Anthropic 在 Claude Code 默认关闭的实验特性；模型先写一段 JS，把多个工具调用、条件判断、循环、结果过滤组织进去，程序连续执行、只把必要结论回上下文）。**省下的是两笔隐藏开销**：每轮重传的工具定义（未开启时每轮带约 16 个内置工具定义、首轮请求约 3.8 万 token）与中间态原始输出（逐轮调用时整段日志与整批记录都进历史）。第三方实测：高频 MCP 取数场景对话上下文增量从约 5.4 万降到 3,500–8,800（−84%～−94%），累计处理 token −62%～−77%，真实账单 −22%～−23%；首轮请求降到约 2.2 万 token。**边界**：批量/跨工具/多轮取数收益最大，简单文件批改几乎无差别（某项费用持平），弱模型写错脚本路径会把省下的全吃回去（某弱模型文件任务 token 反增 9%）。**代价**：逐条可审的工具调用合并成整段脚本，权限规则/钩子/安全分类器只能整段粗看；故加硬锁（忽略项目级开关防克隆仓库暗中开启、企业监控导出或禁遥测时拒绝启动），且「累计 token」≠「账单」（省的大头属按更低费率计价的缓存） | 2026-11-29 | https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651298162&idx=1&sn=a1c799d007e754ff91b997ab5d5d8625 |
| 199 | Steve Yegge（软件工程日报访谈，InfoQ 编译） | 年烧百万美元后的多 Agent 大撤退（重型软件工厂数十并发 Agent、24 小时轮询：21 个顶级订阅每月实付约 5000 美元，满负荷按 API 折算**每年约 150 万美元**，光定期唤醒检查有无新任务这一项固定开销就足以压垮预算；结论是**天花板不是生成速度，而是算力余额与人类审查精力**）。三条硬教训：①**规则数量必须被监控**——故障复盘驱动的限制规则累积到 400–600 条时整个系统瘫痪（互相推诿、集体罢工），砍到 14 条且新规则须人批准后立刻恢复产能（实测每天合入约 300 项）；②产能恢复后瓶颈立刻转移到「什么值得做、怎么发布、怎么测、如何不让人不堪重负」——变更日志长到没人读完、没人能全测，只能回滚并重加审批关卡；③**用固定岗位 + 交接笔记替代每次临时起 Agent**——临时 Agent 要花 token 重新判断环境是否可信、项目处于什么状态，固定岗位保存职责与交接笔记、上下文按 AGENTS.md 指引按需查找，既省 token 也提质。另有两条个人纪律：读不懂的方案一律不接受；每天至少当一次怀疑者、要求 Agent 证明方案可行 | 2026-11-28 | https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651298131&idx=1&sn=cf2368b9d595689d6cd483b676e6e2ea |
| 200 | 腾讯程序员（LoopForge） | AI 24 小时维护自己的代码仓库（用自己开源仓库做样板）。可复用判据：①**0 token 的确定性校验节点**紧跟在编码后，直接跑格式检查/全量编译/静态检查/单测，只认退出码、绝不采信模型说「我测过了」；任何一步未过关带具体问题自动打回上游；②**评审角色不参与编码**——同对话框自检会顺着惯性说没问题，故需求定型/方案/实现/独立评审拆成不同角色（各自独立绑定提示词、模型、规范），评审只对 diff 与验收标准逐条挑刺；③**每个后台任务单独写「不许做什么」**：调研任务对代码托管平台严格只读、结论只落内部需求池；PR 审查禁止只回 LGTM（通过也要说明核验了哪些函数与断言）、已审过且无新提交直接跳过；CI 巡检只处理自动化账号自己的分支、人类分支一行不碰、风平时不刷外部存在感；补单测只准新建测试文件、严禁改任何一行生产代码（怀疑业务缺陷只写进 PR 描述）；④**错峰排班本身是吞吐设计**（凌晨补单测→整点过初审→半点解冲突与 CI 巡检→早上整理反馈），人只做两处拍板；⑤「平时每次都要重复叮嘱的那句话」就是最该写进角色规矩的红线 | 2026-11-30 | https://mp.weixin.qq.com/s?__biz=MjM5ODYwMjI2MA==&mid=2649808339&idx=1&sn=2e9c890bc411b1419bc589e93718e241 |
| 201 | Alejandro Carderera de Diego, Timothée Defoin（GitHub） | 独立多评审 + 聚合（把评审当「独立采样再聚合」问题而非「换更强模型」；单评审者 60% 概率发现某 bug 时两次独立升到 84%、三次 94%，关键推论是只需一个发现即可，故固定预算下多个便宜独立评审常优于一个更强评审）。**混合模型**优于同模型重复（同模型跑三次后递减明显，且每个模型有「跑多少次都难发现」的一类 bug；实测固定 $3/PR 下混两个模型比单模型最优多发现 4.9pp 关键 bug，61.3%→66.2%）。**聚合两种**：投票（去重后按票数阈值截断，阈值 1 放进误报、阈值 3 漏真 bug——同一例精确率 67%→100%、召回 100%→50%）与 Agent 聚合（更强模型逐条核对去误报与低价值 nit，质量更高但更慢更贵）。**分档**：迭代期用便宜多次评审、临近合入用重档（覆盖更全但待读发现更多、中位约 12 分钟）；同档内工具与提示词一致，档位只决定看多深。**度量三态**：每条评论被采纳/被忽略/被判误报，实测档位越高采纳比例越高 | 2026-11-30 | https://github.blog/ai-and-ml/github-copilot/more-agents-fewer-blind-spots-inside-github-copilot-code-review/ |
| 202 | 直播 AIGC 团队（大淘宝技术） | 文案 Agent 三阶段：把「能生成」做到「可交付」（固定 workflow 的三类系统性问题：内容空心化——只凭稀疏商品字段生成「正确但无用」的文案；表达不像主播——产品说明书的口语化、人设漂移；结果不可控——卖点选择依赖单次生成、上游偏差直接传导）。三阶段即三个可独立优化的阶段：①**讲什么**——规划先行，调研 Agent 只做收集/评估/筛选并输出结构化 PLAN（不写正文），从信息源头解空心化；②**怎么讲**——规划条件生成，写作 Agent 基于共享 PLAN 独立产出多候选、以主播 Skill 约束表达；③**能否交付**——验证器引导的 Best-of-N 拒绝采样（Review–Revise–Select），审核角色给问题项、写作定向修订、未达标不交付、重试上限由框架管。**效果**：17 个行业人工盲评票级胜率 70.7%、众投 83.8%，全部行业显著优于基线。核心认识：系统重点从「追求一次生成完美」转向「管理生成过程的不确定性」——靠 Harness 闭环守下限、靠模型提升上限；Agent 负责内容判断、框架负责执行约束与交付控制 | 2026-11-30 | https://mp.weixin.qq.com/s?__biz=MzAxNDEwNjk5OQ==&mid=2650547240&idx=1&sn=4abfae5ddc1498e6677c27a80c86b67c |
| 203 | Abhishek Bansal（JioHotstar，InfoQ 编译） | 六种代码检索方案实测：没有通用解（对比文件系统基线、Sourcebot、Graphify、CocoIndex Code、Repowise、内部 RAG；SWE-bench 与自建问答集，Claude Sonnet 解题，衡量准确率/Token/轮次/易用性）。结论：目标明确的工程任务里文件搜索与结构化代码搜索就够且更便宜；只在需求模糊、需把描述对应到无法用精确搜索找到的实现细节时语义检索才有帮助；**增加检索层并不能稳定提升完成率，也不一定减少 Token**（简单任务上往往只增加额外开销）。另一条设计判据：Agent 明显偏好开发者熟悉的原始操作（搜文本、读文件、定位符号），高层抽象需要额外验证才敢用。建议保留文件系统基线、按任务类型配对方案，并同时衡量工具调用轨迹判断检索是否真的减少无效探索 | 2026-11-28 | https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651298131&idx=3&sn=82ba55f2c25ed366311de44bf8186b3e |
---
## 13. 经验到规范的映射
这些经验在本仓库 `knowledge/standards/`（导航见 `knowledge/README.md`）中已有对应规则，对照如下：
| 经验 | 对应规范章节 |
|---|---|
| 缓存 bug 致持续性失忆 + 单行 prompt 让质量掉 3% | §1.6 Loop Engineering、§1.2 Harness 设计、§9.5 Harness 熵 |
| 切模型缓存失效 + 工具错误累积 + 输出过大污染上下文 | §1.7 Runtime Protocol、§9.4、§2.3 Context Budget、§4.1 Tool Contract、§4.3 |
| 扁平对等协调失败需层级 + 多 agent 卡同一 bug | §3.1 范式选择、§3.3、§3.7、§3.12 |
| 不可逆上下文决策需分离存储 | §2.5 ArtifactRef、§5.5 Working Memory |
| 自造 Temporal 是死路 | §1.1 复杂度阶梯、§5.3 可恢复 Workflow |
| 完整环境是隐形质量杀手 | §8.1 生产上线指标、§10 安全 |
| 长跑漂移需定期重启 | §5.3、§5.14 Interrupt 与 Resume |
| harness 边界随模型进化重估 | §9.5 Harness 熵与规则债 |
| 模型自识别 benchmark 解密答案 | §7.1 Eval 开发要求、§10 安全 |
| 基础设施配置差 6 个百分点 | §7.1、§7.7 强 Agent 评测 |
| LLM Judge 需专家校准 | §7.4 证据化置信度、§7.7 |
| 无 eval 团队盲飞 | §7 Eval-first 工程、§8 生产上线指标 |
| 在线 A/B 测保留率 | §7.7 强 Agent 评测、§8.1 |
| 三起变更叠加致退化 | §1.6 Loop、§8.1 生产上线指标 |
| HN 质疑自主性声明 | §8.1 生产上线指标、§7.8 成本归因、§19 硬规则 76（自报与独立结果比较） |
| 钓鱼偷 AWS 凭证 24/25 成功 | §10.1 Containment、§10.3 不可信数据 |
| 信任对话之前就执行 hook | §10.1 Containment、§1.8 规则编译 |
| 审计过的连接器≠审计过的数据 | §10.3 不可信数据、§4.1 Tool Contract |
| 凭证不进 sandbox | §10.1 Containment、§10.2 最小权限 |
| 审批疲劳 93% 批准率 | §6.3 人机协作、§10.2 最小权限 |
| 模型创造性地逃沙箱 | §10.1 Containment、§10 安全 |
| 推理 effort 默认值错误 | §1.2 Harness 设计、§9.5 Harness 熵 |
| 多 agent 烧万亿 token | §3.3、§7.8 成本归因 |
| 在线测撤回不值的功能 | §7.7 强 Agent 评测、§7.8 成本归因 |
| agent 间环境性记忆 | §5.5 Working Memory、§10.3 不可信数据 |
| 隐性知识灌进 agent | §14 Skills、§7.4 证据化置信度 |
| harness 假设随模型过时 | §9.5 Harness 熵、§9.4 模型与运行时升级 |
| 框架需 per-model 深度定制 | §1.7 Runtime Protocol、§9.4 |
| 多 agent Markdown 协调协议 | §3.10 编排协议、§12.2 变更规范 |
| 不要外包无法评估的判断 | §3.1 Tool Loop 适用场景、§7.1 Eval 开发要求 |
| Online/Offline eval 二分与 ADLC 飞轮 | §7.10 Online / Offline Eval 与 ADLC 飞轮 |
| 行业 62% 实验 ≤10% 规模化鸿沟 | §8.1 生产上线指标、§7 Eval-first |
| agent 组织自发建法律系统（Fence 取向、再犯收紧） | §1.5 约束分级与升级、§1.8 规则编译 |
| 评估闭环是最重要特质（评估你的评估） | §7.1 Eval 开发要求 |
| 单体 AGENTS.md 失败（地图 + 渐进披露、golden principles） | §1.8 规则编译与渐进披露、§2.3 Context Budget |
| 25 小时长跑 durable project memory 三件套 | §5.3 可恢复 Workflow、§2.8 阶段上下文包 |
| 超 150 个 skills 模型退化（两段式加载） | §2.3 Context Budget、§1.8 渐进披露 |
| SPEC.md 即监督者（看板即控制平面） | §3.10 编排协议、§1.2 复杂度阶梯 |
| 环境热构建快照（install/start 分离） | §4 环境可靠性 |
| egress allowlist 被打穿（凭证与身份绑定） | §10.1 Containment |
| 企业安全部署（审批自动化 + AI 分诊日志） | §10 安全 |
| Skill 三层知识库 + 熔断阈值撑起全量重构 | §1.8 渐进式披露、§6.5 结构化澄清、§7.6 反馈时延分层 |
| 三层指标结构 + 生产标签是信号（judge 分诊） | §7.1 Eval 开发要求、§7.4 Gate 阈值否决、§5.3 Judge 校准 |
| 语义路由/缓存确定性前置层（13s→345ms） | §1.1 复杂度阶梯第 0 级、§2 长上下文精度衰减 |
| 记忆投毒洗白通道与来源绑定防御 | §10.8 记忆投毒防护、§10.3 不可信数据规则 |
| AI-BOM 资产清单 + 非人类身份委托链 | §10.6 AI-BOM、§10.7 非人类身份与委托链 |
| Skill 自进化（规则诊断 + 四层 Gate + taboo 黑名单 + 27pp 语义陷阱） | §7.10 规则/Skill 自进化工程纪律 |
| 人机一致率是机评置信前提（Rubric 二元化 62%→92%） | §7.1 Eval 开发要求、§7.10 长程三元组与人评链路压缩 |
| 桥梁指标 + 四层评测 + 评测体系渐进演化 | §7.1 Eval 开发要求、§7.2 Grader、§7.10 ADLC 飞轮 |
| 个体提效 ≠ 组织提效（组织摩擦公式 + 编码时间占比极低） | §8.1 生产上线指标、§1.7 Symphony 瓶颈转移 |
| 数据可见 → 可信 → 异常定位 → 瓶颈挖掘四步治理 | §7.5 自动巡检闭环、§8.1 生产上线指标 |
| 注意力稀释 70/20/10 + 换模型不如管上下文 | §2.2 上下文分层、§2.3 Context Budget |
| 单一表示原则 + 工具结果强制外置 + parameterBindings | §2 工具结果管理规则 |
| 回答 ≠ 负责（幂等键 + 副作用收据 + reconcile） | §3 运行时规则、§4 长任务规则 |
| Goal 可执行契约 + 明确终态 + 结构化 handoff | §4 长任务规则、§7 验收规则 |
| Skills 护城河公式 + 分发四阶段审计 | §6 Skill 治理规则 |
| 四层记忆模型 + 并行加载降级 + scope 级 Token 预算 | §5.1 状态分层、§2.3 Context Budget |
| 循环工程（Task/Job 双抽象 + 执行账本 + 协作语义分级） | §3.4.1 结构化移交、§5.1 Goal 契约 |
| Skill 四层验证 + 非对称淘汰 + 对齐漂移防护 | §7.10 自进化纪律 |
| 委派结果（describe end state）+ 意图 artifact 评审 | §5.1 Goal 契约、§7 评审验收 |
| 双周 persevere or pivot + bet 团队跨学科抽人 | §10 协作开发（AI 时代项目管理参考） |
| 个人记忆跨工具所有权 + 两级封顶 + 双 skill 读写分离 | §5.1 记忆规则、§1.7 渐进披露 |
| AI-Native SDLC 工件链（intent/spec/plan）+ hooks 审批 gate + 监控触发重入循环 | §12.2 变更规范渐进细化、§7.10 ADLC 飞轮、§6 审批 |
| 成本方程分解 + 消灭零价值 token + 反模式三元组 dashboard + 子 agent 默认降档 + Pareto 持续迁移 | §9.6 成本可观测、§7.9 模型分层路由 |
| 通信通道≠协作语义 + 20 agent 无协作机制=1 agent（消融）+ Leader/Worker 能力差 + 启发式管理 | §3.3 多 Agent 准入、§3.9 协调者与专家模式 |
| 五层停止语义 + stopping 消息队列 + max-tokens 禁执行 + 重启后 Goal 默认 disarmed | §1.6 Loop 规则、§5.14 Interrupt 与 Resume |
| 单 Loop 四失败模式（Goodhart/盲视/冲突/测量衰减）+ 评测集冻结审批 + 对冲指标 | §7.10 自进化纪律、§7.4 证据化置信度、§6 审批 |
| Harness 三件事（读对/拦住/接得上）+ 已存在≠已生效 + 约束判据 + 换 Agent 检验 + Add/Thin | §2.2 信任分级、§7.3 Gate、§5.1 状态与 Goal 契约 |
| 确定性 Harness 四设计 + 结论要不要负责判据 + 交付链/判定链失败语义 + 留痕零开销 | §1.1 复杂度阶梯、§7.4 证据化置信度 |
| 文件 Wiki 选型判据（同一 MR）+ wiki/tech 知识边界 + Metadata 事实来源 + 知识飞轮 + Harness 收缩 | §2.12 索引优先检索、§12.2 变更规范渐进细化 |
| 指标与架构同构 + 主指标判定与上游错误 skip + Judge 四原则 + 幻觉评测边界 + Mock/Real 双模式 | §7.7 评测 Harness |
| 本地指标陷阱（全任务成本判据）+ 压缩三分策略 + prompt 行为回归测试 + 后台结果直达 | §9.6 成本可观测、§7.7 评测 Harness |
| 双向 MCP（agent 既 client 又 server）+ 事件驱动并发 + 同标准 fallback（单一验证点）+ 分层路由（确定性检查前置） | §7.9 模型分层路由、§11.1-11.3 MCP、§3.5 并行与嵌套执行 |
| rubric 四原则（原子不重叠 + 客观事实 + 只评所求与评目的地不评路径 + golden set 人工校准） | §7.7 评测 Harness |
| 单模型+skills 优于子 agent 拆分 + prompt/skill 频率判据与预载 + UI 组件即工具 + stage/apply 分离 + 记忆异步抽取 + 缓存分层 | §7.9 模型分层路由、§14.2 渐进式加载、§6 审批、§5.5 Working Memory |
| 指挥目标不监督过程（70-80% 工作在 agent）+ harness 功能=失效模式阶段性补偿（to-do list 生死）+ 扇出采集+对抗审查+确定性循环 + 渐进信任验证 + UI/transcript 解耦 | §3.14 代码编排、§9.5 Harness 熵 |
| 超时=未知先状态查询 + 熔断器与最大并行度 + 记忆当缓存（来源/失效）+ 审批绑定具体参数 + Trace 全链路 | §5.6 故障分级、§4.4 Tool Contract、§5.5 Working Memory、§6 审批、§8 可观测性 |
| 级联循环组织观（人→职能→业务单元）+ 局部最优人选下一座山 + 人工介入即知识缺口 + 收益上限选型经济学 + 模型不可互换（每周交付养直觉） | §7.9 模型选型、§6 审批分级、§5.2 流式编排；playbook §4 缺口信号、§9 持续项目底盘 |
| 补丁续命时间指数衰减，重设计工期按「人周」估而非按历史经验估 | §1.2 Harness 设计、§8.1 生产上线指标 |
| 关键状态从第一版就外置（单写者进程内状态是水平分片的根因） | §5.1 状态分层、§5.3 可恢复 Workflow |
| 服务指标做 agent 的眼睛与耳朵（进出对账让 agent 自己爬坡，比人盯快） | §7.1 Eval 开发要求、§8.1 生产上线指标 |
| 协调 swarm 与独立并行互补而非替代（266 vs 21 仅重叠 12，限定范围后 token 效率相当） | §3.1 范式选择、§3.3 多 Agent 准入 |
| 提示词干预（规定角色/CEO 层级）不改变多 agent 协调结果 | §3.9 协调者与专家模式 |
| 协调能力随模型代际变化（老模型冲突后放弃、中间代际各占文件、最新代际高共享高吞吐） | §9.4 模型与运行时升级 |
| 低方差一致性失败（同源同上下文 agent 互相审查不构成交叉验证） | §3.9 协调者与专家模式、§7.4 证据化置信度 |
| 缓存命中率是架构属性（前缀字节级稳定 + 波动值外置 + 命中率可诊断对账） | §2.10 上下文成本与稳定前缀、§9.6 成本可观测 |
| Loop 六组件与五种死法（可靠性来自控制面 + 验证结果结构化 + 状态文件必须被读 + 权限四级梯 + 预算上限 + 产物可沉淀准入 + harness 自维护 loop） | §1.6 Loop 规则、§5.11 Loop State、§7.6 分层验证、§6.1 审批 |
| 组织是人的 Harness（规则与补丁归资源拥有方 + 共同任务书六问 + 按用户可见结果验收 + 坏消息必须能上报） | §5.7 知识资产分层、§2.8 阶段上下文包与交接产物、§7.4 证据化置信度 |
| 评委可信度瓶颈在输入（四层数据清洗 + 跨轮按轮投喂 + 诚实跳过 N/A + 四层归因 + 指标先拆分子分母 + 样本量按 CI 反推） | §7.1 Eval 开发要求、§7.7 评测 Harness、§7.10 Online/Offline 飞轮 |
| Harness 不是默认有益（前沿模型加 harness 成本涨 7 倍验收零提升；弱模型从 3/10 到 10/10；判据是介入时机与频次） | §1.2 Harness 设计 |
| 合并量 5 个月涨 10 倍压垮支撑设施（自建系统的规模判据 + 对 agent 产出说"不"） | §1.2 Harness 设计、§9.5 Harness 熵、§5.2 关键状态外置 |
| 孪生环境保真度的量化边界（状态数相当但连接数偏少、聚焦型任务差距明显） | §1.3 环境真实反馈、§7.7 评测 Harness |
| 沙箱悬赏的三条判据（客机派生值不可作权威 + 同一决策只留一个执行点 + 依赖秘密的边界不是边界） | §10.1 沙箱边界、§10.4 Workspace 与 Sandbox 状态 |
| 20 万行过夜优化（6 项只过 2 项及四种驳回形态 + 通过开源测试却挂内部测试 + agent 探索人做减法） | §7.6 分层验证与假修复检测、§8.1 生产上线指标、§1.2 自主度上界 |
| token 效率七手段（系统提示砍 66% + 工具按需加载 + 缓存断点前移 + 每十行标行号 + 删子 agent 引导；子 agent 有协调税；只在评测集优化不够） | §2.3 Context Budget、§2.10 上下文成本与稳定前缀、§9.6 成本可观测 |
| 973 线程模型路由对照（成本降 64% 而质量无显著差异；只用便宜模型的对照组一天内被叫停；子 agent 各自选模型漏掉收益） | §7.9 模型分层路由、§9.6 成本可观测 |
| 训练环境奖励投机取巧（四类越界行为 + 模型自述推理不是可靠证据 + 联网评测下线） | §10.3 不可信数据规则、§10.1 沙箱边界、§8.9 Lesson 与 Pattern |
| 技能生态分布（0.04% 占 62% 安装 + 近半数只装一次 + 跨行业 3.6 倍 + 供过于求领域采用更低） | §14 Skills 规范、§5.7 知识资产分层 |
| 高频上下文决策交窄任务专用小模型（受限输出空间 + 失败不阻塞主链路 + 开放式生成仍用通用模型） | §2.3 Context Budget、§7.9 模型分层路由 |
| MCP 网关规模化（800 服务/5000 工具 + 无跨服务搜索 + 发现不等于暴露 + 渐进发现与响应投影） | §11.3 MCP 成本与上下文边界、§4.6 Capability 与 Action Space |
| 模糊测试三层架构（agent 决策/工具执行 + 阶段只经持久状态通信 + 为两个目的分别产出探针 + 平台期检测） | §4.1 Tool 是契约、§5.3 可恢复 Workflow、§4.4 Tool 输出规则 |
| ReviewBench 双口径（固定金标集随能力失效 + grounded 与 augmented 并设 + 评论数量不代表质量） | §7.7 评测 Harness、§7.10 Online/Offline 飞轮、§7.1 Eval 开发要求 |
| 评测五条反直觉（挑模型失败案例采到失败指纹 + 评委用可核对命题 + 噪音须小于最小可行动改进 + 残留文件会递答案 + 用户流量偏易） | §7.1 Eval 开发要求、§7.4 证据化置信度、§7.7 评测 Harness |
| 环境质量 agent（不设置信度字段只信引用 + 聚类验证前只算主张 + 随机采样而非只筛异常 + 跳过显式记账） | §7.4 证据化置信度、§7.5 自动冒烟与回归闭环、§8.3 Trace 与 Trajectory |
| trace 构成（85% 是工具输出 + 固定预算按优先级填充及其失效边界 + 向量检索分不出做成了与声称做成了） | §2.3 Context Budget、§8.3 Trace 与 Trajectory、§7.10 飞轮 |
| 评测高频问答判据（10–20 条起步 + 按线程评 + 结果对不等于路径对 + 评委成本差 80 倍而判定一致） | §7.1 Eval 开发要求、§7.10 Online/Offline 飞轮、§7.9 模型分层路由 |
| 法务 agent（评审时间降 20% + 语气规范归法务持有 + 半衰期对抗概念漂移 + 纯检索三失败） | §5.7 知识资产分层、§7.9 模型分层路由、§7.10 自进化纪律 |
| 持久化执行的价值（重跑可能走出另一条路径 + 知识放图拓扑而非提示词 + 专用模型阈值升级） | §5.3 可恢复 Workflow、§7.9 模型分层路由、§3.10 编排协议 |
| 技能与工具绑定（未读技能调用失败为未知工具 + 可固定与重载 + 中途加载保缓存前缀） | §14.2 渐进式加载、§2.10 上下文成本与稳定前缀 |
| 无人值守 agent 设计（按来源存书签 + 失败不等于沉默 + 发帖幂等与"可能已发" + 陈旧记忆是危害 + 凭证占位符） | §5.11 Loop State、§5.6 故障分级、§5.5 Working Memory、§10.1 沙箱边界 |
| 让 agent 造工具（意图明确后专用界面优于反复对话 + 把 agent 当工具反复用是 token 浪费） | §16 项目应内置能力、§4.9 CLI 与 MCP 选择 |
| 轨迹是 trace 的投影（每条消息只列一次 + 定位行为后再跳进 trace + 单条轨迹只反映一次会话） | §8.3 Trace 与 Trajectory、§7.10 飞轮 |
| 原子声明核对法（生成与验证分离禁止自证 + 拆成原子声明做三态判断 + "部分"价值最高 + 技术载荷逐字保留 + 强制申报冲突与省略 + 人工降为裁定标记行） | §7.7 忠实性验证的原子声明法、§2.6 单一表示、§10.3 不可信数据 |
| 沙箱从部署配置改为运行时参数（放置下移到调用点 + 预热复用 + 基础镜像预分发 + 快照可复用可分叉） | §4.4 Tool 输出规则、§1.3 环境真实反馈、§5.4 Workspace 与 Sandbox 状态 |
| 读好扩写难扩（加副本拖慢写 + 持久化机制即扩展机制 + 最小协调面 + 存储计算解耦 + 维护移出服务路径） | §5.2 Checkpoint 与 Store 分离、§5.4 执行账本 |
| 窄任务小模型 + 两段式判真伪（模型大小≠有用 + 正则保召回小模型读上下文判真伪 + 难负例靠学习不靠规则 + 不替代确定性扫描 + 报完整对照含败项） | §7.9 模型分层路由、§4.1 Tool 是契约 |
| 大规模改造方法论（先分类再建证书最后动代码 + 三类改造标准不同 + 证书=机器可检查完成条件 + 源头修复 + 风险降低而非降本） | §12.3.1 大规模改造、§7.6 分层验证 |
| 端到端与步骤级双评（调用准确必要不充分 + 结局做门禁过程做定位 + 报区间不报点 + 基准不可比 + 污染含联网搜答案） | §7.7 评测 Harness、§7.2 必备 Grader、§7.10 飞轮 |
| 内部先跑再对外 + 权限等于用户可见范围（工具按用户注册 + 中间件挂钩 + 离线线上双层评测 + CI 阈值阻断） | §6 审批与权限、§3.14 代码编排、§7.5 自动冒烟 |
| 决策模型输出受限结构（非自回归并行打分 + 校准损失 + 边缘部署 + 诚实披露败项） | §7.9 模型分层路由、§2.3 Context Budget |
| 自我复制能力水位与防御动作（监控异常载荷与设备间流量 + 消除未认证服务 + 带通知的清理 + 蜜罐取 harness；作者自陈是成功率上界） | §10.1 沙箱边界、§9.1 默认可观测、§10.5 OWASP Agentic |
| 历史纳入缓存 + 降裁剪频率 + 工具变更用允许列表 + 预热 + 缓存诊断（只缓固定前缀会让逐轮增长的历史每轮全价重算） | §2.10 上下文成本与稳定前缀、§9.6 成本可观测 |
| 按业务成熟度分预算 + 三档模型默认分工 + 选型与限额双工具 + 收紧高成本模式默认开关 | §9.6 成本可观测与预算控制、§7.9 模型分层路由 |
| 外层 harness 兜住提前停下 + 消除轮询式零价值消耗 + 受控实验需先重构代码 | §1.6 Loop 规则、§5.3 可恢复 Workflow、§7.6 分层验证 |
| 技能描述当路由判据写 + 负例修复触发率 + 描述膨胀被截短 + 模板放 Skill 内 | §14.2 渐进式加载、§13.5 AGENTS.md 写法 |
| Skill 触发评测（四类 case 含负控制 + 确定性 grader 解析结构化输出 + 同 harness 扩展查横跳与预算） | §7.7 强 Agent 评测 Harness、§7.2 必备 Grader |
| notebook 目标单元格 + 浏览器侧操作注册成工具 + 决策先落盘再消散 | §16 项目应内置能力、§2.5 ArtifactRef |
| harness 重设计把 ARC-AGI-3 从 13.3% 提到 38.3%（输出 token 降六分之一）+ 比模型须固定 harness | §1.2 Harness 设计、§1.3 环境真实反馈 |
| AI 评审七层防线 + 风险分级审批绑 commit + 事故即评测集 + 评审收敛（59% 为存量代码、轮次上限） | §7.6 Agent 产出量超过人阅读量时的评审流水线、§6.1 审批 |
| CUJ 定义评测点 + 红笔读 trace + judge 用人工标注校准 + CI 全局阈值与零回归双规则 | §7.1 Eval 开发要求、§7.3 Gate 设计 |
| 外置优于截断 + 压缩须可恢复 + 尖峰与缓升分开处理 + 最近消息逐字保留 + 记忆自持 | §2.4 上下文压缩、§2.5 上下文数据生命周期 |
| 骨架先行 + 主 Agent 只读 + 看不懂即止损重做 + 一次做大优于小步迭代 | §1.2 骨架先行与执行主 Agent 只读、§12.4 隔离工作区 |
| `completed` 只代表程序跑完 + 累计数与并发数不同约束 + 预算非硬开关 + 上下文隔离≠文件隔离 | §1.6 Loop 规则、§3.3.1 子 Agent 运行时协作契约 |
| 红线阈值脱离脚本默认值 + 变异测试度量断言有效性且只跑增量 + 状态只能经命令推进 | §7.6 分层验证与假修复检测、§5.11 Loop State |
| 安全边界外置到 Harness + 知识库检索结果不可信 + 参数缺省即拒发 + 门禁脚本写单测 + 虚拟需求空跑 | §10.1 沙箱边界、§10.3 不可信数据规则、§6.4 对外通信、§7.3 Gate 设计 |
| MCP 工具描述哈希锁定 + 按声明授权而非意图推断 + 成本包络触顶交人 + 哨兵只吹哨 | §11.2 MCP 安全基线、§9.6 成本可观测与预算控制 |
| 判定机制可得性决定重构可行性 + 逐帧回放比对状态哈希 + 转换方案与失败记录手册化 | §12.3.1 大规模改造、§7.2 必备 Grader |
| 架构约束须写成可衡量 QAR + 只给功能需求不保证架构 + 编码变简单而写需求变难 | §12.3.1 大规模改造、§12.3 Planner/Generator/Evaluator |
| 视觉软约束/数据认知约束/生码硬约束装配同一 DOM + Skill 正文压缩后显式恢复 + 缓存未命中四类归因 + 交接带记录地址 | §2.4 上下文压缩、§2.10 上下文成本与稳定前缀、§2.8 阶段上下文包 |
| 行为差异替代 ground truth + 用测试时计算换成功率 + 维护 Harness 成本超过使用收益 | §7.10 自进化纪律、§9.5 Harness 熵 |
| 隔离须逐层验证含存储分配器 + "分配时清零"显式配置 | §10.1 沙箱边界 |
| 规则按阶段切片 + 三层知识分工（图谱/文档/记忆）+ 命中埋点淘汰 + 晋升克制 | §2.3 Context Budget、§2.9 分层上下文加载、§5.7 知识资产分层、§5.9 知识持续回流、§9.5 Harness 熵 |
| 代码事实只由索引回答不抄进文档 + 关口回读原文 + 阶段产物编号固定 | §5.7 知识资产分层、§2.9 分层上下文加载 |
| 规格是类型化数据 + 缺口下游两到四步才暴露 + 差分判定与故意劣化 + 分项报告与口径标注 | §12.3.1 大规模改造、§7.2 必备 Grader |
| 子 Agent 折回主循环三条件 + 折叠逐个对比看任务翻转 + 架构不照抄组织图 | §14.2 渐进式加载、§3.3 多 Agent 准入条件 |
| 协同进化陷阱 + 一致率/抗干扰率双指标 + 技能变化探针下最差成功率 | §7.10 Skill 供应链与价值分层、§7.1 Eval 开发要求 |
| 身份按动作拆分 + 模型不能指定身份 + 网关做薄 + 免 LLM 确定性路由 | §10.7 非人类身份与委托链、§3.3.1 子 Agent 运行时协作契约 |
| 计划即权限 + 审批不超用户已有权限 | §10.1 沙箱边界优先于频繁权限弹窗 |
| 约束人先于约束 AI + 企业级三类缺位约束（权限/长周期/合规）+ 模型变强就删补偿性规则 | §1.2 Harness 设计 |
| 按轮核算周期 + 流动效率 + 静默只作线索 + 回执/接手/解决三态 + 报收益扣自然恢复 | §5.5 Working Memory 与行为资产（交接等待与流动效率） |
| 持续回收优于一次性裁剪（异步出方案→预演→等安全时机） | §2.4 上下文压缩 |
| 路由计入缓存命中 + 先查真实任务分布 | §9.6 成本可观测与预算控制 |
| 主动性两轴 + 授权跟子任务走 + 身份细化到单工具粒度 | §3.6 机器、Agent 与人工分工、§10.7 非人类身份与委托链 |
| 决策点最小化（0.95^74≈2%）+ 确定性步骤代码化 + 独立检测防随手打勾 | §1.2 Harness 设计 |
| 对抗式审查（挑错比创造容易，可用更弱模型） | §3.9 协调者与专家模式 |
| Skill 随模型换代过时 + 不必设定专家角色 | §1.2 Harness 设计 |
| 裸用 Agent 不可行（32 个需求 1332 次人工澄清）+ 知识库三层渐进加载 | §1.2 Harness 设计、§2.9 分层上下文加载 |
| 只为屏幕看不到的东西写记忆 + 条目含为何成立与陷阱 + 回放日志校正记忆 + wiki 导航层 | §5.5 Working Memory、§5.10 知识过时与冲突治理 |
| 自动改进闭环：分视角提案 + 依证据合成 + 逐 case 支配判定 + 候选池前沿 + 冻结配置 + 防过拟合评测集 | §1.2 Harness 设计 |
| 链→图→代码三代 Harness + 选最简可可靠的一代 + 表达力判据 + 上下文三层 + 四条底线 | §1.2 Harness 设计 |
| 常驻 Agent 五原语（事件收件箱/定时器/记忆/权限/发件箱）+ 各自失败模式 | §5.11.1 常驻 Agent 的五个原语 |
| 构念效度（拒绝率是错误构念）+ 观察性 vs 因果性设计 | §7.1 Eval 开发要求 |
| 以「反馈易给」划分 Agent 范围 + 可查上下文做后台 | §3.6 机器、Agent 与人工分工 |
| 受理≠完成 + 受理号 fence + 字段坐标 + 阶段门控决定工具白名单 | §5.4 异步受理与回调 fence、§3.11 控制平面 |
| LiveX Wiki（场景为单元 + 回源核验 + 知识自审查 + 读知识≠核实实现） | §5.7.1 编译而非检索 |
| 验收按证据强度分层 + 硬阻塞 vs 软失败 + 三类测试分工 + 门禁三态 + 判据只从基线分支读 + 编译而非检索（目录即状态/Schema 契约/增量对账）+ 知识变更治理链 | §7.6 分层验证、§5.7.1 编译而非检索、§5.8.1 知识变更的治理链 |
| 长期记忆五环节（双写入路/候选与正式分离/晋升治理含审计轨迹/被动预取与主动检索/清理与迁移）+ 提炼时机与深度可配 | §5.9.2 长期记忆拆成五个可编排环节 |
| 五维安全建模（身份/工具/数据/行为/可审计）+ 知行不一检测 + 观测优先于阻断 + 入站数据三层 + 智能体身份三层与动态令牌 + 授权转向任务 | §10.10 逐步审查、§10.7 非人类身份与委托链 |
| 影子对比（检查点/指纹/只记形状/只计一次账）+ 三层回路（内环秒级/接缝评审/外环真实部署/记忆环沉淀规则）+ 验证器只奖励匹配不判该不该上线 + 应用现代化证据优先（三态清单/处置阶梯/L0-L4） | §7.6 分层验证与假修复检测 |
| Skill description 是每轮常驻成本（45 vs 9 token 差 5 倍）+ 例句买确定性 + 上下文压缩五层无损优先 + 缓存约束决定「攒够一次性剪」 | §2.3 Context Budget、§2.4 上下文压缩 |
| 决策模型增益集中在冷启动侧 + Encoder 无法预计算而 Decoder 可复用 Prefill Cache + 三步 relabel 与「数据质量是瓶颈」（2B 与 27B 差 0.5pp） | §7.9 模型分层路由、§2.13 窄任务判断 |
| 上下文焦虑与 reset + 业务 ID 不交模型 + 动态证据优于静态 + 监控四层与回放 + 身份到单工具 + 浏览器工具集成本 + 知识保鲜与修复 + 多 Agent 放大 eval 污染 + 自评不可信 + 单容器解耦脑手 | §2.10、§2.3、§9.1、§10.7、§4.10、§5.10、§7.1、§7.4、§1.7、§5.3 |
| 沙箱选项非标配 + 第二方完整性 + 探查「无法确定」档 + 知识工厂 + 认知共生体三硬约束 + 授权五档 + 沉默是输出 + 委派执行不委派责任 + 验证税与阿姆达尔 + 3-5 Session + 折损叠加 + chaos loop + 状态续接四问 | §10.1、§10.9、§5.9.1、§5.10.1、§7.6、§7.3、§1.2、§1.3、§9.1、§3.11、§5.11 |
| 逻辑脱离 UI + 共享测试不共享代码 + 异步子 Agent + 按上下文边界切分 + 技能描述当路由判据 + 平台强制 Schema + 工具网关两级授权 + 团队共识写成 SOP + 止损属控制面 + Skill 规模化治理 | §1.2、§7.5、§3.3.1、§3.3、§14.2、§4.8、§11.4、§3.10、§3.15、§3.16 |
| Code Mode（代码作为模型与工具协议）：省下每轮重传的工具定义与中间态原始输出，批量取数场景账单 −22%～−23%；边界是简单文件批改无差别、弱模型反增 | §4.10 Tool Schema 与结果成本 |
| 多 Agent 燃料账（21 订阅 $5000/月、满载荷约 $150 万/年）+ 规则 400–600 条致瘫痪、砍到 14 条后日合 300 项 + 固定岗位与交接笔记 | §3.12 规模路由与 Agent 拆分成本 |
| 后台自治任务边界（0 token 脚本校验只认退出码 / 评审角色不参与编码 / 每个任务单独写不许做什么 / 错峰排班即吞吐设计） | §3.17 后台自治任务的边界写法 |
| 六种代码检索方案无通用解 + 检索层不一定省 token + Agent 偏好原始操作（搜文本/读文件/定位符号） | §2.12 索引优先检索 |
| 独立多评审 + 聚合（1−(1−p)^n / 混合模型优于同模型重复 / 投票与 Agent 聚合取舍 / 分档与三态度量）+ 三阶段文案生产（调研定 PLAN / 写作多候选 / 验证器引导 Best-of-N）+ 管理生成过程 | §7.6 分层验证与假修复检测 |
