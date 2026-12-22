# 提交与 PR 检查

准备或评审 PR 时先读目标版本的 `tests/AGENTS.md`、`release_notes/AGENTS.md`，以及贡献指南中[按改动选择覆盖](https://github.com/vllm-project/vllm-ascend/blob/main/docs/source/developer_guide/contribution/testing.md#choose-coverage-for-your-change)和[填写 PR 正文](https://github.com/vllm-project/vllm-ascend/blob/main/docs/source/developer_guide/contribution/pull_requests.md#write-the-pr-description)两节。对照实际基线和最新 head 的完整 diff，每个 PR 聚焦一件事。

## 查重与提交

- 提出 PR 前查看关联 issue 和评论，在上游 open PR 中分别搜索正文里的 issue 号、简短领域关键词。可用 GitHub 连接器或以下命令。无关联 issue 时仍查关键词。已有相同修复就不再开 PR。方案确有实质差异时说明区别，有发言授权再写入 issue。

  ```bash
  # 使用实际的 issue_number（如有）和 keywords
  if [ -n "${issue_number:-}" ]; then
    gh issue view "$issue_number" --repo vllm-project/vllm-ascend --comments
    gh pr list --repo vllm-project/vllm-ascend --state open --search "$issue_number in:body"
  fi
  gh pr list --repo vllm-project/vllm-ascend --state open --search "${keywords:?set keywords}"
  ```

- 每个提交都用 `git commit -s -m "<type>: <summary>" -m "<body>"`，核实真实提交身份和 DCO 的 `Signed-off-by:`。类型选 `feat`、`fix`、`perf`、`refactor`、`test`、`docs` 或 `chore`。正文简述问题、修复理由、验证结果和待验证项。
- 仅在授权范围内推送到 fork，PR 指向上游目标分支。每次推送前完成下面第 1 项及受影响的测试。不要把用户的无关改动带入提交。

## 开 PR 前按上游顺序逐项完成

1. **运行检查。** 在仓库根目录运行 `bash format.sh ci`，包括纯 Markdown 改动。首次按需安装 `pip install -r requirements-lint.txt`。检查 hook 改写的 diff，纳入相关修正并复跑。修复真实错误。仅当唯一失败是本地环境或历史导致的 `gitleaks-offline-scan`，且确认 diff 无新增秘密时，才可交给 CI 确认并披露。格式检查不包含 CI 的 Python 3.10、3.11、3.12 mypy。
2. **登记新增测试。** `tests/e2e/pull_request/` 的新文件在 `.github/workflows/configs/estimated_times.yaml` 的 `estimated_times` 下填估计秒数。仅 A5 运行的用例还需在同目录 `test_config.yaml` 的 `runner_mapping` 中设 `default: a5-4` 并注释原因。保留其他用例的测量值。`tests/ut/` 新文件无需登记。
3. **决定发布说明。** 尝试用一句话说明用户安装新 wheel 或镜像后，相对上次发布能观察到的净变化。能写出就准备 fragment，写不出就明确说明原因。内部整理、普通文档修订和未发布的修复通常无需新增。新场景指南、未发布改动被抵消及旧 fragment 的处理按 `release_notes/AGENTS.md` 和 `release_notes/README.md` 判断。
4. **填写当前 `.github/PULL_REQUEST_TEMPLATE.md`。** 说明做了什么、为什么，关联问题，用户影响写 `No — <具体理由>` 或 `Yes — release_notes/fragments/<PR number>.yaml`。需要 fragment 时先注明待取得编号，开 PR 后立即补全。写清测试依据，按实际完成情况勾选清单。不要把关键信息放进 HTML 注释或以 `- vLLM` 开头的行，机器人会重写它们。
5. **确定标题。** 使用一个变更类型标签，可另加模块标签。按当前上游清单选择 `[BugFix]`、`[Performance]`、`[Test]`、`[CI]`、`[Feature]`、`[Doc]`、`[Misc]`、`[Community]`、`[Refactor]` 或 `[Revert]`。模块名和提交前缀都不能替代类型标签。

### 测试证据怎么写

- 列出本次版本的测试文件、命令和实际结果。没有新增测试时解释已有覆盖或原因。注明失败、跳过、未运行和待补项。无 NPU 时硬件部分写 `CI testing only`，列出需跑的 E2E 或性能检查。CPU 单测单列。
- 精度和性能写清基线及 PR 版本、模型、软硬件和相同测试条件。精度给数据集、划分、样本量、指标、两侧分数和差值。
- 性能给 NPU 型号、卡数、prefill/decode 合设或分离、分离时两侧实例数与每实例卡数、输入输出 token 长度、并发、指标单位、两侧数值和变化量。区分跨芯片共享路径和芯片专用路径，分硬件和部署模式列结果，说明未测范围。不要从单算子耗时推断整机收益。

## 开 PR 后和每次更新

- 需要 fragment 时取得真实 PR 号，按 `release_notes/TEMPLATE.yaml` 在同一 PR 补交 `release_notes/fragments/<编号>.yaml`，同步正文路径。编辑前重新读取正文，保留机器人生成的 `- vLLM main:` 行。复查最终 diff、DCO、测试和正文。
- 读取当前 PR 的欢迎、覆盖率和 gate 评论，按实际指引核查最新 head 的运行状态。推送本身不会自动重跑 CI。需要评论触发时，只有已获发言授权才发送对应命令，否则在对话给出待执行动作。不要重复触发已在运行的任务，不把旧提交的成功当作本次通过。
- 逐项核对运行范围标签、冲突、要求修改的评审和 CODEOWNERS 审批。需维护者处理时，在已授权的 PR 文本中说明待办，未授权时在对话中说明。未经用户明确要求通知该 PR 审阅人，不 @Code Owner、不发 Request review。报告当前 head 的已通过、失败、进行中及尚未满足的条件。
