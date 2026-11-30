# 每日拼图 · Daily Wood Puzzle

一个完全离线的单文件拼图小游戏，复刻照片里的木质「每日拼图」：

- 10 块木片，共 47 格；
- 木盘 7 列 × 8 行，共 50 个有效格；
- 把 10 块全部放入木盘，只留下 **月份、日期、星期** 三格；
- 首次打开自动使用今天；也可以选择任意一天来玩，并会记住你选的日期。

游戏本体只有一个 `index.html`，没有后端、没有构建步骤、没有外部依赖。

![桌面预览](preview-desktop.png)

## 直接游玩

1. 双击 `index.html`，或用浏览器打开它。
2. 页面默认显示今天的三格目标（金色凹槽）；如果之前手动选过其他日期，会恢复那一天。
3. 把右侧 10 块木片全部放进木盘，三个凹槽不能被盖住。
4. 全部放好后会显示完成状态，并自动保存进度。

> 建议用本地 HTTP 服务打开，`localStorage` 的保存行为在不同浏览器下更一致：
>
> ```bash
> cd 本目录
> python -m http.server 8000
> ```
>
> 然后访问 <http://localhost:8000>。

## 玩法与操作

| 操作 | 鼠标 | 触屏 |
| --- | --- | --- |
| 移动木片 | 按住拖动 | 按住拖动 |
| 旋转木片 | 左键单击 | 先点选，再按「旋转」按钮 |
| 翻转木片 | 右键单击 | 先点选，再按「翻转」按钮 |
| 选中木片 | 左键单击 | 点一下木片 |
| 放置到棋盘 | 拖到格子，或先选中再点格子 | 拖到格子，或先选中再点格子 |
| 取回木片 | 拖回木块区，或选中后点「放回」 | 同左 |

键盘快捷键：

- `R`：旋转选中的木片
- `F`：翻转选中的木片
- `Delete` / `Backspace`：把选中的木片放回木块区
- `Esc`：取消选中 / 关闭弹层

几个细节：

- **盘外自由摆放**：木片在右侧木块区可以拖到任意位置，不会被自动排回整齐队列。
- **盘内自动吸附**：拖进棋盘范围后，木片会自动吸附到格子；绿色轮廓表示可放置，红色表示不可放置。
- **盘内也能旋转/翻转**：程序会尝试在附近找到一个合法位置；如果完全放不下，就保持原状并提示。
- **提示一块**：卡住时点一下，程序会用内置求解器放好一块；可以连续点到完成。
- **撤回 / 重来**：每一步都可撤回；重来只清空当前这一天的拼盘。
- **换一天**：可以选“前一天 / 后一天”，也可以直接选择任意日期；任意一天都有解。
- **自动保存**：刷新或关闭页面后，当前日期的拼盘、步数、用时和木片位置都会恢复。

## 部署

这是纯静态站点，把 `index.html` 上传到任意静态托管即可。以下是几种最省事的方式。

### 1. Netlify Drop（最快）

1. 打开 <https://app.netlify.com/drop>。
2. 把整个文件夹（或单独把 `index.html`）拖进去。
3. 得到一个 `https://随机名.netlify.app` 地址，直接分享。

### 2. GitHub Pages

```bash
# 在本目录初始化仓库（如果还没有）
git init
git add index.html README.md preview-*.png
git commit -m "daily wood puzzle"

# 在 GitHub 新建仓库后
git remote add origin https://github.com/<your-name>/<your-repo>.git
git branch -M main
git push -u origin main
```

然后在仓库的 **Settings → Pages** 中选择：

- Source: `Deploy from a branch`
- Branch: `main`
- Folder: `/ (root)`

保存后访问 `https://<your-name>.github.io/<your-repo>/`。

### 3. Cloudflare Pages

1. 打开 Cloudflare Dashboard → **Workers & Pages → Create → Pages → Upload assets**。
2. 上传本目录（或 `index.html`）。
3. 不需要构建命令，输出目录留空或填 `/`。

### 4. Vercel

```bash
npm i -g vercel
vercel
```

Framework Preset 选 **Other**，Build Command 留空，Output Directory 留空或填 `.`。

### 5. 局域网 / 自己的服务器

```bash
python -m http.server 8000
```

同一 Wi-Fi 下，手机访问 `http://<电脑的局域网 IP>:8000` 即可。

## 自定义

所有内容都在 `index.html` 里：

- **棋盘有效格**：脚本里的 `PLAYABLE` 集合；当前是顶部两行 6 列、中间五行 7 列、底行右侧 3 列。
- **三格目标位置**：`TARGET_CELLS`，由月份、日期、星期分别计算。
- **木片形状**：`RAW_PIECES` / `PIECES`，当前是 7 个五连方 + 3 个四连方。
- **初始木块区布局**：`TRAY_LAYOUT`、`TRAY_REF_W`、`TRAY_REF_H`。
- **主题色和尺寸**：`:root` 里的 CSS 变量，例如 `--board-cell`、`--paper`、`--accent`。
- **自动使用今天**：`TODAY = startOfDay(new Date())`，按浏览器本地时区计算。

如果改动棋盘或木片，请同时更新求解器使用的 `PLAYABLE` 与 `PIECES`，否则“提示一块”可能无解。

## 数据与隐私

- 进度保存在浏览器 `localStorage`，键名是 `daily-wood-puzzle-v1`。
- 数据只存在当前浏览器、当前站点 origin 下，不会上传到服务器。
- 换域名、换端口、清理浏览器站点数据都会丢失进度。
- 想从零开始，可以在浏览器控制台执行：

```js
localStorage.removeItem('daily-wood-puzzle-v1')
```

然后刷新页面。

## 已验证

- 12 个月 × 31 天 × 7 个星期，共 **2604 种组合全部有解**。
- 桌面 1440px、平板和 390/320px 手机宽度均可正常游玩。
- 鼠标拖拽、点选放置、左键旋转、右键翻转、触屏点选、撤回、重来、提示、完成弹层和刷新恢复均已测试。
- 推荐使用较新的 Chrome、Edge、Safari 或 Firefox；需要支持 Pointer Events、CSS `clamp()`、`BigInt` 和 `localStorage`。

## 文件说明

```text
index.html          游戏本体（单文件，直接部署这个即可）
README.md           本说明
preview-desktop.png 桌面预览
preview-mobile.png  手机预览
preview-date.png    日期选择弹层
preview-solved.png  完成态
preview-win.png     胜利弹层
```

## License

仅用于个人娱乐与学习，可自由修改和分享。
