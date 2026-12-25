# 🎄 圣诞树互动页面

一个**单文件、零外部依赖**的圣诞树互动页面：深蓝到紫色的夜空、闪烁的星星与极光、多层针叶树冠、沿螺旋线流动的彩灯、带光晕的树顶五角星、雪地、礼物盒、飘雪与烟花。全部用原生 Canvas 2D 手绘，不加载任何 CDN、字体、图片、音频或统计脚本，断网也能运行。

- `index.html` —— 页面本体（HTML + CSS + JavaScript 全部内联，双击即可打开）
- `README.md` —— 本说明

---

## 一、怎么玩

| 操作 | 效果 |
|---|---|
| 移动鼠标（电脑） | 画面轻微视差，树与雪有前后层次 |
| 点击 / 轻点画面 | 在点击处放一朵烟花 |
| 底部「换配色」按钮 或 按 `C` | 在 经典红金 / 极光冰蓝 / 玫瑰紫梦 三套配色间切换 |
| 底部「暂停 / 继续」按钮 或 按 `空格` | 暂停 / 继续动画（不影响文字显示） |
| 等待不动 | 每隔几秒在远处自动放一朵小烟花，偶尔有流星划过 |

> 不会自动播放任何声音；页面里没有任何音频。

---

## 二、如何修改文字（改 `CONFIG`）

打开 `index.html`，在文件**最顶部** `<head>` 里找到 `CONFIG` 对象，所有可改的文字、颜色、字号、位置都在这里。改完**保存文件，刷新浏览器**即可生效。

### 1. 改文字内容

```js
text: {
  title:     "圣诞快乐",              // 主标题
  subtitle:  "Merry Christmas",       // 副标题
  blessing:  "愿你的冬天温暖明亮",    // 祝福语
  signature: "—— 你的朋友",           // 署名
  date:      "2026.12.25",            // 日期
  ...
}
```

把引号里的内容换成你想要的即可，例如：

```js
title:     "圣诞快乐呀",
subtitle:  "Merry Christmas",
blessing:  "愿你被这个世界温柔以待",
signature: "—— 想你的小明",
date:      "2026.12.25",
```

### 2. 显示 / 隐藏某一项

```js
show: { title: true, subtitle: true, blessing: true, signature: true, date: true },
```

把对应项改成 `false` 就会隐藏（例如不想要日期：`date: false`）。把某一项文字改成空字符串 `""` 也会隐藏。

### 3. 改颜色、字号、字间距、位置

```js
color: {
  title: "#fff6df", subtitle: "#ffd98a", blessing: "#eaf1ff", signature: "#ffd98a", date: "#c9d6f5"
},
size:       { title: 66, subtitle: 15, blessing: 18, signature: 14, date: 13 }, // 电脑 / 平板字号(px)
mobileSize: { title: 44, subtitle: 11, blessing: 15, signature: 12, date: 11 }, // 手机竖屏字号(px)
position:       { x: 50, y: 4.2 },  // 电脑 / 平板：x = 文字块中心在屏幕宽度的百分比，y = 文字块顶部在屏幕高度的百分比
mobilePosition: { x: 50, y: 3.8 },  // 手机竖屏
glow: 1,                            // 文字发光强度：0 关闭，1 默认，1.5 更亮
```

- 颜色使用十六进制写法，如 `"#ffd98a"`（暖金）、`"#ffffff"`（纯白）、`"#ffb3c7"`（樱粉）。
- 树的高度会自动避开文字：把文字往下移，树会自动缩小，所以不用担心文字压住树。
- 文字太长会自动换行；手机竖屏用 `mobileSize` / `mobilePosition` 单独控制。
- 手机横屏（高度很小的横屏）会自动切换成「左侧文字 + 右侧圣诞树」的布局，字号自动缩放。

### 4. 其它常用开关（都在 `CONFIG` 里，带中文注释）

| 配置项 | 作用 |
|---|---|
| `defaultTheme` | 默认配色：`0` 经典红金，`1` 极光冰蓝，`2` 玫瑰紫梦 |
| `interaction.switchPaletteOnClick` | 设为 `true` 后，**点击画面改为切换配色**（不再放烟花），底部提示文字也会自动跟着变 |
| `interaction.fireworkOnClick` | 设为 `false` 关闭「点击放烟花」 |
| `interaction.autoFireworks` | 是否自动在远处放小烟花 |
| `interaction.keyboard` | 是否启用 `空格` / `C` 快捷键 |
| `interaction.maxDPR` | 清晰度上限，默认 `2`（不要超过 2） |
| `ui.*` | 按钮文字、底部提示文字（电脑端 / 手机端各一套） |
| `text.enter` | 文字淡入的起始延迟、每项间隔、淡入时长（毫秒） |
| `text.fonts` | 标题 / 副标题 / 祝福语 / 署名的字体（只用系统字体，不联网加载） |
| `scene.*` | 针叶密度、雪花密度、呼吸感、视差强度、彩灯流速（一般不用改） |

> 唯一不在 `CONFIG` 里的文字是页面最底部 `<noscript>` 中的提示（只有浏览器禁用 JavaScript 时才会显示），一般无需修改。

---

## 三、如何本地打开

### 方法 1：直接双击（最简单）

双击 `index.html`，用 Chrome / Edge / Safari / Firefox 打开即可，断网也能看。

### 方法 2：本地服务器（可选）

如果你之后把音频、图片拆成独立文件，或想模拟线上环境，可以在 `index.html` 所在文件夹打开终端：

```bash
# Python 3
python -m http.server 8080
# 然后浏览器访问 http://localhost:8080/
```

或者用 VS Code 的 **Live Server** 插件右键 `index.html` → Open with Live Server。

> 现在这个版本没有任何跨域或网络请求，直接双击就完整可用。

---

## 四、如何部署成 HTTPS 链接

### ⚠️ 关于 Gitee（码云）

**Gitee Pages 已经下线，不能用来托管网页了。** 自 2024 年 5 月起，Gitee 官方关闭了 Pages 服务（访问 `gitee.com/你的用户名/仓库名/pages` 会返回 404，仓库「服务」菜单里也没有 Pages 入口），截至 2026 年底仍未恢复。把 `index.html` 传到 Gitee 只能保存代码，**无法生成一个能直接发给朋友打开的 `*.gitee.io` 链接**。

所以请用下面的 **GitHub Pages**（同样免费、自动 HTTPS、国内一般可以直连）。

### 方式 A：GitHub Pages（推荐，免费 + 自动 HTTPS）

**准备：** 一个 GitHub 账号；仓库设为公开（public）才能免费用 Pages。

1. 登录 GitHub，点右上角 `+` → **New repository**。
2. Repository name 填一个**不含个人信息**的名字，例如 `merry-christmas`；可见性选 **Public**；不需要勾选 README；点 **Create repository**。
3. 在新仓库页面点 **uploading an existing file**，把 `index.html` 和 `README.md` 拖进去，点 **Commit changes**。
   （会用 Git 的话也可以：`git init` → `git add index.html README.md` → `git commit` → `git remote add origin https://github.com/你的用户名/merry-christmas.git` → `git push -u origin main`。）
4. 进入仓库 **Settings → Pages**。
5. 在 **Build and deployment** 下：**Source** 选 `Deploy from a branch`，**Branch** 选 `main`，目录选 `/ (root)`，点 **Save**。
6. 等 1–3 分钟，刷新该页面，顶部会出现：
   `Your site is live at https://你的用户名.github.io/merry-christmas/`
7. 这个 `https://...` 链接就是可以直接发给朋友的**安全链接**（HTTPS 加密、无追踪、无外链）。

**以后修改文字后如何更新：** 在仓库里打开 `index.html` → 点铅笔图标编辑（或重新上传覆盖）→ Commit changes → 等 1–2 分钟刷新链接即可。手机浏览器如果看到旧内容，强制刷新或清一下缓存。

**隐私提醒（重要）：**

- Public 仓库的**源码、提交记录、GitHub 用户名**都是公开的。链接里的 `你的用户名` 也会被朋友看到。
- 不要在 `index.html`、`README.md`、仓库名、提交信息里写真实姓名、学校、学号、电话、住址、身份证号、常用邮箱等。
- 如果 GitHub 用户名本身包含真实姓名拼音，而你不希望朋友从链接里看出来，可以新建一个中性用户名的账号，或以后绑定自定义域名。
- 本站没有任何统计、追踪、外链请求；页面里只引用了系统字体，朋友打开时不会向其泄露访问数据给第三方。

### 方式 B：其它免费静态托管（备选）

不想用 GitHub，也可以把 `index.html` 直接拖到下面任意一个平台，都会自动给 HTTPS 链接：

| 平台 | 大致步骤 | 备注 |
|---|---|---|
| **Cloudflare Pages** | 注册 → Workers & Pages → Create → Pages → Upload assets → 上传文件夹 → Deploy | 免费、HTTPS；国内访问速度因地区而异 |
| **Netlify** | 注册 → Sites → Add new site → Deploy manually → 拖入 `index.html` 所在文件夹 | 免费子域名 `*.netlify.app` |
| **Vercel** | 注册 → Add New Project → 上传/导入仓库 → Deploy | 免费子域名 `*.vercel.app` |
| **腾讯云 EdgeOne Pages** | 注册/实名 → 创建 Pages 项目 → 上传文件或关联 Git 仓库 | 国内节点快；绑定大陆自定义域名通常需要 ICP 备案，用平台自带域名即可免备案 |
| **阿里云 OSS / 腾讯云 COS 静态网站** | 创建存储桶 → 上传 `index.html` → 开启静态网站托管 | 稳定但可能产生少量费用，并需配置 HTTPS 证书 |

> 无论用哪家，上传的都只有 `index.html`（和可选的 `README.md`），不需要构建命令，也不需要装任何依赖。

---

## 五、如何录屏（发给不方便点链接的朋友）

### 录屏前的小准备

1. 电脑端：浏览器窗口建议用 **16:9 横屏**（如 1920×1080 全屏，或 1440×900 窗口）。
2. 先按 `F5` 刷新页面，从头录下「文字依次淡入」的过程。
3. 页面加载后等约 2–3 秒，文字全部出现后，再慢慢移动鼠标展示视差 → 在天空处点击放 2–3 朵烟花 → 点一次「换配色」→ 再点击放烟花。
4. 建议总时长 **15–25 秒**，节奏舒缓，不要频繁晃动鼠标。
5. 手机端录屏同理：先刷新，再轻点画面放烟花、点底部按钮换配色；竖屏或横屏都可以，竖屏更适合发朋友圈 / 视频号。

### Windows

- **Xbox Game Bar（系统自带，最省事）：** 按 `Win + G` → 点「捕获」→ 点录制按钮，或直接按 `Win + Alt + R` 开始 / 停止录制。视频保存在 `此电脑 → 视频 → 捕获`。
- **OBS Studio（免费开源，画质与分辨率可控）：** 官网下载安装 → 来源添加「显示器采集」或「窗口采集」→ 右下角「开始录制」。可在「设置 → 输出」里选择录制格式 `mp4` 和分辨率。
- **PowerPoint 录屏：** 插入 → 屏幕录制 → 选择区域 → 录制 → 停止后右键视频「另存为媒体」，可设为 mp4。

### macOS

- **系统自带：** 按 `Shift + Command + 5` → 选择「录制整个屏幕」或「录制所选部分」→ 点「录制」；点菜单栏的停止按钮结束。文件默认在桌面。
- **QuickTime Player：** 文件 → 新建屏幕录制 → 点录制按钮。

### 手机

- **iPhone：** 控制中心 → 屏幕录制（需先在「设置 → 控制中心」里添加）→ 录制完成后在「照片」中查看。
- **Android：** 下拉通知栏 → 找到「屏幕录制」/「录屏」→ 开始录制（不同品牌名称略有差异）。

### 录完后的处理

- **压缩体积：** 微信发送视频建议控制在 20 MB 以内、分辨率 1080p、30fps 即可；可用剪映 / 快剪辑 / HandBrake 压缩或裁剪。
- **转成 GIF / 动态图：** 用 ScreenToGif（Windows 免费）、Gifski（Mac）、或在线工具如 ezgif，建议控制在 8 秒、宽度 600px 左右。
- **发朋友圈 / 小红书：** 直接用手机自带录屏，竖屏 9:16 效果最好；电脑录屏可传到手机后再发。

---

## 六、性能与可访问性说明

- **动画循环：** 全部基于 `requestAnimationFrame`，只用一个 Canvas 2D 画布；静态内容（夜空、雪地、圣诞树、礼物）预先渲染到离屏画布，逐帧只绘制动态部分。
- **DPR 上限：** 设备像素比最高按 `2` 处理（`CONFIG.interaction.maxDPR`），并且整块画布控制在约 920 万像素以内，4K 大屏也不会卡。
- **移动端减负：** 小屏手机 / 横屏手机会自动减少针叶、星星、雪花、烟花粒子数量。
- **自适应降级：** 如果连续约 1.5 秒帧率低于 30fps，会自动减少雪花并关闭极光，优先保证流畅。
- **减少动画偏好：** 系统开启「减弱动态效果 / prefers-reduced-motion」时，页面会自动减少雪花与粒子、减弱摇曳和视差、关闭自动烟花与流星；文字改为短暂淡入。
- **暂停：** 按 `空格` 或点「暂停」可冻结全部动画，再按一次继续。
- **文字可读性：** 文字层是独立的 HTML 文本，带深色投影和暖色光晕，位于画布之上；树会自动避让文字区域。
- **无外部请求：** 页面里没有任何 `http(s)://` 资源引用、没有 `eval`、没有弹窗、没有音频自动播放、没有统计或追踪代码。

### 验收自检清单

- [x] 双击 `index.html` 即可看到完整效果
- [x] 断网可用，打开开发者工具 Network 面板只有 `index.html` 这一个请求
- [x] 控制台无报错、无警告
- [x] 手机竖屏（390×844、360×640）、平板竖屏（768×1024）、笔记本（1024×768）、宽屏（1440×900、1920×1080）、手机横屏（844×390）均已检查
- [x] 修改 `CONFIG.text` 里的文字 / 颜色 / 字号 / 位置 / 显示开关后，刷新即生效
- [x] 点击放烟花、换配色、暂停 / 继续、键盘 `空格` 与 `C` 均正常
- [x] 开启 `prefers-reduced-motion` 后动画强度明显降低且功能正常

---

## 七、浏览器支持

最近两年的 Chrome / Edge / Firefox / Safari（含 iOS Safari、Android Chrome）。使用了 Canvas 2D 的常规能力（`ellipse`、`backdrop-filter` 等），不支持 IE。

祝圣诞快乐，愿你的冬天温暖明亮。🎄✨
