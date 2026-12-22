---
name: vllm-ascend-dev
description: "在 vllm-project/vllm-ascend 及其 fork、本地检出和远程容器中，按上游 AGENTS.md 进行开发、修复、优化、适配、测试、文档、提交、推送和 PR 创建、更新、评审与 CI 跟进。Use for vLLM-Ascend or vllm_ascend development and pull requests, including caller changes outside the package."
---

# vLLM-Ascend 开发与 PR

## 开始前定位规则

1. 从仓库、远端、PR 或容器里的实际源码确认目标版本、基线和改动范围。写代码时同时遵循 `pstack-coding`。仅涉及 vLLM Core、Omni 或其他 Ascend 项目时不套用本流程。
2. 每项任务先读[上游 main 的 AGENTS.md](https://github.com/vllm-project/vllm-ascend/blob/main/AGENTS.md)，再从目标仓库根目录逐级读到各受影响目录的 `AGENTS.md`。按根文件的 **Domain-specific instructions** 逐项匹配实际行为，包括跨目录调用者、测试和预热。修改或评审前读完适用的指南及其关联章节。范围扩大时补读。
3. 以下路径均相对仓库根目录。没有本地检出时，用 GitHub 在相应版本读取。评审时从可信基线读取规则，PR 带来的规则改动也是评审对象。上游有更新时按最新适用规则执行，维护分支同时核对其工具和模板。离线时用可用的仓库指南和下列要点，说明未核实的部分并继续可做的工作。

## 开发和验证

- 先跟踪真实调用、输入输出、状态写入和回退路径。优先复用 vLLM 的扩展点。按 `vllm_ascend/AGENTS.md` 选集成方式。适配模型时读仓库内 `.agents/skills/vllm-ascend-model-adapter/SKILL.md`。
- 新配置优先复用已有项。确需新增时用通用命名的 `--additional-config`，在 `ascend_config.py` 做类型解析和校验，补文档并在 PR 解释原因。禁止随意新增环境变量。仅当配置机制确实无法覆盖时才可例外，按指南在 `envs.py` 集中定义并说明原因、全硬件默认值、范围、敏感性及用户文档。
- NPU 热路径避免主机往返和设备张量 `.item()`。必须同步时记录原因，合入前用 profiling 核实开销。根据改动检查显存、碎片和真实负载。Attention 涉及上下文并行或全图回放时读根表对应设计章节。
- Triton、TileLang 的算子、调用、分发、测试和 JIT 预热均读 `vllm_ascend/ops/AGENTS.md`。验证默认分发、回退及预热复用，区分算子与模型证据。改 runner 或 patch 时分别读 `vllm_ascend/worker/AGENTS.md`、`vllm_ascend/patch/AGENTS.md`，落实注册、说明、测试和 PR 架构论证中适用的要求。
- Python 用 `import regex as re` 和 `from vllm.logger import logger`。插件模块禁用 `init_logger(__name__)`。多个上下文管理器用嵌套 `with`，禁用逻辑运算符组合。超过 100 行的函数写说明注释或文档字符串。
- 导入置顶，循环依赖、进程隔离的懒加载和 `TYPE_CHECKING` 按指南处理。显式传参，模块级优先只留常量和不可变配置。必要的可变状态在 PR 说明生命周期及并发影响。类用 PascalCase，函数、方法和变量用 snake_case，常量用 ALL_UPPER_CASE。为含义不明的数字命名。
- 按 `tests/AGENTS.md` 选检查。先查现有覆盖，复用夹具，以少量行为断言覆盖正常、异常和边界。修复应能复现旧失败。CPU 单测按源目录镜像组织，使用 unittest 和设备 mock，可运行 `TORCH_DEVICE_BACKEND_AUTOLOAD=0 pytest -sv tests/ut/<相关路径>`。集成、多卡、性能结果须有真实 NPU 证据。
- 公共 API 和用户可见变化同步更新项目文档。改文档时按根表的写作指南和测试指南检查链接。改指令或技能时读 `docs/source/developer_guide/contribution/editing_agent_instructions.md`。删除或重命名文件时同步维护 `.github/CODEOWNERS`，检查失效条目。管理发行版时按 `release_notes/AGENTS.md` 进入仓库的 `vllm-ascend-release` 技能。

## 提交与评审

提交、推送、准备或评审 PR、回应反馈及跟进 CI 时读 [提交与 PR 检查](references/pull-request.md)，只执行当前任务授权的操作。只读评审按实际 diff 指出遗漏和证据缺口。

除非用户明确要求通知该 PR 的审阅人，不在正文、评论或评审意见中 @Code Owner，不使用 GitHub Request review。可在当前对话推荐人选。需要维护者操作时遵守同一限制。
