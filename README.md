# 一跃千年：古建奇旅

《一跃千年：古建奇旅》是一款以中国古代建筑为主题的 2D 横版平台跳跃网页游戏。玩家扮演数字媒体专业学生“小研”，在古建筑数字化采集中发现残破古卷《营造法式》，并穿越古桥、徽居、县署、太和殿四段建筑记忆，收集散落残页，避开机关与守卫，最终让古法重光。

本仓库是 Vite + TypeScript + Phaser 3 实现的网页版本，入口位于仓库根目录。

## 技术栈

- Vite 7
- TypeScript 5
- Phaser 3
- Arcade Physics
- HTML5 Canvas / WebGL

## 主要内容

- 四个章节关卡：古桥、徽居、县署、太和殿。
- 平台跳跃、陷阱躲避、敌人巡逻、近战攻击、残页收集和传送门通关。
- 漫画式章节剧情、开场剧情、通关剧情和最终结局。
- 主菜单、关卡选择、暂停菜单、音乐音量控制、全屏切换。
- 本地成就系统：任意章节收集全部残页、任意章节无伤通关。
- 关卡验证 Debug Overlay，用于检查平台、陷阱、敌人、残页和终点布局。

## 目录结构

```text
.
├─ index.html
├─ package.json
├─ vite.config.ts
├─ public/
│  └─ assets/
│     ├─ audio/
│     └─ images/
├─ scripts/
│  ├─ normalize-player-frames.mjs
│  ├─ remove-green-screen.mjs
│  └─ sync-assets.mjs
└─ src/
   ├─ audio/
   ├─ data/
   ├─ objects/
   ├─ scenes/
   ├─ systems/
   ├─ ui/
   ├─ utils/
   ├─ config.ts
   ├─ constants.ts
   └─ main.ts
```

## 本地运行

安装依赖：

```bash
npm install
```

启动开发服务器：

```bash
npm run dev
```

默认地址：

```text
http://localhost:5173
```

`vite.config.ts` 已将开发服务器配置为 `0.0.0.0:5173`，同一局域网内设备也可以通过主机 IP 访问。

## 构建与预览

生成静态网页成品：

```bash
npm run build
```

本地预览构建结果：

```bash
npm run preview
```

构建产物输出到：

```text
dist/
```

`vite.config.ts` 的 `base` 当前为：

```text
/ancient-architecture-journey-web/
```

该配置适合部署到 GitHub Pages 仓库路径。如果部署到网站根路径，需要把 `base` 改为 `/` 后重新构建。

## 操作方式

- `A` / `Left`：向左移动
- `D` / `Right`：向右移动
- `W` / `Up` / `Space`：跳跃
- `J`：攻击
- `R`：重开当前关
- `ESC`：打开 / 关闭暂停菜单
- `Enter`：菜单确认 / 剧情下一句
- 鼠标左键：按钮点击 / 剧情下一句
- `F2`：显示 / 隐藏 Debug Overlay
- `F3`：在浏览器控制台输出关卡验证报告

## 关卡设计

1. **古桥：水上千年通途**
   新手关卡，以石拱桥与水面为主题，包含短水坑、石刺和石兽敌人。

2. **徽居：白墙黑瓦之间**
   屋檐与木梁构成上层路线，玩家需要在院落、屋檐和平台之间移动。

3. **县署：礼法秩序之门**
   以台阶、门楼和院落秩序为核心，加入衙役巡逻与机关障碍。

4. **太和：中轴之巅**
   最终综合关卡，包含火盆、石刺、石狮敌人和更长的高台路线。

每个关卡包含 8 张残页。抵达章节终点传送门后，会进入对应通关剧情。

## 资源说明

运行时资源位于 `public/assets/`：

- `public/assets/images/backgrounds/`：四章背景图和宽屏背景图。
- `public/assets/images/player/`：小研待机、行走、跳跃、攻击和精灵表。
- `public/assets/images/enemies/`：石兽、木偶、衙役、石狮。
- `public/assets/images/traps/`：水、尖刺、火、落石。
- `public/assets/images/tiles/` 和 `public/assets/images/tilesets/`：平台贴图与关卡材质。
- `public/assets/images/cg/`：剧情 CG。
- `public/assets/images/ui/` 和 `public/assets/images/icons/`：菜单、HUD、按钮、面板、图标和成就徽章。
- `public/assets/images/portal/`：传送门待机和激活状态。
- `public/assets/audio/`：背景音乐。

`src/data/assets.ts` 维护 Phaser 资源 key 与文件路径的映射。新增或改名资源时，需要同步更新该文件。

## 维护脚本

```bash
node scripts/remove-green-screen.mjs <input.png> <output.png>
```

用于处理绿幕 PNG，生成透明背景素材。

```bash
node scripts/normalize-player-frames.mjs
```

用于标准化小研角色帧，并生成行走精灵表与完整精灵表。该脚本默认读取相邻素材库中的 `assets/images/player/`。

```bash
node scripts/sync-assets.mjs
```

用于从相邻素材库 `../assets/images` 和 `../assets/audio` 同步资源到当前项目的 `public/assets/`。当前仓库已经包含运行所需资源，日常启动项目不需要先执行同步脚本。

## Debug Overlay

进入任意关卡后可使用：

```text
F2：显示 / 隐藏调试叠层
F3：重新在控制台打印验证报告
```

Overlay 会显示平台、陷阱、敌人巡逻范围、残页、玩家碰撞盒和终点碰撞盒。验证逻辑位于 `src/utils/levelValidation.ts`，用于辅助检查跳距、高度差、陷阱、敌人巡逻区、残页可达性和终点位置。

## 数据与状态

- 关卡数据：`src/data/levels.ts`
- 剧情数据：`src/data/story.ts`
- 资源清单：`src/data/assets.ts`
- 平台材质：`src/data/materials.ts`
- 成就状态：浏览器 `localStorage`
- 音乐音量和静音状态：浏览器 `localStorage`

清空浏览器站点数据后，成就和音量设置会恢复默认值。
