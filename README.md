<p align="center">
  <img src="./assets/readme/showcase.png" width="100%" alt="烟火宵宵 Codex 桌宠动作与视线展示">
</p>

<h1 align="center">烟火宵宵 · Codex 原生桌宠</h1>

<p align="center">
  宵宫灵感的 Q 版烟火少女，包含撑下巴、点烟花、任务反馈和 16 向视线。
</p>

<p align="center">
  <a href="#动作图鉴">动作图鉴</a> ·
  <a href="#快速安装">快速安装</a> ·
  <a href="#16-向视线">16 向视线</a> ·
  <a href="#版权与声明">版权声明</a>
</p>

<p align="center"><b>动态动作预览</b></p>

<table>
  <tr>
    <td width="33%" align="center"><img src="./assets/readme/animations/idle.gif" width="192" alt="撑下巴待机"><br><b>撑下巴待机</b><br><sub><code>idle</code></sub></td>
    <td width="33%" align="center"><img src="./assets/readme/animations/running.gif" width="192" alt="点燃烟花工作中"><br><b>点烟花</b><br><sub><code>running</code> · 工作中</sub></td>
    <td width="33%" align="center"><img src="./assets/readme/animations/jumping.gif" width="192" alt="站立握拳欢呼"><br><b>握拳欢呼</b><br><sub><code>jumping</code></sub></td>
  </tr>
</table>

“烟火宵宵”是一套可以直接安装的 Codex Desktop 原生 v2 桌宠资源包。她会在任务运行、等待确认、完成检查和失败时切换不同动作，并能在支持的运行器中看向鼠标方向。

> [!NOTE]
> 本项目为非官方、非商业的个人同人衍生作品；角色视觉受《原神》宵宫启发，但全部桌宠画面均由 AI 辅助重新设计和生成，不包含从游戏或官方表情包直接提取的图像文件。

## 动作图鉴

<table>
  <tr>
    <td width="33%" align="center"><img src="./assets/readme/animations/idle.gif" width="150" alt="待机"><br><b>撑下巴待机</b><br><sub><code>idle</code></sub></td>
    <td width="33%" align="center"><img src="./assets/readme/animations/running-right.gif" width="150" alt="向右移动"><br><b>向右移动</b><br><sub><code>running-right</code></sub></td>
    <td width="33%" align="center"><img src="./assets/readme/animations/running-left.gif" width="150" alt="向左移动"><br><b>向左移动</b><br><sub><code>running-left</code></sub></td>
  </tr>
  <tr>
    <td align="center"><img src="./assets/readme/animations/waving.gif" width="150" alt="挥手"><br><b>挥手招呼</b><br><sub><code>waving</code></sub></td>
    <td align="center"><img src="./assets/readme/animations/jumping.gif" width="150" alt="站立握拳欢呼"><br><b>握拳欢呼</b><br><sub><code>jumping</code></sub></td>
    <td align="center"><img src="./assets/readme/animations/failed.gif" width="150" alt="低头叹气"><br><b>低头叹气</b><br><sub><code>failed</code></sub></td>
  </tr>
  <tr>
    <td align="center"><img src="./assets/readme/animations/waiting.gif" width="150" alt="等待确认"><br><b>等待确认</b><br><sub><code>waiting</code></sub></td>
    <td align="center"><img src="./assets/readme/animations/running.gif" width="150" alt="工作中"><br><b>点燃引线</b><br><sub><code>running</code> · 工作中</sub></td>
    <td align="center"><img src="./assets/readme/animations/review.gif" width="150" alt="检查中"><br><b>仔细检查</b><br><sub><code>review</code></sub></td>
  </tr>
</table>

<details>
  <summary><b>查看完整 v2 精灵图集</b></summary>
  <br>
  <p align="center"><img src="./output/yanhuo-xiaoxiao/spritesheet.webp" width="620" alt="1536×2288 的 Codex v2 精灵图集"></p>
  <p align="center"><sub>8 × 11 网格；每格 192 × 208。第 0–8 行是标准动作，第 9–10 行是 16 向视线。</sub></p>
</details>

## 快速安装

> v1.1.0 · 2026-10-02：`jumping` 改为站立握拳欢呼，重画 `failed` 与 `running`，修正待机收环，重新导出九组透明 GIF。完整变更见 [CHANGELOG.md](./CHANGELOG.md)。

### Agent 安装（推荐）

把下面这段话复制给能访问网络和本地文件的 Agent：

```text
请帮我安装 GitHub 仓库 https://github.com/sumery8823/yanhuo-xiaoxiao-codex-pet 的 Codex 原生 v2 桌宠“烟火宵宵”。

1. 从 v1.1.0 Release 下载并解压 yanhuo-xiaoxiao-codex-pet-v1.1.0.zip。
2. 创建安装目录：
   - macOS/Linux：~/.codex/pets/yanhuo-xiaoxiao/
   - Windows：%USERPROFILE%\.codex\pets\yanhuo-xiaoxiao\
3. 只把压缩包中的 pet.json 和 spritesheet.webp 复制到该目录。
4. 如果目标文件已存在，先询问我是否覆盖；不要修改其他桌宠。
5. 确认 pet.json 的 id 是 yanhuo-xiaoxiao，spriteVersionNumber 是 2，精灵图尺寸是 1536×2288。
6. 完成后提醒我在 Codex 的 Settings → Pets 中点击 Refresh，再选择“烟火宵宵”。
```

### 从 Release 安装

下载 [v1.1.0 安装包](https://github.com/sumery8823/yanhuo-xiaoxiao-codex-pet/releases/download/v1.1.0/yanhuo-xiaoxiao-codex-pet-v1.1.0.zip)，解压后会得到：

```text
yanhuo-xiaoxiao-codex-pet/
├── pet.json
└── spritesheet.webp
```

macOS / Linux：

```bash
mkdir -p ~/.codex/pets/yanhuo-xiaoxiao
cp yanhuo-xiaoxiao-codex-pet/pet.json ~/.codex/pets/yanhuo-xiaoxiao/
cp yanhuo-xiaoxiao-codex-pet/spritesheet.webp ~/.codex/pets/yanhuo-xiaoxiao/
```

Windows PowerShell：

```powershell
$petDir = Join-Path ([Environment]::GetFolderPath("UserProfile")) ".codex\pets\yanhuo-xiaoxiao"
New-Item -ItemType Directory -Force -Path $petDir | Out-Null
Copy-Item .\yanhuo-xiaoxiao-codex-pet\pet.json -Destination $petDir
Copy-Item .\yanhuo-xiaoxiao-codex-pet\spritesheet.webp -Destination $petDir
```

然后在 Codex 中打开 **Settings → Pets → Refresh**，选择“烟火宵宵”。使用 `/pet` 可以显示或隐藏桌宠。

### 从仓库安装

```bash
git clone https://github.com/sumery8823/yanhuo-xiaoxiao-codex-pet.git
cd yanhuo-xiaoxiao-codex-pet
mkdir -p ~/.codex/pets/yanhuo-xiaoxiao
cp output/yanhuo-xiaoxiao/{pet.json,spritesheet.webp} ~/.codex/pets/yanhuo-xiaoxiao/
```

Windows 用户请把最后一条复制命令换为相应的 `Copy-Item`。

## 动作语义与触发

| 原生状态 | 烟火宵宵的动作 | 典型使用 |
| --- | --- | --- |
| `idle` | 坐着撑下巴、眨眼 | 空闲待机 |
| `running-right` | 向右奔跑 | 桌宠移动 |
| `running-left` | 向左奔跑 | 桌宠移动 |
| `waving` | 抬手招呼 | 启动或互动 |
| `jumping` | 站立握拳欢呼 | 完成或成功反馈 |
| `failed` | 低头叹气、摸脸后恢复 | 失败或受阻 |
| `waiting` | 守着未点燃烟花 | 等待输入或审批 |
| `running` | 专注点燃引线 | Codex 正在工作 |
| `review` | 撑下巴仔细查看 | 结果已就绪 |

## 16 向视线

<p align="center"><img src="./assets/readme/look-directions.png" width="100%" alt="烟火宵宵的16向视线预览"></p>

```text
000  022.5  045  067.5  090  112.5  135  157.5
180  202.5  225  247.5  270  292.5  315  337.5
```

方向从正上方开始顺时针排列。该资源包已通过三名独立审阅员的水平/垂直方向盲测；实际是否跟随鼠标取决于 Codex 当前版本和运行器能力。

## 规格与验证

- Codex 原生桌宠格式：v2
- 图集：透明 RGBA WebP，`1536 × 2288`
- 网格：`8 × 11`，单格 `192 × 208`
- SHA-256：`21ae42a08ab5e6f17e3d5be667c5c02556fb81204955834e4b59cd67d5eb24ce`
- 本次修订通过 v2 网格、帧数、单元格边界、GIF 帧数与可见像素保留检查；16 向视线保持原图像素，沿用此前方向盲测。

## 项目结构

```text
yanhuo-xiaoxiao-codex-pet/
├── README.md
├── NOTICE.md
├── ASSET-USAGE.md
├── output/yanhuo-xiaoxiao/     # 可直接安装的 v2 资源包
├── assets/readme/               # README 宣传图、方向图与 GIF
└── validation/                  # 精简的自动与视觉 QA 记录
```

## 已知限制

- `running` 是 Codex 的“正在处理”状态名，在这里显示为点燃烟花，并不是奔跑。
- `jumping` 槽位现在显示站立握拳欢呼，保留原来的 5 帧接口。
- 16 向视线是否实际跟随鼠标由 Codex 运行器决定。
- AI 生成画面可能保留轻微的逐帧造型差异；本次已在正常尺寸帧条中进行模型视觉检查。

## 版权与声明

本项目是非官方、非商业的个人同人衍生项目，与米哈游、HoYoverse、《原神》及其相关团队不存在隶属、合作、赞助或背书关系。

“宵宫”及《原神》相关角色设计、名称和知识产权属于米哈游及其相关权利人。本项目不主张对这些权利的所有权，也未获得商业授权。桌宠图像由 OpenAI 图像生成能力辅助创作，使用宵宫的烟花主题、暖色祭典气质和发型服饰印象作为灵感，没有直接打包官方游戏资源或官方表情包原图。

本仓库仅供个人学习、非商业展示与技术研究。请勿出售、商业授权、用于广告，或以任何方式暗示官方关联。完整说明见 [NOTICE.md](./NOTICE.md) 与 [ASSET-USAGE.md](./ASSET-USAGE.md)。
