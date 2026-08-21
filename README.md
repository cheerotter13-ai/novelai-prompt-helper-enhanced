# NovelAI Prompt Helper Enhanced - 提示词增强插件

<div align="center">

**[简体中文](#-简体中文) | [English](#-english)**

适用于 [NovelAI](https://novelai.net) 的强大提示词自动补全与增强脚本。基于 [7akoro/Novelai-Prompt-Helper](https://github.com/7akoro/Novelai-Prompt-Helper) 进行深度架构重构与性能强化。

</div>

---

## 🇨🇳 简体中文

### 🌟 核心特性与 v1.4.0 更新

#### 1. ⚡ 0ms 本地优先即时响应 (Local-First) + 后台 SWR 同步
- **0ms 按键即时候选**：打字输入时完全不等待网络返回，直接从内存中 14 万+ 标签快照中极速匹配并渲染弹窗，体验丝滑无延迟。
- **后台 SWR (Stale-While-Revalidate) 增量同步**：在 0ms 呈现本地候选词的同时，后台异步请求 Danbooru 官方 API。若发现新发布的角色/标签（如 `nihilux` 等最新角色），自动增补至候选列表并持久化保存至 IndexedDB 本地数据库。
- **内存 LRU 查询缓存**：对最近 200 次 API 查询结果在内存中进行 LRU 缓存，回删、重复输入 0 延迟命中。

#### 2. 🔤 智能全拼 / 简拼 / 角色人物联想（以 `/` 触发）
- **触发机制**：在输入框中输入 `/` 即可激活拼音联想模式（如 `/jiewen`、`/jw`、`/jingliu`、`/smw`）。
- **全拼 + 首字母简拼双模支持**：
  - `/jiewen` 或 `/jw` $\rightarrow$ 智能联想出 `kiss 亲吻 47.8k`、`kiss day 接吻之日` 等。
  - `/smw` 或 `/shuangmawei` $\rightarrow$ 智能联想出 `twintails 双马尾`。
  - `/cf` 或 `/changfa` $\rightarrow$ 智能联想出 `long_hair 长发`。
  - `/hs` 或 `/heisi` $\rightarrow$ 智能联想出 `black_thighhighs 黑丝`。
- **300+ 热门二次元角色专属中英文映射**：
  - 内置《崩坏：星穹铁道》、《原神》、《绝区零》、《鸣潮》、《蔚蓝档案》、《明日方舟》等热门角色中英对照库。
  - `/jingliu` $\rightarrow$ 第一项精准命中 `jingliu (honkai: star rail) 镜流 1.3k`
  - `/feixiao` $\rightarrow$ 第一项命中 `feixiao (honkai: star rail) 飞霄`
  - `/liuying` 或 `/firefly` $\rightarrow$ 第一项命中 `firefly (honkai: star rail) 流萤`
  - `/ailian` 或 `/ellen_joe` $\rightarrow$ 第一项命中 `ellen_joe 艾莲·乔`
  - `/ganyu` $\rightarrow$ 第一项命中 `ganyu (genshin impact) 甘雨`
  - `/hutao` $\rightarrow$ 第一项命中 `hu_tao (genshin impact) 胡桃`

#### 3. 🎨 品牌标识与界面定制
- 弹窗顶部右上角包含专属的 **`● Cheerotter`** 状态指示徽标。
- 弹窗内置候选词数量动态调节按钮（`- / 数量 / +`），修改后自动本地持久化。

#### 4. ⌨️ 快捷键与括号权重调整
- 支持基于 AST 语法树的提示词括号与权重调整快捷键。
- 自动格式化逗号与词条间距。

---

### 📥 安装与使用说明

1. 浏览器安装 **Tampermonkey（油猴）** 插件。
2. 点击安装本仓库中的 [`novelai-prompt-helper-enhanced.user.js`](./novelai-prompt-helper-enhanced.user.js)。
3. 打开 [NovelAI 图像生成页面](https://novelai.net/image)。
4. **英文补全**：直接输入英文 Tag（如 `1girl, solo`）即可享受 0ms 补全。
5. **拼音/角色查词**：输入 `/` 后紧接拼音或角色名（如 `/jiewen`、`/jingliu`、`/smw`）进行联想。

---

### 📜 上游致谢与开源声明

- 原项目：[7akoro/Novelai-Prompt-Helper](https://github.com/7akoro/Novelai-Prompt-Helper)
- 原作者：`Takoro`
- 衍生强化：`Cheerotter`
- 开源协议：`MIT`

---

## 🇺🇸 English

### 🌟 Key Features & What's New in v1.4.0

#### 1. ⚡ 0ms Local-First Instant Response + Background SWR Live Sync
- **0ms Instant Feedback (Local-First)**: Suggestions match immediately against the in-memory snapshot of 140,000+ tags without blocking on network latency.
- **Stale-While-Revalidate (SWR) Live Sync**: Concurrently queries Danbooru's official `autocomplete.json` API in the background. Newly discovered tags (e.g., `nihilux_(honkai:_star_rail)`) are dynamically added and persisted into IndexedDB.
- **In-Memory LRU Cache**: Caches the last 200 API queries in memory to eliminate redundant requests.

#### 2. 🔤 Intelligent Pinyin & Character Tag Association (Triggered by `/`)
- **Activation**: Type `/` in the prompt box to trigger Pinyin search mode (e.g., `/jiewen`, `/jw`, `/jingliu`, `/smw`).
- **Full Pinyin & Initials / Acronyms Matching**:
  - `/jiewen` or `/jw` $\rightarrow$ matches `kiss (吻|亲吻|接吻)`, `kiss day`, etc.
  - `/smw` or `/shuangmawei` $\rightarrow$ matches `twintails (双马尾)`
  - `/cf` or `/changfa` $\rightarrow$ matches `long_hair (长发)`
  - `/hs` or `/heisi` $\rightarrow$ matches `black_thighhighs (黑丝)`
- **Built-in Anime Character Name Mapping (300+ characters)**:
  - Supports Honkai: Star Rail, Genshin Impact, ZZZ, Wuthering Waves, Blue Archive, Arknights, etc.
  - `/jingliu` $\rightarrow$ Top 1 match: `jingliu (honkai: star rail) 镜流 1.3k`
  - `/feixiao` $\rightarrow$ Top 1 match: `feixiao (honkai: star rail) 飞霄`
  - `/liuying` or `/firefly` $\rightarrow$ Top 1 match: `firefly (honkai: star rail) 流萤`
  - `/ailian` or `/ellen_joe` $\rightarrow$ Top 1 match: `ellen_joe 艾莲·乔`
  - `/ganyu` $\rightarrow$ Top 1 match: `ganyu (genshin impact) 甘雨`
  - `/hutao` $\rightarrow$ Top 1 match: `hu_tao (genshin impact) 胡桃`

#### 3. 🎨 Custom Branding & UI Controls
- Exclusive **`● Cheerotter`** indicator badge in the popup header.
- In-popup candidate limit controls (`- / count / +`) persisted across sessions.

#### 4. ⌨️ Prompt Weight Shortcuts & Formatting
- AST-based weight adjustments and bracket formatting shortcuts.
- Auto comma normalization and clean spacing.

---

### 📥 Installation & Usage

1. Install the **Tampermonkey** browser extension.
2. Install [`novelai-prompt-helper-enhanced.user.js`](./novelai-prompt-helper-enhanced.user.js).
3. Open [NovelAI Image Generation](https://novelai.net/image).
4. **Standard Tag Autocomplete**: Type English tags (e.g., `1girl, solo`) for instant 0ms suggestions.
5. **Pinyin / Character Search**: Type `/` followed by Pinyin or character name (e.g., `/jiewen`, `/jingliu`, `/smw`).

---

### 📜 Upstream Attribution & License

- Original Project: [7akoro/Novelai-Prompt-Helper](https://github.com/7akoro/Novelai-Prompt-Helper)
- Original Author: `Takoro`
- Enhanced Fork: `Cheerotter`
- License: `MIT`
