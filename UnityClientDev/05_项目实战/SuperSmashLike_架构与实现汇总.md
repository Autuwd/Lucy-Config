# SuperSmashLike 项目架构与实现汇总（M0–M27 现状版）

> 版本：2026-11-30（M27 校验与文档重写后修订；工程代码已含 M25 选人页朝向 + M26 手机触屏改动，提交 `c61dd69f` 已推送）
> 依据：逐文件通读工程 `G:\Unity2022Project\SuperSmashLike\Assets\_Game` 下 **107 个运行时脚本（35943 行）** 与 **68 个编辑器脚本（23020 行）**，并对 4 个场景、35 个预制体、197 个动画剪辑、6 份 FighterData 资产做了实测核对。
> 统计口径（全篇统一）：行数 = `(Get-Content 文件).Count`，**含空行与注释**。用 `Measure-Object -Line` 会因忽略空行少算约 15%，两套数字不要混用。
> 【重要】本文以**代码实际状态**为准。`Docs/01_系统架构设计.md` 里画的 `MovementHandler` / `AttackManager` / `DefenseManager` / `CombatSystem` 等类**在代码中并不存在**，那些职责全部集中在 `FighterController`（2670 行）里。

**与 2026-09-19 旧版的差异（为什么必须重写）**

| 项 | 旧版（09-19） | 本版（11-29） |
|---|---|---|
| 代码规模 | 37 脚本 / 5533 行 | 107 运行时 + 68 编辑器 / 58963 行 |
| 里程碑 | M1 防御体系 | M0–M27 全部交付 |
| 游戏状态 | 6 个 | 10 个（多 BattleLoading / StageSelect / RuleSelect / Training） |
| 角色状态 | 未列全 | 13 个（FighterState） |
| AttackData 槽位 | 18 种 | 23 种 |
| 单例 | 未统计 | 10 个 |
| 事件字段 | 未统计 | 14 个（`System.Action` 公共字段，非 C# event） |
| 相机 | 正交 | 透视（2026-11-28 改，FOV 50 / 俯角 6° / 距离 17~43） |
| 赛事系统 | 无 | 6 大模式（锦标赛 / 联赛 / 团队 / 闯关 / 无尽 / 挑战） |
| 剧情层 | 无 | StoryDirector + 6 角色专属章节 + 程序化 CG |
| 输入 | 单套键盘 | 三套 scheme（KeyboardP1 / KeyboardP2 / Gamepad）+ 手机 OnScreen 虚拟按键 |
| UI 皮肤 | 无 | UIThemeAsset + UISkin 运行时自举（深胡桃木 + 金框） |

---

## 一、项目定位与当前进度

| 项 | 内容 |
|---|---|
| 引擎 | Unity **2022.3.62f3**（LTS） |
| 类型 | 2D 平台格斗（Super Smash Bros. like），2.5D 表现（3D 模型 + 2D 物理） |
| 输入 | Unity Input System 1.14.2（手动订阅 + JSON 克隆资产 + bindingMask 分组） |
| 物理 | Rigidbody2D + Collider2D（Trigger 做判定，物理层只做位移与重力） |
| 动画 | Animator + 每角色独立 Controller（AC_*）+ 138 个普通技剪辑 + 24 个必杀剪辑 |
| 渲染 | URP 后处理（Bloom / 暗角 / 色差）+ 透视相机 + 像素特效序列帧 |
| 代码规模 | **运行时 107 文件 / 35943 行**；**编辑器 68 文件 / 23020 行**；合计 **175 / 58963** |
| 资产规模 | 4 场景 / 35 预制体 / 197 动画剪辑 / 7 Animator Controller / 6 角色数据 |
| 里程碑 | **M0–M27 全部交付**（M1–M11 主线，M12 职业化，M13–M18 视觉与皮肤，M19 透视相机，M20–M24 剧情与重开修复，M25 选人页朝向，M26 手机触屏，M27 代码全量校验与文档） |
| 当前阶段 | 项目实现后期，等待人工终验（手感 / 视觉）；非阻塞推进 |
| 备份 | GitHub `Autuwd/SuperSmashLike`；本地 git HEAD `c61dd69f`（M25/M26 代码已提交推送，2026-11-30） |

### 1.1 这个项目"是什么"（一句话）

一个**数据驱动**的 2D 平台格斗游戏：6 个数值/技能/皮肤/招式完全不同的角色，在同一套战斗内核（状态机 + 判定框 + 击飞公式 + 护盾体系）上运行；外围包着 6 种赛事模式（单败淘汰 / 单循环联赛 / 2v2 团队 / 8 关闯关 / 无尽波次 / 8 条挑战）和一套剧情演出层；所有角色数值、招式、舞台、UI 皮肤都是 ScriptableObject 资产，**加第 7 个角色不需要改任何引擎代码**。

### 1.2 目录速览

```
Assets/_Game/
├─ Scripts/            # 175 个 C#（107 运行时 + 68 编辑器）
│  ├─ Core/            # 底座：GameManager / Settings / 存档 / 调试 / 特效池 / 赛事总控
│  ├─ Character/       # 角色：FighterController / CPUPlayer / 状态机 / 生成服务
│  ├─ Combat/          # 战斗：DamageSystem / Hitbox / HitboxEventRelay / Projectile
│  ├─ Input/           # 输入：InputManager / InputBuffer / InputRebindService
│  ├─ Managers/        # 场景内管理器：MatchManager / CameraManager / AudioManager
│  ├─ Stage/           # 舞台：BlastZone / Platform / Backdrop / PostFX
│  ├─ Training/        # 训练场：控制器 / 菜单 / HUD / 帧数据面板
│  ├─ UI/              # 39 个界面脚本（含手机虚拟按键）
│  ├─ Data/            # ScriptableObject 定义（FighterData / GameSettings / StageData…）
│  ├─ Debug/           # 调试竞技场
│  └─ Editor/          # 68 个向导/探针（不进包体）
├─ ScriptableObjects/  # 6 角色 + 5 舞台 + 1 全局设置 + 音频目录
├─ Prefabs/            # 4 特效 / 6 角色 / 12 皮肤 / 4 投射物 / 5 舞台 / 4 UI
├─ Animations/         # 7 Controller + 197 剪辑（CharSet 138 / Specials 24）
├─ Scenes/             # BattleTest（主）/ Animation / DevTestArena / SampleScene
├─ Input/              # Controls.inputactions
├─ Resources/          # UITheme / 18 个特效预制体 / 30 张像素特效 png
└─ Fonts/              # MSYH 动态字体（含运行时字形表增量）
```

---

## 二、代码地图（脚本清单）

> 说明：行数含空行/注释；「职责」一栏写的是**它实际做了什么**，不是类名直译。

### 2.1 Core（15 文件 / 4491 行）

| 脚本 | 行 | 职责 |
|---|---|---|
| `CompetitionManager.cs` | 1735 | **赛事总控（本项目最长的单文件）**。6 种模式的状态机、对阵表推进、闯关地图、评级、奖励、重开、退出。所有赛事界面通过它取数据 |
| `GameManager.cs` | 476 | 单例。10 态游戏状态机 + 4 槽位玩家配置 + 时间源（`baseTimeScale` / `externalFreeze` → `ApplyTimeScale`）+ 暂停/恢复 |
| `MatchPresentationFx.cs` | 265 | 入场光环 + 胜利光晕（用特效 + 时序替代不存在的"胜利动画"） |
| `SettingsStore.cs` | 269 | 设置持久化：JSON 单文件写 `persistentDataPath`，**先写 .tmp 再替换**的准原子策略；三个 event 通知音频/画质/操作变更 |
| `PixelFxSpawner.cs` | 242 | 像素序列帧特效播放（SpriteRenderer 而非 world-space Canvas） |
| `MatchHistoryStore.cs` | 231 | 对战历史（最多 50 场，同样 tmp 原子写） |
| `StoryDirector.cs` | 231 | 剧情插入点收口：各面板只问 `GateArcadeNode(...)`，内部负责"本局已播过就跳过"去重 |
| `VfxManager.cs` | 226 | 伤害分级特效（HitTier）；`SpawnHit/ShieldHit/ShieldBreak/Parry/KO` |
| `PixelFxLibrary.cs` | 154 | 像素特效 id → 序列帧资源的索引（读 `Resources/PixelFx/index.json`） |
| `ObjectPooler.cs` | 148 | 对象池：Spawn 只 SetActive、Despawn 只失活，**禁止 Destroy** |
| `GraphicsSettingsApplier.cs` | 141 | 只应用画质设置，不负责保存（保存归 SettingsStore） |
| `DebugPanel.cs` | 129 | 屏幕调试面板（F1 开关） |
| `CompetitionStore.cs` | 112 | 赛事进度的存档结构 |
| `SmashDebug.cs` | 80 | 分通道日志。`IsOn/Log/LogWarn`，**`LogError` 不受开关控制**；正确用法必须把判断写在 `if` 里，避免插值产生 GC |
| `MatchStats.cs` | 52 | 单场统计结构体 |

### 2.2 Character（7 文件 / 4870 行）

| 脚本 | 行 | 职责 |
|---|---|---|
| `FighterController.cs` | 2670 | **全项目最重的类**。角色的一切：移动/跳跃/重力、攻击起手与连段、判定框开关、伤害与击飞结算、护盾/盾反/破盾、抓取/挣扎/投掷、受身、死亡与重生、统计、表现（闪白/拖尾） |
| `CPUPlayer.cs` | 1509 | AI：8 态状态机 + 16 字段 Perception 感知结构 + 难度档 + 出招选择策略。**只能调 FighterController 的 public 方法**，禁止直接改 velocity / 状态机内部 |
| `FighterSpawnService.cs` | 294 | 按 `GameManager.slotKinds` 与选人结果生成斗士、绑定输入、注册到 MatchManager |
| `FighterStateMachine.cs` | 155 | 纯 C# 类（非 MonoBehaviour）。13 态 + 集中转换规则表 `CanTransitionTo` |
| `FighterAppearance.cs` | 96 | 皮肤/配色应用（变体预制体 + 材质调色板） |
| `ShieldVisual.cs` | 79 | 护盾泡的缩放与透明度（按当前护盾值） |
| `VisualRootMotion.cs` | 67 | 从动画根运动取位移（视觉层） |

### 2.3 Combat（8 文件 / 1141 行）

| 脚本 | 行 | 职责 |
|---|---|---|
| `Hitbox.cs` | 276 | 判定框本体。`Activate()` 里 collider off→on 强制翻转（见 §9.4），命中时命中停、调用 owner.ApplyDamage |
| `Projectile.cs` | 231 | 投射物（走对象池）。`static Spawn` 三个重载 + `ApplyRange/SetHitSize` |
| `HitboxDebugDrawer.cs` | 134 | 判定框可视化 |
| `HitboxEventRelay.cs` | 125 | **动画事件 → 判定框**的转发器（挂在 Visual 上）。抓投拦截 / 远程普攻分流 / 特效尺寸即判定尺寸 / 朝向翻转 |
| `DamageSystem.cs` | 122 | **纯静态函数类**：击飞速度、击飞方向、硬直时长、对盾伤害。无 Unity 依赖，可直接单测 |
| `HitboxPreview.cs` | 113 | 编辑器预览 |
| `HitboxSceneSync.cs` | 75 | 场景内实时同步 |
| `Hurtbox.cs` | 65 | 受击框（多个，按角色部位挂） |

### 2.4 Input（3 文件 / 1115 行）

| 脚本 | 行 | 职责 |
|---|---|---|
| `InputManager.cs` | 591 | 每角色一份。JSON 克隆 InputActionAsset + bindingMask 按玩家分组 + 12 个回调写字段 + Update 里做优先级决策 |
| `InputRebindService.cs` | 432 | 改键服务（3 个 scheme），PlayerPrefs + JSON 覆盖 → 运行时资产；`GroupsContain` 按分号精确匹配 |
| `InputBuffer.cs` | 92 | 输入缓冲：帧号队列，5 帧窗口。同帧去重、过期丢弃 |

### 2.5 Managers（3 文件 / 1848 行）

| 脚本 | 行 | 职责 |
|---|---|---|
| `MatchManager.cs` | 981 | 单场对局流程：开局注册、倒计时、计时器、KO 计数、出界处理、胜负判定、统计、重生、重开/复位 |
| `AudioManager.cs` | 540 | 三声部（SFX / UI / BGM），AudioSource 全代码创建，mixer 可空的两条路径由 `ApplyVolumes()` 统一 |
| `CameraManager.cs` | 327 | **透视**跟随相机：多目标中心 + SmoothDamp、FOV 50、距离 17~43、震屏、闪白。必须在 `LateUpdate` |

### 2.6 Stage（7 文件 / 880 行）

| 脚本 | 行 | 职责 |
|---|---|---|
| `StageBackdrop.cs` | 272 | 视差背板：每帧把远景层包围盒中心对齐到"相机轴线在该层深度处的交点"，只平移 X/Y 保 z |
| `StageManager.cs` | 176 | 按 `StageData` 加载舞台、收集场景根节点 |
| `BlastZone.cs` | 98 | 出界区（`_triggered` 防重入），四边由 `side` 统一表达 |
| `StagePostFX.cs` | 98 | 后处理参数（**后处理相关代码全部收在本文件，删包只需删它**） |
| `StageBackdropScaleLock.cs` | 97 | 背板缩放锁定 |
| `Platform.cs` | 80 | 单向平台（PlatformEffector2D + `Physics2D.IgnoreCollision` 临时豁免实现下落穿透） |
| `StageAtmosphere.cs` | 59 | 环境光/雾色随预制体走（避免改场景 RenderSettings 被覆盖） |

### 2.7 Training（8 文件 / 2268 行）

| 脚本 | 行 | 职责 |
|---|---|---|
| `TrainingMenuPanel.cs` | 834 | 训练菜单（占位/CPU/无敌/慢动作/帧数据开关） |
| `TrainingModeController.cs` | 472 | 训练模式核心：0.5 倍慢动作（LeftShift）、CPU 开关、无敌、摆位（5 种 PlaceKind）、伤害设置 |
| `TrainingInputDisplay.cs` | 297 | 实时显示键位（从 `InputRebindService` 读当前绑定） |
| `TrainingPresetStore.cs` | 189 | 训练预设保存 |
| `TrainingBoxOverlay.cs` | 151 | 判定框叠加显示 |
| `TrainingHud.cs` | 151 | 训练 HUD |
| `TrainingFrameDataPanel.cs` | 89 | 帧数据面板（起手/持续/后摇帧数） |
| `DamagePopup.cs` | 85 | 伤害数字弹出 |

### 2.8 UI（39 文件 / 14616 行）

| 脚本 | 行 | 职责 |
|---|---|---|
| `MainMenuPanel.cs` | 1623 | 主菜单：7 个根按钮 + 分页 + 4 槽位/设备选择 + 个人中心 |
| `SettingsPanel.cs` | 1248 | 设置：音频/画质/操作（改键）/其它 |
| `CharacterSelectPanel.cs` | 1223 | 选人：4 槽位、皮肤/配色、3D 预览台、出招表入口、确认/开局 |
| `UISkinApplier.cs` | 1089 | **运行时自举**给每个 Canvas 挂皮肤组件（见 §6.12） |
| `CompetitionPanelBase.cs` | 717 | 赛事界面基类（全屏 Canvas + 标题 + 提示 + NavList 导航），子类只 `AddItem` |
| `ResultsPanel.cs` | 681 | 结算：排名卡运行时生成，1–4 人自适应 |
| `MatchHistoryPanel.cs` | 656 | 对战历史 |
| `StoryPanel.cs` | 640 | 剧情面板（先 CG 后对话两阶段） |
| `UISkin.cs` | 500 | 九宫格边框换算、按钮/面板/标题样式应用、`ClampBorder` |
| `FighterPreviewStage.cs` | 497 | 选人页 3D 预览台（RT 256x384、模型朝向 `BaseYaw=90°`、左右摆动） |
| `RouteMapPanel.cs` | 484 | 闯关地图（杀戮尖塔式，row=0 最底） |
| `MoveListUI.cs` | 483 | 出招表 |
| `MobileTouchControls.cs` | 349 | **手机虚拟按键**（摇杆 + 6 战斗键 + 暂停/返回），仅移动平台自举 |
| `BracketPanel.cs` | 342 | 对阵表（对称式，左右半区向中央汇聚） |
| `UINavigator.cs` | 336 | 键盘/手柄导航（`Submit` + `OnFocusChanged`） |
| `PausePanel.cs` | 320 | 暂停 |
| `KeyHintBar.cs` | 290 | 底部按键提示（键鼠/手柄两套文案），含 Esc/P 兜底 |
| `MatchModePanel.cs` | 282 | 规则选择（命数/时间） |
| `RuleSelectPanel.cs` | 251 | 规则页 |
| `KeyHintBarIcons.cs` | 249 | 提示图标 |
| `FrameMeter.cs` | 244 | 帧数表（预设体驱动，子物体命名规约 `Cells/Cell0..59`、`Seg0..2`、`Cursor`、`Info`，**改名会失效**） |
| `StageSelectPanel.cs` | 220 | 选图 |
| `UIFlowController.cs` | 174 | **状态 → 面板映射的唯一入口** |
| `TitlePanel.cs` | 165 | 标题 |
| `ArcadePanel.cs` | 161 | 闯关 |
| `CountdownUI.cs` | 161 | 倒计时 3-2-1 |
| `StockDisplay.cs` | 150 | 命数显示 |
| `CardView.cs` | 152 | 卡片 |
| `EndlessPanel.cs` | 122 | 无尽 |
| `MenuInput.cs` | 97 | 菜单输入（旧 Input 兜底 + `Keyboard.current`） |
| `ChallengePanel.cs` | 88 | 挑战 |
| `UiAudioBinder.cs` | 86 | UI 音效绑定 |
| `PixelFxPlayer.cs` | 78 | 像素特效播放（UI 层） |
| `SlidingToggle.cs` | 77 | 滑动开关 |
| `DamageDisplay.cs` | 73 | 伤害百分比显示 |
| `MenuLayoutNavigation.cs` | 69 | 布局导航 |
| `MoveListItem.cs` | 40 | 出招表条目 |
| `MenuInputBridge.cs` | 26 | 把 MenuInput 转 public 给 Core 层 |

### 2.9 Data（5 文件 / 898 行）

| 脚本 | 行 | 职责 |
|---|---|---|
| `FighterData.cs` | 492 | 角色数据：身份/移动/视觉/23 个 AttackData 槽/皮肤/配色/`SpecialKind` |
| `GameSettings.cs` | 202 | 全局规则：命数/时间/伤害倍率/队伍/重生/命中停/护盾（含一批死字段，见 §10） |
| `DebugSettings.cs` | 79 | 调试通道开关 |
| `AudioCatalog.cs` | 64 | 音效目录 |
| `StageData.cs` | 61 | 舞台数据（含 `blastZoneWidth/Height`、`selectableStages` 被实际使用） |

### 2.10 Debug（1 文件 / 220 行）

| 脚本 | 行 | 职责 |
|---|---|---|
| `TestArenaRuntime.cs` | 220 | 调试竞技场运行时 |

### 2.11 Editor（68 文件 / 23020 行）

主编排工具链（前 10 大）：`StageVisualWizard.cs` 3668（舞台视觉一键搭建）、`CharacterAnimSetWizard.cs` 773、`M20StoryFlowVerifyWizard.cs` 695、`SettingsPanelWizard.cs` 689、`TrainingSceneWizard.cs` 592、`DemoSetupWizard.cs` 555、`M16PanelFlowVerifyWizard.cs` 553、`M23ArcadeFixVerifyWizard.cs` 476、`StageRuleSetupWizard.cs` 469、`M24RestartResetVerifyWizard.cs` 435。

**它们不是"一次性脚本"，而是可重跑的构建工具**：每个向导都带 `MenuItem`、可批量改资产、可自己断言结果（`OK/FAIL` 计数），因此「改一个数值 → 重跑向导 → 全工程一致」。这是本项目能在 3 个月里堆出 5.9 万行还能保持自洽的核心原因。

---

## 三、分层与依赖方向

```
┌──────────────────────────────────────────────────────────────┐
│ UI 层（39 个面板）                                            │
│  MainMenu / CharacterSelect / StageSelect / RuleSelect /      │
│  Pause / Result / Training / Competition 六模式面板 + 皮肤层  │
└───────────────┬──────────────────────────────────────────────┘
                │ 只读状态 + 调 public API（不直接改战斗数据）
┌───────────────▼──────────────────────────────────────────────┐
│ Core 编排层                                                   │
│  GameManager（10 态）/ UIFlowController（状态→面板）/          │
│  CompetitionManager（赛事）/ MatchManager（单场）/             │
│  StoryDirector（剧情）/ SettingsStore（持久化）                │
└───────────────┬──────────────────────────────────────────────┘
                │ 注册/查询，通过事件回流
┌───────────────▼──────────────────────────────────────────────┐
│ 角色 / 战斗层                                                 │
│  FighterController（2670）→ FighterStateMachine（13 态）      │
│  CPUPlayer（1509）→ Perception → Decide → Act                 │
│  InputManager → InputBuffer → TryAttack/TrySpecial            │
│  HitboxEventRelay → Hitbox → DamageSystem（纯函数）           │
└───────────────┬──────────────────────────────────────────────┘
                │ 只读配置
┌───────────────▼──────────────────────────────────────────────┐
│ Data 层（ScriptableObject，6 类）                              │
│  FighterData / GameSettings / StageData / UIThemeAsset /      │
│  AudioCatalog / DebugSettings                                 │
└──────────────────────────────────────────────────────────────┘
```

**依赖规则（写进代码评审的三条）**

1. **数据层不许反向引用运行时**：`Data/*.cs` 不出现 `GameManager`、`FighterController` 等类型（只有 `FighterData` 引用 `GameObject` 预制体字段）。
2. **战斗层不碰 UI**：`Character/` `Combat/` 里没有任何 `UnityEngine.UI` / TMPro 引用；UI 只通过 14 个 `Action` 事件或只读属性取数。
3. **编排层不写玩法细节**：`GameManager` 只切状态、算时间源；具体"打死一个角色扣几条命"在 `MatchManager`；"这一局算不算锦标赛的一轮"在 `CompetitionManager`。

**已知违规点（技术债，诚实列出）**

- `FighterController` 同时承担「物理位移 / 攻击 / 防御 / 抓取 / 表现 / 统计」六类职责，2670 行，是最大的单点复杂度。
- `InputManager.Update()` 里做了"按键 → 具体招式"的决策（`GetImmediateAttack` / `GetTiltAttack` / `GetSmashAttack` / `GetContextualSpecial`），严格说属于角色层职责；好处是 `FighterController` 不必知道输入，代价是输入层与招式表耦合。
- UI 层存在**三套输入写法并存**（`InputManager` 的 Action、`MenuInput` 的旧 Input + Keyboard.current、`CharacterSelectPanel` 直接轮询 `Input.GetKeyDown` + `Gamepad.current`）。加手机/新设备时要改三处，见 §6.2.6。
---

## 四、模块间通信方式（6 种）

### 4.1 单例直取（全局唯一资源）

全项目 **10 个单例**，全部是 `public static X Instance { get; private set; }` + `Awake()` 里去重：

| 单例 | 位置 | 为什么必须唯一 |
|---|---|---|
| `GameManager` | `Core/GameManager.cs` | 全局状态与时间源，多份会导致 TimeScale 打架 |
| `MatchManager` | `Managers/MatchManager.cs` | 一场比赛只能有一个计时器/一次胜负判定 |
| `CompetitionManager` | `Core/CompetitionManager.cs` | 赛事进度只能有一份，且要跨场景存活 |
| `StageManager` | `Stage/StageManager.cs` | 场景里只有一个舞台容器 |
| `AudioManager` | `Managers/AudioManager.cs` | 声部池不能被重复创建（否则音量叠乘） |
| `VfxManager` | `Core/VfxManager.cs` | 特效池共享 |
| `ObjectPooler` | `Core/ObjectPooler.cs` | 池表唯一，否则同一预制体两个池 |
| `PixelFxLibrary` | `Core/PixelFxLibrary.cs` | 序列帧资源索引只加载一次 |
| `PixelFxSpawner` | `Core/PixelFxSpawner.cs` | 像素特效实例池 |
| `MobileTouchControls` | `UI/MobileTouchControls.cs` | 虚拟键盘 UI 只能有一套（否则触摸事件被吃两次） |

**约定**：单例自带 `EnsureInstance()` 或惰性自举的，允许在场景里不存在时被第一次调用创建（`AudioManager`、`VfxManager`、`CompetitionManager`、`MobileTouchControls`）；其余必须在场景里显式摆放。

### 4.2 Inspector 序列化引用（同一场景内固定关系）

用于"场景内天然固定"的关系，避免运行时查找：

- `FighterController.fighterData`（角色数据 SO）、`animator`、`rb`、`visual`、`mainCollider`、`hurtbox`
- `MatchManager.cameraManager`、`spawnPoints[]`
- `UIFlowController` 的 8 个面板引用（`titlePanel` / `characterSelectPanel` / … / `hud`）
- `HitboxEventRelay.target`（指向同一角色下的 `Hitbox`）
- `StageBackdrop.cameraSpaceOffset` 等构图参数

### 4.3 `System.Action` 公共字段（跨层解耦，本项目最主流）

**全项目 14 个事件字段，全部是 `public System.Action<...> xxx;` 公共字段，不是 C# `event`。**

| 事件 | 声明处 | 触发者 | 订阅者 |
|---|---|---|---|
| `OnStateChanged(FighterState, FighterState)` | `FighterStateMachine.cs:50` | 状态机 | `FighterController`（驱动动画）、帧数据显示 |
| `OnStateChanged(FighterState, FighterState)` | `FighterController.cs:305` | 转发状态机 | HUD、训练面板、AI |
| `OnDamaged(float, FighterController)` | `FighterController.cs:306` | 受击结算 | `MatchManager`（统计）、伤害飘字 |
| `OnKilled(FighterController, int)` | `FighterController.cs:307` | 死亡 | `MatchManager`（扣命/胜负） |
| `OnParrySuccess(FighterController)` | `FighterController.cs:308` | 盾反成功 | 特效、统计 |
| `OnHit(FighterController)` | `Hitbox.cs:41` | 判定命中 | 命中停、音效 |
| `OnGameStateChanged(GameState)` | `GameManager.cs:261` | `SwitchState` | `UIFlowController`、各面板 |
| `OnTimerUpdated(float)` | `MatchManager.cs:94` | 每秒 | HUD 计时器 |
| `OnPlayerScored(int)` | `MatchManager.cs:96` | **无触发（死事件）** | 无 |
| `OnGameOver(int)` | `MatchManager.cs:97` | 胜负判定 | 结算面板 |
| `OnMatchStart()` | `MatchManager.cs:98` | 开局 | 各系统复位 |
| `OnPlayerOutOfBounds(FighterController)` | `BlastZone.cs:46` | 出界 | `MatchManager` |
| `Submit` | `UINavigator.cs:129` | 确认键 | 当前面板 |
| `OnFocusChanged(int)` | `UINavigator.cs:130` | 焦点移动 | 当前面板 |

**为什么用公共字段而不是 C# event（面试常问）**：
- 优点：订阅/退订语法简单（`+=` / `-=`），Inspector 里也能看到引用情况；
- 代价：外部可以 `?.Invoke()` 直接触发（绕过真实逻辑），也可以覆盖 `x = null` 把别人的订阅一起清掉；
- 本项目用纪律弥补：**只有声明者自己 Invoke**，退订必须在 `OnDisable`/`OnDestroy` 里成对出现，且 `MatchManager` 用字典存委托引用来精确退订（`_damagedHandlers` / `_killedHandlers`），避免匿名 lambda 无法退订的问题。

统一触发写法：`OnDamaged?.Invoke(damage, attacker);`

### 4.4 Animation Event（动画 → 代码的跨界通道）

**这是本项目"手感"的关键设计**：判定框不是靠计时器开的，而是由动画剪辑上的事件打开的。

```
AttackClip.anim
  └─ AnimationEvent(name="Activate", time=0.13s)   ← 美术/向导标时间
                │
        HitboxEventRelay.Activate()   （挂在角色 Visual 上，同物体有 Animator）
                │
        ┌───────┴────────┬──────────────┬─────────────────┐
   抓投拦截        远程普攻分流     特效尺寸即判定尺寸      设朝向 → Activate
```

好处（写进答辩材料）：
1. **前摇/持续/后摇由美术资产的帧决定，不是代码常量** —— 改动画节奏不需要改 C#。
2. 视觉与判定永远同步：玩家看到的手挥到哪里，判定就在哪里。
3. 换一套动画 = 换一套手感，不用重新调时间表。

代价：动画事件改名/丢失会导致"打不到人"，所以工序里必须有一次"剪辑事件数量断言"（`AttackDataEventSync.cs` 向导就在做这件事：每个攻击剪辑必须恰好 3 个事件）。

### 4.5 双向引用（仅抓取系统）

`FighterController.grabTarget` 与 `FighterController.grabber` 互为引用。这是唯一允许的双向引用，因为"谁抓谁"必须两边都知道（被抓方要跟随、抓人方要控制释放）。

### 4.6 静态纯函数（无状态计算）

`Combat/DamageSystem.cs` 是 `public static class`，输入 `(AttackData, 当前伤害, 目标体重)`，输出 `(击飞速度, 方向, 硬直时长)`。不碰任何 Unity 运行时对象，**因此可以被 NUnit 直接测**——这是本项目唯一"天生可单测"的部分，也是答辩时"如果有时间我会补单测"的最佳落点。

---

## 五、单模块数据传输（数据怎么流）

### 5.1 输入数据流

```
物理输入（键盘/手柄/触屏）
   │  Unity Input System 底层
   ▼
InputAction（8 个动作，绑定组 KeyboardP1 / KeyboardP2 / Gamepad）
   │  bindingMask 过滤（每个角色只认自己那组）
   ▼
InputManager 的回调（OnMove/OnJump/OnAttack…）  ← 只写字段，不做决策
   │  public 字段：MoveInput / JumpPressed / AttackPressed / ShieldHeld / …
   ▼
InputManager.Update()  ← 每帧消费，按优先级决策出"具体哪一招"
   │  TryAttack(jab1) / TrySpecial(specialSide) / TryJump() / TryGrab() …
   ▼
FighterController
```

**关键点**：`InputManager` 里"回调只写字段、Update 里才决策"是刻意分离的。回调发生在任意时刻（同一帧可能多次），如果直接在回调里调 `TryAttack`，一次按键可能被处理多次（长按 + 重复），而且顺序不可控。

### 5.2 攻击数据流（最关键的一条链）

```
玩家按 J
 → InputManager.Update()
     ├ 空中/无方向 → GetImmediateAttack() → aerialNeutral 或 jab1
     ├ 地面有方向 → 进入 chargePending 判定窗
     └ 长按 ≥ 阈值 → StartCharge(smashSide)；短按 → TryAttack(tiltSide)
 → FighterController.TryAttack(AttackData)
     ├ 状态机 CanAct() 检查
     ├ CloneAttackData() ← 必须克隆，见 §9.4
     ├ isAttacking = true; attackData = clone
     ├ animator.SetInteger("AttackType", animIndex)
     └ 状态机 → Attack
 → Animator 播放对应剪辑
 → 剪辑上的 AnimationEvent("Activate") 触发
 → HitboxEventRelay.Activate()
     ├ 抓投？→ 不走判定框
     ├ 远程普攻？→ SpawnNormalProjectile + hitboxActivatedThisAttack=true
     ├ 尺寸 = 特效尺寸（或 AttackData.hitboxSize）
     └ Hitbox.Activate()  ← collider off→on 翻转
 → 物理引擎 OnTriggerEnter2D → Hitbox.OnTriggerEnter2D
     ├ 队伍免伤检查
     ├ FighterController.ApplyDamage(attackData, this)
     └ 命中停 HitstopRoutine()
```

### 5.3 伤害与击飞数据流

```
ApplyDamage(AttackData attack, FighterController attacker)
  ├ 无敌/重生锁定检查 → return
  ├ 伤害倍率：damage * GameSettings.damageRatio
  ├ 护盾路径：ShieldHeld 且面向攻击方 → 扣 CurrentShieldHP → 盾反窗口内 → PerformParry
  ├ 普通路径：
  │    CurrentDamage += damage          （0~999 封顶）
  │    attacker.RegisterHitLanded(damage)
  │    OnDamaged?.Invoke(damage, attacker)
  │    GameManager.Instance 命中停（hitstopDuration * hitstopScale）
  │    VfxManager.SpawnHit(tier)
  │    FlashHit() 闪白
  │    ApplyKnockback(DamageSystem.CalculateKnockbackDirection(attack, 朝向),
  │                   DamageSystem.CalculateKnockbackVelocity(attack, 当前伤害, 体重),
  │                   DamageSystem.CalculateHitstun(...))
  └ 死亡判定：CurrentDamage >= 999 或已出界
```

**注意顺序**：先累加伤害，**再用新的百分比算击飞**。顺序反了会导致最后一击的击飞按旧值算（少一档，手感明显偏软）。

### 5.4 状态数据流（单一真相源）

`FighterStateMachine.CurrentState` 是**唯一真相源**。任何"角色现在在干什么"的判断都读它，不存在"isAttacking 和 state==Attack 不一致"的情况：

- `isAttacking` 等 bool 是**派生标志**，只用于快速判断和兼容旧代码，写入点必须紧跟状态切换。
- 动画播放也是从 `OnStateChanged` 派生（`FighterController` 订阅状态机事件 → 设 Animator 参数），而不是自己另算一套。

### 5.5 UI 数据流

```
状态变化 → GameManager.SwitchState → OnGameStateChanged
                                        │
                                 UIFlowController.HandleStateChanged
                                        │  打开/关闭 8 个面板
                                        ▼
                                 各面板 Start/OnEnable 拉取数据（只读）
```

UI **从不主动推进游戏流程**，只发"请求"（`GameManager.StartMatch()`、`CompetitionManager.ContinueFromResult()`），由 Core 层决定是否真的能进。

---

## 六、核心流程逐条拆解

### 6.1 启动链路

```
场景 BattleTest.unity 加载
 → 各单例 Awake（顺序由脚本执行顺序决定，不保证）
     GameManager.Awake: SmashDebug.Settings = debugSettings; 单例去重
     AudioManager / VfxManager / ObjectPooler / StageManager …
 → UIFlowController.Start()  ← 在 Start 里订阅，不在 OnEnable
     （理由：Unity 保证所有 Awake 先于任何 Start，杜绝 Instance 为 null）
 → GameManager.Start()
     skipToBattle ? StartMatch() : SwitchState(GameState.Title)
 → SwitchState(Title)
     CurrentGameState = Title; LastStateChangeFrame = Time.frameCount
     OnGameStateChanged?.Invoke(Title)
 → UIFlowController 打开标题面板
```

### 6.2 输入 → 动作决策（`InputManager.Update`，优先级从上到下）

`Update()` 开头先判可玩性：`playable = GameManager.IsCombatState(true) && MatchManager.IsMatchActive`，不可玩或处于 `IsRespawnLocked` 时 `ClearLatchedInput()` 并早退（**这条早退极其重要**：否则暂停/结算期间按下的键会滞留到恢复后一次性触发）。

然后依次：

1. **移动**：写 `MoveInput`（摇杆/方向键，死区 + 归一化）
2. **下落穿板**：方向下双击，窗口 `DownDoubleTapWindow = 0.25s` → `DropThroughPlatform()`
3. **跳跃**：`TryJump()`（内含 coyote time 与 jump buffer）
4. **攻击四分支**（优先级最高，因为要做"抢招"判定）：
   - 被抓住 → `OnMashGrabEscape()`（连打挣脱）
   - 正在抓人 → 丢弃本次攻击（防止抓取态死锁）
   - 空中或无方向 → `GetImmediateAttack()`（零延迟，无蓄力）
   - 地面有方向 → 进 `chargePending` 判定窗
5. **蓄力**：长按超过 `longPressThreshold` → `StartCharge(GetSmashAttack(dir))`；短按 → `TryAttack(GetTiltAttack(dir))`
6. **蓄力松手**：`ReleaseCharge()`
7. **抓取/投掷**：`TryGrab()`，抓住后方向键决定投掷方向
8. **护盾**：`SetShielding(ShieldHeld)`，同时 `TechInputHeld = ShieldHeld`（受身复用护盾键）

**方向解析规则（写死在三处，保持一致）**：先看 `dir.y`（上/下），再看 `dir.x`（前/后）。因为平台格斗里"上攻击/下攻击"是独立招式，斜方向优先取竖直。

### 6.3 `FighterController.Update()` 主循环

`Update()` 里按固定顺序（顺序本身就是设计）：

```
UpdateTimers()      计时器递减：无敌、重生锁定、闪白、硬直剩余…
UpdateGravity()     重力（含 fastFall 加速下落、土狼时间内不下落太快）
UpdateMovement()    读取 InputManager 的 MoveInput → 水平速度
UpdateAnimation()   把状态与速度同步给 Animator（State / Speed / IsGrounded 参数）
```

为什么顺序不能乱：`UpdateMovement` 依赖 `UpdateTimers` 算出的"当前是否可控"，`UpdateAnimation` 依赖前两者算出的最终速度。

### 6.4 `FighterController.FixedUpdate()`

物理量必须放这里（`Time.deltaTime` 抖动会让跳跃高度不稳定）：

```
读取 knockbackVelocity → rb.velocity = new Vector2(x, knockbackY)  或  常规移动速度
击飞中：持续减速 + 落地判定
地面检测：Physics2D.OverlapCircle(groundCheck.position, groundCheckRadius, GroundMaskAll)
```

`GroundMaskAll = (1 << 6) | (1 << 0)`——除了地面层，还包含 Default 层，**因为站在对手头上也算地面**（大乱斗的经典行为）。

### 6.5 攻击命中链路（含打击感三件套）

```
Hitbox.OnTriggerEnter2D(other)
 ├ 已命中过（同一 attack）→ return          ← hitboxActivatedThisAttack
 ├ 目标是自己的 owner → return
 ├ 队伍免伤 → return
 ├ 目标处于无敌/重生锁定 → return
 → owner.ApplyDamage(attackData, target)
 → OnHit?.Invoke(target)
 → 打击感三件套：
     ① 命中停：GameManager 把 Time.timeScale 压到 hitstopScale 一段时间，用 WaitForSecondsRealtime
     ② 震屏：CameraManager.Shake(振幅按伤害分级)
     ③ 特效：VfxManager.SpawnHit(tier) + 音效（SelectHitSfx 按伤害选）
 → 命中提醒：target.FlashHit()
```

**命中停的坑（面试可讲）**：`WaitForSeconds` 是受 `Time.timeScale` 影响的，在 `timeScale≈0` 时永远等不到，所以必须用 `WaitForSecondsRealtime`；恢复时必须还原 `GameManager.BaseTimeScale` 而不是硬写 1（否则慢动作训练模式会被命中停打断）。

### 6.6 击飞与硬直

```
速度 = (knockbackBase + knockbackGrowth*伤害相关项) * (100/体重) * 1.4 + 18
方向 = 水平分量按击飞角旋转，竖直分量恒为正（向上）
硬直 = 按击飞速度分段线性插值（10~60 → 0.15~0.30s；60~165 → 0.30~0.833s，上界对齐 Knockback.anim 时长）
```

**为什么硬直上界要等于动画时长**：硬直结束时角色要能立刻行动，如果硬直比动画长，玩家会看到"动画放完了但人还僵着"，操作延迟感很强。

**令牌机制（`knockbackToken`）**：连续两次击飞时，旧的那次"硬直结束"协程必须作废，否则第二次击飞会被第一次的恢复逻辑提前解开。

### 6.7 死亡 / 重生 / 淘汰

```
BlastZone.OnTriggerEnter2D(fighter)
 → _triggered 防重入（同一帧多次触发）
 → MatchManager.OnPlayerOutOfBounds(fighter, side)
     ├ fighter.remainingStocks--
     ├ _koCounts[pid]++
     ├ 平台格斗规则：KO 者得分的计入由 winnerID 决定
     ├ 剩余命 > 0 → 延迟 RespawnPlayer
     └ 剩余命 = 0 → 淘汰；剩最后一人 → EndMatch(winner)
 → 重生：ResetToSpawn(spawnPos) → CurrentDamage = 0 → 无敌闪烁 respawnLockTime(1.6s)
```

### 6.8 抓取 / 挣扎 / 投掷

- **抓**：`TryGrab()` 用 `Physics2D.OverlapBox(grabBoxSize=(1.8,1.2), grabBoxOffset=(0.9,0.6))` 找目标 → 双向引用挂上 → 状态机进 `Grab`/`Grabbed`。
- **挣扎**：被抓方连打攻击键（`OnMashGrabEscape`），累计 ≥ `escapeMashThreshold = 8` 次即挣脱。
- **投**：抓人方按方向 → `PerformThrow(ThrowDir)` 四方向；`throwKnockbackScale = 0.35` 让投掷起手击飞很轻，落地后才重（`ApplySlamThrow`）。
- **碰撞恢复**：`RestoreCollisionAfterThrow(victim, delay=0.6s)` —— 投掷期间两人 Collider 互相忽略，必须在投完/挣脱后恢复，否则角色会"穿人"飘过去。

### 6.9 防御 / 盾反 / 破盾

```
按住护盾键 → SetShielding(true)
 ├ CurrentShieldHP 随时间恢复（shieldRegenPerSecond）
 ├ 受击时：CalculateShieldDamage = Min(shieldHP, attack.shieldDamage)
 ├ 盾反窗口：shieldStartFrame 后 parryWindowFrames(10 帧) 内受击 → PerformParry
 │     → 攻击方进入 parryStunDuration(1.2s) 硬直，防守方获得收益
 └ 护盾值 ≤ 0 → BreakShield() → shieldBreakStunDuration(3s) 巨大硬直
```

**用帧号而不是秒**：`shieldStartFrame` 与 `Time.frameCount` 比较，因为"10 帧"必须精确，用秒在 30/60/144Hz 下判定宽度完全不同。

### 6.10 蓄力（Smash，长按机制）

```
地面 + 有方向 + 攻击键按下
 → 进入 chargePending（等待判长按还是短按）
 → 超过 longPressThreshold → StartCharge(smashAttack)
     chargeTimer 累加，上限 maxChargeTime = 0.8s
     伤害倍率 1.0 → chargeDamageMultiplier(1.25)
     击飞倍率 1.0 → chargeKnockbackMultiplier(1.15)
 → 松手 ReleaseCharge() → TryAttack(带倍率的克隆数据)
```

### 6.11 连段（Jab 三连）

```
jab1 命中/结束 → 在 IsInComboWindow() 内再次按攻击 → jab2 → jab3（终结）
AdvanceCombo() 维护 comboStep
连段窗口用 animator 的 normalizedTime 判断（comboWindowStart=0.3 / comboWindowEnd=1.0）
```

**为什么用 `normalizedTime` 不用秒**：不同角色 jab 剪辑长度不同（Rogue 0.339s / Knight 0.400s / Barbarian 0.456s，实测），用秒会让快角色窗口过宽、慢角色窗口过窄。用归一化时间则"剪辑放到 30%~100% 之间可以接下一段"对所有人都一致。

### 6.12 受身（Tech）

- 被击飞、即将落地时按护盾键（`TechInputHeld`）→ `PerformTech()`
- 效果：以 `techBounceSpeed = 6` 弹起，`techInvincibleTime = 0.5s` 无敌，并形成"受身起身"动画
- 这是高手的核心防御手段，也是"深度"的体现（答辩时可以演示）

### 6.13 UI 数据流

见 §5.5。补充：`UIFlowController` 里 `Battle | Paused | Training` 都会打开 HUD（暂停时 HUD 保留，因为暂停面板是半透明的）。

### 6.14 相机

透视相机，`LateUpdate()` 里：

1. 收集所有存活斗士的位置 → 求包围盒中心
2. 目标距离由包围盒宽度映射到 `[minDistance=17, maxDistance=43]`
3. `Mathf.SmoothDamp` 平滑位置与距离（`moveSmoothTime=0.15` / `zoomSmoothTime=0.3`）
4. 俯角 `cameraPitch = 6°`，焦点高度 `focusHeight = 0.5`
5. 震屏叠加（`Shake`）

**必须 `LateUpdate`**：`Update` 里角色还没动完，相机会抖。

---

## 七、数据结构一览

### 7.1 FighterData（ScriptableObject，每角色一份，492 行定义）

| 分组 | 字段 | 说明 |
|---|---|---|
| 身份 | `fighterName` / `portraitIcon` / `fighterPrefab` | 显示名、立绘、预制体 |
| 移动 | `weight` / `walkSpeed` / `runSpeed` / `airSpeed` / `jumpForce` / `jumpCount` / `fallSpeed` / `fastFallSpeed` | 见 §7.5 六角色对照 |
| 死字段 | `doubleJumpForce` / `airDodgeCount` | 声明存在但**从未实现** |
| 视觉 | `weightClass` / `uiColor` | 体重档、UI 主题色 |
| 招式 | **23 个 AttackData 槽** | 见 §7.2 |
| 皮肤 | `List<SkinEntry> skins` | `skinName` / `skinPrefab` / `skinPortrait` |
| 配色 | `List<Material> palettes` | Synty FantasyRivals 4 套调色板 |
| 技能 | `SpecialKind` 四槽（N/S/U/D） | 见 §7.4 |
| AI | `aiArchetype`（0=Melee / 1=Ranged） | 决定 AI 的接近策略 |

提供方法：`GetSkinPrefab/GetSkinName/GetSkinPortrait/SkinCount/PaletteCount/GetPalette`（越界回退默认值）。

**皮肤 vs 配色（容易混淆，答辩常被问）**：
- **皮肤** = 整套模型级替换：各自一个变体预制体，共享同一 Avatar（所以动画通用），能换装备外形。
- **配色** = 同一模型换图集材质：只换颜色，不能换外形，成本极低。
- 两者可叠加：选皮肤 A + 配色 3。

### 7.2 AttackData（内嵌 class，不是 SO）

一个 AttackData 有 5 组字段：

| 组 | 字段 | 要点 |
|---|---|---|
| 动画 | `animIndex` | 写进 Animator 的 `AttackType` 整数参数；**23 个槽各有一个固定值，见下表** |
| 伤害 | `attackName` / `damage` / `shieldDamage` | `attackName` 还被根运动白名单按名字匹配 |
| 击飞 | `knockbackAngle` / `knockbackBase=8.4` / `knockbackGrowth=5` / `hitstunOverride=-1` | 默认值已按 Smash 惯例缩放过：旧版 30/50 会让击飞速度到 100+，硬直映射全线封顶 |
| 时间 | `startupTime=0.1` / `activeTime=0.1` / `recoveryTime=0.2` | 秒；但实际判定由动画事件驱动，这三个值用于 AI 预判与帧数据面板 |
| 打击感 | `hitstopDuration=0.05` | 命中停时长（× `GameSettings.hitstopScale`） |
| 取消 | `canSpecialCancel`（**生效**）/ `cancelIntoAttacks`（死）/ `canJumpCancel`（死） | 只有必杀取消实现了 |
| 表现 | `hitEffectPrefab` / `pixelFxId` / `pixelFxCastId` | 像素特效优先，空则回退 3D 粒子 |
| 判定 | `hitboxOffset` / `hitboxSize` / `rangedAttack` / `projectilePrefab` | **`hitboxSize=0` 是经典坑，见 §9.4** |

### 7.3 23 个招式槽与 animIndex 权威映射

| # | 槽位 | animIndex | 说明 |
|---|---|---|---|
| 1-3 | `jab1` `jab2` `jab3` | 0 1 2 | 地面轻击三连（jab1 本来就是 0，判"全 0 bug"要看是否所有槽都是 0） |
| 4-6 | `tiltSide` `tiltUp` `tiltDown` | 10 11 12 | 强攻击；tiltDown 地面时会带小跳 |
| 7-9 | `smashSide` `smashUp` `smashDown` | 20 21 22 | 蓄力攻击 |
| 10-14 | `aerialNeutral` `aerialForward` `aerialBack` `aerialUp` `aerialDown` | 30 31 32 33 34 | 空中五招 |
| 15-18 | `specialNeutral` `specialSide` `specialUp` `specialDown` | 40 41 42 43 | 必杀四招 |
| 19 | `grab` | （空） | 抓取不走 AttackType |
| 20-23 | `throwForward` `throwBack` `throwUp` `throwDown` | 50 51 52 53 | 四方向投 |

**坑**：`animIndex` 是整数序号（0/10/20/30/40/50 起跳，每档留 10 位余量），不是数组下标；改顺序不影响，但改**数值**会让 Animator 播错动画（因为 Controller 里按整数分支）。

### 7.4 SpecialKind（策略模式落点）

```csharp
public enum SpecialKind {
    LegacyAuto = 0,   // 有 projectilePrefab 就投弹，specialUp 就瞬移（旧角色兼容）
    Projectile = 1,   // 纯投射物
    MeleeHitbox = 2,  // 纯近身判定
    Charge = 3,       // 蓄力型
    Reflect = 4,      // 反弹型
    Dash = 5          // 位移型
}
```

**六角色实际分配**（`specialNeutral/Side/Up/Down`）：

| 角色 | N | S | U | D |
|---|---|---|---|---|
| Archer | 0 | 1 | 1 | 2 |
| Barbarian | 0 | 2 | 2 | 2 |
| Knight | 0 | 2 | 2 | 2 |
| Mage | 0 | 1 | 1 | 2 |
| Paladin | 0 | 2 | 5 | 2 |
| Rogue | 0 | 2 | 5 | 2 |

（数字对应 SpecialKind 枚举值。Archer/Mage 的 Side/Up 是投射物，Paladin/Rogue 的 Up 是位移，Barbarian/Knight 全近身。）

### 7.5 六角色数值对照（实测自 `FD_*.asset`）

| 角色 | weight | walkSpeed | runSpeed | airSpeed | jumpForce | jumpCount | AI 原型 |
|---|---|---|---|---|---|---|---|
| Archer 射手 | 85 | 6.5 | 9.0 | 7.0 | 13 | 2 | 远程 |
| Barbarian 野蛮人 | 120 | 4.0 | 6.0 | 4.5 | 13 | 2 | 近战 |
| Knight 剑士 | 110 | 2.8 | 5.5 | 3.5 | 14 | 2 | 近战 |
| Mage 法师 | 75 | 5.5 | 8.0 | 7.5 | 14 | 3 | 近战 |
| Paladin 圣骑士 | 105 | 4.8 | 7.5 | 5.5 | 11 | 2 | 近战 |
| Rogue 游侠 | 80 | 7.0 | 10.0 | 8.0 | 12 | 2 | 近战 |

**设计意图（答辩可讲）**：
- 体重与速度成反比（Barbarian 120/4.0 最慢最耐打，Rogue 80/10.0 最快最脆），这是平台格斗的标准做法（重量影响击飞距离，速度影响机动）。
- 法师 `jumpCount=3` 是唯一的二段跳角色，用机动性换伤害。
- 圣骑士 `jumpForce=11` 最低，但护盾与必杀位移强，定位是"站桩反击型"。

### 7.6 GameSettings（全局 SO，202 行）

| 字段 | 状态 | 说明 |
|---|---|---|
| `stockCount` | **生效** | 命数 |
| `matchTimeSeconds` | **生效** | 时间制时长 |
| `damageRatio` | **生效** | 伤害倍率 |
| `enableTeamMode` | **生效** | 团队模式 |
| `respawnTime` | **生效** | 重生延迟 |
| `hitstopScale` | **生效** | 命中停缩放 |
| `shieldMaxHP` | **生效** | 护盾上限 |
| `shieldRegenPerSecond` | **生效** | 护盾恢复 |
| `blastZoneWidth` / `blastZoneHeight` | **死字段** | 真值在 `StageData` |
| `enableItems` / `itemSpawnInterval` / `maxItemsOnField` | **死字段** | 道具系统未做 |
| `respawnInvincibilityFrames` / `shieldSize` / `enableFriendlyFire` | 未标注但无消费者 | 未实现 |

### 7.7 输入参数表（Animator 参数，代码写 / 动画读）

| 参数 | 类型 | 写入点 | 用途 |
|---|---|---|---|
| `State` | int | `FighterController.UpdateAnimation` | 13 态，**顺序不能改**（枚举值直接当参数值） |
| `Speed` | float | 同上 | 走/跑混合树 |
| `IsGrounded` | bool | 同上 | 落地/空中动画 |
| `AttackType` | int | `SetAttackAnim` | animIndex，决定播哪一招 |
| `HitDirection` | int/float | `EnterHitstun` | 受击方向 |
| `IsShielding` | bool | `SetShielding` | 护盾动画 |

### 7.8 Animator Controller 结构

每角色一个 `AC_<Role>.controller`（75KB 左右），共 6 个 + 1 个 `FighterAnimator.controller`（模板）。

- **双层设计**：Base Layer（移动/待机/跳跃）+ Action Layer（攻击/受击，权重由代码控制）。
- 为什么分两层：攻击动画必须能打断移动动画但不能被移动动画覆盖；用一层 + AnyState 过渡会导致"走着走着突然切回走路"。
- 138 个普通技剪辑（`Clips/CharSet`）+ 24 个必杀剪辑（`Clips/Specials`），每角色 23 招 + 若干动作。

---

## 八、已实现 vs 未实现

### 8.1 已实现（可用，143 项，明细见 `Docs/16_功能清单与进度追踪.md`）

**核心玩法**
- 4 人混战 / 1v1 / 2v2 团队，命数制与时间制
- 6 个角色，每人 23 招（含 4 必杀），共 138 个招式动画
- 移动（走/跑/跳/二段跳/速降）、土狼时间、跳跃缓冲、输入缓冲
- 攻击体系：Jab 三连、强攻击、蓄力 Smash、空中五招、必杀四招、抓取 + 四方向投
- 防御体系：护盾（有 HP）、盾反（10 帧窗口）、破盾（3 秒硬直）、受身（Tech）
- 击飞公式 + 分段硬直 + 命中停 + 震屏 + 特效 + 拖尾
- 死亡/扣命/重生（1.6 秒无敌）/淘汰/胜负判定

**模式**
- 训练场：慢动作（0.5x）、CPU 开关、无敌、5 种摆位、伤害设置、帧数据面板、判定框叠加
- 锦标赛：4/8/16 人单败淘汰，自动轮空
- 联赛：单循环圆桌轮转，积分 + 三级 tiebreaker
- 团队赛：2v2，队伍免伤
- 闯关：8 关 + 2 Boss，S/A/B/C 评级，杀戮尖塔式地图
- 无尽：波次递增，命数/续关
- 挑战：8 条独立挑战（连段/伤害/盾反/无伤等）

**表现与工程**
- 5 张舞台（Arena / Colosseum / Dungeon / Forest / Tower），透视相机 + 视差背板 + 后处理
- 6 角色 × 3 套外观（默认 + `Fighter_<角色>_Skin1/Skin2` 两个变体预制体）× 4 套配色（Synty 材质调色板）
- UI 皮肤系统（深胡桃木 + 金框，运行时自举）
- 剧情层：6 角色专属章节 + 程序化 CG（有美术用美术，没有就现画）+ 配音台词
- 对战历史、个人统计、设置持久化（原子写）
- 68 个编辑器向导（可重跑的构建工具）
- 手机虚拟按键（摇杆 + 6 键 + 暂停/返回，仅移动平台自举）

### 8.2 未实现 / 死代码（重要，答辩时如实说明）

| 项 | 状态 | 说明 |
|---|---|---|
| `TauntPressed` | 写入但无消费方 | 嘲讽功能未做（`InputManager.cs:56/363/582`） |
| `attackTimer` | 只写不读 | `FighterController.cs` 四处赋值，`FrameMeter` 自记时间不依赖它 |
| `OnPlayerScored` | 声明无 Invoke | `MatchManager.cs:96` |
| `doubleJumpForce` / `airDodgeCount` | 死字段 | `FighterData.cs:43/46` |
| `cancelIntoAttacks` / `canJumpCancel` | 死字段 | 仅 `CloneAttackData` 复制，无逻辑读取 |
| `GameSettings` 的道具与出界字段 | 死字段 | 见 §7.6 |
| 局域网联机 | **主动裁剪** | 方案保留在 `Docs/14_局域网联机扩展方案.md`，未实施 |
| 手机双人 | 未做 | 需要两套虚拟键或分屏 |
| 手机面板级返回 | 未做 | 各面板读 K/小键盘2/Esc，手机都没有；已补 `buttonEast` 但面板未适配 |
| 道具系统 | 未做 | SO 字段预留 |

**已过时的旧结论（不要照抄旧文档）**：
- `CalculateFinalDamage` **已被使用**（`FighterController.cs:1757`），不是死方法。
- `StageData` **已被大量使用**（`GameSettings.selectableStages` / `StageManager.LoadStage` / `StageSelectPanel` / `StageBackdrop.cameraBounds`），不是"整个类未读取"。
---

## 九、上手路径（给自己复习用 / 给答辩老师讲用）

### 9.1 第 1 步：把项目跑起来

1. Unity Hub 打开 `G:\Unity2022Project\SuperSmashLike`（Unity 2022.3.62f3）。
2. 打开场景 `Assets/_Game/Scenes/BattleTest.unity`。
3. 直接 Play：`GameManager.skipToBattle` 如果勾了会直接进战斗；不勾则从标题开始。
4. 想快速看战斗：勾 `skipToBattle`，或从主菜单选「单人 → 1v1 → 选人 → 选图 → 开始」。

### 9.2 第 2 步：读代码的顺序（按理解成本递增，别一上来读 FighterController）

| 顺序 | 文件 | 为什么先读它 | 预计耗时 |
|---|---|---|---|
| 1 | `Data/FighterData.cs` | 先知道"数据长什么样"，后面所有逻辑都是消费这些字段 | 30 分钟 |
| 2 | `Data/GameSettings.cs` | 全局规则参数，理解"哪些能调" | 15 分钟 |
| 3 | `Character/FighterStateMachine.cs`（155 行） | 最小的完整状态机，理解 13 态与转换表 | 30 分钟 |
| 4 | `Combat/DamageSystem.cs`（122 行） | 纯函数，公式一目了然 | 20 分钟 |
| 5 | `Combat/Hitbox.cs` + `HitboxEventRelay.cs` | 理解"动画事件驱动判定"这个核心设计 | 40 分钟 |
| 6 | `Input/InputManager.cs` + `InputBuffer.cs` | 理解输入层与决策优先级 | 60 分钟 |
| 7 | `Managers/MatchManager.cs` | 理解一局比赛的完整生命周期 | 60 分钟 |
| 8 | `Character/FighterController.cs`（2670 行） | **最后读**。按 region 分块读（见 §9.3） | 3 小时 |
| 9 | `Character/CPUPlayer.cs` | 理解 AI 为什么不能碰状态机内部 | 1 小时 |
| 10 | `Core/GameManager.cs` + `UI/UIFlowController.cs` | 全局状态与 UI 映射 | 40 分钟 |
| 11 | `Core/CompetitionManager.cs` | 赛事层（可选，最复杂的外围） | 2 小时 |

### 9.3 `FighterController` 的 9 个 region（按这个顺序读，不要从头读到尾）

| # | region | 行范围 | 内容 |
|---|---|---|---|
| 1 | Inspector 配置 | L36–L216 | 所有可调参数（读注释，很多坑写在里面） |
| 2 | 运行时状态 | L217–L302 | 当前状态、计时器、统计 |
| 3 | 事件 | L303–L311 | 4 个 Action 字段 |
| 4 | Unity 生命周期 | L312–L588 | `Awake` / `Start` / `Update` / `FixedUpdate` / `OnDestroy` |
| 5 | 核心私有逻辑 | L589–L983 | **按 Update 顺序排列**：`UpdateTimers` → `UpdateGravity` → `UpdateMovement` → `UpdateAnimation` → `TryPerformJump` |
| 6 | 公开 API—输入层 | L984–L1699 | `SetShielding` / `TryJump` / `TryAttack` / `TrySpecial` / `TryGrab` / `StartCharge` / `ReleaseCharge` |
| 7 | 公开 API—战斗系统 | L1700–L2427 | `ApplyDamage` / `ApplyKnockback` / `PerformParry` / `PerformTech` / `PerformThrow` / `Respawn` / `Kill` |
| 8 | 私有工具 | L2428–L2648 | 连段窗口、动画参数、克隆、诊断 |
| 9 | 调试可视化 | L2649–L2670 | `OnDrawGizmosSelected` |

### 9.4 改代码前必读的"陷阱清单"（13 条，每条都是踩过的坑）

1. **`AttackData` 是 class，不是 struct**：`TryAttack(data)` 必须 `CloneAttackData(data)` 后再改（蓄力倍率会污染 SO 资产，退出 Play 后资产被永久改掉）。这是全项目最经典的坑。
2. **`OnTriggerEnter2D` 是边沿触发**：同一个判定框第二次攻击不会触发，必须在 `Activate()` 里 `collider.enabled = false; collider.enabled = true;` 强制翻转。
3. **`hitboxSize = 0` 等于打不到人**：`HitboxEventRelay` 会直接覆盖预制体的 collider 尺寸，如果既没配 `pixelFxId` 又没配 `hitboxSize`，会打一次 `Debug.LogWarning` 然后零尺寸判定。
4. **`animIndex` 全 0 会让 23 招播同一动画**：判据不是"jab1 是 0"（它本来就是 0），而是"**所有槽位都是 0**"。
5. **命中停必须用 `WaitForSecondsRealtime`，恢复时必须还原 `GameManager.BaseTimeScale`**：硬写 1 会破坏慢动作训练模式。
6. **`Invoke` 一个没有订阅者的委托会 NRE**：本项目全部用 `?.Invoke`。
7. **订阅必须在 `OnDisable`/`OnDestroy` 成对退订**：`MatchManager` 用字典存委托引用来精确退订（匿名 lambda 无法 `-=`）。
8. **`AddComponent` 在编辑期不触发 `Awake`**（除非 `[ExecuteAlways]`）：编辑器向导里手工 `Awake`/反射补状态。
9. **状态机 `TransitionTo` 被拒时只记日志不报错**：如果角色"卡住不动"，先开 `DebugChannel.State` 看切换被拒的日志。
10. **`DebugChannel` 未打开时 `SmashDebug.Log` 一条都不输出**：看起来像"某函数从没被调用"，是假阴性。
11. **协程竞态用令牌（token）解决**：`knockbackToken` / 击飞协程；`Reset` 时清令牌。
12. **动画剪辑缺 `RootT.y` 会让角色下沉**：修法是 `RebaseRoot()`（拉到 Idle 站立高度 0.894，x/z 限幅 ±0.35）。
13. **`AnimatorOverrideController` 的键是"原始剪辑名"不是状态名**：且多个状态复用同一剪辑时无法分别覆盖 → 本项目改为每角色克隆 Controller 后按状态名换 `motion`。

### 9.5 快速定位问题的调试入口

| 现象 | 先看哪里 |
|---|---|
| 打不到人 | `DebugChannel.Combat` + `HitboxEventRelay` 的 warning；查 `hitboxSize` / 动画事件是否存在 |
| 角色卡住不动 | `DebugChannel.State` 看"切换被拒"；看 `CanAct()` |
| 输入没反应 | `DebugChannel.Input`；查 `bindingMask` 是否正确组（单人/双人/手机不同） |
| 击飞距离不对 | `DamageSystem` 三个公式 + `AttackData` 的 `knockbackBase/Growth` |
| 角色沉到地里 | 动画剪辑 `RootT.y`（§9.4 第 12 条） |
| 暂停按两次没反应 | `GameManager.TogglePause` 的同帧去重（M26 加的）与 0.2s 冷却 |
| 相机会抖 | 是否写在 `Update` 而不是 `LateUpdate` |

---

## 十、完整执行链路：从按键到击飞（代码级）

### 10.0 先建立时间轴概念

Unity 一帧的固定顺序（本项目依赖这个顺序）：

```
FixedUpdate（可能 0~N 次，物理）
 → Update（每帧一次，逻辑）
 → 协程（yield return null 的在 Update 之后）
 → LateUpdate（相机）
 → 渲染
 → 帧末（End of frame，协程 yield return new WaitForEndOfFrame）
```

**本项目的用法**：
- 物理位移 / 重力 / 击飞速度 → `FixedUpdate`
- 输入决策 / 计时器 / 动画参数 → `Update`
- 相机 → `LateUpdate`
- 命中停 → `WaitForSecondsRealtime`（不受 timeScale 影响）
- 截图 / 写盘 → `EndOfFrame`

### 10.1 阶段 0：开局注册链（一次性）

```
GameManager.StartMatch() → SwitchState(Battle)
 → MatchManager.OnGameStateChangedHandler(GameState.Battle)
     ├ StartCoroutine(MatchFlow())
     │    ├ 倒计时 3 秒（countdownTime）
     │    ├ SubscribeFighterEvents 每个斗士
     │    ├ SpawnAndBindHUD
     │    └ IsMatchActive = true
     └ FighterSpawnService.SpawnForCurrentMatch()
          ├ 按 slotKinds 生成 4 个斗士（或更少）
          ├ 每个绑 InputManager（人类）/ CPUPlayer（CPU）
          └ GameManager.RegisterFighter(fighter)
```

### 10.2 阶段 1：输入采集（事件驱动，发生在任意帧）

```
玩家按 J
 → Input System 底层产生 Action 事件
 → InputBinding.Matches 检查 bindingMask（只有匹配组的动作才触发）
 → InputManager.OnAttackCtx（started）
     AttackPressed = true; AttackPressTime = Time.time
 → （同一帧内可能还有 canceled 回调）
```

**注意**：回调里**只写字段**，不做任何游戏逻辑。

### 10.3 阶段 2：输入决策（`InputManager.Update`，每帧消费）

见 §6.2 的八步优先级。核心是"空中 / 地面有方向 / 地面无方向"三分支，决定出哪一招。

### 10.4 阶段 3：攻击起手（`FighterController.TryAttack`）

```
TryAttack(AttackData data)
 ├ 状态机 CanAct()？不能 → return
 ├ data == null → return
 ├ data = CloneAttackData(data)          ← 关键
 ├ isAttacking = true
 ├ attackData = data
 ├ StateMachine.TransitionTo(Attack)
 ├ SetAttackAnim(data)  → animator.SetInteger("AttackType", data.animIndex)
 └ 起手特效（若有 pixelFxCastId）
```

### 10.5 阶段 4：状态 → 动画（分两步，隔 1~2 帧）

```
状态机 CurrentState = Attack
 → OnStateChanged 触发
 → FighterController.UpdateAnimation()
      animator.SetInteger("State", (int)Attack)
      animator.SetInteger("AttackType", animIndex)
 → Animator 状态机匹配到对应状态
 → 下一帧开始播放剪辑
```

**为什么隔 1~2 帧**：Animator 的参数变化要到下一次 `Animator.Update` 才生效。

### 10.6 阶段 5：动画事件 → 判定框

见 §4.4。这是本项目最值得讲的设计。

### 10.7 阶段 6：命中检测（物理引擎回调）

```
Physics2D 检测到 Hitbox 的 Trigger 与其他 Collider 重叠
 → Hitbox.OnTriggerEnter2D(other)
     ├ 已命中过 → return
     ├ other 没有 Hurtbox → 试着取 FighterController
     ├ 队伍免伤检查
     ├ 无敌检查
     → ApplyDamage
```

### 10.8 阶段 7：伤害结算（`FighterController.ApplyDamage`）

见 §5.3。要点：先累加伤害再算击飞。

### 10.9 阶段 8：击飞应用（`ApplyKnockback`）

```
ApplyKnockback(dir, speed, hitstunOverride)
 ├ knockbackToken++（作废旧协程）
 ├ knockbackVelocity = dir * speed
 ├ isInKnockback = true
 ├ StateMachine.TransitionTo(Knockback)
 ├ 打拖尾（knockbackTrailMinSpeed = 6）
 ├ hitstun = hitstunOverride >= 0 ? hitstunOverride : DamageSystem.CalculateHitstun(speed, ...)
 └ StartCoroutine(EndHitstunAfter(hitstun))
```

### 10.10 阶段 9：物理表现（`FixedUpdate`）

```
FixedUpdate()
 ├ 击飞中：rb.velocity = knockbackVelocity，逐帧减速
 ├ 地面检测：OverlapCircle
 └ 出界判定由 BlastZone 的 Trigger 负责
```

### 10.11 阶段 10：打击感三件套

1. **命中停**：`Time.timeScale = hitstopScale`，`WaitForSecondsRealtime(duration)` 后还原。
2. **震屏**：`CameraManager.Shake(amplitude, duration)`，振幅按伤害分级。
3. **特效**：`VfxManager.SpawnHit(tier)` + 音效（`SelectHitSfx` 按伤害选）。

### 10.12 阶段 11：UI 刷新（事件订阅方，与上面并行）

```
OnDamaged → DamageDisplay 更新百分比
OnTimerUpdated → HUD 计时器
OnGameOver → ResultsPanel
```

### 10.13 阶段 12：硬直结束（协程）

```
EndHitstunAfter(hitstun)   // 协程
 ├ WaitForSeconds(hitstun)
 ├ if (token 已变) return          ← 令牌校验
 ├ isInKnockback = false
 ├ knockbackVelocity = zero
 └ StateMachine.TransitionTo(IsGrounded ? Idle : Fall)
```

### 10.14 阶段 13：出界 → 扣命 → 重生

见 §6.7。

### 10.15 完整调用时序图（一条链路全貌）

```
[玩家]        [InputManager]     [FighterController]     [Animator]      [HitboxEventRelay]  [Hitbox]   [Target]
  按 J   →   OnAttackCtx(写字段)
              Update(): 决策
                TryAttack(jab1)  →  CanAct? → Clone → isAttacking=true
                                    TransitionTo(Attack)
                                    SetAttackAnim
                                                                 Animation 开始播
                                    UpdateAnimation → SetInteger(State/AttackType)
                                                                 剪辑播放
                                                                 事件 Activate@0.13s
                                                                          →  Activate()
                                                                                 尺寸/朝向
                                                                                 collider off→on
                                                                                             OnTriggerEnter2D
                                                                                             ApplyDamage
                                                                                             OnDamaged → HUD
                                                                                             击飞/硬直
                                                                                             命中停/震屏/特效
```

### 10.16 跨模块接口清单（改代码前先看这张）

| 调用方 | 被调方 | 接口 | 说明 |
|---|---|---|---|
| InputManager | FighterController | `TryAttack/TrySpecial/TryJump/TryGrab/SetShielding/StartCharge/ReleaseCharge` | 输入层只调这些 |
| Hitbox | FighterController | `ApplyDamage(AttackData, FighterController)` | 判定 → 结算 |
| HitboxEventRelay | Hitbox | `Activate()` / `Deactivate()` | 动画 → 判定 |
| FighterController | MatchManager | `RegisterFighter` / 事件订阅 | 注册与回报 |
| MatchManager | GameManager | `EndMatch()` / `SwitchState` | 一局结束 |
| CompetitionManager | GameManager | `RequestCompetitionMatch` / `StartMatch` | 赛事驱动对局 |
| 各面板 | GameManager | `SwitchState` / `StartMatch` / `TogglePause` | UI 只发请求 |
| 各面板 | CompetitionManager | `ContinueFromResult` / `StartTournament` … | 赛事推进 |
| StoryDirector | 各面板 | `GateArcadeNode(...)` | 剧情插入 |
| InputRebindService | InputManager | `ApplyTo(runtimeAsset)` + `OnOverridesChanged` | 改键 |

---

## 十一、代码编写原理与设计意图（为什么这么写）

### 11.1 主循环纪律：三种 Update 各有其职

| 回调 | 放什么 | 放错会怎样 |
|---|---|---|
| `FixedUpdate` | 刚体速度、重力、击飞位移 | 放 `Update` → 帧率不同跳跃高度不同 |
| `Update` | 计时器、输入决策、动画参数 | 放 `FixedUpdate` → 高帧率下丢输入 |
| `LateUpdate` | 相机跟随 | 放 `Update` → 相机抖 |
| `WaitForSecondsRealtime` | 命中停 | 放 `WaitForSeconds` → timeScale≈0 时永久卡住 |

### 11.2 决策与执行分离

`InputManager`（决策：按 J 该出 jab1 还是 aerialNeutral）与 `FighterController`（执行：给定一招，怎么播动画、开判定、结算）彻底分开。

**好处**：
- 换输入设备只改 InputManager（M26 加虚拟按键就是只加一层，没有动 FighterController）。
- 接 AI 只改 CPUPlayer（AI 直接产出"我想打哪一招"，走同一个 `TryAttack` 入口，所以 AI 和玩家的出招规则完全一致，无法作弊）。
- 可以做回放/帧同步（输入序列 = 决策结果序列）。

### 11.3 事件驱动 vs 轮询：怎么选

| 场景 | 选择 | 理由 |
|---|---|---|
| 攻击命中、状态变化、游戏状态 | **事件**（`Action`） | 低频、需要多方响应、不关心帧序 |
| 移动输入、护盾按住 | **轮询**（字段） | 高频、每帧都要用、事件会有丢失风险 |
| 相机跟随、UI 数值 | **轮询**（每帧读只读属性） | 必须同帧一致，事件会分散在帧内不同时刻 |

### 11.4 引用类型陷阱：`AttackData` 是 class

`FighterData.attackData` 是 SO 资产里的共享实例。`TryAttack` 直接改会永久污染资产（Editor 里退出 Play 也回不去）。所以要 `CloneAttackData`。

**代价**：每次攻击都 new 一个对象 → GC。本项目的取舍：攻击频率远低于每帧，可接受；如果要极致零 GC，可改成"预分配 23 个运行期槽位，每次攻击把 SO 的值 copy 进槽位"。

### 11.5 边沿触发陷阱：`OnTriggerEnter2D`

Unity 的 `OnTriggerEnter2D` 只在"开始重叠"时触发一次。同一判定框连续两段攻击，中间没有真正离开过，就不会再触发。**修法**：`Activate()` 里强制 `enabled=false → true`，物理引擎会重新发出 Enter。

### 11.6 令牌机制：协程竞态的解药

`int knockbackToken`：每次开始新的击飞就 `++`；协程里先记下自己的 token，醒来后比对，不一致就 `return`。

**为什么不用 `StopCoroutine`**：`StopCoroutine` 需要保存 `Coroutine` 句柄，而句柄可能被提前清空（多个入口）；令牌是单向递增，可靠性更高，而且不依赖协程引用。

### 11.7 协程 vs 计时器 vs `Invoke`

| 方案 | 用在哪 | 为什么 |
|---|---|---|
| 协程 | 硬直结束、命中停、延迟重生、开场流程 | 需要"等一段时间后做一件事"，且要能被令牌作废 |
| 计时器字段（`UpdateTimers` 递减） | 无敌剩余、闪白剩余、重生锁定 | 每帧都要读当前剩余量（UI/逻辑判断） |
| `Invoke` | **本项目基本不用** | 无法取消、无法传参、反射开销、名字字符串易错 |

### 11.8 状态机设计：集中式转换规则表

`CanTransitionTo(newState)` 用 switch 集中表达"谁能到谁"，而不是散落在各个动作分支里。好处：
- 非法转换一处拦截（比如"Grab 不能直接到 Jump"）。
- 新增状态只改一处。
- "切换被拒"可以打日志，排障时一眼看出卡在哪。

**两条铁律**：
1. `Dead` 不能 `TransitionTo(Idle)`，重生必须走 `Initialize(Idle)`（因为 Dead 的规则里没有出口）。
2. **外部禁止调 `TransitionTo`**（尤其 AI）；AI 只能通过 `FighterController` 的 public 方法间接驱动状态。CPUPlayer 源码注释原文写的就是这条。

### 11.9 对象池：为什么投射物必须用

投射物每帧可能生成（射手连射）、寿命 2 秒、数量可达几十个。`Instantiate/Destroy` 每次都有堆分配 + GC。对象池把分配前置到第一次使用，之后只有 `SetActive` 切换。

**本项目的池特性**：用**预制体名字**做 key；`Spawn` 不实例化只激活；`Despawn` 只失活**禁止 Destroy**（否则池会空）。

### 11.10 ScriptableObject 数据驱动

**为什么用 SO 而不是 JSON/CSV**：
- 编辑器里可视化编辑 + Inspector 引用（能直接拖预制体）。
- 资源依赖 Unity 管理（打包自动带进去）。
- 不用写解析代码。

**代价**：运行时修改会污染资产（§11.4）、版本控制是二进制不好 diff。

### 11.11 防御性编程四原则

1. **空引用先判**：`if (target == null) return;`（Unity 的 `== null` 已重载，能识别已销毁对象）。
2. **单例可能不存在**：`if (MatchManager.Instance != null)`，因为训练场/编辑器预览里可能没有。
3. **越界回退默认值**：`GetSkinPrefab(index)` 越界返回默认皮肤而不是抛异常。
4. **日志分级**：`SmashDebug.LogError` 不受开关控制（真的错误），其余走通道（性能考虑）。

### 11.12 Inspector 参数暴露原则

- 外部可调的放 `[Header]` 分组，加 `[Tooltip]` 中文说明。
- 内部实现细节用 `[HideInInspector]` 或 private + `[SerializeField]`。
- 一组相关参数用 `[Range]` 限定范围（如 `spinSwingDeg` 限 0~60）。

### 11.13 委托订阅的对称性

`OnEnable` 订阅 → `OnDisable` 退订；`Start` 订阅（需要单例就绪时）→ `OnDestroy` 退订。**绝不在 `Awake` 订阅**（此时其他单例可能还没初始化）。

`MatchManager` 的做法：注册时把 lambda 存进字典，退订时用字典里的同一引用 `-=`。这是"匿名 lambda 无法退订"的标准解法。

### 11.14 时间源唯一性

全局只有两个时间源：
- `Time.timeScale`（由 `GameManager.ApplyTimeScale` 独家写：`baseTimeScale * (externalFreeze ? 0 : 1)`）
- `Time.unscaledDeltaTime` / `WaitForSecondsRealtime`（UI 动画、命中停、选人页模型旋转）

**任何业务代码都不许直接写 `Time.timeScale`**，否则慢动作训练模式会被别的系统覆盖。

### 11.15 命名与组织规范

- 文件名 = 类名（Unity 要求 MonoBehaviour 必须一致）。
- namespace = `SuperSmashLike.<目录名>`（`Core`/`Character`/`Combat`/`InputSystem`/`Managers`/`Stage`/`Training`/`UI`）。
- 7 个文件没有 namespace（历史遗留：`VisualRootMotion` / `HitboxSceneSync` / `TestArenaRuntime` / `CountdownUI` / `DamageDisplay` / `FrameMeter` / `StockDisplay`），`FighterData` 也在全局。
- 事件字段命名 `OnXxx`；私有字段 `_camelCase`；常量 `PascalCase`。
- 注释风格：`【做什么】/【为什么这样存】/【调用时机】/【坑】` 这类中文方括号段落，全项目统一。

### 11.16 这个项目的技术债与改进方向（诚实版）

| # | 技术债 | 影响 | 建议 |
|---|---|---|---|
| 1 | `FighterController` 2670 行 6 类职责 | 改一处容易碰坏另一处，新人难读 | 拆成 `MovementController` / `CombatResolver` / `DefenseController` / `GrabController` / `FighterStats` |
| 2 | 核心算法零单测 | 改公式无回归保护 | `DamageSystem`、`TournamentBracket`、`LeagueScheduler` 都是无 Unity 依赖的纯逻辑，可直接 NUnit |
| 3 | UI 输入三套写法并存 | 加新设备要改三处 | 统一收口到 `MenuInput` 一层 |
| 4 | 暂停双通道（Action + KeyHintBar 轮询） | 靠 0.2s 冷却去重，设计债 | 收敛成一个入口 |
| 5 | 无 asmdef，全在一个程序集 | 编译慢、边界不清 | 按层拆 asmdef（Core / Combat / UI / Editor） |
| 6 | 动画剪辑全量打包（197 个 138MB） | 包体大 | 改 Addressables 按需加载 |
| 7 | 死字段/死事件残留（§8.2） | 误导阅读 | 清理或标注 `[Obsolete]` |
| 8 | `GameManager` 承担槽位配置 + 状态机 + 时间源 | 三个关注点耦合 | 槽位配置拆成 `MatchConfig` |

---

## 十二、工程化：68 个编辑器向导（本项目的"隐形核心"）

### 12.1 为什么需要向导

手工在 Inspector 里配 6 角色 × 23 招 × 每个招式的判定框/动画事件/图标 = 数千次点击，且**不可重现**（换台电脑就没了）。向导把"配置"变成"代码"，可以：
- 重跑（改完数值再跑一遍就一致）
- 自检（跑完打印 `OK n / FAIL m`）
- 版本化（向导本身就是代码，进 git）

### 12.2 三层结构

```
MenuItem 入口（菜单可点）
    ↓
静态方法入口（批处理 -executeMethod 可调）
    ↓
核心逻辑（加载资产 → 改字段 → AssetDatabase.SaveAssets → 断言）
```

批处理调用方式：

```powershell
& "G:\Unity6Hub\Unity2022\Editor\Unity.exe" -batchmode -nographics -quit `
  -projectPath "G:\Unity2022Project\SuperSmashLike" `
  -executeMethod SuperSmashLike.Editor.XxxWizard.RunAll `
  -logFile "G:\...\xxx.log"
```

### 12.3 分类（68 个）

| 类别 | 数量 | 代表 |
|---|---|---|
| 视觉/舞台搭建 | 12 | `StageVisualWizard`(3668)、`DungeonStageWizard`、`ForestStageWizard`、`StageRuleSetupWizard` |
| 角色/招式配置 | 14 | `CharacterAnimSetWizard`(773)、`SpecialAnimWizard`、`AttackTableWizard`、`WeaponWizard`、`FighterBalanceWizard` |
| 皮肤/立绘 | 6 | `SkinSetupWizard`、`SkinPortraitWizard`、`PortraitIconWizard` |
| UI | 10 | `SettingsPanelWizard`、`UISkinWizard`、`UISkinBakeWizard`、`HudDiamondWizard` |
| 剧情/赛事 | 9 | `M20StoryFlowVerifyWizard`、`M23ArcadeFixVerifyWizard`、`M22CharacterArcadeVerifyWizard` |
| 验证/探针 | 10 | `M24RestartProbe`、`M24RestartResetVerifyWizard`、`M16PanelFlowVerifyWizard`、`TrainingSmokeTest` |
| 音频/特效 | 5 | `AudioSetupWizard`、`PlaceholderSfxGenerator`、`PixelFxWizard` |
| 构建/工具 | 2 | `BuildScript`、`MSYHDynamicFontRebuild` |

### 12.4 验证向导的写法（答辩可讲的"工程化"亮点）

```csharp
// 断言式验证：跑完打印 OK/FAIL，退出码可被 CI 读取
int ok = 0, fail = 0;
foreach (var fd in LoadAllFighters()) {
    if (fd.smashSide != null && fd.smashSide.animIndex == 20) ok++;
    else { fail++; Debug.LogError($"[FAIL] {fd.name} smashSide.animIndex"); }
}
Debug.Log($"[{WIZARD_NAME}] OK {ok} / FAIL {fail}");
if (Application.isBatchMode && fail > 0) EditorApplication.Exit(1);
```

本项目实测的两个验证结果：`M24RestartProbe` OK 11 / FAIL 0；`M23ArcadeFixVerifyWizard` OK 78 / FAIL 0。

### 12.5 UI 皮肤为什么是"运行时自举"而不是向导改场景

这是一个**技术决策**，答辩时可以讲：

- 用编辑器向导打开 `BattleTest.unity` 再保存，Unity 会把整个场景重新序列化：**42353 行 → 58198 行，382 → 538 个 GameObject**（嵌套预制体被展开），回归风险不可接受。
- 所以改为 `UISkinApplier` 在运行时给每个根 Canvas 挂组件：场景文件 **0 改动**，皮肤逻辑集中在一个 1089 行文件里，改样式只改这一个文件。
- 代价：编辑器里看不到最终效果（要 Play 才看到），所以另有一个 `UISkinPreviewWizard` 做离线预览。

### 12.6 UI 九宫格换算（`UISkin.cs` 的核心算法）

Synty 素材的 `spriteBorder` 是**原图像素值**（`Frame_Box_Small_01` 边角 30px、`Frame_Box_04` 边角 150px，差 5 倍），直接 Sliced 会让小控件变形。

换算公式：

```
pixelsPerUnitMultiplier = border / 期望的边角屏幕像素尺寸
```

**上一版的 bug**：按钮 420×56、期望边角 14px、**不限幅** → 边角变成 20px × 2 = 40px，中间只剩 16px，框被压扁得像没换素材。

**修法** `ClampBorder`：边角 ≤ 控件短边 × `borderClampRatio`（默认 0.26），且**必须在 layout 算完之后调用**（否则拿到的短边是 0）。

---

## 十三、性能与优化（实测数据）

### 13.1 数据（2026-11 实测，答辩可引用）

| 指标 | 优化前 | 优化后 | 手段 |
|---|---|---|---|
| 每帧 GC 分配 | 3.77 KB | 3.53 KB | 缓存组件引用、避免 `GetComponent`、事件不产生闭包 |
| 帧率 | 583.2 fps | 616.2 fps | `_aliveScratch` 复用数组（MatchManager 每帧收集存活者不 new List） |
| 动画内存 | 72 MB | 40 MB | 三级压缩（关键帧精简 + 浮点精度 + 去冗余曲线） |
| 图集 | 未统计 | 1 个 SpriteAtlas（`Assets/_Game/Art/UI_Atlas.spriteatlas`） | UI 图集化；Draw Call 收益未单独测量，不编数字 |

### 13.2 主要优化点

1. **对象池**：投射物、命中特效、伤害飘字。
2. **每帧零分配**：`MatchManager._aliveScratch`（预分配 List，每帧 `Clear + Add` 而不是 new）；`_damagedHandlers` / `_killedHandlers` 字典缓存委托。
3. **`SmashDebug` 的调用纪律**：`if (SmashDebug.IsOn(ch)) SmashDebug.Log(ch, $"...")` —— 判断写在 `if` 外面，避免字符串插值产生 GC。
4. **动画按状态复用剪辑**：待机/走路/跳跃共用少量剪辑，攻击才用专属剪辑。
5. **像素特效用 SpriteRenderer 不用 world-space Canvas**：正交相机下 Canvas 要么不渲染要么尺寸错。

### 13.3 已知未优化

- 197 个动画剪辑全量打包（138 MB），启动时不加载但包体大 → 应改 Addressables。
- `AttackData` 每次攻击 `new` 一次克隆对象（见 §11.4）。
- 场景 `BattleTest.unity` 1.6 MB，加载时间未做分段。

---

## 十四、快速索引：按"我想知道…"查

| 我想知道 | 看哪节 |
|---|---|
| 项目有多大 / 用什么技术 | §1 |
| 脚本都干什么 | §2 |
| 模块怎么分层、谁依赖谁 | §3 |
| 模块之间怎么通信 | §4 |
| 数据怎么流 | §5 |
| 某个玩法怎么实现的 | §6（6.1–6.14 逐条） |
| 数据结构长什么样 | §7 |
| 哪些做了、哪些没做 | §8（含死代码清单） |
| 怎么读这个项目 | §9（含陷阱清单 13 条） |
| 从按键到击飞的完整链路 | §10（13 个阶段） |
| 为什么这么设计 | §11（16 条原理） |
| 工程化怎么做 | §12（68 个向导） |
| 性能怎么样 | §13 |
