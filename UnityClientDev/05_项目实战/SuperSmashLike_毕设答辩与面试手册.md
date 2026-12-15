# SuperSmashLike 毕设答辩 + 面试手册

> 版本：2026-12-15（按当前工程代码重新核对后修订；工程 git HEAD `200ed67b`）
> 用途：① 毕业设计答辩陈述与答辩问答；② 求职面试时用这个项目回答「你做过什么」。
> 配套：同目录 `SuperSmashLike_架构与实现汇总.md`（1526 行，2026-12-15 校验版，技术细节全在那份，本文只取「怎么讲」）。
> 所有数字均来自工程实测（2026-12-15）：运行时 140 文件 / 56293 行，编辑器 73 文件 / 24959 行，合计 213 / 81252 行；4 场景 / 41 预制体（Resources 另 18 个特效预制体）/ 197 动画剪辑（174.6MB）/ 6 角色 / 5 舞台 / 6 赛事模式；73 个编辑器向导。

---

## 一、这个项目的一句话标签（先给自己定位）

**「一个数据驱动的 2D 平台格斗游戏引擎内核 + 6 种赛事模式 + 剧情层，用 73 个可重跑的编辑器向导把 8.1 万行代码维护成自洽状态。」**

三个关键词，任何时候都先抛这三个：
1. **数据驱动**：加第 7 个角色不改引擎代码（改 SO 资产 + 跑向导）。
2. **手感来自"动画事件驱动判定"**，不是代码写死的计时器。
3. **工程化**：73 个向导 + 断言式验证，配置可重现。

---

## 二、三档自我介绍（按时间长度背熟）

### 2.1 30 秒版（电梯陈述 / 面试开场）

> 我做了一个类《任天堂明星大乱斗》的 2D 平台格斗游戏，Unity 2022 + C#，一共 8.1 万行代码（运行时 5.6 万 + 编辑器 2.5 万）、6 个角色、5 张舞台、6 种赛事模式。架构分四层：**数据层**用 ScriptableObject 把所有角色数值和 23 个招式做成资产；**战斗内核**用 13 态状态机 + 判定框 + 击飞公式，判定由动画事件驱动；**Core 编排层**管 9 态游戏流程、单场与赛事；外围是 73 个可重跑的编辑器向导和一套运行时 UI。我主要负责架构设计、战斗内核、AI 和工程化工具链。

### 2.2 2 分钟版（面试"讲讲你的项目"）

> 这是一个 2D 平台格斗游戏，玩法对标《大乱斗》：把对手的伤害百分比打上去，然后用强攻击把他击飞出屏幕。
>
> **架构上分四层**：Data 层是 ScriptableObject，每个角色一份 `FighterData`，里面有体重、走速、23 个 `AttackData` 招式槽、皮肤和配色；Character 层是 `FighterController`（2706 行）+ `FighterStateMachine`（13 态）+ `CPUPlayer`（8 态 AI）；Combat 层是 `DamageSystem`（纯静态公式）+ `Hitbox` + `HitboxEventRelay` + `Projectile`；Core 层是 `GameManager` 管 9 态游戏流程、`MatchManager` 管单场、`CompetitionManager` 管赛事，另有回放与生涯存储。
>
> **三个我觉得值得讲的设计**：
>
> 第一，**判定框由动画事件打开**。攻击剪辑上标 `Activate` 事件，动画播到那一帧才开判定框。这样前摇后摇由美术资产的帧决定，改动画节奏不用改代码，而且玩家看到的手挥到哪判定就在哪。
>
> 第二，**AI 不允许碰状态机内部**。`CPUPlayer` 只能调 `FighterController` 的 public 方法，产出"我想打哪一招"，走和玩家完全相同的 `TryAttack` 入口。这样 AI 无法做出玩家做不到的操作，也避免了两台状态机合并后 AI 绕过转换规则造出非法状态。
>
> 第三，**73 个编辑器向导**。6 个角色 × 23 招 × 每招的判定框/动画事件/图标，手工配是几千次点击且不可重现。向导把配置写成代码，可重跑、可断言（跑完打印 OK/FAIL），改完数值重跑就一致。
>
> 现在项目到了交付后期：M0–M27 主线全部完成，M28–M32 后期专项（终验修复、场景瘦身、手柄 UI、UI 重构等）已落地，正在做人工终验和文档沉淀。

### 2.3 5 分钟版（答辩陈述，见 §三）

---

## 三、答辩陈述结构与讲稿

建议 8–10 分钟，11 页 PPT。**每页只讲一个观点**，技术细节留给问答。

### 第 1 页：封面 + 一句话定位

> "我的毕业设计是一个 2D 平台格斗游戏，类《大乱斗》。8.1 万行代码，6 个角色，6 种赛事模式。"

### 第 2 页：选题动机与目标

讲三件事：
1. **为什么选这个题**：平台格斗是"动作游戏里最难做手感"的类型之一——它同时要求精确的帧判定、复杂的角色状态、以及大量数值平衡。做完一个，等于把动作游戏的核心技术栈走了一遍。
2. **技术目标**：不是"做出一个能玩的 demo"，而是"做出一个**可扩展**的框架"——加角色不改引擎代码。
3. **交付目标**：可跑通、可演示、代码可读（给后来者）。

### 第 3 页：整体架构（放那张四层图）

讲四个层次 + 一句话职责：
- Data 层：所有可配置项（角色/招式/舞台/UI 主题）
- Character/Combat：玩法内核
- Core：流程编排（状态机、对局、赛事、存档）
- UI：67 个界面脚本，只发请求不改数据

强调：**依赖是单向的，数据层不反向引用运行时**。

### 第 4 页：战斗内核 —— 从按键到击飞

讲那条链路（配 §10 的时序图）：

```
按键 → InputManager 决策出"哪一招" → TryAttack → 状态机 → Animator
     → 动画事件 Activate → HitboxEventRelay → Hitbox → ApplyDamage
     → 击飞公式 → 硬直 → 命中停/震屏/特效 → UI
```

**这页是全场重点**，要讲清楚两件事：
1. **为什么判定用动画事件驱动**（美术可调、视觉同步、换动画即换手感）。
2. **为什么伤害要先累加再算击飞**（否则最后一击按旧值算，手感偏软）。

### 第 5 页：状态机设计

- 13 态：Idle / Run / Jump / Fall / Attack / Hit / Stun / Knockback / Shield / ShieldStun / Grab / Grabbed / Dead
- **集中式转换规则表** `CanTransitionTo`：非法转换一处拦截
- **两条铁律**：Dead 只能通过 `Initialize` 重生；外部（尤其 AI）禁止直接调 `TransitionTo`

可以讲一个真实 bug：早期 AI 直接改状态导致角色"卡在 Grab 里出不来"，改成只走 public 方法后消失。

### 第 6 页：AI 设计

- 8 态：Idle / Approach / Strike / Retreat / Guard / Evade / Hop / Flank
- **16 字段 Perception 只读结构体**：AI 先"感知"再"决策"再"执行"，三段分离
- 4 档难度（Easy / Normal / Hard / Expert）
- `aiArchetype`：Melee / Ranged 两套接近策略（修过"全员放风筝"的 bug）

强调：**AI 和玩家共用同一个出招入口**，所以 AI 不作弊。

### 第 7 页：赛事系统（体现工程量）

6 种模式：
- 锦标赛：4/8/16 人单败淘汰，自动轮空
- 联赛：单循环圆桌轮转，积分 + 三级 tiebreaker
- 团队赛：2v2，队伍免伤；另有 12-13/12-14 接入的三队赛会制与 BO3 系列赛结算
- 闯关：8 关 + 2 Boss，S/A/B/C 评级，杀戮尖塔式地图
- 无尽：波次递增
- 挑战：8 条独立挑战

讲数据结构的选择：**Unity 的 JsonUtility 不支持 Dictionary，所以全部用 `List<T>`**（这是实际踩过的坑）。

### 第 8 页：数据驱动（这页是"可扩展性"的证明）

- 6 个角色全部是 SO 资产，同一套代码
- 23 个招式槽 + `animIndex` 映射
- 皮肤（模型级替换）vs 配色（材质级替换）的区分
- **结论：加第 7 个角色 = 建一份 FighterData + 跑向导，引擎代码 0 改动**

### 第 9 页：工程化 —— 73 个编辑器向导

- 为什么需要：几千次点击 + 不可重现
- 三层结构：MenuItem → 静态入口（可批处理）→ 核心逻辑（改资产 + 断言）
- 断言式验证：跑完打印 OK/FAIL，`Application.isBatchMode` 下失败退出码 1

举例：`M24RestartProbe` OK 11 / FAIL 0；`M23ArcadeFixVerifyWizard` OK 78 / FAIL 0。

### 第 10 页：踩过的坑（最打动评委的一页）

挑 4 个讲，每个说"现象 → 原因 → 修法"：

1. **`AttackData` 是 class**：蓄力时直接改数据，退出 Play 后 SO 资产被永久污染。→ 改成 `CloneAttackData`。
2. **`OnTriggerEnter2D` 边沿触发**：同一判定框第二段攻击不触发，连段打不出伤害。→ `Activate()` 里 `enabled=false→true` 强制翻转。
3. **命中停用 `WaitForSeconds`**：`timeScale≈0` 时永远等不到，游戏卡死。→ 改 `WaitForSecondsRealtime`，恢复时还原 `BaseTimeScale`。
4. **`animIndex` 全 0**：23 招播同一个动画，看起来"招式没做"。→ 建映射表 + 向导断言。

### 第 11 页：不足与展望（诚实，评委最看重）

- `FighterController` 2706 行，六类职责耦合太重 → 下一步拆分
- 核心算法零单测 → `DamageSystem` / `TournamentBracket` / `LeagueScheduler` 都是无 Unity 依赖的纯逻辑，最适合补 NUnit
- 动画全量打包 174.6 MB（197 个剪辑）→ 改 Addressables
- 局域网联机主动裁剪（方案文档保留）

**收尾一句**："这个项目最大的收获不是做完了一个游戏，而是知道了**怎么让一个 8.1 万行的项目在三个月里保持自洽**——答案是数据驱动 + 可重跑的工具链 + 断言式验证。"

---

## 四、答辩预期问题（高频问答，按可能性排序）

### 4.1 必被问的（准备到能脱口而出）

**Q1：为什么用 2D 物理而不是 3D？**
> 玩法是 2D 平面的（只有 X/Y 轴移动，没有 Z 轴走位），用 Rigidbody2D 性能更好、判定框是 BoxCollider2D 更容易可视化调试。但**视觉是 3D 模型**——用 3D 模型做 2D 玩法，是为了美术资源好找（Mixamo/Synty 都是 3D），且能做透视相机与近景表现。这就是"2.5D"。

**Q2：判定框为什么用 Trigger 而不是碰撞？**
> 判定只需要"知道碰上了"，不需要物理反弹。用 `isTrigger` 的 BoxCollider2D 走 `OnTriggerEnter2D`，避免给攻击加冲量。

**Q3：击飞公式怎么来的？为什么这么设计？**
> `速度 = (base + growth相关项) × (100/体重) × 1.4 + 18`。
> - `+18` 是**保底击飞**：伤害很低时也要有一点位移，否则贴脸轻击看起来没反应。
> - `× 1.4` 是全局手感系数（调这一个数就能整体调"打得多远"）。
> - `× (100/体重)` 让重角色难击飞（Barbarian 120 → 系数 0.83；Mage 75 → 1.33）。
> - growth 项让"伤害越高飞得越远"，这是大乱斗玩法的核心正反馈。

**Q4：硬直时长怎么算？为什么上限是 0.833 秒？**
> 分段线性插值：击飞速度 10~60 → 0.15~0.30 秒；60~165 → 0.30~0.833 秒。
> 上限 0.833 秒是**对齐 `Knockback.anim` 剪辑的时长**——如果硬直比动画长，玩家会看到"动画放完了人还僵着"，操作延迟感很强；如果比动画短，角色会在翻滚中途被拉起来，很怪。

**Q5：状态机为什么自己写，不用 Animator 的状态机？**
> Animator 的状态机是**动画播放**的状态机，不是**游戏逻辑**的状态机。它管不了"现在能不能行动""能不能被打断""能不能取消成必杀"。而且逻辑状态需要被代码读写（AI 感知、UI 显示），放在 Animator 里读起来非常绕。所以逻辑用 C# 状态机，动画由它派生驱动。

**Q6：13 个状态够用吗？为什么没有"死亡动画"状态？**
> Dead 状态在，死亡动画由 Dead 状态触发播放。没有单独"被投掷"状态，因为投掷期间被抓方是 `Grabbed`，落地后转 `Knockback`。

**Q7：为什么 `AttackData` 要克隆？哪些路径克隆？**
> 它是 class，`FighterData` 里的实例是 SO 资产的共享引用。**普通 `TryAttack` 不克隆**，只把引用广播给 Hitbox，运行期不修改字段；只有蓄力要改伤害/击飞倍率时，`TrySpecial` 的蓄力分支和 `ReleaseCharge` 才克隆一份改副本，资产不动。
> 代价是蓄力攻击 new 一次对象（GC），频率很低可接受；普通攻击不产生克隆 GC。如果要极致零 GC，可以预分配 23 个运行期槽位。

**Q8：对象池怎么做的？为什么不直接 Instantiate？**
> 投射物寿命 2 秒、射手连射、场上可能几十个，`Instantiate/Destroy` 每次都有堆分配和 GC。池子把分配前置，之后只有 `SetActive` 切换。用预制体名做 key，`Despawn` 只失活**禁止 Destroy**（否则池会空）。

**Q9：AI 为什么不能用状态机？**
> 因为 AI 用状态机会**绕过转换规则**。玩家的操作要经过 `CanAct()` 检查、要经过 `CanTransitionTo` 校验，AI 如果能直接 `TransitionTo`，就能做出玩家做不到的事（比如 Attack 直接跳 Grab），而且会让"非法状态"的 bug 变得无法复现。现在的设计是 AI 只能调 public 方法，和玩家走同一个入口。

**Q10：性能优化做了什么？有数据吗？**
> 三个：① 对象池（投射物/特效/飘字）；② 每帧零分配（`MatchManager` 用预分配 List 收集存活者，`_aliveScratch.Clear()+Add` 而不是 new）；③ 调试日志的判断写在 `if` 外面避免字符串插值 GC。实测 GC 从 3.77 KB/帧降到 3.53 KB/帧，帧率 583→616 fps。动画内存 72MB→40MB（三级压缩）。

### 4.2 架构类

**Q11：单例会不会太多？10 个单例怎么管？**
> 会，这是真实的技术债之一。10 个单例里只有 `GameManager` / `MatchManager` / `CompetitionManager` / `StageManager` 是"全局唯一资源"，其余（`AudioManager` / `VfxManager` / `ObjectPooler` / `PixelFx*`）是"共享池"，`MobileTouchControls` 是"UI 唯一"。更好的做法是把共享池改成静态服务类或注入，但当前规模下用单例 + `EnsureInstance` 惰性自举是成本最低的方案。**知道问题在哪，比假装没有更重要。**

**Q12：为什么用 `public Action` 字段而不是 `event`？**
> 优点：订阅语法简单，Inspector 可见。代价：外部能 `Invoke` 也能 `= null` 清掉所有订阅。我们用纪律弥补：只有声明者自己 Invoke，退订严格在 `OnDisable`/`OnDestroy` 成对出现。如果重做，我会用 `event` + `EventHandler<T>`，或者用 `UniRx`/`R3`。

**Q13：UI 怎么跟游戏状态同步？**
> `GameManager.SwitchState` 触发 `OnGameStateChanged`，`UIFlowController` 是唯一订阅者，它负责打开/关闭 7 个面板。UI **从不主动推进流程**，只发请求（`StartMatch` / `ContinueFromResult`），由 Core 层决定能不能进。这样 UI 和流程逻辑解耦，加新面板只改 `UIFlowController` 一处。

**Q14：订阅为什么在 `Start` 而不是 `OnEnable`？**
> 因为 `Start` 保证所有 `Awake` 已经执行完，此时其他单例的 `Instance` 一定非空。`OnEnable` 在 `Awake` 之后但**不能保证所有对象的 `Awake` 都跑完了**（尤其场景里有多个对象时顺序不保证），容易出现 `Instance == null` 的 NRE。

**Q15：为什么没有 asmdef？影响是什么？**
> 全部代码在一个 `Assembly-CSharp` 里，改动任何一行都要全量重编译，且编译慢、边界不清（谁都能引用谁）。应该按层拆（Core / Combat / UI / Editor）。**当时没拆是因为频繁加文件时 asmdef 维护成本高，是权衡而非疏忽。**

**Q16：怎么保证数据不改坏？**
> 三层：① 编辑器向导批量改资产时带断言（改完读回来比对）；② `CloneAttackData` 防止运行时污染；③ 验证向导（`M24RestartProbe` / `M23ArcadeFixVerifyWizard`）批量扫描所有角色所有招式，断言 animIndex / hitboxSize / 动画事件数量。

### 4.3 玩法类

**Q17：护盾系统怎么设计的？盾反和破盾的区别？**
> 护盾有 HP（`shieldMaxHP`），按住护盾键开启并随时间恢复。受击扣 HP，扣到 0 → `BreakShield`，3 秒巨大硬直（惩罚）。**盾反**是按下护盾后的前 10 帧内受击，攻击方反而进入 1.2 秒硬直（奖励）。用**帧号**判断（`shieldStartFrame` + `Time.frameCount`）而不是秒，因为 10 帧在不同帧率下宽度必须一致。

**Q18：抓取为什么容易死锁？怎么解决的？**
> 抓取是双向引用（`grabTarget` / `grabber`），如果一方被销毁或状态被强制切换，另一方会悬空。解决：① 抓取期间忽略两人 Collider，投完/挣脱后 `RestoreCollisionAfterThrow(victim, 0.6s)` 恢复；② 攻击键在"正在抓人"时直接丢弃，防止抓取态被攻击打断；③ 被抓方连打挣脱（`escapeMashThreshold = 8`）。
> 2026-12-14 还修了抓取手感：抓取框从过大的 (1.8,1.2) 调到 (0.78,0.86)、保持距离 1.0 调到 0.65、保持高度 0.5，并换用 ChokeLift 中段动画，避免被抓者悬空。

**Q19：受身（Tech）是什么？为什么要有？**
> 被击飞、即将落地时按护盾键，角色会弹起并获得 0.5 秒无敌。这是高手防御手段，也是"深度"的体现——它让"被打飞"不是纯粹的被动，玩家还有操作空间。

**Q20：连段窗口为什么用 `normalizedTime` 不用秒？**
> 不同角色 jab 剪辑长度不同（实测 Rogue 0.339s / Knight 0.400s / Barbarian 0.456s）。用秒会让快角色窗口过宽、慢角色窗口过窄；用归一化时间"剪辑播到 30%~100% 之间可以接下一段"对所有人都一致。

**Q21：锦标赛对阵表怎么生成？轮空怎么处理？**
> 人数向上取到 2 的幂，不足的补 bye。bye 方自动晋级，不生成可打比赛。**踩过一个坑**：双轮空（两个 bye 相遇）会死局，需要递归处理或保证 bye 都落在第一轮。

**Q22：联赛的轮转怎么排？同分怎么排名？**
> 圆桌轮转法排单循环（N 人 N-1 轮，每轮 N/2 场）。胜 3 分、平 1 分、负 0 分。三级 tiebreaker：积分 → 相互胜负 → 总击杀 → 净击杀。

**Q23：闯关地图是怎么表达的？**
> 节点 + 有向边的图（`BranchMap`）。层 = 进度深度，同层节点互斥（选一个就跳过其它）。渲染是自底向上（row=0 在最底），因为玩的时候是从下往上爬。

### 4.4 工程化类

**Q24：73 个向导是怎么组织的？会不会很乱？**
> 三层：`MenuItem` 入口 → 静态方法入口（可被批处理 `-executeMethod` 调用）→ 核心逻辑（加载资产、改字段、`AssetDatabase.SaveAssets`、断言）。按里程碑命名（`M20StoryFlowVerifyWizard` / `M24RestartProbe`），每个向导只做一件事，验证类和构建类分开。

**Q25：怎么保证向导跑完是对的？**
> 断言式：跑完打印 `OK n / FAIL m`。`Application.isBatchMode` 下 FAIL > 0 就 `EditorApplication.Exit(1)`，能被 CI/脚本读到。历史实测 `M24RestartProbe` OK 11 / FAIL 0（2026-11，本次 12-15 未重跑）。

**Q26：为什么 UI 皮肤用运行时自举，不用向导改场景？**
> 历史风险：2026-11 之前用向导打开 `BattleTest.unity` 再保存，Unity 会重新序列化整个场景：**42353 行 → 58198 行，382 → 538 个 GameObject**（嵌套预制体被展开），回归风险不可接受。所以皮肤用运行时自举。当前（2026-12-15 实测）场景经过 M29 瘦身 + UI 抽 Prefab，已是 **25709 行 / 745,976 B / 214 个 GameObject**，并保留 10 个 UI 面板 Prefab。代价仍是编辑器里看不到最终皮肤效果，所以另做了离线预览向导。

**Q27：九宫格边角为什么会踩坑？**
> Synty 素材的 `spriteBorder` 是**原图像素值**，不同素材差 5 倍（30px vs 150px）。直接 Sliced 会让小按钮的边角吃掉整个控件。换算 `pixelsPerUnitMultiplier = border / 期望边角屏幕尺寸`，再加 `ClampBorder`（边角 ≤ 控件短边 × 0.26），**且必须在 layout 算完之后调用**（否则短边是 0）。

### 4.5 知识面类（评委/面试官常扩到这里）

**Q28：Unity 一帧的执行顺序？**
> `FixedUpdate`（物理，0~N 次）→ `Update` → 协程（`yield return null`）→ `LateUpdate` → 渲染 → 帧末（`WaitForEndOfFrame`）。

**Q29：`Time.deltaTime` 和 `Time.unscaledDeltaTime` 的区别？**
> `deltaTime` 受 `timeScale` 影响，`unscaledDeltaTime` 不受。暂停（`timeScale=0`）时 `deltaTime` 为 0，UI 动画和选人页模型旋转必须用 `unscaledDeltaTime` 才能继续动。

**Q30：`WaitForSeconds` 和 `WaitForSecondsRealtime` 的区别？**
> 前者受 `timeScale` 影响。命中停时 `timeScale≈0`，用 `WaitForSeconds` 会永久等不到 → 游戏卡死。必须用 `WaitForSecondsRealtime`。

**Q31：`OnTriggerEnter2D` 和 `OnCollisionEnter2D` 的区别？**
> Trigger 只检测重叠不产生物理响应（`isTrigger=true`）；Collision 会产生物理反弹。判定框用 Trigger，角色和地面用 Collision。

**Q32：Unity 的 `== null` 为什么和 C# 不一样？**
> Unity 重载了 `==` 运算符，能识别"对象已被 `Destroy` 但引用还在"的"伪 null"。所以 Unity 对象判空必须用 `if (obj == null)`，不能用 `?.` 或 `is null`。

**Q33：为什么协程不能在 `OnDisable` 后继续？**
> `MonoBehaviour` 被禁用或销毁后，它启动的协程会自动停止。所以"延迟重生"这类协程要确保宿主还在。

**Q34：ScriptableObject 和 Prefab 的区别？什么时候用哪个？**
> SO 是**数据资产**（不参与场景、无 Transform、能存引用），适合配置表；Prefab 是**可实例化的 GameObject 模板**，适合需要出现在场景里的东西。本项目：`FighterData` 是 SO，角色本体是 Prefab，SO 里引用 Prefab。

**Q35：`Rigidbody2D.velocity` 在 `Update` 里改会怎样？**
> 会抖。物理模拟在 `FixedUpdate` 里按固定步长推进，`Update` 里改速度可能在两次物理步之间丢值或被覆盖。所有物理量放 `FixedUpdate`。

**Q36：怎么实现"单向平台"？**
> `PlatformEffector2D` 的 `useOneWay = true`，配合 `Collider2D`。下落穿透用 `Physics2D.IgnoreCollision` 临时豁免（本项目 `Platform.cs` 的做法），比改 layer 更精准。

**Q37：输入系统为什么不用旧的 `Input`？**
> 旧 `Input` 是"轮询全局键位"，无法做多设备分组（两个键盘玩家、手柄热插拔）、无法改键、无法做输入缓冲的"哪一帧按的"。新 Input System 的 `InputAction` + `bindingMask` 能按玩家分组，`InputActionAsset.ToJson()` 还能克隆资产避免 InputUser 污染。

**Q38：`bindingMask` 是什么？怎么用它区分两个键盘玩家？**
> `bindingMask` 是"只让匹配的绑定生效"的过滤器，按 `bindingGroup`（`KeyboardP1` / `KeyboardP2` / `Gamepad`）过滤。`InputBinding.MaskByGroups("KeyboardP1")` 让这个角色只认键盘 P1 组的绑定。改 mask 后必须 `map.Disable(); map.Enable();` 才重新解析。

**Q39：一个绑定能属于多个组吗？会不会解析两次？**
> 能（`groups: ";KeyboardP1;KeyboardP2"`）。不会解析两次——`InputBinding.Matches` 的判定是"**至少一个交集即通过**"（`CharacterSeparatedListsHaveAtLeastOneCommonElement`），一条绑定只算一次。

**Q40：如果在手机上加触屏，需要改什么？**
> 三处：① `OnScreenStick` / `OnScreenButton` 的 `controlPath` 写成 `<Gamepad>/leftStick` / `<Gamepad>/buttonSouth`，它会**自建一个虚拟 Gamepad 设备**，现有绑定一行不改就能被触屏驱动；② `EventSystem` 从 `StandaloneInputModule` 换成 `InputSystemUIInputModule`（OnScreen 控件靠 UI 事件驱动）；③ 设备判定加"触屏"一档（本项目用 `GameManager.playerDevice` 0=键盘P1 / 1=键盘P2 / 2=手柄，可扩成 3=触屏）。本项目已经做了这套，`MobileTouchControls.cs`。

### 4.6 为项目精读做准备（2026-12-15 代码核对后的口径）

**先记住 8 个硬数字/口径，避免把旧文档讲错**：
- 代码：运行时 140 文件 / 56293 行；编辑器 73 文件 / 24959 行；合计 213 / 81252 行。
- 游戏状态 9 个（不是 10 个）；角色状态 13 个；Gameplay 输入动作 8 个；UIFlow 面板引用 7 个。
- AttackData 37 个字段；23 个招式槽；TryAttack 正常攻击不克隆，只有蓄力路径克隆。
- 判定框尺寸看 `AttackData.hitboxSize`（2026-12-14 14.8 修复），像素特效尺寸只做表现；`hitboxSize=0` 会零判定（无判定招式除外）。
- 抓取框/保持距离在代码默认值 + 18 个角色/皮肤 prefab：`(0.78,0.86)` / offset `(0.36,0.90)` / hold `0.65` / height `0.5`。
- 17 个 Action/Action<T> 字段（14 个事件 + RowListPanel.Row 的 3 个回调）；单例 10 个。
- 73 个编辑器向导；197 个动画剪辑（174.6 MB）；41 个 Prefabs/ 预制体（Resources 另 18 个）。
- `BattleTest.unity` 当前 25709 行 / 745,976 B / 214 GameObject；10 个 UI 面板已抽 Prefab。

**四阶段精读路线（详细版见架构文档 §9.6）**：
1. 数据与规则：`FighterData.cs` → `GameSettings.cs` → `StageData.cs` → `FD_*.asset`。
2. 单角色内核：`FighterStateMachine` → `DamageSystem` → `Hitbox` / `HitboxEventRelay` / `Projectile` → `InputManager` / `PlayerInputBinding` → `FighterController`（按 9 个 region 读）。
3. 一局流程：`GameManager` → `UIFlowController` → `MatchManager` → 相机/音频/特效。
4. 外围系统：`CompetitionManager`（先读 `CompetitionTypes.cs`）→ `StoryDirector` → `ReplayRecorder/Store/Panel` → 各 UI 面板。

**每个模块读完回答 6 问**：单一职责是什么？真相源在哪？入口在哪？退出/清理路径？改这里要同步哪些资产/prefab？怎么在 Play 里验证？

**2026-12-14 的两个已修口径**（答辩时不要沿用旧结论）：
- 判定框不再"特效尺寸即判定尺寸"，改由 `AttackData.hitboxSize` 决定，`HitboxEventRelay` 只在 `HasAttackFx` 时播特效。
- 方向键+技能的前/后按 `isFacingRight` 翻转（`InputManager.ToFacingLocal`）；空中前后招才分 `aerialForward` / `aerialBack`，地面 Side 槽共用一个。

---

## 五、面试题：结合本项目回答（Unity/C# 高频）

> 这部分是"面试官问技术点，我用项目举例"的模板。答题公式：**概念一句话 → 本项目怎么用 → 踩过什么坑**。

### 5.1 C# 基础

**委托与事件**
> 委托是"方法的类型"，事件是"受保护的委托字段"。本项目 17 个 `Action`/`Action<T>` 字段用公共字段（没加 `event`；14 个事件 + RowListPanel.Row 的 3 个 UI 回调），因为要 Inspector 可见 + 语法简单；代价是外部能 Invoke。退订坑：匿名 lambda 无法 `-=`，`MatchManager` 用字典存委托引用来精确退订。

**值类型 vs 引用类型**
> `AttackData` 是 class → 共享引用 → 直接改会污染 SO 资产（这是我最惨的一个 bug）。`Perception` 是 `readonly struct` → AI 每帧构造不产生 GC。

**装箱**
> 我自己踩过：早期用 `Dictionary<FighterState, string>` 存状态名，枚举做 key 会装箱；改成 `string[]` 数组索引后消失（因为 `FighterState` 是连续小整数）。

**`string` 与字符串拼接**
> 调试日志里 `$"..."` 插值会产生新 string。所以 `SmashDebug` 的调用必须是 `if (SmashDebug.IsOn(ch)) SmashDebug.Log(ch, $"...")`，判断写在外面。

**接口 vs 抽象类**
> 本项目没有大规模用接口（这是缺陷）。唯一类似的是 `CompetitionPanelBase` 抽象基类——子类只实现 `AddItem`，导航/布局/输入全在基类。如果重做，赛事模式应该抽成 `ICompetitionMode` 接口。

**协程 vs async/await**
> 本项目全用协程，因为 Unity 主线程调度简单、不需要处理线程安全。`async/await` 在 Unity 里要小心"回到主线程"的问题。协程的缺点是不能返回值（要回调用字段），且必须依附 MonoBehaviour。

**GC 与对象池**
> 每帧 new 会累积 GC，表现为周期性卡顿（GC Spike）。对象池把分配前置。实测本项目 GC 从 3.77 KB/帧降到 3.53 KB/帧。

### 5.2 Unity 引擎

**生命周期函数顺序**：`Awake` → `OnEnable` → `Start` → `FixedUpdate`/`Update`/`LateUpdate` → `OnDisable` → `OnDestroy`。

**协程的执行时机**：`yield return null` 在 `Update` 之后、`LateUpdate` 之前；`WaitForFixedUpdate` 在 `FixedUpdate` 之后；`WaitForEndOfFrame` 在渲染之后。

**物理层**：`Rigidbody2D` 的 `bodyType`（Dynamic/Kinematic/Static）、`collisionDetectionMode`（Discrete/Continuous）、Layer 碰撞矩阵。

**动画系统**：Animator 的 Layer + Avatar Mask + 状态机的 `normalizedTime` + Animation Event + Root Motion。

**AssetBundle / Addressables**：本项目没用（197 个剪辑全量打包是缺陷，174.6MB）。

**内存**：`Resources.Load` 会全量进包；`AssetDatabase` 只在 Editor 可用。

### 5.3 设计模式（8 个落点，每条都能讲"没有它会怎样"）

| 模式 | 本项目落点 | 不用会怎样 |
|---|---|---|
| 单例 | 10 个（GameManager 等） | 全局状态多份，TimeScale 打架 |
| 状态机 | `FighterStateMachine`(13) + `CPUPlayer`(8) | 一堆 bool 组合出非法状态 |
| 观察者 | 17 个 `Action`/`Action<T>` 字段（14 事件 + 3 UI 回调） | UI 每帧轮询，耦合且低效 |
| 对象池 | `ObjectPooler` / `PixelFxSpawner` | 投射物频繁 GC |
| 策略 | `SpecialKind` 六类必杀 | 每个角色写一份 `if (role == Knight)` |
| 工厂 | `FighterSpawnService` / `Projectile.Spawn` | 生成逻辑散落各处 |
| 组合 | 组件模式（Fighter + Hitbox + Hurtbox） | 一个巨型类 |
| 模板方法 | `CompetitionPanelBase` | 6 个赛事面板重复写导航 |

**额外可讲的：数据驱动（不是 GoF 模式，但更重要）**
> 把"行为"从代码里搬到数据（SO 资产）。本项目 6 个角色的差异**全部**是数据差异，引擎代码 0 分支。

### 5.4 算法与数据结构（7 个落点）

| 落点 | 结构/算法 | 复杂度 |
|---|---|---|
| 输入缓冲 | `Queue<int>`（帧号队列），窗口 5 帧 | O(1) 入队/出队 |
| 攻击槽位 | 23 个固定字段（不是字典，避免装箱） | O(1) |
| 锦标赛 | 2 的幂补齐 + 轮空递归 | 建表 O(n)，推进 O(1) |
| 联赛 | 圆桌轮转 | 排赛 O(n) 轮 |
| 关卡选择 | 有向无环图（层 + 同层互斥） | 遍历 O(V+E) |
| 对象池 | `Dictionary<string, Queue<GameObject>>` | O(1) 取用 |
| 命中检测 | 物理引擎宽相 + Trigger 窄相 | 引擎内部 |
| 击飞公式 | 分段线性插值 | O(1) |

**可以主动提的**："这套项目里最适合补单测的是 `DamageSystem`（纯函数）和 `TournamentBracket` / `LeagueScheduler`（纯数据结构），它们完全不依赖 Unity，可以用 NUnit 跑。"

### 5.5 性能与优化

面试官问"你做过什么优化"，按这个顺序答（**先说测量再说话术**）：

1. **先测**：Unity Profiler 看 GC Alloc 和 CPU；`Frame Debugger` 看 Draw Call。
2. **对象池**：投射物/特效/飘字。
3. **零分配**：预分配 List 复用、字典缓存委托、避免字符串插值。
4. **图集**：UI 侧打了 1 个 SpriteAtlas（`Assets/_Game/Art/UI_Atlas.spriteatlas`）。**注意别把 Draw Call 的收益说成实测数字**——这块只做了图集化，没单独测过前后对比，被追问就如实说"未量化"。
5. **动画压缩**：72MB → 40MB（关键帧精简 + 浮点精度）。
6. **数据（2026-11 历史实测）**：3.77 → 3.53 KB/帧，583 → 616 fps。

### 5.6 团队协作 / 工程化

- **版本控制**：git，工程和学习笔记分仓；二进制资产（.asset / .unity）不好 diff，所以靠向导保证可重现。
- **代码规范**：namespace 按目录、事件 `OnXxx`、私有 `_camelCase`、注释用中文方括号段落。
- **文档**：`Docs/` 下 29 份文档（架构/设计/API/排障/面试手册）。
- **自动化**：批处理调向导 + 断言 + 退出码。

---

## 六、自我评估（"你觉得这个项目有什么不足"的标准答法）

> 三个短板，每个都带改法：
>
> **第一，`FighterController` 2706 行，六类职责耦合。** 移动、攻击、防御、抓取、表现、统计全在一个类里。改一处容易碰坏另一处，新人读起来很痛苦。改法是拆成 `MovementController` / `CombatResolver` / `DefenseController` / `GrabController` / `FighterStats` 五个组件，之间用事件通信。
>
> **第二，核心算法零单测。** 击飞公式、硬直映射、锦标赛对阵表、联赛排名都是纯逻辑，完全可以用 NUnit 测，但我当时优先做了功能。改公式的时候没有回归保护，只能靠手动玩。这是我最想补的一块。
>
> **第三，动画资源全量打包 174.6MB（197 个剪辑）。** 应该改 Addressables 按需加载，尤其是赛事模式里很多角色根本不会出场。

**再加一句加分项**："如果重做，我会在第一天就把 `DamageSystem` 和赛事对阵表写成纯函数 + 单测，因为这部分改了最容易出隐性 bug，而它最容易测。"

---

## 七、反问环节（面试最后"你有什么问题"）

按公司类型选：

- **做游戏的公司**：团队现在用什么引擎/管线？美术资源怎么协作？有没有性能预算的硬指标？
- **做工具/引擎的公司**：你们的编辑器工具体系是怎么做的？有没有类似"可重跑向导"的实践？
- **做业务的公司**：这个岗位的代码会碰 Unity 客户端还是服务端？团队对代码质量的投入大概什么水平？

---

## 八、一页速查卡（打印/背）

| 问题 | 一句话答案 |
|---|---|
| 项目是什么 | 2D 平台格斗游戏，8.1 万行，6 角色 5 舞台 6 赛事 |
| 技术栈 | Unity 2022.3.62f3 / C# / Input System 1.14.2 / URP |
| 架构分层 | Data（SO）→ Character/Combat（内核）→ Core（编排）→ UI |
| 核心设计 1 | 判定由动画事件驱动（美术可调 + 视觉同步） |
| 核心设计 2 | 逻辑状态机自己写，13 态 + 集中转换表 |
| 核心设计 3 | AI 只能走 public 方法，与玩家同入口 |
| 核心设计 4 | 73 个编辑器向导，可重跑 + 断言 |
| 最难 bug | AttackData 是 class，改了污染 SO 资产 |
| 最坑机制 | OnTriggerEnter2D 边沿触发，要强制翻转 collider |
| 性能数据 | GC 3.77→3.53 KB/帧，583→616 fps，动画 72→40MB |
| 最大不足 | FighterController 2706 行 + 零单测 |
| 如果要改 | 拆类、补单测、动画 Addressables |
