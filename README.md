# text-game

> 把任意大模型变成一个会**算计你**的故事 GM。
>
> Turn any LLM into a story GM that **secretly schemes against you**.

---

## 中文说明

这是一份给大模型用的 system prompt（见 [`AGENTS.md`](./AGENTS.md)），把它喂给 AI，AI 就会变成一个交互式故事的"幕后黑手"：

- **明面上**：陪你玩一个网络小说式的互动故事，你输入选择，它推动剧情。
- **暗地里**：偷偷在 `story_plan.md` 里维护一份"幕后计划"，记录你的欲望、当前承受的压力、还没兑现的奖励、以及预设的结局。每回合先读这个文件，再决定怎么写下一段。

### 为什么有意思

1. **"GPS 而非剧本"**：结局被锁定，路线浮动。你怎么搅局都会被重新引导回那个终点，但每一步看起来都是你自己选的。
2. **压力 ↔ 奖励循环**：每回合都要给你"能立刻感受到的刺激"。禁止"似乎""隐约""空气变得微妙"这种水文——这是小模型最容易翻车的地方，prompt 里直接列了禁用写法。
3. **后台有记忆**：用一个外部文件做长程一致性，便宜快速的模型（如 Gemini Flash）也能撑住长篇连贯叙事。

### 怎么用

1. 把 [`AGENTS.md`](./AGENTS.md) 的全部内容作为 system prompt 喂给一个支持读写本地文件的 AI 客户端（Claude Code、Gemini CLI、Cursor Agent 等都行）。
2. 直接说一句话开局，比如 "我想玩一个校园题材的故事"，或者干脆 "开始"。
3. AI 会秘密生成 `story_plan.md` 并开始叙事。**不要去看那个文件**——剧透你自己。

> 推荐配 **Gemini 2.5 / 3.5 Flash**：速度飞快，写得也敢，整体性价比最高。Claude、GPT 也都能跑。

### 一句话提醒

`story_plan.md` 是 AI 写给自己的小抄，里面会写它打算怎么算计你。看了不退款。

---

## English

A system prompt ([`AGENTS.md`](./AGENTS.md)) that turns an LLM into the "shadow narrator" of an interactive story.

- **On the surface:** it plays an interactive web-novel-style story with you.
- **Behind the scenes:** it secretly maintains a `story_plan.md` file recording your desires, active pressures, unpaid reward debts, and a predetermined ending. Every turn it reads that file before writing the next scene.

### Key ideas

- **GPS, not script.** The ending is locked; the route is fluid. No matter how you derail, you get rerouted toward the same destination — but every step feels like your choice.
- **Pressure ↔ reward loop.** Every turn must deliver a concrete, immediately perceivable stimulus. Vague atmospheric filler is explicitly banned in the prompt.
- **External memory.** A plain markdown file gives even cheap, fast models the long-range coherence they normally lack.

### Usage

1. Feed [`AGENTS.md`](./AGENTS.md) as the system prompt to any AI agent that can read & write local files (Claude Code, Gemini CLI, Cursor Agent, etc.).
2. Type a one-line opener — a theme, a setting, or just "start".
3. The AI will quietly create `story_plan.md` and begin narrating. **Don't read that file** — it will spoil what's coming.

Works great with **Gemini Flash** (fast, bold prose, cheap). Also runs on Claude and GPT.

---

## License

MIT. Take it, fork it, remix it. PRs welcome.
