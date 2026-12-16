# SuperSmashLike 无尽模式肉鸽化设计方案

> 版本：v1.0（2026-12-16）
> 状态：待主人验收
> 适用范围：SuperSmashLike 工程 `G:\Unity2022Project\SuperSmashLike`
> 关联里程碑：M33（新增，计划外专项；M28/M29 已于 11-29 / 12-02 交付，M30/M31/M32 为后期记录里的手柄对齐 / 训练四轮 / UI 重构专项）
> 编写者：Lucy（DSH 接手）

---

## 0. 文档说明

### 0.1 这份文档是什么

这是一份**可直接照着开工**的技术规格书，覆盖：

- 玩法循环设计（局内怎么玩、局外怎么玩、两层怎么咬合）
- 模块划分与新增文件清单
- 关键类 / 字段 / 方法签名
- 存档数据结构与版本迁移
- UI 流程与复用组件
- 一期 / 二期的实施切分与验收判据

### 0.2 这份文档不是什么

- **不是工程日排期表**（主人未选该档）
- **不是实现代码**（实现阶段再写）
- **不含回放 / 分享码**（主人 2026-12-16 明确：肉鸽模式不需要回放）

### 0.3 已拍板的设计决策（不可自行更改）

| 决策 | 内容 | 拍板时间 |
|---|---|---|
| D1 规模分两期 | 一期轻量（在现有分支图上叠加词条三选一 + 种子随机 + 修 4 个 bug）；二期深度（程序化地图 + 局外 Meta 树 + 商店节点）。每期独立可验收 | 2026-12-16 |
| D2 词条形态混合 | 祝福三选一（Boons，打赢后弹 3 选 1，只选不可叠）+ 被动符文（Runes，局内掉落自动生效、可叠层） | 2026-12-16 |
| D3 局外成长 | 硬币 + 商店：每局结算给硬币，局外商店解锁起始增益 / 词条扩充池 / 新角色 | 2026-12-16 |
| D4 地图生成 | 参数化模板池 + 种子：保留树状分支结构，节点类型/奖励/难度从模板池按种子权重抽，每局不同 | 2026-12-16 |
| D5 文档深度 | 设计方案 + 详细技术规格 | 2026-12-16 |
| D6 不做回放 | 肉鸽模式不需要回放（不含分享码中的回放部分） | 2026-12-16 |


### 0.4 与 12-10 备案口径的逐条对应

12-10 主人在 `G:\OpenCode\ReStart\修复排期表.md`（§2026-12-10 18:37）备案了肉鸽化的原始口径，原文写明「**先记录、之后从头设计制作**」。本表把那些口径与本设计方案逐条对齐，暴露差异点交主人拍板。

| 12-10 备案口径 | 本文档对应 | 状态 |
|---|---|---|
| 局外成长**按角色分别记录**（每角色一份独立档案：等级 / 已解锁祝福 / 局外加成） | §3.5.1 `RoguelikeSave` 是**全局单份**（coins / unlockedBoons / unlockedStartPerks / unlockedFighters） | **差异** —— 未做「按角色分档」 |
| 局外成长**可免费洗点**（重置不损失已解锁内容） | 无洗点入口 | **缺失** —— 未涉及 |
| 局内**三选一升级**（攻击 / 防御 / 机动 / 资源） | §2.3 祝福 Boons 三选一；§3.3 效果指令表覆盖伤害 / 防御 / 机动 / 资源四类 | 已覆盖 |
| **杀戮尖塔式网状**随机路线图导向最终 boss | §2.4 保留现有**树状**分支（D4 拍板：不推翻 `RouteMapPanel` UI）；每 5 波一个 Boss 波 | **差异** —— 树状 vs 网状 |
| **地图随机、祝福随机** | §2.7 种子系统 + §2.4 模板池按种子权重抽；§3.2.1 `RunSeed` 确定性 PRNG | 已覆盖 |
| 需新增数据 `RoguelikeRun` / `CharacterMeta` / `BlessingDef` / `RogueNode` | §3.1 实际命名为 `RunState` / `BoonCatalog`+`BoonDef` / `RuneCatalog`+`RuneDef` / 复用 `BranchMap.BranchNode` + `RoguelikeMapGenerator` | **命名差异** —— `CharacterMeta` 未建（对应上面「按角色档案」） |

**三处待主人拍板的差异点**：

1. **局外档案是否按角色拆分**（对应上表第 1、6 行）：拆了 → 局外加成可按角色分别累积，代价是存档结构变大、商店 UI 要多一层「选角色」；不拆 → 局外成长全局共享，实现简单
2. **是否补免费洗点入口**：在局外商店加「重置该角色加成」按钮；洗点只重置等级 / 点数，**不动已解锁标记**（与 12-10「重置不损失已解锁内容」一致）
3. **路线图树状还是网状**：**建议一期先做树状**（`RouteMapPanel.DrawGraph` 已按二叉分叉画好，扩成网状要改绘制算法）；二期再上「汇合节点 + 网状连线」


---

## 1. 现状盘点（已核对到代码行）

### 1.1 无尽模式当前实现

```
EndlessPanel（难度选择）→ cm.StartEndless(difficulty)
    → BranchMap.BuildEndless(difficulty)      // 固定 5 层，每层 2 选 1
    → RouteMapPanel.Show(Kind.Endless, map, difficulty)
    → 选节点 → cm.StartEndlessNode(map, node)
        → PrepareDuel(fd, node.cpuDifficulty, node.label)
        → ApplySpecialRule(RuleFromReward(node.reward))
        → gameSettings.stockCount = Clamp(EndlessLives, 1, 3)
    → 战斗 → 结算页 → cm.AdvanceAfterMatch()
        → case Endless: EndlessStreak++
           → 若 EndlessMap.IsFinished → BuildEndless(difficulty + streak/5)
           → OpenBranchPanel(1)
```

关键文件与行号：

| 位置 | 内容 |
|---|---|
| `Assets/_Game/Scripts/Competition/BranchMap.cs:284` | `BuildEndless(int startDifficulty)` — 写死 5 层 |
| `Assets/_Game/Scripts/Competition/BranchMap.cs:19-30` | `enum BranchReward` — 9 种奖励类型 |
| `Assets/_Game/Scripts/Competition/BranchMap.cs:32-63` | `class BranchNode` — 节点数据 |
| `Assets/_Game/Scripts/Core/CompetitionManager.cs:1762` | `StartEndlessNode(BranchMap, BranchNode)` |
| `Assets/_Game/Scripts/Core/CompetitionManager.cs:2603` | `BeginEndlessRound()` — **定义了但从未被调用** |
| `Assets/_Game/Scripts/UI/RouteMapPanel.cs:232` | `DrawGraph()` — rowH 已 clamp 到 50..96，为 18 层预留 |
| `Assets/_Game/Scripts/UI/RouteMapPanel.cs:361` | `ApplyReward(BranchNode)` — 奖励分派 |
| `Assets/_Game/Scripts/UI/EndlessPanel.cs:69` | 预览也调 `BuildEndless`（预览与实战同一份静态图） |

### 1.2 已确认的真 bug（一期必修）

**Bug 1 — 无尽「恢复 8% 伤害」完全不生效**

- `CompetitionManager.cs:1798` `ApplyArcadeHeal(float percent)` 写 `_arcadePendingHeal`
- `CompetitionManager.cs:1818` `_arcadePendingHeal` 声明
- **全工程搜索 `_arcadePendingHeal` 只有这 2 处**（1 处赋值 + 1 处声明），**没有任何消费方**
- 闯关模式同样受影响（`RouteMapPanel.cs:368` 调用它）

**Bug 2 — 无尽「+1 命」加到了错误的对象**

- `CompetitionManager.cs:1803` `ApplyArcadeExtraLife` 改的是 `ArcadeLives`（闯关的命数）
- `CompetitionManager.cs:1841` 无尽用的是独立的 `EndlessLives`
- 结果：无尽分支里的「+1 命」奖励**加到了闯关计数器上**

**Bug 3 — 无尽「+600 分」加到了错误的计数器**

- `CompetitionManager.cs:1813` `ApplyArcadeBonusScore` 只加 `ArcadeScore`
- 无尽模式**没有自己的分数体系**（只有 `EndlessStreak` 连胜数）
- 结果：无尽分支的 BonusScore 奖励无效

**Bug 4 — 难度递增断链**

- `CompetitionManager.cs:2603` `BeginEndlessRound()` 里有正确的按轮次算法：
  `diff = Clamp(_endlessDifficulty + (EndlessRound - 1) / 5, 0, 3)`
- 但**无尽模式走的是 `StartEndlessNode`**，难度取自 `node.cpuDifficulty`（地图里的固定值）
- `BeginEndlessRound` **全工程仅在定义处出现，无调用点**
- 结果：面板上写着「每 5 轮提升难度」，实际难度只由地图节点决定

### 1.3 现有可复用资产（已核对）

| 资产 | 位置 | 可怎么用 |
|---|---|---|
| `RowListPanel` | `UI/RowListPanel.cs:49` | `Row.Toggle/Step/Action/Info` + `SetTabs/SetRows/Refresh` — **词条三选一与局外商店的直接载体** |
| `InfoPopup` | `UI/InfoPopup.cs:26` | `Show(title, body, onClosed)` — 词条详情说明弹窗 |
| `TrophyCatalog` | `UI/TrophyCatalog.cs:13`（`TrophyDef`）、`:30`（`TrophyTotals`）、`:76`（类本体）、`:182`（`Evaluate`） | `TrophyDef{id,name,desc,icon,tier,threshold,requireUses,perCharacter,value}`、`TrophyTotals{uses,wins,kills,deaths,maxCombo,damage,chars}`、`Evaluate(def, character, out unlocked, out date)` — 成就系统已有熟练度概念 |
| `CareerPanel` | `UI/CareerPanel.cs:71`（`CharacterAgg` 私有类） | 已有 `CharacterAgg.Proficiency / Level / Kd`，分页 + 滚动 + 卡片体系成熟 — **局外 Meta 树可套它的卡片语言** |
| `MatchHistoryStore` | `Core/MatchHistoryStore.cs:46`（`MaxRecords=50`）、`:150`（`PerModeLimit=30`） | `BuildSummary()`、`RecordsOfMode(mode)`、`Modes()` — 统计维度已够 |
| `ChallengeCatalog` | `Competition/ChallengeCatalog.cs:40` | `ChallengeKind` 8 种 + `ChallengeSpec{id,title,description,stars,kind,cpuDifficulty,thresholdA,thresholdB}` — 难度契约可复用它的数据风格 |
| `CompetitionStore` | `Core/CompetitionStore.cs:17`（类本体）、`:23`（`FilePath`）、`:55`（原子写 `Save()`） | 原子写（.tmp + File.Replace）+ `FilePath = persistentDataPath/supersmashlike/competition.json` — 局外存档的样板 |
| `PlayerMatchStats` | `Core/MatchStats.cs:16` | 已含 `kills/deaths/damageDealt/damageTaken/maxCombo/parryCount/techCount/stocksRemaining/finalDamage`；外层快照 `MatchStatsSnapshot` 在 `:34` |
| `FighterController` 可调字段 | `Character/FighterController.cs`：`gravityScale:114`、`fastFallMultiplier:119`、`jumpBufferTime:120`、`coyoteTime:121`、`debugInvincible:156`、`throwKnockbackScale:160`、`grabHoldDistance:187`、`escapeMashThreshold:189`、`heavyStunDuration:267`（另有 `chargeDamageMultiplier / chargeKnockbackMultiplier / parryWindowFrames / parryStunDuration / shieldBreakStunDuration` 位于同文件 `可调参数` 区块） | **全部可作为词条作用靶点** |
| `FighterData` 可调字段 | `Data/FighterData.cs` | `weight / walkSpeed / runSpeed / airSpeed / jumpForce / doubleJumpForce / jumpCount / airDodgeCount / fallSpeed / fastFallSpeed / shieldMaxHPMultiplier` |
| `AIProfile` | `Character/CPUPlayer.cs:155` | 10 个参数（decisionInterval / attackCooldown / strikeChance / guardChance / evadeChance / chaseChance / flankChance / pressureChance / punishChance / finisherBias）+ `ApplyTuning` 按 `FighterData.AITuning` 乘子 — **词条可以动态调 AI 档位** |
| `MusicId` | `Data/AudioCatalog.cs:36` | 10 个值，**已按舞台分 5 首战斗曲**（BattleArena/Forest/Dungeon/Colosseum/Tower），但**无按血量/连击动态切曲** |

### 1.4 已确认的空白

| 缺口 | 核实方式 | 结论 |
|---|---|---|
| 道具系统 | glob `**/*{Item,Pickup,Collect,Drop}*.cs` | **完全不存在任何运行时脚本**（`MoveListItem.cs` 是招式列表项，无关）。`GameSettings.cs:81-83` 的 `enableItems / itemSpawnInterval / maxItemsOnField` 确认是死字段 |
| 局内增益 / 词条机制 | 全工程无 perk / buff / boon / rune 任何机制 | 需要全新建 |
| 局外货币 / 商店 | `CompetitionSave` 只有 `endlessBestStreak / arcadeBestScore / arcadeBestGrade / completedChallenges` | 需要全新建 |
| 种子 / 可复现 | 全工程无 PRNG 种子机制（`Random.Range` 均为全局无种子） | 需要全新建 |
| 回血接口 | `FighterController.cs:225` `public float CurrentDamage { get; private set; }` — **无 public setter** | 需要新增受控接口 |
| 分屏相机 | `CameraManager.cs:37` 单个 `targetCamera` + `safeFrameRatio` | 无分屏架构（2-4 人同屏需重做相机，见 §7.3） |

---

## 2. 玩法设计

### 2.1 核心循环

```
                        ┌──────────────────────────────────────┐
                        │                                      │
     局外商店 → 局内一层 → 战斗 → 结算 → 三选一祝福 → 下一层
     （硬币）   （分支图）  （规则）  （分数）  （或掉符文）   ↑
                        │                                      │
                        └──── 失败 → 局外结算 → 商店 ──────────┘
```

### 2.2 一局的完整流程（玩家视角）

1. **选人页**：选角色（沿用现有 `CharacterSelectPanel`）
2. **无尽模式页**：选起始难度（沿用 `EndlessPanel`，新增「显示种子 / 输入种子」）
3. **路线图页**：从 2~3 个候选节点中选一个（沿用 `RouteMapPanel`）
4. **战斗**：标准对战，但叠加当前持有的祝福与符文
5. **结算页**：显示本层收益（分数 / 连胜 / 掉落的符文）
6. **祝福选择**：如果本层是「战斗节点」且通关，弹出**三选一祝福**（`RowListPanel`）
7. 回到第 3 步，直到失败或主动结束

### 2.3 祝福（Boons）与符文（Runes）的分工

| | 祝福 Boons | 符文 Runes |
|---|---|---|
| 获得方式 | 打赢战斗后**三选一**（玩家主动挑） | 局内**随机掉落**（自动生效） |
| 可否重复 | **不可叠**（同一祝福只能持有一次） | **可叠层**（如「伤害 +10%」可叠 3 层） |
| 强度 | 强（改变打法） | 弱（数值型小加成） |
| 数量上限 | 每局 8 个 | 每局 12 层 |
| 作用范围 | 全局规则 / 战斗参数 | 战斗参数 |

**为什么这样分**：祝福三选一是「主动决策点」（哈迪斯的核心爽点），符文是「积累的数值感」（降低决策疲劳）。两者节奏互补：每层最多 1 次决策，其余靠掉落。

### 2.4 无尽路线的地图结构

```
第 1 波（固定）           第 2..N 波（模板池抽）        每 5 波
   普通战          →      ┌─ 战斗（普通/精英）          →  Boss 波
                       ├─ 补给（回血 + 加命）
                       ├─ 商店（花硬币买祝福）
                       └─ 休整（纯奖励，无战斗）
```

- **第 1 波固定**：保证开局稳定、可教学
- **每 5 波一个 Boss 波**：`isBoss = true`，难度跳档，奖励翻倍
- **分支宽度**：第 2..4 波 2 选 1，第 5 波起 2~3 选 1（`EndlessPanel.cs:70` 现在写死「每波二选一」的文案要跟着改）
- **层数**：无限（`IsFinished` 判定为真时重建地图继续，与现有 `:3427-3431` 逻辑一致）

### 2.5 难度契约（Ascension）

难度不只是「CPU 档位 +1」，而是**规则变化**。每 5 波抽取 1 条契约：

| 契约 | 效果 | 补偿 |
|---|---|---|
| 禁格挡 | 玩家不能举盾 | 分数 ×1.5 |
| CPU 加速 | CPU 决策间隔 -30% | 分数 ×1.3 |
| 一条命 | 命数制改为 1 条命 | 分数 ×2.0 |
| 伤害减半 | 玩家造成伤害 ×0.5 | 分数 ×1.5 |
| 残血狂化 | 玩家伤害 >100% 时 CPU 全属性 +20% | 分数 ×1.4 |

契约通过 `ChallengeKind` 同风格的纯数据描述，在**开打前**写入 `GameSettings` / `FighterController` 公开字段。

### 2.6 局外成长（硬币 + 商店）

**硬币来源**：
- 每层战斗胜利：`50 × 波次系数`
- 每层首次通关新节点：`+20`
- 每局结束：`剩余命数 × 100 + 分数 / 10`

**商店售卖**（三类）：

| 类别 | 示例 | 价格 | 效果 |
|---|---|---|---|
| 起始增益 | 「开局护盾 +30」 | 200 | 每局开始自动生效 |
| 词条扩充 | 「祝福池 +1（解锁稀有池）」 | 800 | 永久扩充 `BoonPool` |
| 新角色 | 「解锁角色 X」 | 1500+ | 加入可选手列表 |

**商店落点**：`RowListPanel` + `InfoPopup`（已有），新建 `MetaShopPanel`（继承 `CompetitionPanelBase`）。

### 2.7 种子系统

- 种子在**进无尽模式时**生成（可用 `DateTime.Now.Ticks` 或随机 uint），UI 上显示
- 玩家可手动输入种子复现
- 种子决定：地图节点类型、奖励、对手选择、符文掉落、祝福候选池
- **注意**：Unity 的 `Random.Range` 不可播种 → 必须自建确定性 PRNG

---

## 3. 技术方案

### 3.1 新增文件清单

```
Assets/_Game/Scripts/Roguelike/
├── RoguelikeTypes.cs          // 枚举与纯数据（BoonDef / RuneDef / ContractDef / NodeKind）
├── RunSeed.cs                 // 确定性 PRNG
├── RoguelikeMapGenerator.cs   // 模板池 + 种子 → BranchMap
├── RunState.cs                // 单局运行时状态（祝福/符文/硬币/契约/种子）
├── BoonCatalog.cs             // 祝福定义表
├── RuneCatalog.cs             // 符文定义表
├── ContractCatalog.cs         // 难度契约定义表
├── BoonEffectApplier.cs       // 把祝福/符文应用到 FighterController（唯一的副作用入口）
├── RoguelikeStore.cs          // 局外存档（硬币 + 已解锁项）
├── RoguelikePanelBase.cs?     // 不需要，词条三选一用 RowListPanel
Assets/_Game/Scripts/UI/
├── BoonChoicePanel.cs         // 祝福三选一
├── RunePickup.cs              // 符文掉落物（世界坐标 Pickup）
├── MetaShopPanel.cs           // 局外商店
└── RoguelikeRunPanel.cs       // 无尽模式页改造（种子显示/输入）
Assets/_Game/Scripts/Editor/
└── M33RoguelikeVerifyWizard.cs // 无头验证（照 M23ArcadeFixVerifyWizard 样板）
```

### 3.2 核心类型签名

#### 3.2.1 `RunSeed` — 确定性 PRNG

```csharp
namespace SuperSmashLike.Roguelike
{
    /// <summary>确定性伪随机数发生器（xorshift32）。
    /// 【为什么不用 UnityEngine.Random】它不支持播种，且全局状态会被其它系统污染，
    ///   导致同一个种子在不同机器/不同局跑出不同结果。</summary>
    public sealed class RunSeed
    {
        public uint Value { get; private set; }
        public RunSeed(uint seed) { Value = seed == 0 ? 0x9E3779B9u : seed; }

        /// <summary>下一个 uint（xorshift32）</summary>
        public uint NextUInt();

        /// <summary>[0, maxExclusive) 的整数</summary>
        public int Range(int maxExclusive);

        /// <summary>[minInclusive, maxExclusive) 的整数</summary>
        public int Range(int minInclusive, int maxExclusive);

        /// <summary>[0,1) 的浮点</summary>
        public float Value01();

        /// <summary>按权重抽一个下标（weights 可为负 → 按 0 处理）</summary>
        public int WeightedIndex(float[] weights);

        /// <summary>洗牌（Fisher-Yates），返回打乱后的新数组</summary>
        public T[] Shuffle<T>(T[] source);

        /// <summary>派生一条新种子（用于子系统互不干扰）</summary>
        public RunSeed Derive(string tag);
    }
}
```

#### 3.2.2 `RoguelikeTypes.cs` — 枚举与纯数据

```csharp
namespace SuperSmashLike.Roguelike
{
    /// <summary>肉鸽路线的节点类型（决定进入后做什么）</summary>
    public enum RoguelikeNodeKind
    {
        Battle = 0,   // 普通战斗
        Elite,        // 精英战（高难度高收益）
        Rest,         // 休整（纯奖励，无战斗）
        Supply,       // 补给（回血 + 加命）
        Shop,         // 局内商店（花硬币买祝福）
        Boss,         // Boss 波（每 5 波）
    }

    /// <summary>祝福（Boons）：打赢后三选一，不可叠</summary>
    public sealed class BoonDef
    {
        public string id;
        public string name;
        public string description;
        public int tier;              // 1=普通 2=稀有 3=史诗
        public string icon;           // Resources/UI/Boon 下的文件名
        public bool unlockedByShop;   // 是否需要在局外商店解锁才进池

        /// <summary>应用回调：由 BoonEffectApplier 统一解释 effect 字段</summary>
        public string effect;         // 见 §3.3 效果指令表
        public float value;
    }

    /// <summary>符文（Runes）：局内掉落，自动生效，可叠层</summary>
    public sealed class RuneDef
    {
        public string id;
        public string name;
        public string description;
        public string effect;
        public float value;
        public int maxStacks = 5;
        public float dropWeight = 1f;
    }

    /// <summary>难度契约（Ascension）：每 5 波一条，规则变化 + 分数补偿</summary>
    public sealed class ContractDef
    {
        public string id;
        public string name;
        public string description;
        public string effect;
        public float scoreMultiplier = 1f;
        public float weight = 1f;
    }

    /// <summary>节点模板池的一条</summary>
    public sealed class NodeTemplate
    {
        public RoguelikeNodeKind kind;
        public string label;
        public string detail;
        public int difficultyOffset;     // 相对当前波次难度的偏移
        public float[] rewardWeights;    // 奖励类型权重（长度 = BranchReward 种数）
        public float minWave;            // 从第几波开始才可能出现
        public float maxWave;            // 到第几波为止（Infinity = 不限）
        public float weight;             // 被抽中的权重
    }
}
```

#### 3.2.3 `RunState.cs` — 单局运行时状态

```csharp
namespace SuperSmashLike.Roguelike
{
    /// <summary>单局（一次无尽旅程）的全部运行时状态。
    /// 【生命周期】StartEndless 时创建，FinishCompetition 时销毁。
    /// 【注意】这是纯内存状态，不落盘 —— 肉鸽模式不做断点续玩。</summary>
    public sealed class RunState
    {
        public uint Seed;
        public RunSeed Rng;
        public int Wave;                    // 当前波次（1 起）
        public int Lives;                   // 剩余命数
        public int Coins;                   // 本局硬币
        public int Score;                   // 本局分数
        public int Streak;                  // 本局连胜
        public List<string> BoonIds = new();      // 已持有的祝福 id（不可叠）
        public Dictionary<string, int> RuneStacks = new();  // 符文 id → 层数
        public string ActiveContractId = "";      // 当前生效的契约 id
        public List<int> ClearedNodeIds = new();   // 已通关的节点 id

        public const int MaxBoons = 8;
        public const int MaxRuneStacks = 12;

        public bool HasBoon(string id) => BoonIds.Contains(id);
        public int RuneStack(string id) => RuneStacks.TryGetValue(id, out int v) ? v : 0;
    }
}
```

#### 3.2.4 `RoguelikeMapGenerator.cs` — 模板池 + 种子

```csharp
namespace SuperSmashLike.Roguelike
{
    public static class RoguelikeMapGenerator
    {
        /// <summary>生成一波节点（2~3 个），由种子决定类型与奖励</summary>
        public static List<BranchNode> GenerateWave(RunState run, int wave, int baseDifficulty);

        /// <summary>生成整张初始地图（起点 + 前 N 波）</summary>
        public static BranchMap GenerateInitial(RunState run, int baseDifficulty, int initialWaves = 8);

        /// <summary>在现有地图尾部追加一波（无尽模式走完当前图后调用）</summary>
        public static BranchMap AppendWave(BranchMap map, RunState run, int wave, int baseDifficulty);

        /// <summary>默认模板池</summary>
        public static List<NodeTemplate> DefaultTemplates();
    }
}
```

**关键点**：地图**不是一次生成完的**。无尽模式每打完 5 波（或走完当前图）才追加一波，层数随玩家推进增长 —— 这样 `RouteMapPanel.DrawGraph` 的 18 层预留才有意义。

#### 3.2.5 `BoonEffectApplier.cs` — 唯一副作用入口

```csharp
namespace SuperSmashLike.Roguelike
{
    /// <summary>把祝福 / 符文 / 契约应用到实际战斗对象。
    /// 【为什么集中在一个类】FighterController 有十几个可调字段，
    ///   如果散落在各处写，改一处就可能漏一处。这里是唯一的写入点。</summary>
    public static class BoonEffectApplier
    {
        /// <summary>战斗开始时应用（由 MatchManager 在斗士生成后调用）</summary>
        public static void ApplyToFighters(RunState run);

        /// <summary>战斗结束时撤销（避免污染下一场）</summary>
        public static void Revert();

        /// <summary>当前生效的加成快照（UI 显示用）</summary>
        public static Dictionary<string, float> ActiveModifiers { get; }

        /// <summary>祝福效果指令表 —— 见 §3.3</summary>
        private static void ApplyBoon(BoonDef def, RunState run);
        private static void ApplyRune(RuneDef def, int stacks, RunState run);
        private static void ApplyContract(ContractDef def, RunState run);
    }
}
```

### 3.3 效果指令表

所有祝福 / 符文 / 契约统一用 `effect` 字符串 + `value` 表达，**避免为每个词条写一个类**。

| effect 字符串 | 作用点 | 说明 |
|---|---|---|
| `damageMul` | `FighterController` 伤害 | 玩家侧伤害 ×value（只作用于 pid 0，不动 `GameSettings.damageRatio`——它是全局的） |
| `damageTakenMul` | 同上 | 玩家受到伤害 ×value |
| `shieldHpMul` | `ResolveMaxShieldHP` 结果 | 护盾上限 ×value |
| `shieldRegenAdd` | `shieldRegenPerSecond` | 护盾回复 +value /秒 |
| `parryWindowAdd` | `parryWindowFrames` | 盾反窗口 +value 帧 |
| `chargeDamageMul` | `chargeDamageMultiplier` | 蓄力伤害 ×value |
| `gravityMul` | `gravityScale` | 重力 ×value |
| `fastFallMul` | `fastFallMultiplier` | 快落 ×value |
| `moveSpeedMul` | `FighterData.walkSpeed/runSpeed` | 移动速度 ×value（运行时改角色实例字段） |
| `jumpForceMul` | `jumpForce` | 跳跃力 ×value |
| `livesAdd` | `RunState.Lives` / `gameSettings.stockCount` | 命数 +value |
| `healPercent` | `CurrentDamage` | 恢复 value% 伤害（**需新增受控 setter**） |
| `coinMul` | 结算硬币 | 硬币 ×value |
| `scoreMul` | 结算分数 | 分数 ×value |
| `cpuDecisionMul` | `CPUPlayer` 的 `AIProfile.decisionInterval` | CPU 决策间隔 ×value |
| `cpuGuardMul` | `AIProfile.guardChance` | CPU 防御倾向 ×value |
| `cpuPunishMul` | `AIProfile.punishChance` | CPU 抓后摇概率 ×value |
| `disableShield` | 举盾输入拦截 | 玩家不能举盾 |
| `stockToOne` | `gameSettings.stockCount` | 命数改 1 |
| `noDamageHeal` | — | 结算时伤害归零（无伤契约的配套） |

**重要约束**：
- `GameSettings.damageRatio`（`Data/GameSettings.cs:39`）**双方都生效**，不能用来做「只增玩家」→ 玩家侧增伤必须走 `FighterController` 层的乘法
- `CurrentDamage` 是 `private set`（`Character/FighterController.cs:225`）→ **必须新增受控接口**，不能开公共 setter（参考 `Training/TrainingModeController.cs:450-476` 的教训：它用反射绕过，是技术债不是范例）

### 3.4 新增接口（FighterController）

```csharp
// 追加到 Assets/_Game/Scripts/Character/FighterController.cs

/// <summary>受控地降低当前伤害（回血 / 治疗类效果用）。
/// 【为什么不开 public setter】CurrentDamage 与击飞速度计算有不变式耦合，
///   外部随手写会破坏「伤害越高越容易被打飞」的手感。
/// 【规则】不允许降到负数；返回值 = 实际恢复量。</summary>
public float ReduceCurrentDamage(float amount);

/// <summary>受控地提高当前伤害（惩罚类效果用，如「残血狂化」的加深）</summary>
public float IncreaseCurrentDamage(float amount);
```

### 3.5 存档结构

#### 3.5.1 局外存档 `roguelike.json`

新建 `RoguelikeStore`，**完全照抄 `CompetitionStore` 的原子写模式**（`.tmp` + `File.Replace`）：

```csharp
namespace SuperSmashLike.Roguelike
{
    [System.Serializable]
    public class RoguelikeSave
    {
        public int version = 1;
        public int coins;                              // 累计硬币
        public List<string> unlockedBoons = new();    // 局外解锁的祝福 id
        public List<string> unlockedStartPerks = new();// 局外解锁的起始增益 id
        public List<string> unlockedFighters = new();  // 局外解锁的角色名
        public int bestWave;                           // 历史最高波次
        public int bestScore;                          // 历史最高分
        public int totalRuns;                          // 总局数
        public int totalWins;                          // 总胜场（通关 Boss 波数 >= 5）
        public string lastSeed = "";                   // 上次种子（便于复现）
    }

    public static class RoguelikeStore
    {
        public static RoguelikeSave Data { get; private set; } = new RoguelikeSave();
        public static bool Loaded { get; private set; }
        public static event System.Action OnChanged;

        public static string FilePath { get; } =
            System.IO.Path.Combine(
                UnityEngine.Application.persistentDataPath, "supersmashlike", "roguelike.json");

        public static void Load();
        public static void Save();

        public static void AddCoins(int amount);
        public static bool Unlock(string id);          // 已解锁返回 false
        public static bool IsUnlocked(string id);
    }
}
```

#### 3.5.2 复用 `CompetitionSave` 的部分

`CompetitionSave`（`Competition/CompetitionTypes.cs:144`）**保持不变**，只追加两个字段用于肉鸽纪录：

```csharp
public class CompetitionSave
{
    public int version = 1;
    public int endlessBestStreak;
    public int arcadeBestScore;
    public string arcadeBestGrade = "";
    public List<string> completedChallenges = new List<string>();

    // 【M33 新增】肉鸽模式纪录
    public int roguelikeBestWave = 0;
    public int roguelikeBestScore = 0;
    public string roguelikeLastSeed = "";
}
```

**为什么单独建 `roguelike.json` 而不是全塞进 `CompetitionSave`**：肉鸽存档结构（解锁列表）会比赛事存档频繁变动，混在一起会让 `CompetitionStore` 的版本迁移变复杂。

### 3.6 一期必修的 4 个 bug — 具体改法

#### Bug 1 — 回血不生效

**根因**：`ApplyArcadeHeal` 写入 `_arcadePendingHeal`，无消费方。

**改法**：
1. 新增 `CompetitionManager.ApplyPendingHealToFighters()`：在**战斗开始后**（斗士已生成）把待恢复量应用给人类
2. 调用点：`Managers/MatchManager.cs:1353`（`ApplyPendingModifiersToFighters()` 之后、`StartMatch()` 之前）；赛事重开路径对应 `:192`
3. 应用完清零 `_arcadePendingHeal`
4. 回血目标 = `FighterController.ReduceCurrentDamage(currentDamage * percent / 100f)`

**注意（关键时序）**：战斗开场顺序是
`FighterSpawnService.SpawnForCurrentMatch()` → `ResetMatchData()`（内部 `ResetForMatch` 把 `CurrentDamage` 归零，`FighterController.cs:2077`）→ `ApplyPendingModifiersToFighters()` → `StartMatch()`。
所以回血**必须排在 `ResetMatchData()` 之后**，否则刚恢复的伤害会被同场的归零操作抹掉；
同时必须在斗士生成之后，否则 `FighterController` 尚未存在 → NRE。
另外 `Respawn()`（`FighterController.cs:2214`）也会把 `CurrentDamage` 清零 —— 肉鸽模式的「跨波次保留伤害」属于额外设计，一期不做。

#### Bug 2 — 无尽「+1 命」加错对象

**改法**：新增**模式无关**的奖励入口，让 `RouteMapPanel.ApplyReward` 按当前模式分派：

```csharp
// CompetitionManager 新增
/// <summary>按当前模式加命（闯关加 ArcadeLives，无尽加 EndlessLives）</summary>
public void ApplyRewardExtraLife(int count)
{
    if (Mode == CompetitionMode.Endless)
        SetEndlessLives(EndlessLives + count);
    else
        ApplyArcadeExtraLife(count);
}
```

`RouteMapPanel.ApplyReward`（方法签名在 `UI/RouteMapPanel.cs:361`，switch 体从 `:366` 起）改为调 `cm.ApplyRewardExtraLife(...)`。

**顺带**：`StartEndlessNode` 里 `stockCount = Clamp(EndlessLives, 1, 3)` —— 上限 3 会让「+1 命」在 3 命时无效。要么把上限提到 5（但 `stockCount` 语义是命数制条数），**建议**保留上限 3 但把无尽命数改为「允许到 4」（`SetEndlessLives` 上限已是 9，但 `gameSettings.stockCount` 被 clamp 到 3）→ 需同步放开 clamp 上限为 `Mathf.Clamp(EndlessLives, 1, 5)`。

#### Bug 3 — 无尽「+600 分」加错计数器

**改法**：给无尽加自己的分数：

```csharp
// CompetitionManager 新增
public int EndlessScore { get; private set; } = 0;

/// <summary>按当前模式加分</summary>
public void ApplyRewardBonusScore(int amount)
{
    if (Mode == CompetitionMode.Endless) EndlessScore += Mathf.Max(0, amount);
    else ApplyArcadeBonusScore(amount);
}
```

结算时（`FinishCompetition`）把 `EndlessScore` 写入 `RoguelikeSave.bestScore` / `CompetitionSave.roguelikeBestScore`。

#### Bug 4 — 难度递增断链

**改法**：改 `StartEndlessNode`（`CompetitionManager.cs:1762`），难度改成**波次算法**而非地图固定值：

```csharp
// 【M33·修复】难度按波次计算，而不是用地图节点里的固定值。
// 【为什么】BeginEndlessRound 里已有的算法从来没被调用，
//   导致面板上写着"每 5 轮提升难度"实际不生效。
int diff = Mathf.Clamp(_endlessDifficulty + (EndlessRound - 1) / 5, 0, 3);
// 精英 / Boss 节点再在此基础上 +1
// 【注意】BranchNode 目前【没有 kind 字段】（只有 reward / cpuDifficulty / isBoss / isTimed），
//   所以一期只能按 isBoss 与 reward==Elite 判断；二期做程序化地图时再给 BranchNode 加 kind。
if (node.isBoss) diff = Mathf.Clamp(diff + 1, 0, 3);
```

`BeginEndlessRound` 改造为**调用 `StartEndlessNode`**（避免两套逻辑），或者标记为 `[Obsolete]` 删除。

**注意**：`EndlessRound` 在 `StartEndlessNode` 里被设为 `node.row + 1`（`:1767`）。改成按**实际推进波次**累加（`EndlessRound = run.Wave`），否则地图重建后波次会跳回 1。

**波次不一致的连带影响**：`AdvanceAfterMatch` 的 `case CompetitionMode.Endless`（`CompetitionManager.cs:3422-3441`）在 `EndlessMap.IsFinished` 时用 `BranchMap.BuildEndless(_endlessDifficulty + EndlessStreak / 5)` 重建地图 —— 难度档位走的是「连胜数 / 5」，与波次算法是两套口径。修 Bug 4 时必须统一为同一口径，否则会出现「地图重建后难度突然跳档」。

### 3.7 UI 流程

#### 3.7.1 祝福三选一 `BoonChoicePanel`

复用 `RowListPanel`：

```csharp
public class BoonChoicePanel : MonoBehaviour
{
    public static void Show(RunState run, List<BoonDef> candidates, Action<string> onPick);

    // 内部用 RowListPanel.Row.Action(label, () => onPick(boon.id))
    // 顶部显示当前持有：祝福列表 + 符文层数
    // 键盘 / 手柄：上下选择 + 确认（RowListPanel 自带 UINavigator）
}
```

**交互**：3 张卡片横排（复用 `RouteMapPanel` 的候选按钮样式），或用 `RowListPanel` 的行式三行。**建议行式**（工程已有 `TrainingMenuPanel` 用法，改动最小）。

#### 3.7.2 局内商店节点

点进 Shop 节点 → 商店面板（`RowListPanel` + `InfoPopup`）：
- 顶部：本局硬币数
- 列表：可购买的祝福（价格 / 效果说明 / 是否已买）
- 点击 → 扣币 → 加祝福 → 刷新

#### 3.7.3 局外商店 `MetaShopPanel`

继承 `CompetitionPanelBase`（已有导航/高亮/返回体系）：
- Tab 1：起始增益
- Tab 2：祝福池扩充
- Tab 3：角色解锁
- 顶部显示硬币余额（`RoguelikeStore.Data.coins`）

#### 3.7.4 种子 UI

`EndlessPanel` 增加：
- 一个「种子」文本行（显示 `run.Seed`，可复制）
- 一个「输入种子」输入框（或用 `InfoPopup` + 简单文本输入）
- 文案「每波二选一」改为动态（按实际分支数）

### 3.8 局外解锁如何影响局内

| 解锁项 | 影响方式 |
|---|---|
| 起始增益 | `RunState` 创建时预置祝福（如「开局护盾 +30」→ 直接设 `Lives` 或开局 `ReduceCurrentDamage`） |
| 祝福池扩充 | `BoonCatalog.PoolFor(run)` 过滤掉 `unlockedByShop && !RoguelikeStore.IsUnlocked(id)` 的祝福 |
| 角色解锁 | `GameSettings.selectableFighters` 加入被解锁的角色（`FighterData` 是 ScriptableObject，运行时改列表即可） |

---

## 4. 一期实施清单（轻量）

**目标**：在现有分支图上叠加词条三选一 + 种子随机 + 修 4 个 bug。不做局外商店，不做完整程序化地图（但**分支图的节点类型/奖励/对手必须受种子控制**，否则「同种子复现」无法验收 —— 见 1.11）。

| 序号 | 任务 | 交付判据 |
|---|---|---|
| 1.1 | 修 Bug 1（回血生效） | 无尽模式选「恢复 8% 伤害」分支，战斗开始后玩家 `CurrentDamage` 下降 8%（相对开打瞬间的值），结算页显示剩余伤害 |
| 1.2 | 修 Bug 2（+1 命生效） | 无尽模式选「+1 命」分支后，下一场 `gameSettings.stockCount` 相应 +1（上限放宽到 5） |
| 1.3 | 修 Bug 3（+600 分生效） | 无尽模式选「+600 分」分支后，结算页分数 +600 |
| 1.4 | 修 Bug 4（难度递增生效） | 无尽第 6 波的 CPU 档位比第 1 波高至少 1 档（无头验证脚本读 `gameSettings.cpuDifficulty`） |
| 1.5 | `RunSeed` 确定性 PRNG | 无头验证：同种子两次调用产出相同序列；不同种子序列不同 |
| 1.6 | `BoonCatalog` + `RuneCatalog` 数据表 | 至少 12 个祝福 + 10 个符文，各带 id/name/description/effect/value |
| 1.7 | `BoonEffectApplier` 生效链 | 无头验证：应用「伤害 +20%」后，玩家打 CPU 的实际扣血比对照局高约 20% |
| 1.8 | `FighterController.ReduceCurrentDamage` / `IncreaseCurrentDamage` | 反射验证 + 训练模式摆位伤害不回归 |
| 1.9 | 祝福三选一面板 | 打赢后弹出，选中的祝福在下一场生效；同一祝福不重复出现在候选池 |
| 1.10 | 符文掉落 | 战斗中有概率掉符文，拾取后自动生效并显示层数 |
| 1.11 | 种子生成与显示 + 分支图受种子控制 | `EndlessPanel` 显示种子；同种子重开 → 分支图节点类型、奖励、对手选择**完全一致**（故 `RoguelikeMapGenerator` 与 `BranchMap.BuildEndless` 的种子版**提前到一期**，§5 的 2.1 只做「模板池化」的扩展） |
| 1.12 | 无头验证脚本 `M33RoguelikeVerifyWizard` | 一次批处理跑完 1.1~1.11 的全部断言，全绿 |

**一期的 UI 改动清单**：
- `EndlessPanel.cs`：加种子行、改「每波二选一」文案
- `RouteMapPanel.cs`：`ApplyReward` 改为模式无关分派
- 新增 `BoonChoicePanel.cs`
- 新增 `RunePickup.cs`（符文拾取物）、`RoguelikeRunPanel.cs`（无尽模式页的种子显示/输入）

---

## 5. 二期实施清单（深度）

**目标**：程序化地图 + 局外 Meta 树 + 局内商店节点 + 完整局外成长。

| 序号 | 任务 | 交付判据 |
|---|---|---|
| 2.1 | `RoguelikeMapGenerator` 模板池 | 同种子生成同图；不同种子生成不同图；每 5 波必出 Boss |
| 2.2 | 无尽层数无限化 | 打到第 20 波时 `RouteMapPanel` 仍能正常绘制（rowH clamp 生效，图不重叠） |
| 2.3 | 局内商店节点 | Shop 节点可花硬币买祝福，扣币正确，余额不足时有提示 |
| 2.4 | `RoguelikeStore` 局外存档 | 退出游戏重进，硬币与解锁项保留；存档文件在 `persistentDataPath/supersmashlike/roguelike.json` |
| 2.5 | `MetaShopPanel` 局外商店 | 可用硬币解锁起始增益 / 祝福池扩充 / 角色 |
| 2.6 | 难度契约 | 第 5 波起随机出现契约，契约效果生效，分数补偿正确 |
| 2.7 | 局内道具系统 | `GameSettings.enableItems` 打开后场上真的刷道具（当前是死字段） |
| 2.8 | 成就接入新玩法 | `TrophyCatalog` 加「局外成就」分类：无尽 10 波通关、单局零伤、种子复现通关 |
| 2.9 | 局外统计深化 | `MatchHistoryPanel` 增加：按模式胜率、最高波次、平均波次 |
| 2.10 | 动态 BGM | 低血量 / 连击数分档切曲（`AudioManager` 现只有按状态 + 按舞台映射） |
| 2.11 | 新手引导 | 首局进入时提示格挡 / 蓄力 / 技 |
| 2.12 | 新角色解锁 | 局外商店解锁的新角色进入选人列表（**瓶颈是美术资源，不是代码**） |

---

## 6. 风险与注意事项

### 6.1 高风险项

| 风险 | 说明 | 对策 |
|---|---|---|
| **词条污染下一场战斗** | `FighterController` 的字段是实例字段，但如果通过 ScriptableObject 资产改就会永久污染 | 只改**运行时实例**字段，绝不碰 `FighterData` / `AttackData` 资产（参考 `FighterController.cs:1667` `CloneAttackData` 深拷贝的既有纪律） |
| **既有代码已经在污染 `FighterData` 资产** | `CompetitionManager.ApplyPendingModifiersToFighters`（`:2713-2714`）直接写 `f.fighterData.walkSpeed *= _pendingSpeedMul;` —— `fighterData` 是共享的 ScriptableObject 资产，**实例销毁后倍率仍然留在资产里**，下一局再叠加 | 肉鸽的 `moveSpeedMul` **不要照抄这一行**。要么给 `FighterController` 加实例级速度乘子字段，要么在生成斗士时克隆一份 `FighterData`。这是既有技术债，一期至少做到「肉鸽不加剧」 |
| **祝福效果与特殊规则冲突** | `ApplySpecialRule`（`CompetitionManager.cs:2655`）会写 `_pendingGravityMul/_pendingScaleMul/_pendingSpeedMul`（声明在 `:2683-2685`），随后由 `ApplyPendingModifiersToFighters`（`:2688`）一次性乘到斗士身上并清零 | 词条应用时机必须在 `ApplyPendingModifiersToFighters` **之后**，或让两者用**乘法叠加**而非赋值 |
| **`GameSettings.damageRatio` 是全局的** | 用它做「只增玩家」会让 CPU 也变强 | 玩家侧增伤走 `BoonEffectApplier` 的实例级乘法 |
| **`CurrentDamage` 无 setter** | 回血类效果需要新接口 | 加 `ReduceCurrentDamage` / `IncreaseCurrentDamage` 受控方法，**不开 public setter** |
| **种子无法真正复现** | 若某个系统用了全局 `Random.Range`（对手选择、符文掉落），同种子仍会不同 | 所有肉鸽相关随机**必须**走 `RunSeed`；`StartEndlessNode`（`:1770`）与 `BeginEndlessRound`（`:2609`）里各有一处 `Random.Range(0, pool.Count)`，两处都要改 |
| **回血被开局归零覆盖** | 开场顺序里 `ResetMatchData()` 会调 `ResetForMatch` 把 `CurrentDamage` 清零 | 回血必须在 `ResetMatchData()` **之后**施加（详见 §3.6 Bug 1 的时序说明） |

### 6.2 中风险项

| 风险 | 说明 | 对策 |
|---|---|---|
| 地图层数过多 UI 挤 | `DrawGraph` 的 rowH 下限 50，18 层时图高 900 > 可用 560 | 已有的 clamp 就是为此准备的；层数 > 15 时考虑只画「当前波次 ±3 波」的窗口 |
| `RouteMapPanel` 硬编码 2 选 1 | `:191` `totalW = _choices.Count * 520f` 已按数量算，但文案写死「每波二选一」 | 文案改为动态 |
| 祝福池随解锁变大 | 三选一可能出现大量重复 | 用 `RunSeed.Shuffle` 后取前 3 个未持有的 |
| 词条数量爆炸 | 8 祝福 + 12 符文层 = 20 个效果同时生效 | 一期限制祝福 8 / 符文 12；二期视手感调整 |

### 6.3 低风险项

- `TrophyCatalog` / `CareerPanel` / `MatchHistoryStore` 的数据结构已足够支撑二期扩展，主要工作是加数据与加 Tab，不涉及架构改动
- `CompetitionStore` / `SettingsStore` / `MatchHistoryStore` 三者的原子写模式完全一致，新存档直接照抄

---

## 7. 明确不做的内容

### 7.1 回放与分享码（主人 2026-12-16 明确排除）

- 不做肉鸽模式的回放录制 / 播放
- 不做基于回放的分享码
- **保留**：现有 `ReplayPanel` 与普通对战回放功能不动（不是本次范围）

### 7.2 网络联机对战

- 工程无网络层（无 Netcode / 无回滚同步）
- 真人联机 = 重写战斗同步，与「毕设已交付」的定位冲突
- **不做**

### 7.3 2-4 人同屏分屏

- `CameraManager` 是单相机架构（`CameraManager.cs:37`），分屏需重做相机
- `GameManager.slotKinds` 支持 4 槽，但当前赛事都是 1 人 + CPU
- **排在二期之后，且需先确认是不是真需求**

### 7.4 真正的自由地图生成

- §4 的 1.1~1.12 一期范围里的「模板池 + 种子」已能覆盖 80% 观感
- 真正的自由生成需要关卡语义校验（地形 / 出生点 / 高低差），成本陡增、收益递减
- **不做**

---

## 8. 验收清单（一期）

跑完 `M33RoguelikeVerifyWizard` 后，逐条人工确认：

- [ ] 无尽模式选「恢复伤害」分支，战斗开始后玩家伤害确实降低
- [ ] 无尽模式选「+1 命」分支，下一场命数确实 +1
- [ ] 无尽模式选「+600 分」分支，结算分数确实 +600
- [ ] 无尽第 6 波 CPU 档位比第 1 波高
- [ ] 同一种子连续开两局，地图节点类型与奖励完全一致
- [ ] 打赢后弹出三选一，选中的祝福在下一场真实生效
- [ ] 同一祝福不会重复出现在候选池
- [ ] 符文掉落可拾取，层数正确显示
- [ ] 普通对战模式（不涉及肉鸽）行为**零变化**
- [ ] 闯关模式（Arcade）行为**零变化**（除 §3.6 Bug 2 / Bug 3 的模式无关分派改动外）
- [ ] 训练模式不回归（`CurrentDamage` 新接口不破坏摆位伤害）

---

## 9. 附录

### 9.1 涉及文件总表

**新增**（10 个脚本 + 1 个编辑器脚本）：

```
Assets/_Game/Scripts/Roguelike/RoguelikeTypes.cs
Assets/_Game/Scripts/Roguelike/RunSeed.cs
Assets/_Game/Scripts/Roguelike/RoguelikeMapGenerator.cs
Assets/_Game/Scripts/Roguelike/RunState.cs
Assets/_Game/Scripts/Roguelike/BoonCatalog.cs
Assets/_Game/Scripts/Roguelike/RuneCatalog.cs
Assets/_Game/Scripts/Roguelike/ContractCatalog.cs
Assets/_Game/Scripts/Roguelike/BoonEffectApplier.cs
Assets/_Game/Scripts/Roguelike/RoguelikeStore.cs
Assets/_Game/Scripts/UI/BoonChoicePanel.cs
Assets/_Game/Scripts/UI/MetaShopPanel.cs
Assets/_Game/Scripts/Editor/M33RoguelikeVerifyWizard.cs
```

**修改**：

```
Assets/_Game/Scripts/Character/FighterController.cs      // +ReduceCurrentDamage / +IncreaseCurrentDamage
Assets/_Game/Scripts/Core/CompetitionManager.cs           // +4 个奖励分派入口、难度递增修复、EndlessScore
Assets/_Game/Scripts/Competition/CompetitionTypes.cs      // CompetitionSave +3 字段
Assets/_Game/Scripts/UI/RouteMapPanel.cs                  // ApplyReward 改模式无关
Assets/_Game/Scripts/UI/EndlessPanel.cs                   // +种子行、改文案
```

### 9.2 关键代码位置索引（核对于 2026-12-16）

| 主题 | 文件:行 |
|---|---|
| 无尽模式入口 | `Core/CompetitionManager.cs:1825` `StartEndless` |
| 无尽节点开打 | `Core/CompetitionManager.cs:1762` `StartEndlessNode` |
| 未被调用的难度算法 | `Core/CompetitionManager.cs:2603` `BeginEndlessRound` |
| 无尽推进逻辑 | `Core/CompetitionManager.cs:3422-3441` `case CompetitionMode.Endless` |
| 奖励入口（无消费方） | `Core/CompetitionManager.cs:1798-1818` |
| 特殊规则应用 | `Core/CompetitionManager.cs:2655` `ApplySpecialRule` |
| 特殊规则落地到斗士 | `Core/CompetitionManager.cs:2688` `ApplyPendingModifiersToFighters` |
| 无尽地图构建 | `Competition/BranchMap.cs:284` `BuildEndless` |
| 奖励枚举 | `Competition/BranchMap.cs:19-30` |
| 节点数据结构 | `Competition/BranchMap.cs:32-63` |
| 路线图绘制 | `UI/RouteMapPanel.cs:232` `DrawGraph` |
| 奖励分派 | `UI/RouteMapPanel.cs:361` `ApplyReward` |
| 受击主流程 | `Character/FighterController.cs:1694` `ApplyDamage` |
| 伤害累加 | `Character/FighterController.cs:1747-1749` |
| CurrentDamage 定义 | `Character/FighterController.cs:225` |
| 蓄力改数值的安全范式 | `Character/FighterController.cs:1661` `ReleaseCharge` |
| AI 档位 | `Character/CPUPlayer.cs:155` `AIProfile` / `:323` `Profiles` / `:267` `ApplyTuning` |
| 槽位系统 | `Core/GameManager.cs:63-115` |
| 赛事存档 | `Competition/CompetitionTypes.cs:144` `CompetitionSave` |
| 赛事存档读写 | `Core/CompetitionStore.cs:17`（类）/ `:23`（`FilePath`）/ `:55`（原子写 `Save()`） |
| 设置存档（原子写样板） | `Core/SettingsStore.cs:144`（`Save()`，`.tmp` + `File.Replace`） |
| 对局历史 | `Core/MatchHistoryStore.cs:46`（`MaxRecords`）/ `:150`（`PerModeLimit`） |
| 行式列表组件 | `UI/RowListPanel.cs:49` |
| 说明弹窗 | `UI/InfoPopup.cs:26` |
| 奖杯目录 | `UI/TrophyCatalog.cs:13`（`TrophyDef`）/ `:30`（`TrophyTotals`）/ `:182`（`Evaluate`） |
| 生涯页 | `UI/CareerPanel.cs:71`（`CharacterAgg`） |
| 挑战目录 | `Competition/ChallengeCatalog.cs:40` |
| 音频枚举 | `Data/AudioCatalog.cs:36` |
| 道具死字段 | `Data/GameSettings.cs:81-83` |
| 伤害比例（全局） | `Data/GameSettings.cs:39` |
| 战斗开场时序 | `Managers/MatchManager.cs:1346`（生成斗士）→ `:1348`（`ResetMatchData`）→ `:1353`（赛事修饰）→ `:1355`（`StartMatch`） |
| 回血待办应用点（Bug 1 落点） | `Managers/MatchManager.cs:1353` 之后 / `:1355` 之前 |

### 9.3 术语对照

| 中文 | 英文 / 代码名 | 说明 |
|---|---|---|
| 祝福 | Boon | 打赢后三选一，不可叠 |
| 符文 | Rune | 局内掉落，自动生效，可叠层 |
| 难度契约 | Ascension / Contract | 每 5 波一条规则变化 |
| 局外成长 | Meta Progression | 硬币 + 商店解锁 |
| 种子 | Seed | 确定性 PRNG 的初始值 |
| 模板池 | Template Pool | 节点类型的加权候选表 |
