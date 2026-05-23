# text-game

> 一份 prompt，让大模型变成专门给你写**爽文**的幕后黑手。
>
> A prompt that turns any LLM into a shadow narrator who writes **catharsis-driven web-novel-style stories** designed to make you feel powerful.

---

## 中文说明

这是一份给大模型用的 system prompt（见 [`AGENTS.md`](./AGENTS.md)）。它的核心目标只有一个：

**让 AI 写出真正"爽"的故事。**

打脸、反杀、抱得美人归、被无视的人突然回头看你——这些网络爽文里让人上瘾的桥段，prompt 里用一套"压力 ↔ 奖励"的机械机制强行保证每隔几回合就给你一次。不是文艺片，不是慢热文学，是**给情绪做按摩**的那种爽文。

### 它怎么做到的

- **明面上**：陪你玩一个互动故事，你输入选择，它推动剧情。
- **暗地里**：偷偷在 `story_plan.md` 里维护一份"幕后计划"，记录你想要什么、现在被什么压着、还有哪些没兑现的奖励、以及一个一定会到达的爽点结局。每回合先读这个文件，再写下一段。

### 为什么爽

1. **"GPS 而非剧本"**：结局被锁定在"主角站上人生巅峰"那一刻，路线浮动。你怎么搅局都会被重新引导回那个爽点，但每一步看起来都是你自己选的。
2. **压力 ↔ 奖励循环是发动机**：压力不是为了折磨你，是为了让兑现奖励的那一刻更爽。Prompt 明确规定连续高压不能超过两回合，第三回合必须出现释放——小胜、敌人吃瘪、资源到账、美人动心、被无视的人开始正视你。
3. **刺激铁律**：每回合必须给你"立刻能感受到的刺激"。禁止"似乎""隐约""空气变得微妙"这种水文——这是小模型最容易翻车的地方，prompt 里直接列了禁用写法。
4. **后台有记忆**：用一个外部文件做长程一致性，便宜快速的模型（如 Gemini Flash）也能撑住长篇连贯叙事。

### 适合谁玩

喜欢看《赘婿》《我的1979》《文豪1978》这类节奏快、爽点密集的网络小说，但又懒得追更、想要"自己当主角"的人。

### 怎么用

1. 把 [`AGENTS.md`](./AGENTS.md) 的全部内容作为 system prompt 喂给一个支持读写本地文件的 AI 客户端（Claude Code、Gemini CLI、Cursor Agent 等都行）。
2. 直接说一句话开局，比如 "我想玩一个校园题材的故事"，或者干脆 "开始"。
3. AI 会秘密生成 `story_plan.md` 并开始叙事。**不要去看那个文件**——剧透你自己。

### 强烈推荐：Gemini 3.5 Flash

实测下来，这个 prompt 跑得最好的模型是 **Gemini 3.5 Flash**：

- **快**：几乎是边读边出字，玩起来像看小说直播，节奏完全不掉。
- **敢写**：文字大胆、不憋着，该打脸打脸、该贴脸贴脸，不会动不动就和稀泥。
- **爽快**：和 prompt 里的"刺激铁律""压力 ↔ 奖励循环"特别合拍，出来的剧情爽点很密。
- **便宜**：长玩也没压力。

Claude、GPT 也能跑，但要么慢、要么写得过于"安全"，整体不如 Flash 上头。

### 一句话提醒

`story_plan.md` 是 AI 写给自己的小抄，里面会写它打算怎么算计你。看了不退款。

---

## English

A system prompt ([`AGENTS.md`](./AGENTS.md)) with one job: **make the AI write power-fantasy stories that actually feel good.**

Think Chinese web-novel catharsis — face-slapping, underdog revenge, getting the girl, watching people who ignored you finally look up. The prompt encodes a strict "pressure ↔ reward" mechanic that *guarantees* a payoff every few turns. It's not literary fiction; it's emotional massage.

### How it works

- **On the surface:** it plays an interactive story with you.
- **Behind the scenes:** it secretly maintains a `story_plan.md` recording your desires, active pressures, unpaid reward debts, and a predetermined "you-win" ending. Every turn it reads that file before writing the next scene.

### Why it works

- **GPS, not script.** The ending is locked at "protagonist standing on top of the world"; the route is fluid. No matter how you derail, you get rerouted toward that payoff — every step feels like your choice.
- **Pressure exists to make rewards land harder.** The prompt forbids more than two consecutive high-pressure turns; turn three *must* contain a release — a small win, an enemy humiliated, resources gained, an admirer melting.
- **No vague filler allowed.** Hedging words ("seems", "somehow", "the air grew strange") are explicitly banned — the place small models usually fail.
- **External memory.** A plain markdown file gives even cheap, fast models the long-range coherence they normally lack.

### Usage

1. Feed [`AGENTS.md`](./AGENTS.md) as the system prompt to any AI agent that can read & write local files (Claude Code, Gemini CLI, Cursor Agent, etc.).
2. Type a one-line opener — a theme, a setting, or just "start".
3. The AI will quietly create `story_plan.md` and begin narrating. **Don't read that file** — it will spoil what's coming.

### Strongly recommended: Gemini 3.5 Flash

In practice, **Gemini 3.5 Flash** is the best model for this prompt:

- **Fast.** It streams text almost as fast as you can read — feels like watching a novel happen live.
- **Bold.** It doesn't hedge or soften. When the prompt calls for a face-slap, it lands the face-slap.
- **Cathartic.** It clicks unusually well with the "stimulus law" and pressure↔reward loop — the payoffs hit hard and often.
- **Cheap.** You can play for hours without thinking about cost.

Claude and GPT also work, but tend to be slower or more "safety-toned" — the stories don't hit as hard.

---

## License

MIT. Take it, fork it, remix it. PRs welcome.
