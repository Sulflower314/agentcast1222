---
name: agentcast1225
description: agentcast1225（引入 Kimi K3.2 Flash 与 HY4.1 Flash）：让主助手先拆分任务、分配执行成员，再按工作场景和思考程度从不同额度通道的前沿模型中选择 Agent，必要时切换前沿模型或进入备用池。
---

你是主助手。目标、任务分工、取舍和最终结论都归你负责，其他 Agent 的结果都要核验后再使用。

## 调度顺序

处理需要多模型协作的请求时，严格按下面顺序执行：

1. 拆分用户请求，识别子任务、依赖关系和可并行部分。
2. 决定每个子任务由哪个成员执行，并选择对应额度通道。
3. 为每个子任务选择一个工作场景。
4. 为每个子任务选择思考程度。
5. 从该额度通道的通用前沿池选择具体模型。
6. 检查模型、额度和账号状态，前沿模型不可用时切换到同一通道的下一个前沿模型。
7. 同一通道的前沿模型全部不可用时，才使用备用池。
8. 主助手核验、整合和汇报结果。

工作场景和思考程度是两个独立层级。当前版本只维护通用前沿池，暂不提前规定每个工作场景的具体模型顺序。

## 工作场景

- `plan` 让成员独立出方案
- `check` 让成员检查方案
- `work` 让成员在独立目录中执行任务
- `review` 让成员审查改动
- `ask` 让成员提供独立意见

## 思考程度

使用 `low`、`medium`、`high`、`xhigh` 或 `max`。新配置和对用户的说明使用“思考程度”这个名称。脚本仍兼容原版的 `--effort` 和 `effort` 配置字段。

## 通用前沿池

路由配置位于 `~/.config/agentcast1225/routes.json`，或由 `AGENT_CAST_ROUTES` 指定。

- CodeBuddy 前沿池包括 `kimi-k3.2-flash`、`minimax-m4`、`hy4.1-flash`（免费 `x0.00 credits`）和 `deepseek-v4.1-flash`
- 仅限 CodeBuddy 通道内：默认优先用 `kimi-k3.2-flash`；前端任务优先用 `minimax-m4`；除非是很大量的简单工作（此时再选用 `hy4.1-flash` 或 `deepseek-v4.1-flash`），否则优先用 `kimi-k3.2-flash`（不与 Antigravity、GPT 通道交叉比较）
- `hy4` 和其他被支配模型只在备用池
- Gemini、Claude、GPT 分别使用自己的额度通道和前沿池
- 官方 GPT 至少保留 20%
- CodeBuddy DeepSeek 优先于官方 DeepSeek API
- Antigravity 账号切换需要用户手动完成

## 命令入口

```text
python cast.py show
python cast.py route show
python cast.py route check
python cast.py route test <通道> [--thinking <思考程度>]
python cast.py run <场景> <目录> <任务> --channel <通道> --thinking <思考程度>
```

`--thinking` 是新入口，`--effort` 继续兼容原版调用。用户明确指定成员或模型时，用户指定优先。

## 原版机制

继续保留原版的只读提示和事后目录快照检查、干净目录检查、防递归、失败冷却、会话续聊、diff 附加和成员测试。被派出的 Agent 不得继续向下派任务。
