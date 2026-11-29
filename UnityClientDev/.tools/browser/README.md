# 美术资源获取工具链

> 用来从 **Mixamo / itch.io** 等站点查找并下载模型、动画、美术素材，自动落到 Unity 工程。

## 目录

```
.tools/browser/
├── core.js              浏览器核心（持久化 profile，登录态一次保存长期有效）
├── login.js             打开有界面的窗口，供人手动登录
├── check.js             后台检查登录态（不弹窗）
├── grab_token.js        从 Mixamo 的 localStorage 抓 access_token（有效期 24h）
├── mixamo.js            Mixamo 搜索 / 导出 / 下载 / 批量下载
├── fetch.js             通用抓页面 / 抓链接 / 下载文件
├── request.js           带登录 cookie 的 HTTP 请求
├── verify_login.js      用真实业务接口验证登录态
├── batch_roles.json     18 个职业动画的下载清单（可编辑后重跑）
├── profile/             ★ 登录态（约 67MB，**不要提交 git**）
├── downloads/           下载产物
└── .mixamo_token        缓存的 Mixamo token（24h 有效）
```

## 一次性设置

```powershell
cd .tools/browser
npm install playwright-core --no-audit --no-fund     # 13MB，不下载浏览器，复用本机 Chrome
```

## 登录（每个站点只需一次）

```powershell
node login.js https://www.mixamo.com/       # 人手动登录，登录完关掉窗口
node login.js https://itch.io/login         # 同上
node check.js https://www.mixamo.com/       # 确认登录态
```

**登录态保存在 `profile/`**，之后所有脚本自动复用，无需重新登录。

## Mixamo 用法

```powershell
# 抓 token（登录后运行；token 过期时报 401013 就重跑这一条）
node grab_token.js

# 搜索动作
node mixamo.js search "draw arrow"
node mixamo.js search "shield bash"

# 导出并下载单个动作
node mixamo.js pull <动作ID> <输出文件名>

# 批量下载（清单在 batch_roles.json）
node mixamo.js batch batch_roles.json
```

**关键坑**：Mixamo 的认证 **不在 cookie 里，而在 `localStorage.access_token`**；
请求头必须同时带 `Authorization: Bearer <token>` 和 **`X-Api-Key: mixamo2`**
（缺后者会返回 `403000 Api Key is required`）。导出成功返回的是 **202 / "The job has been queued"**，
不是 200 —— 别把它当失败。

## itch.io 用法

itch.io 有官方 API，**不需要浏览器、不需要过人机验证**：

```
GET https://itch.io/api/1/<API_KEY>/me             验证 key
GET https://itch.io/api/1/<API_KEY>/my-purchases   已购资源
```

API Key 在 https://itch.io/user/settings/api-keys 生成（需人登录一次）。

## 抓页面 / 下载任意文件

```powershell
node fetch.js links  <URL>                  # 列出页面所有链接
node fetch.js text   <URL>                  # 页面正文
node fetch.js file   <URL> [文件名]          # 直接下载（自动带登录 cookie）
node fetch.js api    <URL> [METHOD] [JSON]  # 调需要登录的接口
```

## 产出如何进 Unity

1. 把 FBX 复制到 `G:\Unity2022Project\SuperSmashLike\Assets\External\Mixamo\`
2. 在 Unity 里把导入类型设为 **Humanoid**（`ModelImporter.animationType = Human`）
3. 用 `Assets/_Game/Scripts/Editor/CharacterAnimSetWizard.cs` 分配到角色招式槽：
   改 `BuildProfiles()` 里的槽位 → 键名 = FBX 文件名（不含扩展名）
4. 跑菜单 `Tools → SuperSmashLike → 角色专属战斗动画/生成全部`
   或批处理 `-executeMethod SuperSmashLike.EditorTools.AnimBatchEntry.Everything`

**注意**：生成器会自动把源剪辑的时间轴压到该招式的帧数表时长，并重新打回
`Activate / Deactivate / AttackFinished` 三个判定事件 —— **手感不变，只换外观**。
超过目标时长 3 倍的源动作会裁窗口：拉弓/施法/举盾/翻滚取**中段**，其他取**结尾段**。

## 已下载的 Mixamo 动作（26 个）

| 类别 | 文件 |
|---|---|
| 射手 | `MIX_Archer_DrawArrow` / `ShootArrow` / `AimingIdle` / `Powershot` / `BowMeleeKick` / `BowMeleePunch` |
| 圣骑士 | `MIX_Paladin_ShieldBlockIdle` / `BlockImpact` / `HighAttack` / `LowAttack` / `PowerSlash` / `HiltMelee` / `SlashCombo` |
| 游侠 | `MIX_Rogue_DaggerStab` / `MIX_Rogue_Roll` |
| 法师 | `MIX_Mage_CastTwoHandFwd` / `CastSustained` / `CastUpwardPull` |

## 安全提醒

- `profile/` 含你的登录态，**禁止提交到 git**（`.tools/` 已在隔离目录）
- `.mixamo_token` 有效期 24 小时，过期重跑 `grab_token.js`
- itch.io 的 API Key 等同密码，不要外传
