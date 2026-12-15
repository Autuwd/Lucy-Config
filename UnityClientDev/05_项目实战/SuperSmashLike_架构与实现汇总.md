# SuperSmashLike 项目架构与实现汇总（2026-12-15 校验版）

> 版本：2026-12-15（按当前工程代码逐文件校验后修订；工程 git HEAD `200ed67b`，工作区另有 4 个此前已存在的 TMP 字体资产改动，与本次文档无关）
> 依据：对 `G:\Unity2022Project\SuperSmashLike\Assets\_Game` 下 **140 个运行时脚本（56293 行）** 与 **73 个编辑器脚本（24959 行）** 做逐文件扫描，并核对 4 个场景、41 个 `Prefabs/` 预制体（另有 Resources 下 18 个特效预制体）、197 个动画剪辑（174.6 MB）、7 个 Animator Controller、6 份 FighterData、5 份 StageData 与 29 份 Docs。
> 统计口径（全篇统一）：行数 = `(Get-Content 文件).Count`，**含空行与注释**。用 `Measure-Object -Line` 会因忽略空行少算约 15%，两套数字不要混用。
> 【重要】本文以**代码实际状态**为准。`Docs/01_系统架构设计.md` 里画的 `MovementHandler` / `AttackManager` / `DefenseManager` / `CombatSystem` 等类**在代码中并不存在**，那些职责全部集中在 `FighterController`（2706 行）里。

**与 2026-11-30 旧版的差异（本次校验重点）**

| 项 | 11-30 版 | 本版（12-15） |
|---|---|---|
| 代码规模 | 107 运行时 + 68 编辑器 / 58963 行 | 140 运行时 + 73 编辑器 / 81252 行 |
| 里程碑 | M0–M27 全部交付 | M0–M27 + M28–M32 后期专项（终验修复 / 场景瘦身 / 手柄 UI 对齐 / UI 重构等） |
| 游戏状态 | 10 个 | 9 个（Boot / Title / CharacterSelect / StageSelect / RuleSelect / Battle / Paused / Result / Training） |
| 角色状态 | 未列全 | 13 个（FighterState 未变） |
| AttackData | 未统计字段数 | 23 个槽；AttackData 共 37 个字段 + 只读属性 TotalDuration |
| 单例 | 未统计 | 10 个（7 个公开静态 Instance，3 个像素特效单例用私有 `_instance` 惰性属性） |
| Action 字段 | 未统计 | 17 个（14 个事件字段 + RowListPanel.Row 的 3 个 UI 回调） |
| UI 脚本 | 39 个 / 14616 行 | 67 个 / 28423 行（含手机触屏、出招表、生涯、回放等） |
| 预制体 | 35 个 | 41 个（UI 7 + 赛事 UI 3 + 原有 31），Resources 另有 18 个特效预制体 |
| 动画剪辑 | 197 个 / 138MB | 197 个 / 174.6MB |
| 判定框口径 | 特效尺寸即判定尺寸 | `AttackData.hitboxSize` 为判定尺寸，特效只做表现（2026-12-14 14.8 修复） |
| 新增系统 | — | 回放录制/播放、生涯奖杯、三队赛会制、UI 输入统一等 |

---

## 一、项目定位与当前进度

| 项 | 内容 |
|---|---|
| 引擎 | Unity **2022.3.62f3**（LTS） |
| 类型 | 2D 平台格斗（Super Smash Bros. like），2.5D 表现（3D 模型 + 2D 物理） |
| 输入 | Unity Input System 1.14.2（手动订阅 + JSON 克隆资产 + bindingMask 分组） |
| 物理 | Rigidbody2D + Collider2D（Trigger 做判定，物理层只做位移与重力） |
| 动画 | Animator + 每角色独立 Controller（AC_*）+ 197 个动画剪辑（其中 138 个普通技 + 24 个必杀） |
| 渲染 | URP 后处理（Bloom / 暗角 / 色差）+ 透视相机 + 像素特效序列帧 |
| 代码规模 | **运行时 140 文件 / 56293 行**；**编辑器 73 文件 / 24959 行**；合计 **213 / 81252** |
| 资产规模 | 4 场景 / 41 预制体（Resources 另有 18 个特效预制体）/ 197 动画剪辑 / 7 Animator Controller / 6 角色数据 / 5 舞台 / 29 份 Docs |
| 里程碑 | **M0–M27 全部交付** + M28–M32 后期专项（终验修复、场景瘦身、手柄 UI 对齐、UI 重构等） |
| 当前阶段 | 项目实现后期，等待人工终验（手感 / 视觉）；非阻塞推进 |
| 备份 | GitHub `Autuwd/SuperSmashLike`；本地 git HEAD `200ed67b`（2026-12-14） |

### 1.1 这个项目"是什么"（一句话）

一个**数据驱动**的 2D 平台格斗游戏：6 个数值/技能/皮肤/招式完全不同的角色，在同一套战斗内核（状态机 + 判定框 + 击飞公式 + 护盾体系）上运行；外围包着 6 种赛事模式（单败淘汰 / 单循环联赛 / 团队 / 8 关闯关 / 无尽波次 / 8 条挑战）、剧情演出层、生涯和回放系统；所有角色数值、招式、舞台、UI 皮肤都是 ScriptableObject 资产，**加第 7 个角色不需要改任何引擎代码**。

### 1.2 目录速览

```
Assets/_Game/
├─ Scripts/            # 213 个 C#（140 运行时 + 73 编辑器）
│  ├─ Core/            # 底座：状态机 / 存档 / 调试 / 特效池 / 赛事总控 / 回放
│  ├─ Character/       # 角色：FighterController / CPUPlayer / 状态机 / 生成服务
│  ├─ Combat/          # 战斗：DamageSystem / Hitbox / HitboxEventRelay / Projectile
│  ├─ Input/           # 输入：InputManager / InputBuffer / InputRebindService / PlayerInputBinding
│  ├─ Managers/        # 场景内管理器：MatchManager / CameraManager / AudioManager
│  ├─ Stage/           # 舞台：BlastZone / Platform / Backdrop / PostFX
│  ├─ Training/        # 训练场：控制器 / 菜单 / HUD / 帧数据面板
│  ├─ Competition/     # 赛事与冒险：CompetitionTypes / Tournament / League / TeamCup / Story / Arcade
│  ├─ UI/              # 67 个界面脚本（含手机虚拟按键、出招表、生涯、回放）
│  ├─ Data/            # ScriptableObject 定义（FighterData / GameSettings / StageData…）
│  ├─ Debug/           # 调试竞技场
│  └─ Editor/          # 73 个向导/探针（不进包体）
├─ ScriptableObjects/  # 6 角色 + 5 舞台 + 全局设置 + 音频目录等
├─ Prefabs/            # 41 个：4 特效 / 6 角色 / 12 皮肤 / 4 投射物 / 5 舞台 / 7 UI / 3 赛事 UI
├─ Animations/         # 7 Controller + 197 剪辑（174.6 MB）
├─ Scenes/             # BattleTest（主）/ Animation / DevTestArena / SampleScene
├─ Input/              # Controls.inputactions
├─ Resources/          # UITheme / 18 个特效预制体 / 像素特效序列帧
└─ Fonts/              # MSYH 动态字体（含运行时字形表增量）
```

---

## 二、代码地图（脚本清单）

> 说明：行数 = `(Get-Content 文件).Count`（含空行/注释）；「职责」是该脚本实际职责，取自脚本顶部注释，自动摘要不完整的条目已人工补齐。清单由脚本扫描 `Assets/_Game/Scripts` 生成，数据截至 2026-12-15。总计：运行时 140 文件 / 56293 行，编辑器 73 文件 / 24959 行，合计 213 / 81252。

### 2.1 Core（17 文件 / 7496 行）

| 脚本 | 行 | 职责 |
|---|---|---|
| `CompetitionManager.cs` | 3704 | CompetitionManager — M11 赛事总控（锦标赛 / 联赛 / 团队 / 闯关 / 无尽 / 挑战） |
| `CompetitionStore.cs` | 112 | CompetitionStore — 赛事成就的本地持久化（M11-D8） |
| `DebugPanel.cs` | 129 | DebugPanel — 运行时调试开关面板（IMGUI） |
| `GameManager.cs` | 621 | GameManager — 全局游戏状态管理器（单例） |
| `GraphicsSettingsApplier.cs` | 178 | GraphicsSettingsApplier — 画面设置的即时应用层（静态类） |
| `MatchHistoryStore.cs` | 288 | MatchHistoryStore — 本地对战记录的持久化入口（M9-D2/D3） |
| `MatchPresentationFx.cs` | 265 | MatchPresentationFx — 第 4 期：入场 / 胜利表现层 |
| `MatchStats.cs` | 52 | MatchStats — 单场对局统计数据（M9-D1） |
| `ObjectPooler.cs` | 148 | ObjectPooler — 通用对象池（单例） |
| `PixelFxLibrary.cs` | 154 | PixelFxLibrary — 像素特效注册表（M14） |
| `PixelFxSpawner.cs` | 287 | PixelFxSpawner — 像素特效播放器（M14） |
| `ReplayRecorder.cs` | 140 | ReplayRecorder — 对局输入录制（Q30 回放系统的数据层，2026-12-05） |
| `ReplayStore.cs` | 368 | ReplayStore — 对局回放的本地存储（Q30，2026-12-05；【U53-6】2026-12-12 重写） |
| `SettingsStore.cs` | 269 | SettingsStore — 全局设置的唯一持久化入口（静态类） |
| `SmashDebug.cs` | 80 | SmashDebug — 调试日志统一门面（静态类） |
| `StoryDirector.cs` | 231 | StoryDirector — 冒险模式剧情调度（决定"什么时候演、演哪段"） |
| `VfxManager.cs` | 470 | VfxManager — 战斗特效统一入口（单例） |

### 2.2 Character（7 文件 / 5138 行）

| 脚本 | 行 | 职责 |
|---|---|---|
| `CPUPlayer.cs` | 1741 | CPUPlayer — CPU 决策层（M3 · D1 骨架） |
| `FighterAppearance.cs` | 96 | FighterAppearance — 运行时把「配色」套到角色实例上（M17） |
| `FighterController.cs` | 2706 | FighterController — 斗士角色主控制器（整个项目的核心类） |
| `FighterSpawnService.cs` | 294 | FighterSpawnService — 战斗/训练开局按选人结果重建斗士（M6-D1） |
| `FighterStateMachine.cs` | 155 | FighterStateMachine — 角色状态机（纯 C# 类，非 MonoBehaviour） |
| `ShieldVisual.cs` | 79 | ShieldVisual — 护盾视觉（纯表现层） |
| `VisualRootMotion.cs` | 67 | VisualRootMotion — 根运动接管 |

### 2.3 Combat（8 文件 / 1191 行）

| 脚本 | 行 | 职责 |
|---|---|---|
| `DamageSystem.cs` | 122 | DamageSystem — 伤害/击飞计算系统（静态工具类） |
| `Hitbox.cs` | 311 | Hitbox — 攻击判定框 |
| `HitboxDebugDrawer.cs` | 134 | HitboxDebugDrawer — 判定框调试绘制（训练/调试用） |
| `HitboxEventRelay.cs` | 120 | HitboxEventRelay — 动画事件转发器 |
| `HitboxPreview.cs` | 113 | HitboxPreview — 判定框场景预览（挂在 AttackHitbox 上，和 Hitbox 同物体） |
| `HitboxSceneSync.cs` | 75 | HitboxSceneSync — 判定框场景可视化编辑（挂在 AttackHitbox 上） |
| `Hurtbox.cs` | 85 | Hurtbox — 受击判定框 |
| `Projectile.cs` | 231 | Projectile — 投射物（箭 / 火球通用） |

### 2.4 Input（4 文件 / 1492 行）

| 脚本 | 行 | 职责 |
|---|---|---|
| `InputBuffer.cs` | 92 | InputBuffer — 帧号输入缓冲（纯 C# 类，非 MonoBehaviour） |
| `InputManager.cs` | 805 | InputManager — 输入管理器 |
| `InputRebindService.cs` | 468 | InputRebindService — 运行时按键重绑定服务（M8-D3） |
| `PlayerInputBinding.cs` | 127 | PlayerInputBinding — 玩家槽位 → 输入设备 的权威解析层（2026-12-02 新增） |

### 2.5 Managers（3 文件 / 2850 行）

| 脚本 | 行 | 职责 |
|---|---|---|
| `AudioManager.cs` | 651 | AudioManager — 全局音频管理器（单例，跨场景常驻） |
| `CameraManager.cs` | 513 | CameraManager — 摄像机管理器 |
| `MatchManager.cs` | 1686 | MatchManager — 比赛管理器 |

### 2.6 Stage（7 文件 / 880 行）

| 脚本 | 行 | 职责 |
|---|---|---|
| `BlastZone.cs` | 98 | BlastZone — 屏幕外边界淘汰区域 |
| `Platform.cs` | 80 | Platform — 可穿越平台（单向平台） |
| `StageAtmosphere.cs` | 59 | StageAtmosphere — 舞台氛围载体（每张舞台预制体里挂一个） |
| `StageBackdrop.cs` | 272 | StageBackdrop — 舞台视差背板 |
| `StageBackdropScaleLock.cs` | 97 | StageBackdropScaleLock — 舞台背板缩放锁 |
| `StageManager.cs` | 176 | StageManager — 舞台加载 / 切换管理器（M4-D2） |
| `StagePostFX.cs` | 98 | StagePostFX — 全局画面后处理（Bloom + 暗角 + 色彩分级） |

### 2.7 Training（8 文件 / 3578 行）

| 脚本 | 行 | 职责 |
|---|---|---|
| `DamagePopup.cs` | 85 | DamagePopup — 训练模式伤害飘字 |
| `TrainingBoxOverlay.cs` | 199 | TrainingBoxOverlay — 训练模式判定框游戏内可视化 |
| `TrainingFrameDataPanel.cs` | 118 | TrainingFrameDataPanel — 训练模式帧数据面板 |
| `TrainingHud.cs` | 343 | TrainingHud — 训练模式 HUD |
| `TrainingInputDisplay.cs` | 1410 | TrainingInputDisplay — 训练模式输入显示与输入轨迹 |
| `TrainingMenuPanel.cs` | 615 | TrainingMenuPanel — 训练菜单（W02 起改为"行式面板"） |
| `TrainingModeController.cs` | 619 | TrainingModeController — 训练模式总控 |
| `TrainingPresetStore.cs` | 189 | TrainingPresetStore — M18-B2：训练设置保存 / 加载（缺口 4） |

### 2.8 UI（67 文件 / 28423 行）

| 脚本 | 行 | 职责 |
|---|---|---|
| `ArcadePanel.cs` | 172 | ArcadePanel — 经典闯关独立面板 |
| `BracketPanel.cs` | 615 | BracketPanel — 淘汰赛对阵图（U14 2026-12-10 二次重做：左→右经典树状图） |
| `CardView.cs` | 160 | CardView — 卡片通用视图 |
| `CareerCarousel.cs` | 296 | 像选择地图那样：中间一张大卡、左右两侧各露半张，←→ 切换时有滑动过渡。 |
| `CareerPanel.cs` | 1340 | 全屏「角色生涯 / 奖杯成就」。 |
| `ChallengePanel.cs` | 88 | ChallengePanel — 挑战模式独立面板 |
| `ChampionPanel.cs` | 206 | ChampionPanel — 赛事冠军面板（U54） |
| `ChampionSpark.cs` | 42 | ChampionSpark — 冠军面板的一颗烟花粒子（U54） |
| `CharacterSelectPanel.cs` | 2791 | CharacterSelectPanel — 选人界面 |
| `CompetitionPanelBase.cs` | 863 | CompetitionPanelBase — 赛事类面板基类（统一导航 + 统一构建工具） |
| `CompetitorPalette.cs` | 42 | CompetitorPalette — 赛事里"每个参赛者一种专属色"的统一取色表 |
| `CountdownCameraDirector.cs` | 183 | CountdownCameraDirector — 开局 3-2-1 的逐个玩家聚焦运镜（Q25，2026-12-05） |
| `CountdownUI.cs` | 161 | CountdownUI — 开局倒计时 UI |
| `DamageDisplay.cs` | 125 | DamageDisplay — 玩家信息块（菱形：角色头像 + 击飞百分比 + 命数） |
| `EndlessPanel.cs` | 133 | EndlessPanel — 无尽模式独立面板 |
| `FighterPreviewStage.cs` | 562 | FighterPreviewStage — 选人界面「3D 角色模型展示台」（M17） |
| `FrameMeter.cs` | 244 | FrameMeter — 帧数表（预设体驱动 v4） |
| `InfoPopup.cs` | 187 | InfoPopup — 轻量「说明 + 确定」弹窗（12-14） |
| `InputGlyphs.cs` | 189 | InputGlyphs — 训练模式 HUD 同款「方向箭头 + 圆形动作键」图形工厂 |
| `KeyHintBar.cs` | 503 | KeyHintBar — 全局底部按键提示条 |
| `KeyHintBarIcons.cs` | 465 | KeyHintBarIcons — 底部提示条的"图标 + 文字"渲染器 |
| `KoBorderFlash.cs` | 188 | 【做什么·U61/U62】角色被击飞时，屏幕四边亮起"该角色配色"的高亮框 + 内圈柔光，随后淡出。 |
| `LeaguePanel.cs` | 352 | LeaguePanel — 联赛积分榜 + 赛程面板（U47 2026-12-10 新增） |
| `MainMenuPanel.cs` | 2099 | MainMenuPanel — 主页（竖直按钮列表） |
| `MatchHistoryPanel.cs` | 1356 | MatchHistoryPanel — 对战记录面板（M9-D2/D3） |
| `MatchModePanel.cs` | 482 | MatchModePanel — 比赛模式独立面板（锦标赛 / 联赛 / 团队赛） |
| `MenuInput.cs` | 535 | MenuInput — 菜单键读取的统一入口 |
| `MenuInputBridge.cs` | 42 | MenuInputBridge — 把 internal 的 MenuInput 暴露给 Core 层 |
| `MenuLayoutNavigation.cs` | 69 | 按屏幕/画布上的实际位置寻找方向上的下一个 Selectable |
| `MobileTouchControls.cs` | 397 | MobileTouchControls — 手机触屏虚拟按键（M26） |
| `MoveArt.cs` | 117 | MoveArt — 招式图标解析 |
| `MoveCommandIcons.cs` | 217 | MoveCommandIcons — 把"招式输入指令"字符串翻译成**训练 HUD 同款图标**（U28 2026-12-09） |
| `MoveDetailPreview.cs` | 420 | MoveDetailPreview — 出招表右侧「招式效果」信息卡（U27 2026-12-09 第三版） |
| `MoveListCard.cs` | 299 | MoveListCard — 出招表左侧单条（U27 2026-12-09 第三次重做） |
| `MoveListItem.cs` | 40 | 出招表条目 — 固定高卡片：图标 + 名称/指令 + 数据 + 描述 |
| `MoveListUI.cs` | 1241 | MoveListUI — 出招表面板 |
| `MoveNames.cs` | 75 | MoveNames — 招式英文 attackName → 中文显示名（U28 2026-12-09） |
| `PausePanel.cs` | 352 | 战斗内暂停菜单。 |
| `PixelFxPlayer.cs` | 78 | PixelFxPlayer — 像素特效序列帧播放器（M14 原型验证用） |
| `PlayerColors.cs` | 147 | 玩家/CPU 的统一配色与标签文案（HUD 姓名牌、头顶名牌、赛事配色都用这一套）。 |
| `PlayerTagManager.cs` | 163 | 三人以上混战时，在每个角色**头顶**挂一个小标签：P1/P2…（玩家各自配色）或灰色 CP1/CP2…。 |
| `ProjectFont.cs` | 91 | ProjectFont — 工程主字体的唯一解析入口（U27 2026-12-05） |
| `ReplayPanel.cs` | 456 | ReplayPanel — 对局回放播放器（Q30，2026-12-05） |
| `ResultsPanel.cs` | 1323 | ResultsPanel — 结算面板（M9-D1） |
| `ResultsPerfProbe.cs` | 223 | ResultsPerfProbe — 结算卡顿专用探针（U53-6 / U74 后续） |
| `RouteMapPanel.cs` | 539 | RouteMapPanel — 路线图独立面板（杀戮尖塔式，自底向上） |
| `RowListPanel.cs` | 743 | RowListPanel — 全项目统一的行式两列面板骨架（W04 2026-12-06） |
| `RuleSelectPanel.cs` | 238 | RuleSelectPanel — 规则选择界面（M4-D3） |
| `SettingsPanel.cs` | 632 | SettingsPanel — 全屏设置面板（W06 改版：街霸式行列表） |
| `SlidingToggle.cs` | 77 | SlidingToggle — 滑动开关（UGUI Toggle 的滑块左右滑动 + 开关高亮） |
| `StageSelectPanel.cs` | 590 | StageSelectPanel — 地图选择界面（M4-D2） |
| `StockDisplay.cs` | 150 | StockDisplay — 命数 + 计时器显示（单玩家） |
| `StoryPanel.cs` | 641 | StoryPanel — 剧情演出面板（CG 阶段 + 对话框阶段） |
| `TeamColorOwned.cs` | 15 | TeamColorOwned — 团队色归属标记 |
| `TeamCommandHud.cs` | 184 | TeamCommandHud — 团队赛「队友指令」HUD（P1） |
| `TeamCupPanel.cs` | 166 | TeamCupPanel — 三队赛会制赛程面板（12-14 新增） |
| `TeamSeriesPanel.cs` | 124 | TeamSeriesPanel — 团队赛 BO3 系列赛结算面板（P1 2026-12-13 新增） |
| `TeamSetupPanel.cs` | 1177 | TeamSetupPanel —— 团队赛「队伍设置」（2026-12-13 第 4 版：坐标化 2D 导航） |
| `TitlePanel.cs` | 177 | TitlePanel — 标题面板 |
| `TmpGlyphs.cs` | 81 | TmpGlyphs — 动态字体缺字兜底（U27 2026-12-05） |
| `TrophyCatalog.cs` | 218 | TrophyCatalog — 生涯奖杯目录 |
| `UIFlowController.cs` | 348 | UIFlowController — UI 流程控制器 |
| `UINavigator.cs` | 299 | UINavigator — 全局 UI 导航（键盘 / 手柄统一语义） |
| `UISkin.cs` | 500 | UISkin — UI 皮肤应用器（把 UIThemeAsset 套到 Image / Button / TMP_Text 上） |
| `UISkinApplier.cs` | 1136 | UISkinApplier — 运行时全局套皮肤（自举，无需改场景） |
| `UIThemeAsset.cs` | 173 | UIThemeAsset — 全项目唯一的 UI 视觉令牌表（颜色 / 字体 / 九宫格图） |
| `UiAudioBinder.cs` | 86 | UiAudioBinder — UI 音效绑定器（M8-D2） |

### 2.9 Data（5 文件 / 919 行）

| 脚本 | 行 | 职责 |
|---|---|---|
| `AudioCatalog.cs` | 81 | AudioCatalog — 音频资源目录（ScriptableObject 资产） |
| `DebugSettings.cs` | 79 | DebugSettings — 调试开关配置（ScriptableObject 资产） |
| `FighterData.cs` | 496 | FighterData — 角色数据配置（ScriptableObject 资产） |
| `GameSettings.cs` | 202 | GameSettings — 全局游戏规则配置（ScriptableObject 资产） |
| `StageData.cs` | 61 | StageData — 舞台数据配置（ScriptableObject 资产） |

### 2.10 Debug（1 文件 / 220 行）

| 脚本 | 行 | 职责 |
|---|---|---|
| `TestArenaRuntime.cs` | 220 | TestArenaRuntime — 调试竞技场运行时（热键换角色） |

### 2.11 Competition（13 文件 / 4106 行）

| 脚本 | 行 | 职责 |
|---|---|---|
| `ArcadeCatalog.cs` | 76 | ArcadeCatalog — 经典闯关关卡表 + 评分（M11-D6/D7） |
| `ArcadeCharacterCatalog.cs` | 447 | ArcadeCharacterProfile — 冒险模式的「角色专属章节」档案 |
| `ArcadeHeroStories.cs` | 228 | ArcadeHeroStories — 六个角色的专属剧情（序章 / 尾声 / 落败） |
| `ArcadePlayerVoice.cs` | 691 | ArcadePlayerVoice — 玩家角色的台词层（冒险模式） |
| `BranchMap.cs` | 363 | BranchMap — 分支进度图（闯关 / 无尽共用） |
| `ChallengeCatalog.cs` | 97 | ChallengeCatalog — 挑战模式定义（M11-D8） |
| `CompetitionTypes.cs` | 152 | CompetitionTypes — M11 赛事系统的纯数据类型 |
| `LeagueScheduler.cs` | 193 | LeagueScheduler — 循环联赛赛程 + 积分榜（M11-D3/D4） |
| `StoryCatalog.cs` | 358 | StoryCatalog — 演出美术解析器（CG 图 / 说话人头像 / 基调配色） |
| `StoryScript.cs` | 780 | StoryScript — 冒险模式的剧情脚本（纯数据 + 纯文本） |
| `TeamCup.cs` | 156 | TeamCup — 三队赛会制（12-14 主人指定的团队赛赛制） |
| `TeamDef.cs` | 335 | TeamDef — 团队赛的队伍实体（P1 规则层，2026-12-13） |
| `TournamentBracket.cs` | 230 | TournamentBracket — 单败淘汰对阵表（M11-D1/D2） |

### 2.12 Editor（73 文件 / 24959 行）

| 脚本 | 行 | 职责 |
|---|---|---|
| `AnimBatchEntry.cs` | 90 | AnimBatchEntry — 批处理入口（编辑器未打开时用命令行跑） |
| `ArcherMageSetupWizard.cs` | 360 | ArcherMageSetupWizard — M6-D3b：一键搭建"弓箭手（Archer）/ 法师（Mage）"角色资产 |
| `AttackDataEventSync.cs` | 307 | AttackDataEventSync — 攻击时序自动同步（编辑器工具） |
| `AttackTableWizard.cs` | 206 | AttackTableWizard — M6-D3：补齐 Barbarian / Archer / Mage 的出招表与必杀配置 |
| `AudioSetupWizard.cs` | 219 | AudioSetupWizard — M8-D1 音频系统一键配置（编辑器工具） |
| `BuildScript.cs` | 76 | 用 EditorBuildSettings 里已启用的场景，打 Windows 64 位 Release 包 |
| `CharacterAnimSetWizard.cs` | 902 | CharacterAnimSetWizard — 角色专属战斗动画生成器 |
| `CharacterHitFxWizard.cs` | 307 | CharacterHitFxWizard — 第 4 期：角色专属命中特效 |
| `DebugPanelWindow.cs` | 156 | DebugPanelWindow — 调试开关编辑器面板 |
| `DemoSetupWizard.cs` | 632 | DemoSetupWizard — 一键初始化工具（编辑器窗口） |
| `DungeonStageWizard.cs` | 350 | DungeonStageWizard — M7-D2 地牢舞台一键搭建（编辑器工具） |
| `ExtractClips.cs` | 49 | ExtractClips — 把 FBX 里的只读动画 clip 导出为独立 .anim |
| `FighterBalanceWizard.cs` | 444 | FighterBalanceWizard — M11-6 角色差异化数值落地 |
| `FighterDataEditor.cs` | 92 | FighterDataEditor — 角色数据自定义 Inspector 编辑器 |
| `ForestStageWizard.cs` | 338 | ForestStageWizard — M7-D1 森林舞台一键搭建（编辑器工具） |
| `HitboxLayoutWizard.cs` | 197 | 批量修正六角色 12 个普攻槽的判定框布局 + 特效锚点 |
| `HitboxSceneSyncEditor.cs` | 70 | HitboxSceneSyncEditor — 检测 AttackHitbox 被拖动 → 自动写回资产 |
| `HudDiamondWizard.cs` | 212 | HudDiamondWizard — 把 UI_HUD 的 P1/P2 玩家信息块改成菱形样式 |
| `InputIconSetupWizard.cs` | 74 | InputIconSetupWizard — Q21：把 Synty 键位图标导入为 Sprite 并验证 |
| `M11PlaceholderCleanupWizard.cs` | 115 | M11PlaceholderCleanupWizard — 清理 M11 遗留的占位页文字 |
| `M13VerifyWizard.cs` | 171 | M13VerifyWizard — M13 交付自检（编辑器工具，只读） |
| `M16PanelFlowVerifyWizard.cs` | 632 | 在 Play 模式下自动复现并验证"赛事/路线面板"的四个玩家反馈缺陷 |
| `M16UIPreviewWizard.cs` | 323 | M16UIPreviewWizard.cs —— M16 界面重做：实拍预览 + 状态报告 |
| `M18VerifyWizard.cs` | 433 | M18VerifyWizard — M18 收尾专项的自动化自检（A3 / B1 / B2 / B3） |
| `M20StoryFlowVerifyWizard.cs` | 825 | M20StoryFlowVerifyWizard.cs —— 冒险模式剧情链路：Play 模式自动验证 |
| `M20StoryPreviewWizard.cs` | 244 | M20StoryPreviewWizard.cs —— 冒险模式剧情演出：离线实拍预览 |
| `M21ArcadeRunVerifyWizard.cs` | 356 | M21ArcadeRunVerifyWizard.cs —— 冒险模式"整局跑通"结构验证 |
| `M22CharacterArcadeVerifyWizard.cs` | 374 | M22CharacterArcadeVerifyWizard.cs —— 角色专属冒险章节：结构验证 |
| `M23ArcadeFixVerifyWizard.cs` | 549 | M23ArcadeFixVerifyWizard.cs —— R1 / R2 / R3 三项反馈的验证 |
| `M23StoryPlayerPreviewWizard.cs` | 320 | M23StoryPlayerPreviewWizard.cs —— 玩家说话人（R3）的离线实拍 |
| `M24RestartProbe.cs` | 345 | M24RestartProbe.cs —— 极简、无状态机的重启探针 |
| `M24RestartResetVerifyWizard.cs` | 509 | M24RestartResetVerifyWizard.cs —— "重新开始后对局没有重置" 的 Play 模式验证 |
| `M31VerifyWizard.cs` | 147 | M31VerifyWizard — M31 输入/UI 修复验证向导 |
| `M7StageRosterWizard.cs` | 55 | M7StageRosterWizard — M7-D3 选图接入（编辑器工具） |
| `MSYHDynamicFontFix.cs` | 51 | MSYHDynamicFontFix — 动态字体缺字修复 |
| `MSYHDynamicFontRebuild.cs` | 213 | MSYHDynamicFontRebuild.cs (一次性修复工具 v2 - TMP 3.0.9 API) |
| `MainMenuSettingsWizard.cs` | 189 | MainMenuSettingsWizard — 把设置面板接入主页「设置」页（M10） |
| `MoveThumbnailRenderer.cs` | 929 | MoveThumbnailRenderer — 招式缩略图批量渲染 |
| `PaladinSetupWizard.cs` | 410 | PaladinSetupWizard — M6-D2：一键搭建"圣骑士（Paladin）"角色全套资产 |
| `PerfSetupWizard.cs` | 179 | 1) 把 _Game/Art 下的 UI 图标/舞台 UI 贴图收敛为 512 上限 + 关 Mipmap |
| `PixelFxBindWizard.cs` | 232 | PixelFxBindWizard — 把 pixelfx 特效绑定到 6 角色的招式数据（M14） |
| `PixelFxImportWizard.cs` | 143 | PixelFxImportWizard — pixelfx sprite sheet 批量导入切片 |
| `PixelFxTuneWizard.cs` | 134 | PixelFxTuneWizard — 必杀技数值调整（M14） |
| `PixelFxWizard.cs` | 232 | PixelFxWizard — pixelfx 素材验证演示（M14 原型） |
| `PlaceholderSfxGenerator.cs` | 216 | PlaceholderSfxGenerator — 生成占位音效 WAV（离线工具，可重复运行） |
| `PortraitIconWizard.cs` | 258 | PortraitIconWizard — M6-D3c：生成 Rogue / Paladin 角色头像（头肩特写图标） |
| `ProjectileRangeWizard.cs` | 296 | ProjectileRangeWizard — 远程普攻/必杀的射程落地（M14·任务③） |
| `RangedAttackWizard.cs` | 141 | RangedAttackWizard — 远程职业普通攻击向导 |
| `RenderCompareMontage.cs` | 67 | 生成并排对比图：把 5 张风格图拼成一张长图，便于一眼对比 |
| `RenderStyleCompareWizard.cs` | 193 | RenderStyleCompareWizard — 渲染风格对比实验（M14 验证） |
| `RogueSetupWizard.cs` | 353 | RogueSetupWizard — M6-D1：一键搭建"游侠（Rogue）"角色全套资产 |
| `SettingsPanelWizard.cs` | 803 | SettingsPanelWizard — 一键在 BattleTest 场景搭出设置面板（M8-D3/D4） |
| `SkinPortraitWizard.cs` | 347 | SkinPortraitWizard — M18-A3：生成 18 套皮肤的卡片立绘 |
| `SkinSetupWizard.cs` | 428 | SkinSetupWizard — M17 皮肤与配色搭建器（编辑器向导） |
| `SpecialAnimWizard.cs` | 409 | SpecialAnimWizard — 必杀技动画重排（M14·任务②④） |
| `SpecialKindWizard.cs` | 184 | SpecialKindWizard — 必杀技语义分配 |
| `StageBuilderWindow.cs` | 265 | StageBuilderWindow — 「场景搭建器」一键工具（M16） |
| `StageRuleSetupWizard.cs` | 552 | StageRuleSetupWizard — M4-D2/D3 一键搭建（编辑器工具） |
| `StageVisualWizard.cs` | 4057 | StageVisualWizard — M13 舞台显示效果升级（编辑器工具） |
| `TestArenaWizard.cs` | 191 | 创建一个不经过任何菜单的场景：打开即可直接对战， |
| `TrainingFlowProbe.cs` | 121 | TrainingFlowProbe — 无头诊断：真实走 GameManager.StartTraining() 入口， |
| `TrainingSceneWizard.cs` | 699 | TrainingSceneWizard — M5 训练模式场景接线（编辑器工具） |
| `TrainingSmokeTest.cs` | 170 | TrainingSmokeTest — M5 训练模式无头 Play 冒烟（编辑器一次性工具） |
| `UIArtImportWizard.cs` | 162 | UIArtImportWizard.cs —— M16 UI 美术资源导入设置（Sprite 类型 + 九宫格 border） |
| `UICompetitionPrefabWizard.cs` | 165 | 把「代码拼装」的比赛模式面板在**编辑期**跑一遍构建流程， |
| `UIPrefabExtractionWizard.cs` | 383 | 按依赖顺序把三个 UI 面板从场景抽成 Prefab 资产，场景里只保留 Prefab 实例 |
| `UISkinBakeWizard.cs` | 230 | UISkinBakeWizard — 把「运行时换皮」烘焙进资产（M16） |
| `UISkinDiagWizard.cs` | 77 | UISkinDiagWizard — 皮肤生效实况诊断（编辑器工具，只读） |
| `UISkinPreviewWizard.cs` | 231 | UISkinPreviewWizard — UI 皮肤实拍预览（编辑器工具，只读） |
| `UISkinWizard.cs` | 153 | UISkinWizard — M13 统一皮肤（奇幻暖色版）一键落地（编辑器工具） |
| `UIThemeM16Wizard.cs` | 119 | UIThemeM16Wizard.cs —— M16 界面重做：把新美术资源写进 UITheme.asset |
| `VfxSetupWizard.cs` | 153 | VfxSetupWizard — M10-D1 一键装配战斗特效 |
| `WeaponWizard.cs` | 345 | WeaponWizard — 职业武器修正向导 |

---

## 三、分层与依赖方向

```
┌──────────────────────────────────────────────────────────────┐
│ UI 层（67 个界面脚本）                                        │
│  MainMenu / CharacterSelect / StageSelect / RuleSelect /      │
│  Pause / Result / Training / Competition 六模式面板 + 皮肤层  │
└───────────────┬──────────────────────────────────────────────┘
                │ 只读状态 + 调 public API（不直接改战斗数据）
┌───────────────▼──────────────────────────────────────────────┐
│ Core 编排层                                                   │
│  GameManager（9 态）/ UIFlowController（状态→面板）/          │
│  CompetitionManager（赛事）/ MatchManager（单场）/             │
│  StoryDirector（剧情）/ SettingsStore（持久化）                │
└───────────────┬──────────────────────────────────────────────┘
                │ 注册/查询，通过事件回流
┌───────────────▼──────────────────────────────────────────────┐
│ 角色 / 战斗层                                                 │
│  FighterController（2706）→ FighterStateMachine（13 态）      │
│  CPUPlayer（1741）→ Perception → Decide → Act                 │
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
2. **战斗层不碰 UI**：`Character/` `Combat/` 里没有任何 `UnityEngine.UI` / TMPro 引用；UI 只通过 17 个 `Action`/`Action<T>` 字段或只读属性取数。
3. **编排层不写玩法细节**：`GameManager` 只切状态、算时间源；具体"打死一个角色扣几条命"在 `MatchManager`；"这一局算不算锦标赛的一轮"在 `CompetitionManager`。

**已知违规点（技术债，诚实列出）**

- `FighterController` 同时承担「物理位移 / 攻击 / 防御 / 抓取 / 表现 / 统计」六类职责，2706 行，是最大的单点复杂度。
- `InputManager.Update()` 里做了"按键 → 具体招式"的决策（`GetImmediateAttack` / `GetTiltAttack` / `GetSmashAttack` / `GetContextualSpecial`），严格说属于角色层职责；好处是 `FighterController` 不必知道输入，代价是输入层与招式表耦合。
- UI 层仍保留多套输入写法（`InputManager` 的 Action、`MenuInput` 的 Keyboard/Gamepad 轮询、部分面板直接读 `Input`）。M30 已把手柄/键盘 UI 导航对齐到统一语义，但新设备接入仍需注意这几处，见 §11.16。
---

## 四、模块间通信方式（6 种）

### 4.1 单例直取（全局唯一资源）

全项目 **10 个单例**。管理类 7 个用 `public static X Instance { get; private set; }` + `Awake()` 去重；像素特效相关的 `VfxManager` / `PixelFxLibrary` / `PixelFxSpawner` 用私有 `_instance` 字段 + 惰性 `Instance` 属性：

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
- `UIFlowController` 的 7 个面板引用（`titlePanel` / `characterSelectPanel` / `stageSelectPanel` / `ruleSelectPanel` / `resultsPanel` / `hud` / `pausePanel`）
- `HitboxEventRelay.target`（指向同一角色下的 `Hitbox`）
- `StageBackdrop.cameraSpaceOffset` 等构图参数

### 4.3 `System.Action` 公共字段（跨层解耦，本项目最主流）

**全项目共 17 个 `System.Action` / `System.Action<T>` 字段：14 个事件字段 + `RowListPanel.Row` 的 3 个 UI 回调。全部是公共字段，不是 C# `event`。**

| 事件/回调 | 声明处 | 触发者 | 订阅者/用途 |
|---|---|---|---|
| `OnStateChanged(FighterState, FighterState)` | `FighterStateMachine.cs:50` | 状态机 | `FighterController`（驱动动画）、帧数据显示 |
| `OnStateChanged(FighterState, FighterState)` | `FighterController.cs:307` | 转发状态机 | HUD、训练面板、AI |
| `OnDamaged(float, FighterController)` | `FighterController.cs:308` | 受击结算 | `MatchManager`（统计）、伤害飘字 |
| `OnKilled(FighterController, int)` | `FighterController.cs:309` | 死亡 | `MatchManager`（扣命/胜负） |
| `OnParrySuccess(FighterController)` | `FighterController.cs:310` | 盾反成功 | 特效、统计 |
| `OnHit(FighterController)` | `Hitbox.cs:41` | 判定命中 | 命中停、音效 |
| `OnGameStateChanged(GameState)` | `GameManager.cs:278` | `SwitchState` | `UIFlowController`、各面板 |
| `OnTimerUpdated(float)` | `MatchManager.cs:108` | 计时未结束期间 | HUD 计时器 |
| `OnPlayerScored(int)` | `MatchManager.cs:110` | **无触发（死事件）** | 无 |
| `OnGameOver(int)` | `MatchManager.cs:111` | 胜负判定 | 结算面板 |
| `OnMatchStart` | `MatchManager.cs:112` | 倒计时结束、可以行动时 | 各系统复位 |
| `OnPlayerOutOfBounds(FighterController)` | `BlastZone.cs:46` | 出界 | `MatchManager` |
| `Submit` | `UINavigator.cs:113` | 确认键 | 当前面板 |
| `OnFocusChanged(int)` | `UINavigator.cs:114` | 焦点移动 | 当前面板 |
| `Row.adjust(int)` | `RowListPanel.cs:66` | 行内 ←/→ | 数值行增减 |
| `Row.activate()` | `RowListPanel.cs:67` | 确认键 | 行操作 |
| `Row.onFocus()` | `RowListPanel.cs:68` | 焦点进入 | 行预览回调 |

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
        ┌───────┴────────┬────────────────┬─────────────────┐
   抓投拦截        远程普攻分流      读取 AttackData     设朝向 → Activate
   (不走近战框)    SpawnNormalProjectile   hitboxSize
```

好处（写进答辩材料）：
1. **前摇/持续/后摇由动画资产的帧决定，不是代码常量** —— 改动画节奏不需要改 C#。
2. **判定由动画事件开关，判定尺寸由数据决定**：`AttackData.hitboxSize` 是判定框的权威尺寸（2026-12-14 14.8 修复），像素特效尺寸只负责表现；玩家看到的手挥到哪里、数据配置的判定在哪里，二者需保持匹配。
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
InputAction（8 个动作：Move/Jump/Attack/Special/Shield/Grab/Taunt/Pause，绑定组 KeyboardP1 / KeyboardP2 / Gamepad）
   │  PlayerInputBinding 解析玩家槽位 → 设备；bindingMask 过滤
   ▼
InputManager 的回调（OnMove/OnJump/OnAttack/OnSpecial…）  ← 只写字段，不做决策
   │  public 字段：MoveInput / JumpPressed / AttackPressed / ShieldHeld / …
   ▼
InputManager.Update()  ← 每帧消费，按优先级决策出"具体哪一招"
   │  TryAttack(jab1) / TrySpecial(...) / TryJump() / TryGrab() …
   │  特殊技由 OnSpecialCtx 在松开时直接调用 TrySpecial
   ▼
FighterController
```

**关键点**：`InputManager` 里"回调只写字段、Update 里才决策"是刻意分离的。回调发生在任意时刻（同一帧可能多次），如果直接在回调里调 `TryAttack`，一次按键可能被处理多次（长按 + 重复），而且顺序不可控。唯一例外是特殊技：`OnSpecialCtx` 按下快照方向、松开时一次性调用 `TrySpecial`（见 §6.2）。

### 5.2 攻击数据流（最关键的一条链）

```
玩家按 J
 → InputManager.Update()
     ├ 被抓中 → OnMashGrabEscape()
     ├ 抓取中 → 丢弃本次攻击（等待 Grab 分支投掷）
     ├ 空中/无方向 → GetImmediateAttack() → aerialNeutral / aerialForward / aerialBack 或 jab1
     └ 地面有方向 → 进入 chargePending 判定窗
         ├ 长按 ≥ 阈值 → StartCharge(GetSmashAttack(pendingDir))
         └ 短按 → TryAttack(GetTiltAttack(pendingDir))
 → FighterController.TryAttack(AttackData)
     ├ 抓取中 → PerformThrow(GetThrowDirection())
     ├ 防呆：击飞/举盾/Dead 直接 return；正在攻击时只处理 jab 连段
     ├ SetAttackAnim(data); comboStep=0
     ├ attackData = data               （直接引用，不克隆；SO 数据运行时只读）
     ├ 把 attackData 引用广播给所有 Hitbox
     ├ isAttacking = true; attackTimer = 三段时长之和; attackFallbackTimer = 1.2s
     └ 状态机 → Attack（tiltDown 在地面会附带小跳）
 → Animator 播放对应剪辑
 → 剪辑上的 AnimationEvent("Activate") 触发
 → HitboxEventRelay.Activate()
     ├ 抓投？→ 不走判定框
     ├ 远程普攻？→ SpawnNormalProjectile + hitboxActivatedThisAttack=true
     ├ 尺寸 = AttackData.hitboxSize（0 时警告）；特效只在 HasAttackFx 时播放（纯表现）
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
                                        │  打开/关闭 7 个面板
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
4. **攻击分支**（顺序敏感）：
   - 被抓住 → `OnMashGrabEscape()`（连打挣脱）
   - 正在抓人 → 丢弃本次攻击（防止抓取态死锁；实际投掷在抓取键分支里用 `TryAttack` 触发）
   - 空中或无方向 → `GetImmediateAttack()`（零延迟，无蓄力）
   - 地面有方向 → 进 `chargePending` 判定窗（方向在按下瞬间快照）
5. **短按/长按判定窗**：长按超过 `longPressThreshold` → `StartCharge(GetSmashAttack(pendingAttackDir))`；短按 → `TryAttack(GetTiltAttack(pendingAttackDir))`
6. **蓄力松手**：`ReleaseCharge()`
7. **特殊技**：不在 `Update` 轮询；`OnSpecialCtx` 在按下时记录 `pendingSpecialDir` 与时间，松开时调用 `TrySpecial(GetContextualSpecial(pendingSpecialDir), isLongPress)`
8. **抓取/投掷**：`TryGrab()`；已在抓且有人 → 用 `TryAttack(jab1)` 走 `PerformThrow`（方向由当前摇杆决定）
9. **护盾**：`SetShielding(ShieldHeld)`，同时 `TechInputHeld = ShieldHeld`（受身复用护盾键）

**方向解析规则**：所有招式选择前先 `ToFacingLocal(dir) = (dir.x * facing, dir.y)`（`facing = isFacingRight ? 1 : -1`），结果中 `x > 0` 永远表示**角色前方**、`x < 0` 表示身后（2026-12-14 14.8 修复）。然后先看 `local.y`（上/下），再看 `local.x`（前/后）；斜方向优先取竖直。当前 `FighterData` 只有 `aerialForward` / `aerialBack` 两个独立空中前后槽；地面 `tiltSide` / `smashSide` / `specialSide` 仍是单个横招槽，不拆分前后。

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

- **抓**：`TryGrab()` 用 `Physics2D.OverlapBox(center, grabBoxSize, 0)` 找目标。当前默认 `grabBoxSize=(0.78,0.86)`、`grabBoxOffset=(0.36,0.90)`（18 个角色/皮肤预制体已同步，2026-12-14 14.8 修复；旧值为 (1.8,1.2)/(0.9,0.6) 或 Barbarian 的 (0.78,0.86)/(0.36,0.9)）→ 双向引用挂上 → 状态机进 `Grab`/`Grabbed`。
- **被抓位置**：`grabHoldDistance=0.65`、`grabHoldHeight=0.5`（旧值距 1.0 会让被抓者悬空）；抓取动画使用 `MIX_Throw_ChokeLift` 中段（MidAnchorKeys 含 `ChokeLift`），不再是尾部起手帧。
- **挣扎**：被抓方连打攻击键（`OnMashGrabEscape`），累计 ≥ `escapeMashThreshold = 8` 次即挣脱。
- **投**：`PerformThrow(ThrowDir)` 四方向；`throwKnockbackScale = 0.35` 让投掷起手击飞很轻，落地后才重（`ApplySlamThrow`）。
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

### 7.1 FighterData（ScriptableObject，每角色一份，496 行定义）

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

### 7.2 AttackData（内嵌 class，不是 SO，`Data/FighterData.cs:327` 起）

一个 AttackData 共 **37 个字段 + 只读属性 `TotalDuration`**（startup + active + recovery）：

| 组 | 字段 | 要点 |
|---|---|---|
| 动画 | `animIndex` / `attackName` | `animIndex` 写进 Animator 的 `AttackType` 整数参数；`attackName` 用于根运动白名单/显示名 |
| 伤害 | `damage` / `shieldDamage` | 对血量和护盾的伤害 |
| 击飞 | `knockbackAngle` / `knockbackBase=8.4` / `knockbackGrowth=5` / `hitstunOverride=-1` | 默认值按 Smash 惯例缩放；旧版 30/50 会让击飞速度到 100+ |
| 时间 | `startupTime=0.1` / `activeTime=0.1` / `recoveryTime=0.2` | 秒；实际判定由动画事件驱动，这三个值用于 AI 预判、帧数据面板和兜底计时 |
| 打击感 | `hitstopDuration=0.05` / `hitEffectPrefab` / `hitSound` | 命中停 = 时长 × `GameSettings.hitstopScale` |
| 取消 | `canSpecialCancel`（**生效**）/ `cancelIntoAttacks`（死）/ `canJumpCancel`（死） | 只有必杀取消实现了 |
| 表现 | `pixelFxId` / `pixelFxCastId` | 像素特效优先，空则回退 3D 粒子；特效尺寸只做表现 |
| 判定 | `hitboxOffset` / `hitboxSize` / `fxAnchor` / `useFxAnchor` | `hitboxSize` 是判定框权威尺寸（2026-12-14 14.8 后不再被特效尺寸覆盖）；`hitboxSize=0` 是经典坑，见 §9.4 |
| 远程/特殊 | `projectilePrefab` / `projectileSpawnOffset` / `projectileSpeed`（默认 12） / `projectileRange`（默认 0） / `projectileAngle`（默认 0） / `rangedAttack` / `specialUpDistance`（默认 12） / `specialKind` / `chargeMaxMultiplier`（默认 2） / `canReflectProjectiles` / `dashSpeed`（默认 12） | 投射物、瞬移、蓄力、位移等必杀参数；`specialKind` 见 §7.4 |
| 展示 | `inputCommand` / `description` / `moveIcon` | 出招表与 UI 显示 |

**运行时读写约定**：`TryAttack` 直接把 SO 里的 AttackData 引用广播给 Hitbox，**不克隆**；运行期只读这些字段。蓄力需要改伤害/击飞倍率时，只有 `TrySpecial`（`FighterController.cs:1175`）和 `ReleaseCharge`（`:1667`）调用 `CloneAttackData`，避免污染 SO 资产。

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
| `stockCount` / `matchTimeSeconds` / `damageRatio` / `enableTeamMode` / `respawnTime` / `hitstopScale` | **生效** | 命数、时间制、伤害倍率、团队模式、重生延迟、命中停缩放 |
| `shieldMaxHP` / `shieldRegenPerSecond` | **生效** | 护盾上限与恢复 |
| `enableFriendlyFire` | **生效** | 队伍免伤开关；`Hitbox.cs:216` 读，赛事/团队赛有置 false 的路径 |
| `blastZoneWidth` / `blastZoneHeight` | **死字段** | 真值在 `StageData` |
| `enableItems` / `itemSpawnInterval` / `maxItemsOnField` | 仅规则 UI 写读，运行时无道具消费 | 道具系统未做 |
| `respawnInvincibilityFrames` / `shieldSize` | **无运行时消费** | 未实现 |

> 结论：`GameSettings` 现有 41 个字段，真正驱动战斗的只是上表标注"生效"的一组。改规则参数前先在代码里搜字段名，确认有消费者再改。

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
- 197 个动画剪辑（约 174.6 MB），其中 138 个普通技剪辑（`Clips/CharSet`）+ 24 个必杀剪辑（`Clips/Specials`），其余为公共/动作剪辑。

---

## 八、已实现 vs 未实现

### 8.1 已实现（可用，明细见 `Docs/16_功能清单与进度追踪.md`）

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
- 团队赛：2v2，队伍免伤；另有 12-13/12-14 接入的三队赛会制（`TeamCup`）与 BO3 系列赛结算（`TeamSeriesPanel`）
- 闯关：8 关 + 2 Boss，S/A/B/C 评级，杀戮尖塔式地图
- 无尽：波次递增，命数/续关
- 挑战：8 条独立挑战（连段/伤害/盾反/无伤等）

**表现与工程**
- 5 张舞台（Arena / Colosseum / Dungeon / Forest / Tower），透视相机 + 视差背板 + 后处理
- 6 角色 × 3 套外观（默认 + `Fighter_<角色>_Skin1/Skin2` 两个变体预制体）× 4 套配色（Synty 材质调色板）
- UI 皮肤系统（深胡桃木 + 金框，运行时自举）
- 剧情层：6 角色专属章节 + 程序化 CG（有美术用美术，没有就现画）+ 配音台词
- 对战历史、个人统计、设置持久化（原子写）
- 回放系统：`ReplayRecorder` 记录输入、`ReplayStore` 本地存储、`ReplayPanel` 回放（2026-12-05 起，12-12 重写存储）
- 生涯/奖杯：`CareerPanel` + `CareerCarousel` + `TrophyCatalog`
- UI 工程化：10 个面板已抽成 Prefab（7 个 UI + 3 个赛事 UI），`BattleTest.unity` 当前 25709 行 / 745,976 B / 214 GameObject
- 输入工程化：`PlayerInputBinding` 统一玩家槽位→设备解析；键盘/手柄 UI 导航统一到 `UINavigator`/`MenuInput`
- 73 个编辑器向导（可重跑的构建工具）
- 手机虚拟按键（摇杆 + 6 键 + 暂停/返回，仅移动平台自举）

### 8.2 未实现 / 死代码（重要，答辩时如实说明）

| 项 | 状态 | 说明 |
|---|---|---|
| `TauntPressed` | 写入但无消费方 | 嘲讽功能未做（`InputManager.cs:63/569/796`） |
| `attackTimer` | 只写不读 | `FighterController.cs:69` 声明，4 处赋值，`FrameMeter` 自记时间不依赖它 |
| `OnPlayerScored` | 声明无 Invoke | `MatchManager.cs:110` |
| `doubleJumpForce` / `airDodgeCount` | 死字段 | `FighterData.cs:43/46` |
| `cancelIntoAttacks` / `canJumpCancel` | 死字段 | 无逻辑读取（仅随数据复制存在） |
| `GameSettings` 的道具与出界字段 | 死字段 | 见 §7.6 |
| 局域网联机 | **主动裁剪** | 方案保留在 `Docs/14_局域网联机扩展方案.md`，未实施 |
| 手机双人 | 未做 | 需要两套虚拟键或分屏 |
| 手机面板级返回 | 未做 | 各面板读 K/小键盘2/Esc，手机都没有；已补 `buttonEast` 但面板未适配 |
| 道具系统 | 未做 | SO 字段预留 |

**已过时的旧结论（不要照抄旧文档）**：
- `CalculateFinalDamage` **已被使用**（`FighterController.cs:1747`），不是死方法。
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
| 1 | `Data/FighterData.cs`（496 行） | 先知道"数据长什么样"，后面所有逻辑都是消费这些字段；重点看 FighterData/AttackData/23 槽 | 40 分钟 |
| 2 | `Data/GameSettings.cs`（202 行） | 全局规则参数，理解"哪些字段真的生效"（见 §7.6） | 15 分钟 |
| 3 | `Character/FighterStateMachine.cs`（155 行） | 最小的完整状态机，理解 13 态与转换表 | 30 分钟 |
| 4 | `Combat/DamageSystem.cs`（122 行） | 纯函数，公式一目了然 | 20 分钟 |
| 5 | `Combat/Hitbox.cs`（311 行）+ `HitboxEventRelay.cs`（120 行）+ `Projectile.cs`（231 行） | 理解"动画事件驱动判定"、hitboxSize 口径、远程分流 | 60 分钟 |
| 6 | `Input/InputManager.cs`（805 行）+ `InputBuffer.cs`（92 行）+ `PlayerInputBinding.cs`（127 行） | 理解输入层、决策优先级与设备分组 | 80 分钟 |
| 7 | `Managers/MatchManager.cs`（1686 行） | 理解一局比赛的完整生命周期与重启/赛事接入 | 90 分钟 |
| 8 | `Character/FighterController.cs`（2706 行） | **最后读**。按 region 分块读（见 §9.3） | 3 小时 |
| 9 | `Character/CPUPlayer.cs`（1741 行） | 理解 AI 为什么不能碰状态机内部 | 1.5 小时 |
| 10 | `Core/GameManager.cs`（621 行）+ `UI/UIFlowController.cs`（348 行） | 全局 9 态与 7 面板映射 | 40 分钟 |
| 11 | `Core/CompetitionManager.cs`（3704 行） | 赛事层（可选，最复杂的外围；先读 `CompetitionTypes.cs`） | 2 小时 |
| 12 | `Core/ReplayRecorder.cs` + `ReplayStore.cs` + `UI/ReplayPanel.cs` | 回放数据层与播放（可选） | 40 分钟 |

### 9.3 `FighterController` 的 9 个 region（按这个顺序读，不要从头读到尾）

| # | region | 行范围 | 内容 |
|---|---|---|---|
| 1 | Inspector 配置 | L36–L218 | 所有可调参数（读注释，很多坑写在里面） |
| 2 | 运行时状态 | L219–L304 | 当前状态、计时器、统计 |
| 3 | 事件 | L305–L313 | 4 个 Action 字段 |
| 4 | Unity 生命周期 | L314–L597 | `Awake` / `Start` / `Update` / `FixedUpdate` / `OnDestroy` |
| 5 | 核心私有逻辑 | L598–L992 | **按 Update 顺序排列**：`UpdateTimers` → `UpdateGravity` → `UpdateMovement` → `UpdateAnimation` → `TryPerformJump` |
| 6 | 公开 API—输入层 | L993–L1689 | `SetShielding` / `TryJump` / `TryAttack` / `TrySpecial` / `TryGrab` / `StartCharge` / `ReleaseCharge` |
| 7 | 公开 API—战斗系统 | L1690–L2460 | `ApplyDamage` / `ApplyKnockback` / `PerformParry` / `PerformTech` / `PerformThrow` / `Respawn` / `Kill` |
| 8 | 私有工具 | L2461–L2681 | 连段窗口、动画参数、克隆、诊断 |
| 9 | 调试可视化 | L2682–L2706 | `OnDrawGizmosSelected` |

### 9.4 改代码前必读的"陷阱清单"（15 条，每条都是踩过的坑）

1. **`AttackData` 是 class，不是 struct**：SO 里的 AttackData 是共享引用。`TryAttack` 正常攻击直接引用广播（只读，不克隆）；只有在蓄力分支（`TrySpecial` / `ReleaseCharge`）修改倍率时才 `CloneAttackData`。以后在运行期新增改字段的逻辑，先确认那条路径是否克隆，否则污染 SO 资产（退出 Play 后资产被永久改掉）。
2. **`OnTriggerEnter2D` 是边沿触发**：同一个判定框第二次攻击不会触发，必须在 `Activate()` 里 `collider.enabled = false; collider.enabled = true;` 强制翻转。
3. **`hitboxSize = 0` 等于打不到人**：2026-12-14 14.8 后 `HitboxEventRelay` 用 `AttackData.hitboxSize` 作为近战判定尺寸，特效尺寸不再覆盖它；如果 hitboxSize 配 0，会打一次 `Debug.LogWarning` 然后零尺寸判定（瞬移上必杀等无判定招式例外）。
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
14. **方向键 + 技能的前/后必须按面朝向换算**：InputManager 用 `ToFacingLocal(dir)` 乘 `isFacingRight`；世界 x 直接选前后招会在面朝左时反。`aerialForward` / `aerialBack` 必须按本地前后选；地面 Side 槽目前共用一个。
15. **抓取框和抓取保持距离在 `FighterController` 字段 + 18 个角色/皮肤预制体上**：只改代码默认值不改 prefab，运行时会继续读 prefab 序列化旧值；当前默认 `grabBoxSize=(0.78,0.86)`、`grabBoxOffset=(0.36,0.90)`、`grabHoldDistance=0.65`、`grabHoldHeight=0.5`。

### 9.5 快速定位问题的调试入口

| 现象 | 先看哪里 |
|---|---|
| 打不到人 | `DebugChannel.Combat` + `HitboxEventRelay` 的 warning；查 `hitboxSize` / 动画事件是否存在 |
| 判定框过大/过小 | 先看 `AttackData.hitboxSize` 与 `hitboxOffset`（用 `HitboxDebugDrawer` / 训练场叠加）；特效尺寸只做表现 |
| 方向键+技能前后反了 | `InputManager.ToFacingLocal` 与 `GetImmediateAttack` / `GetTiltAttack` / `GetSmashAttack` / `GetContextualSpecial`；确认按了 `isFacingRight` 翻转 |
| 抓取看起来悬空 | `grabHoldDistance` / `grabHoldHeight`（代码 + 18 个 prefab）；抓取剪辑 `grab.anim` 是否来自 ChokeLift 中段 |
| 角色卡住不动 | `DebugChannel.State` 看"切换被拒"；看 `CanAct()` |
| 输入没反应 | `DebugChannel.Input`；查 `bindingMask` 是否正确组（单人/双人/手机不同） |
| 击飞距离不对 | `DamageSystem` 三个公式 + `AttackData` 的 `knockbackBase/Growth` |
| 角色沉到地里 | 动画剪辑 `RootT.y`（§9.4 第 12 条） |
| 暂停按两次没反应 | `GameManager.TogglePause` 的同帧去重（M26 加的）与 0.2s 冷却 |
| 相机会抖 | 是否写在 `Update` 而不是 `LateUpdate` |

### 9.6 为项目精读做准备的路线与检查表（2026-12-15）

**四阶段精读路线**

1. **数据与规则（先读）**：`FighterData.cs`（496 行）→ `GameSettings.cs` → `StageData.cs` → `FD_*.asset` / `Stage_*.asset`。目标：能说出 23 个招式槽与 37 个 AttackData 字段，知道哪些 GameSettings 字段真的被消费（§7.6）。
2. **单角色内核（核心）**：`FighterStateMachine` → `DamageSystem` → `Hitbox` / `HitboxEventRelay` / `Projectile` → `InputManager` / `PlayerInputBinding` → `FighterController`。目标：手绘一遍"输入 → 状态 → 动画事件 → 判定 → 伤害 → 击飞 → 硬直"的时间轴（§10）。
3. **一局流程**：`GameManager`（9 态）→ `UIFlowController`（7 面板）→ `MatchManager`（开局/重启/计时/结算）→ `CameraManager` / `AudioManager` / `VfxManager`。目标：说清 Battle 状态进入时谁先被调用、重启时哪些状态被重置。
4. **外围系统**：`CompetitionManager`（赛事/闯关/生涯）→ `StoryDirector` / `StoryScript` → `ReplayRecorder` / `ReplayStore` / `ReplayPanel` → UI 面板。目标：知道各模式如何只通过 public API 驱动 `GameManager.StartMatch` 和结果回流。

**每精读一个模块，至少回答 6 个问题**

- 这个脚本的"单一职责"是什么？它不负责什么？
- 状态和数据流的唯一真相源在哪里？哪些字段是派生/死字段？
- 入口在哪（Unity 生命周期 / 动画事件 / 输入回调 / 面板按钮）？
- 退出路径和清理路径是什么（OnDisable / ResetMatch / 死亡 / 状态切换）？
- 如果我要改这里，需要同步改哪些资产或 prefab（如 23 槽、18 个角色 prefab、动画事件）？
- 怎么在 Play 里验证（用哪个 DebugChannel / 训练面板 / 反射探针 / 截图）？

**精读笔记格式建议**：每个模块记录"入口 → 调用链（文件:行号）→ 数据读写 → 与旧理解的差异 → 待确认问题"。发现新的死代码/口径错误，先回写本文档对应章节，再继续读。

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
（StartMatch 先 IsCompetitionMatch=false、ResetPauseCooldown()、PurgeDestroyedFighters()，再切 Battle）
 → GameManager.SwitchState → OnGameStateChanged
 → MatchManager.OnGameStateChangedHandler(GameState.Battle)
     ├ 若 _matchStarted 为 false：
     │    ├ StageManager.LoadSelectedStage()（读 GameSettings.selectableStages）
     │    ├ RandomizeSpawnAssignment(spawnPoints.Length)
     │    ├ FighterSpawnService.SpawnForCurrentMatch()  ← 生成并注册斗士
     │    ├ ResetMatchData()
     │    ├ BindPortraits()
     │    ├ CompetitionManager.ApplyPendingModifiersToFighters()
     │    ├ StartMatch():
     │    │    ├ UIFlowController.PrewarmResultsLayout()
     │    │    ├ KoBorderFlash.EnsureInstance()
     │    │    ├ MatchTimeRemaining = gameSettings.matchTimeSeconds
     │    │    └ StartCoroutine(MatchFlow())
     │    ├ _matchStarted = true
     │    └ RebindFighterEvents(all)
     └ MatchFlow():
          ├ 倒计时前：绑定 HUD/名牌、Prewarm、CountdownCameraDirector
          ├ 倒计时 3 秒（countdownTime）
          ├ IsCountdownPhase = false
          ├ IsMatchActive = true
          ├ 记录比赛时间、InitTeamStocks()
          ├ 非训练局启动 ReplayRecorder
          └ 进入可操作战斗
离开 Battle / Paused / Result 的状态切换：VfxManager.ClearAllInScene() + ResetMatchData()（RestartingRun 守卫例外）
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

见 §6.2 的九步优先级。核心是"空中 / 地面有方向 / 地面无方向"三分支，决定出哪一招；特殊技在 `OnSpecialCtx` 的 canceled 回调里走 `TrySpecial`。

### 10.4 阶段 3：攻击起手（`FighterController.TryAttack`）

```
TryAttack(AttackData data)
 ├ 正在抓人 → PerformThrow(GetThrowDirection())；return
 ├ isInKnockback / isShielding / Dead → return
 ├ isAttacking：只在 jab1/2/3 且 comboStep<2 时处理连段窗口，其余 return
 ├ 正常起手：
 │    inputBuffer.Clear(); comboStep = 0
 │    SetAttackAnim(data) → animator.SetInteger("AttackType", data.animIndex)
 │    attackData = data          ← 直接引用，不克隆
 │    广播 attackData 给所有 Hitbox
 │    isAttacking = true; hitboxActivatedThisAttack = false
 │    attackTimer = 三段时长之和; attackFallbackTimer = 1.2f
 │    若 data == tiltDown && IsGrounded：小跳并消耗二段跳
 │    StateMachine.TransitionTo(Attack)
 └ 起手特效若配置了 pixelFxCastId 则由播放路径处理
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
                TryAttack(jab1)  →  ref data → isAttacking=true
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

`FighterData.attackData` 是 SO 资产里的共享实例。**任何在运行期修改它的地方都会永久污染资产**（Editor 里退出 Play 也回不去）。

当前代码的约定：
- `TryAttack` 正常攻击直接 `attackData = data` 并广播引用给 Hitbox，**不克隆**；运行期只读这些字段（不修改伤害/击飞等）。
- 只有蓄力路径需要改倍率时才克隆：`TrySpecial` 的蓄力分支（`FighterController.cs:1175`）和 `ReleaseCharge`（`:1667`）调用 `CloneAttackData`。
- 如果以后要加"运行期削减伤害""临时改击飞"等逻辑，要么走克隆，要么先复制 data 再广播，否则会静默改坏 SO 资产。

**代价**：普通攻击不产生克隆 GC；蓄力一次攻击产生一个克隆对象，攻击频率远低于每帧，可接受。如果要做零 GC，可预分配 23 个运行期槽位复用。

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
- namespace = `SuperSmashLike.<目录名>`（`Core`/`Character`/`Combat`/`InputSystem`/`Managers`/`Stage`/`Training`/`UI`/`Competition`）。注意两个例外：`AudioManager` 放在 `Managers/` 目录但 namespace 是 `SuperSmashLike.Core`；`FighterData` 在 `Data/` 目录但 namespace 是 `SuperSmashLike.Core`。
- 7 个文件没有 namespace（历史遗留：`VisualRootMotion` / `HitboxSceneSync` / `TestArenaRuntime` / `CountdownUI` / `DamageDisplay` / `FrameMeter` / `StockDisplay`）。
- 事件字段命名 `OnXxx`；私有字段 `_camelCase`；常量 `PascalCase`。
- 注释风格：`【做什么】/【为什么这样存】/【调用时机】/【坑】` 这类中文方括号段落，全项目统一。

### 11.16 这个项目的技术债与改进方向（诚实版）

| # | 技术债 | 影响 | 建议 |
|---|---|---|---|
| 1 | `FighterController` 2706 行 6 类职责 | 改一处容易碰坏另一处，新人难读 | 拆成 `MovementController` / `CombatResolver` / `DefenseController` / `GrabController` / `FighterStats` |
| 2 | 核心算法零单测 | 改公式无回归保护 | `DamageSystem`、`TournamentBracket`、`LeagueScheduler` 都是无 Unity 依赖的纯逻辑，可直接 NUnit |
| 3 | UI 输入三套写法并存 | 加新设备要改三处 | 统一收口到 `MenuInput` 一层 |
| 4 | 暂停双通道（Action + KeyHintBar 轮询） | 靠 0.2s 冷却去重，设计债 | 收敛成一个入口 |
| 5 | 无 asmdef，全在一个程序集 | 编译慢、边界不清 | 按层拆 asmdef（Core / Combat / UI / Editor） |
| 6 | 动画剪辑全量打包（197 个 174.6MB） | 包体大 | 改 Addressables 按需加载 |
| 7 | 死字段/死事件残留（§8.2） | 误导阅读 | 清理或标注 `[Obsolete]` |
| 8 | `GameManager` 承担槽位配置 + 状态机 + 时间源 | 三个关注点耦合 | 槽位配置拆成 `MatchConfig` |
| 9 | 抓取框/保持距离同时存在代码默认值与 18 个 prefab 序列化值 | 改一处容易漏另一处，已出现 prefab 旧值 | 由编辑器向导统一写入 prefab，或运行期强制覆盖；改前跑 `.tools` 校验 |

---

## 十二、工程化：73 个编辑器向导（本项目的"隐形核心"）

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

### 12.3 分类与代表（73 个）

> 下面是按主要用途做的非严格分组（一个向导只列一次，合计 73 个；完整清单见 §2.12）。

| 类别 | 代表 |
|---|---|
| 视觉/舞台/渲染 | `StageVisualWizard`(4057)、`DungeonStageWizard`、`ForestStageWizard`、`StageRuleSetupWizard`、`StageBuilderWindow`、`RenderStyleCompareWizard`、`RenderCompareMontage`、`PerfSetupWizard` |
| 角色/招式/动画/判定 | `CharacterAnimSetWizard`(902)、`SpecialAnimWizard`、`AttackTableWizard`、`WeaponWizard`、`FighterBalanceWizard`、`HitboxLayoutWizard`、`AttackDataEventSync`、`PixelFxBindWizard`、`ProjectileRangeWizard`、`RangedAttackWizard` |
| 皮肤/立绘/头像 | `SkinSetupWizard`、`SkinPortraitWizard`、`PortraitIconWizard`、`FighterDataEditor` |
| UI/输入 | `SettingsPanelWizard`、`UISkinWizard`、`UISkinBakeWizard`、`UISkinPreviewWizard`、`UISkinDiagWizard`、`UISkinApplier` 相关向导、`HudDiamondWizard`、`UIPrefabExtractionWizard`、`UICompetitionPrefabWizard`、`UIArtImportWizard`、`UIThemeM16Wizard`、`MainMenuSettingsWizard`、`InputIconSetupWizard` |
| 剧情/赛事/验证 | `M20StoryFlowVerifyWizard`、`M20StoryPreviewWizard`、`M21ArcadeRunVerifyWizard`、`M22CharacterArcadeVerifyWizard`、`M23ArcadeFixVerifyWizard`、`M23StoryPlayerPreviewWizard`、`M16PanelFlowVerifyWizard`、`M16UIPreviewWizard`、`M18VerifyWizard`、`M31VerifyWizard`、`M11PlaceholderCleanupWizard` |
| 验证/探针 | `M24RestartProbe`、`M24RestartResetVerifyWizard`、`M13VerifyWizard`、`TrainingFlowProbe`、`TrainingSmokeTest`、`M7StageRosterWizard` |
| 音频/特效 | `AudioSetupWizard`、`PlaceholderSfxGenerator`、`PixelFxWizard`、`PixelFxImportWizard`、`PixelFxTuneWizard`、`VfxSetupWizard`、`CharacterHitFxWizard` |
| 构建/工具/字体 | `BuildScript`、`MSYHDynamicFontRebuild`、`MSYHDynamicFontFix`、`TestArenaWizard`、`ExtractClips`、`DemoSetupWizard`、`DebugPanelWindow`、`AnimBatchEntry` |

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

历史验证记录（2026-11）：`M24RestartProbe` OK 11 / FAIL 0；`M23ArcadeFixVerifyWizard` OK 78 / FAIL 0。本次 2026-12-15 校验未重跑全部向导，只做了编译与代码/资产核对。

### 12.5 UI 皮肤为什么是"运行时自举"而不是向导改场景

这是一个**技术决策**，答辩时可以讲：

- 历史风险：2026-11 之前用编辑器向导打开 `BattleTest.unity` 再保存，Unity 会重新序列化整个场景：**42353 行 → 58198 行，382 → 538 个 GameObject**（嵌套预制体被展开），回归风险不可接受。
- 当前状态（2026-12-15 实测）：经过 M29 场景瘦身 + `UIPrefabExtractionWizard` / `UICompetitionPrefabWizard` 抽 Prefab，`BattleTest.unity` 为 **25709 行 / 745,976 B / 214 GameObject**；仍有 10 个 UI 面板作为 Prefab 实例存在。
- 所以 `UISkinApplier` 继续在运行时给每个根 Canvas 挂组件：皮肤逻辑集中在一个 **1136 行**文件里，改样式只改这一个文件。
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

### 13.1 数据（2026-11 历史实测；2026-12-15 未重测）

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
5. **像素特效用 SpriteRenderer 不用 world-space Canvas**：透视相机下 world-space Canvas 的尺寸/排序更难稳定，SpriteRenderer 更直接。

### 13.3 已知未优化

- 197 个动画剪辑全量打包（174.6 MB），启动时不加载但包体大 → 应改 Addressables。
- 蓄力攻击每次 `new` 一次克隆对象（普通 TryAttack 已不克隆，见 §11.4）。
- 场景 `BattleTest.unity` 当前 25709 行 / 745,976 B / 214 GameObject（已比 11 月的 1.6 MB 轻），加载时间未做分段。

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
| 怎么读这个项目 / 精读准备 | §9（含陷阱清单 15 条、§9.6 精读路线） |
| 从按键到击飞的完整链路 | §10（13 个阶段） |
| 为什么这么设计 | §11（16 条原理） |
| 工程化怎么做 | §12（73 个向导） |
| 性能怎么样 | §13 |
