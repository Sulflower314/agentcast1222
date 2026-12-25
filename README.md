# agentcast1225

`agentcast1225` 参考并改自 GitHub 开源项目 **agentcast（agent-cast）**，保留了原版的多工具接入、ACP 客户端、场景模板和安全护栏，重点补上了**按额度通道划分的帕累托前沿路由**。

**为什么叫 `1225`**：相比之前的 `1222` 版本，这一版正式引入了新发布的 **`Kimi K3.2 Flash`（`kimi-k3.2-flash`）** 和免费升级后的 **`HY4.1 Flash`（`hy4.1-flash`）**，重排了 CodeBuddy 积分前沿，并整理了不同成本口径下的前沿曲线。

---

## 适合谁用

如果你电脑上同时装了好几个 AI 编程 CLI，手里还分散着不同渠道的额度——比如 **Antigravity 的 Gemini / Claude 共享额度、GPT 官方额度 + Sub2API 中转、CodeBuddy 积分、官方 DeepSeek API**——平时想让它们互相出方案、挑毛病、分块写代码、审 diff，又不想每次手动切窗口复制，也不想把贵额度随便花在性价比低的档位上，这个仓库就是按这种用法改的。

如果平时只用网页聊天、本地没装命令行工具，或者想拿它去审来历不明的外部仓库，就不太适合（只读约束靠提示词和事后目录快照检查，不是系统级硬沙箱）。

---

## 相比直接手切或原版，主要改了什么

- **每个额度通道单独算帕累托前沿（Pareto Frontier）**
  各家额度互不相通，CodeBuddy 积分不能抵 GPT 订阅，Antigravity 额度也不能折现成美元。只按全网排名选模型，很容易把贵额度烧在普通任务上。这里先把不同额度拆成独立通道，再在每个通道里筛出「同成本下更强、同能力下更省」的前沿模型；花更多额度却没更强的**被支配模型（Dominated Model）**不进前沿池，只按需放进备用池。
- **工作场景和思考程度拆开控制**
  `plan` / `check` / `work` / `review` / `ask` 只管怎么协作，思考程度（`low` / `medium` / `high` / `xhigh` / `max`）单独决定想多深。简单活不用开高思考，难活也不会被默认档位拖后腿。
- **前沿池优先，挂完再进备用池**
  调度顺序固定：主助手先拆任务 → 选成员和额度通道 → 选场景和思考程度 → 从该通道前沿池挑模型。遇到限流或报错，先切同通道下一个前沿模型；整条前沿池都不可用时，才用备用池。
- **保留原版 `agentcast` 的安全护栏**
  所有外派结果都由主助手回代码核实后再采纳；只读场景事后比对文件快照；派活前检查干净目录；子助手禁止再向下派发；连续失败自动冷却；配置里不存任何密钥。

---

## 前沿是怎么分配的

看下面几张图时只需要记一个概念：**帕累托前沿**就是「成本—能力」图里最靠左上角的那条折线。落在线右下方的模型属于**被支配模型**——花的钱或额度更多，但能力没超过线上更便宜的点。

另外，看成本不能只看每百万 Token 标价。有的模型单价便宜，但思考输出特别长（Token 冗余度高），跑完一道题的实际总花费并不低，所以这里统一用**单任务实际开销**或**平台实测倍率**来画。

### 1. 全局视角：相对 USD 单任务成本

把几条通道的主流模型放到同一把美元尺子下（参考 Artificial Analysis Intelligence Index v5.1 单任务实测成本）：

![相对 USD 单任务成本帕累托前沿](assets/frontier-usd.png)

这张图主要用来对齐全局坐标。因为不同通道的额度不能互换，实际调度不会按一张美元图一刀切，而是进入下面各自的额度通道看局部前沿。

### 2. CodeBuddy 积分倍率

CodeBuddy 按「模型倍率 × Token 用量」扣积分，下面只比较 CodeBuddy 通道内部，不和 Antigravity、GPT 交叉对比：

![CodeBuddy 积分通道帕累托前沿](assets/frontier-codebuddy-credits.png)

- **`kimi-k3.2-flash`（`x0.10`）**：CodeBuddy 内**默认首选**。倍率只有 `kimi-k3.1-pro`（`x0.97`）的约十分之一，综合分已经追平旗舰。
- **`minimax-m4`（`x0.35`）**：**前端任务优先**，界面生成和复杂前端代码表现更稳、输出更紧凑。
- **`hy4.1-flash`（`x0.00` 免费）**：12 月 24 日升级到 HY4.1 Flash 后速度和能力都有提升，排在 DeepSeek Flash 前面，**大批量简单工作优先用它**。
- **`deepseek-v4.1-flash`（`x0.11`）**：输出紧凑、速度快，用于大量简单任务或兜底；CodeBuddy 的 DeepSeek 也优先于官方 DeepSeek API。
- **`hy4std`（`x0.29`）** 只放备用池；`step-5`、`qwen4-max`、`glm-5.4`、`kimi-k3.1-pro`、`kimi-k3` 都在前沿下方，不进前沿池。

### 3. Antigravity（AGY）额度

Antigravity 按 API 价格与消耗权重共享额度，账号切换需要用户自己手动完成。这里把 Gemini 和 Claude 拆成两条独立通道：

![Antigravity 额度双通道前沿](assets/frontier-antigravity-quota.png)

- **`gemini-antigravity`**：前沿池为 `Helium medium` → `Neon medium` → `Neon high` → `Neon xhigh`；`Hydrogen` 和 `Carbon` 全档位放在备用池（同额度下 Neon 整体更占优）。
- **`claude-antigravity`**：前沿池为 `Sonnet 5.5 medium` → `Sonnet 5.5 high` → `Opus 5.5 high`；`Sonnet low` 和 `Opus low / medium` 放在备用池。

### 4. GPT 额度（Sub2API + 官方保留）

GPT 系列同一模型可以通过思考程度（`low → max`）拉开成本和能力梯度：

![GPT 额度通道前沿](assets/frontier-gpt-quota.png)

- **`gpt-sub2api`**（日常主力）：前沿池是 `GPT-6.2 Sol` 全档位 + `GPT-6.3 Astra`（`low / high / xhigh / max`）。`Astra medium` 夹在中间，同能力段用 `Sol max` 更省，冲高直接用 `Astra high`，所以放进备用池。
- **`gpt-official`**（特殊指定）：**官方 GPT 额度至少保留 20%**，日常不动，只留给 `GPT-6.3 Astra max` 攻坚。

### 当前全通道路由表（`routes.json`）

| 通道 | 成员 | 前沿池顺序 | 备用池 | 备注 |
| :--- | :--- | :--- | :--- | :--- |
| `codebuddy-points` | `codebuddy` | `kimi-k3.2-flash` → `minimax-m4` → `hy4.1-flash` → `deepseek-v4.1-flash` | `hy4std` | 默认 Kimi；前端 MiniMax；大量简单活再选 HY4.1 / DeepSeek |
| `gemini-antigravity` | `antigravity` | `Helium med` → `Neon med` → `Neon high` → `Neon xhigh` | `Hydrogen` / `Carbon` | 账号需手动切换 |
| `claude-antigravity` | `antigravity` | `Sonnet 5.5 med` → `Sonnet 5.5 high` → `Opus 5.5 high` | `Sonnet low` / `Opus low, med` | 账号需手动切换 |
| `gpt-sub2api` | `codex-sub2api` | `GPT-6.2 Sol`（全档）→ `GPT-6.3 Astra`（`low/high/xhigh/max`） | `GPT-6.3 Astra med` | GPT 日常通道 |
| `gpt-official` | `codex-official` | `GPT-6.3 Astra max` | 无 | 官方至少保留 20%，仅特殊指定 |
| `deepseek-official` | `dsh` | `deepseek-v4.1-flash` | 无 | 仅特殊指定，优先用 CodeBuddy DeepSeek |

---

## 平时怎么用

不用背命令，按平时说话的方式叫主助手就行：

- “这个方案也让 Gemini 独立出一份”
- “让 GPT 看看我的方案，挑挑漏洞”
- “前端这块交给 CodeBuddy 的 MiniMax 写”
- “让 GPT 审一下刚才未提交的改动”
- “让 GPT 和 Gemini 同时看看这个设计”

用户明确点名成员或模型时，按你说的来，不会自作主张覆盖。

---

## 安装与常用命令

直接把仓库交给助手装：

```text
帮我安装这个 skill：https://github.com/Sulflower314/agentcast1225
```

如果在多个工具里共用，推荐 clone 到 `~/.agents/skills/agentcast1225` 再建软链接，配置（`~/.config/agentcast1225/`）和自定义场景会自动共享：

```bash
git clone --depth 1 https://github.com/Sulflower314/agentcast1225.git ~/.agents/skills/agentcast1225

# Claude Code
mkdir -p ~/.claude/skills && ln -sfn ~/.agents/skills/agentcast1225 ~/.claude/skills/agentcast1225

# Antigravity（如果尚未在 skills.json 里指向 ~/.agents/skills）
mkdir -p ~/.gemini/config/skills && ln -sfn ~/.agents/skills/agentcast1225 ~/.gemini/config/skills/agentcast1225
```

常用路由检查与调用命令（`--thinking` 向下兼容原版 `--effort`）：

```text
python cast.py setup
python cast.py show
python cast.py route show
python cast.py route check
python cast.py route test codebuddy-points --thinking high
python cast.py run ask <目录> <任务> --channel codebuddy-points --thinking medium
```

---

## 工具支持与扩展

只需要 Python 3.9+，没有第三方依赖，内置自动识别 15 个工具（见 [`agents.json`](agents.json)）：

- **直接调 CLI**：Codex、Claude Code、Antigravity、智谱 ZCode、OpenClaw
- **通过 ACP 接入**：Gemini CLI、Grok Build（原 Cursor）、OpenCode、Hermes Agent、pi（`pi-acp`）、DeepSeek Harness、CodeBuddy、Qwen Code、Kimi Code、MiniMax Code

自定义场景放在 `~/.config/agentcast1225/scenes/`，接入自研 Agent 或环境文件见 [`references/extend.md`](references/extend.md)。

---

## 致谢与协议

本项目参考并基于 GitHub 开源项目 **agentcast（agent-cast）** 魔改，底层多工具调用、ACP 客户端与护栏设计均承接自原项目，特此致谢。

采用 [MIT 协议](LICENSE) 开源。
