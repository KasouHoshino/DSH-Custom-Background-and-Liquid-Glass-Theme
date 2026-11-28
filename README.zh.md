# dsh-custom-background · v1.1.2

为 DeepSeek Harness 的 Web 界面加上自定义壁纸与 Apple 风格的毛玻璃材质，并在「设置 → 通用」里新增一行独立设置。

> 本副本已适配 **DSH 0.2.2-rc.5**。上游 1.1.0 用 `nth-child` 位置定位外壳容器，并把毛玻璃挂在这版已经改名的 CSS-module 类名上；具体改了哪几处、为什么改，见 [ADAPTED.md](ADAPTED.md)。

## 安装

### 方式一：一键安装包（`dsh-custom-background-setup_by_Nagisa_v1.1.2.exe`）

1. **先把 exe 复制到桌面或下载文件夹再双击。** 放在 DSH 工作区里时，Windows 会以「低完整性级别」启动它，它就没有权限写 `%USERPROFILE%\.dsh`；安装器检测到这种情况会退出并提示你换个位置。
2. 选择安装位置（默认 exe 同级目录）、界面语言，点「安装」。
3. 安装器会依次：解包插件 → 按所选语言烘焙默认界面语言 → 把 `link:` 依赖和 bundle 条目写进 `%USERPROFILE%\.dsh\profiles\<profile>\package.json`（自动备份 `package.json.bak`，UTF-8 无 BOM）→ 用 junction 把包链接进 `node_modules\@local`。
4. 重启 DeepSeek Harness，打开「设置 → 通用 → 背景」。

静默安装：

```bat
dsh-custom-background-setup_by_Nagisa_v1.1.2.exe /silent /target <安装目录> /profile desktop /lang zh /norestart /log <日志文件>
```

返回码：`0` 成功，`1` 出错，`2` 当前进程权限不足（低完整性）。

### 方式二：脚本安装（本目录）

```powershell
powershell -ExecutionPolicy Bypass -File .\install.ps1
```

不需要复制文件：profile 用 `link:` 指向本目录，插件就留在原地。开关：`-Profile <名字>`（默认 `desktop`）、`-Source <路径>`、`-Target <路径>`（先复制过去）、`-Lang <代码>`（烘焙默认界面语言）。

安装完刷新页面（`Ctrl+R`）或重启 DSH 即可；之后改插件文件只需刷新页面，宿主会重新从磁盘读取客户端包。

## 功能

### 壁纸

画在外壳 frame 上（不画在 `body` 上——body 层在外壳自身的不透明背景之下，看不见）：

| 模式 | 说明 |
|---|---|
| 无壁纸 | 保持外壳自带背景 |
| 本地图片 | 拖拽 + 缩放裁切（画幅 = 窗口比例）→ 原始像素 → ≤ 6 MP 无损 PNG，否则 JPEG 0.95 |
| 图片链接 | `https://` 地址直接使用（不裁切） |
| GIF / 动态 WebP | 原文件原样保存，保留动画（不裁切） |
| 视频（mp4/webm/mov） | 真实 `<video>` 图层（`z-index:-2`），静音循环，窗口隐藏时暂停 |

### 毛玻璃

一层材质，由 `--cb-alpha`、`--cb-blur` 两个变量驱动，覆盖：对话气泡、输入卡片及其工具条、代码块与横幅、对话框/菜单、终端屏、工具卡、文件预览、右栏引导面板、侧栏文件页等表面。模态遮罩反过来做成**全透明**，让浮层直接浮在壁纸上而不是压暗它。

内容区（中栏 / 右栏）是透明的，壁纸直接透出；需要「纸」的时候调高「文字可读性」即可。

### 设置项（设置 → 通用 → 背景）

背景来源（预设 / 图片链接 / 本地文件）、透明度、磨砂强度、文字可读性（在壁纸上加一层纱，不改变文字本身）、界面语言、移除背景。

## 存储

- `localStorage["dsh-custom-background.prefs"]`：预设、图片/视频键名、滑块值（几百字节）。
- IndexedDB `dsh-custom-background` / `images`：图片或视频的二进制本体（localStorage 只有约 5 MB，放不下原图）。

## 快捷键与诊断

- **Alt + 点击**：面板里打印点击目标及其三层祖先的类名链（已全选，可直接 `Ctrl+C`）。
- **Alt + Shift + H**：随后 3 秒内新插入 DOM 的节点会连同类名列出——用来给「鼠标一离开就消失」的浮层命名。
- **Alt + Shift + G**：临时关闭本插件注入的全部样式表，用来区分「插件问题」和「外壳问题」。
- **Alt + Shift + K**：「文件卡片」背景色转储。

## 适配范围

- DSH `0.2.2-rc.5`（Web 与桌面端同一套代码）。
- 插件形态：`window.__ModuleLoader__.load({ id, factory })` 的客户端包 + 空宿主入口；`dsh.client.platform = "web"`，`inject = ['slots', 'theme']`。
- 设置行：`ctx.slots.inject('settings.general.item', …)`，id `custom-background`，order 9（该槽位由「设置 → 通用」页声明，行内容自带标题，不接收任何 props）。
- 主题层：`ctx.theme.overrideTokens(PLUGIN_ID, …)` 覆盖 `--dsw-alias-bg-base`、`--dsw-specific-sidebar-fill`、品牌色/文字色/焦点环、圆角、阴影，以及滚动条 `--dsh-scrollbar-thumb-border`。
- 插件管理界面里的名字与简介来自 `locale/<语言>.json` 的 `meta.title` / `meta.description`，详情页正文来自 `meta.detail` 指定的 Markdown。

## 技术备注（踩过的坑，仍然成立）

1. **CSS-module 哈希随构建变化**：客户端包注入的类名形如 `<前缀>_<名字>`（`mP3x-q_frame`、`GRgSLq_card`），外壳样式表则是 `_<名字>_<哈希>_<行>`。所以选择器只锚定「名字」那一段，不锚定哈希。
2. **每个区域只能有一层填充**：两层半透明白不是线性叠加（`1-(1-a)²`），内层改成 `transparent` 比调参数可靠。
3. **不要在 `position: fixed` 内容的祖先上放 `backdrop-filter`**：它会让该元素变成包含块，浮层和权限卡片会错位。滤镜交给伪元素承载。
4. **不要改消息容器的 padding/margin**：外壳靠滚动定位，高度一变就滚歪。
5. **不要覆盖 `--dsw-scrollbar-width`**：滚动条占位一变，正文宽度就跳。
6. **不要覆盖字体 token**：外壳字体栈已按平台回落，只改一部分会混用两种字体。
7. **内联样式会被 React 重渲染抹掉**：用带 `!important` 的样式表规则，它还能压过内联样式且在重渲染后存活。
8. 重复出现的表面（每条消息）不要加投影/滤镜，否则重排时会闪黑边；用 `noShadow`。

## 文件清单

| 文件 | 说明 |
|---|---|
| `client.js` | 客户端插件：壁纸、毛玻璃、设置行、诊断探针 |
| `index.js` | 宿主入口（空实现，只为满足 bundle 行） |
| `icon.png` | 插件管理界面的图标（256×256 调色板 PNG，40 KB；宿主的硬上限是 256 KiB） |
| `package.json` | 包清单：`dsh.client`、`dsh.bundle.patch`、`exports` 的 `.` / `./client` / `./locale/*` |
| `cordis.patch.yml` | 把 `custom-background` 这一行插入 cordis 条目树 |
| `locale/en.json`、`locale/zh.json` | 插件管理界面的展示名与简介（标题固定为 `dsh-custom-background`） |
| `install.ps1` / `uninstall.ps1` | 脚本安装 / 卸载 |
| `README.md` / `README.zh.md` | 英文 / 中文说明（插件详情页按界面语言选） |
| `ADAPTED.md` | 0.2.2-rc.5 适配说明 |
| `AGENT_INSTALL.md` | 交给 AI 代理安装时的步骤 |
| `SHA256SUMS.txt` | 各文件 SHA256 校验和 |

## 卸载

```powershell
powershell -ExecutionPolicy Bypass -File .\uninstall.ps1
```

然后重启 DSH 并删除本目录。脚本会移除 profile 里的 `link:` 依赖、bundle 条目（保留 `package.json.bak`）以及 `node_modules\@local` 下的 junction。

## 许可

MIT，见 [LICENSE](LICENSE)。
