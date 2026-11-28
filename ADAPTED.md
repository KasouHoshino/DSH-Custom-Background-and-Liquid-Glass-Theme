# 适配记录：dsh-custom-background 1.1.0 → DSH 0.2.2-rc.5

原始插件：`dsh-custom-background_by_Nagisa_1.1.0_source`（保持不动，作为对照）。
本目录：适配后的 `1.1.2` 版本，包名不变（`@local/dsh-custom-background_by_nagisa`），因此桌面 profile 里已有的
`dsh.profile.bundles` 条目和依赖键都还能直接沿用，只需要把链接指向本目录。

## 一、接口层：全部兼容，无需改动

在安装的 DSH `0.2.2-rc.5` 里逐项核对了插件用到的四个 Extension API，签名都没有变化：

| 插件用法 | 0.2.2-rc.5 现状 |
| --- | --- |
| `window.__ModuleLoader__.load({ id, factory })` | 不变。官方客户端包（如 `dsh-client-ui-layout/lib/client.js`）用的是同一形状，且没有任何升级指南提到过该契约。 |
| `package.json` 的 `dsh.client`（`platform` / `immediately` / `inject`） | 不变，`dsh-client-modules` 仍按 `exports["./client"]` 读现成文件、不做构建。 |
| `ctx.slots.inject('settings.general.item', () => ctx.slots.register({ name, id, order }, Component))` | 槽位仍在 `dsh-cordis-client-runner` 的 slot manifest 里，`id` 必填、`order` optional、**owner 不传 props**——和插件里 `BackgroundRow` 不收 props 的写法一致。 |
| `ctx.theme.overrideTokens(source, { token: { light, dark } })` | 不变；`validateOverrides` 不校验 token 白名单，只要求值是 `{ light, dark }` 字符串对。 |

结论：**API 不用动**。真正会失效的是 DOM 结构、CSS Module 类名和设计 token 名。

## 二、改了什么

### 1. 滚动条 token 改名（`client.js` `SURFACE_LAYER`）

```diff
- '--dsw-scrollbar-thumb-border': { light: '2px', dark: '2px' },
+ '--dsh-scrollbar-thumb-border': { light: '2px', dark: '2px' },
```

0.2.2 把滚动条几何 token 从 `--dsw-scrollbar-*` 整体挪到了 `--dsh-scrollbar-*`，并且声明在 `body` 上
（`dsh-client-ui-theme/src/styles/scrollbar.css`）。旧名字在新版本里是空操作。

### 2. 外壳材质：帧的子节点结构变了（`shellCss()`）

旧代码靠 `FRAME > div:nth-child(1)`（侧栏）和 `FRAME > div:nth-child(2) > *`（内容区表面）取元素。
0.2.2 的 `AppFrame` 改成具名列（`sidebarCol` / `centerCol` / `rightbarCol` / `bottomRow` / `overlayLayer`
/ `leadingSeat`），`nth-child` 会打到错误的节点上。改用列名做锚点：

```diff
- 'html FRAME > div:nth-child(1){background-color:transparent !important;}',
- 'html FRAME > div:nth-child(2) > *{ ... rgba(255,255,255,0.82) ... }',
+ 'html FRAME > [class*="sidebarCol"],html FRAME > [class*="centerCol"],
+  html FRAME > [class*="rightbarCol"],html FRAME > [class*="bottomRow"]{background-color:transparent !important;}',
+ 'html FRAME > [class*="sidebarCol"]{border-right-color:transparent !important;}',
+ 'html FRAME > [class*="centerCol"] > *,html FRAME > [class*="rightbarCol"] > *{ ... 完全透明 ... }',
```

CSS Module 的局部名（`centerCol` 等）在压缩后仍然保留，hash 前缀会随构建变，所以用 `[class*="…"]`。
`FRAME`（`div:has(> [data-shell-overlay])`）本身仍然有效——`data-shell-overlay` 还在 `overlayLayer` 上。

内容列那层填充在本目录的 `1.1.2` 里已经改成完全透明，见下面第 6 条。

### 3. 玻璃材质：8 条选择器失效，逐条重定向（`GLASS_TARGETS`）

0.2.2 里有两套并存的类名格式：客户端包注入的是 `<hash>_<局部名>`（如 `GRgSLq_card`），
而 `dsh-web-frontend` 打包出来的共享样式是 `_<局部名>_<hash>_<行号>`（如 `_bubble_1sgyj_1`）。
后者只有中间那段是稳的，所以这类选择器必须整段重写而不是留着旧 hash 等它自己复活。

| 旧选择器（1.1.0） | 新选择器（0.2.2-rc.5） | 依据 |
| --- | --- | --- |
| `[class*="LOmM4q_bubble"]` | `[class*="_bubble_1sgyj_"]` | 用户消息气泡现在由共享样式表绘制（`background: var(--dsw-specific-bubble)`）；chat 包里只剩布局用的 `_userRow` / `_userStack`。 |
| `[class*="_header_1pq26_"]` | `[class*="_header_1mqf1_"],[class*="_banner_kjs70_"]` | 代码块标题行 + `[data-code-block-banner]` 条，两者都该透出卡片材质。 |
| `[class*="_bubble_44yfq_"]` | `[class*="_bubble_gm1ra_"]` | 悬浮 tooltip 气泡（`--dsw-alias-tooltip-bg`、`position: fixed`）。 |
| `[class*="_tab_6nhg2_"]` | `[class*="_tab_1lga9_"]` | 依然是「悬停/选中时把背景刷成 transparent」的那种 tab，所以 `keepOnHover` 照旧有效。 |
| `[class*="_4EiRdG_root"]` | `[class*="_4EiRdG_page"]` | 文件侧栏面板把 `root` 改名成 `page`（`_body` / `_content` / `_header` 未变）。 |
| `[class*="_content_7gxqk"]` | **删除** | 新版本没有对应的「实底 leaf 表面」；仍然存在的 `_content_*` 都是无背景的 flex 包裹层，刷上去等于给纯文本画方框。 |
| `[class*="_card_38jqx_"]` | **删除** | 可复制的消息卡片已不存在；剩下的 `_card_*` 分别是代码块卡片（已被 `.md-code-block` 覆盖）、hovercard 浮层和布局列，都不是原来那块表面。 |

仍然有效、未改动的：`GRgSLq_card` / `GRgSLq_dock` 系列、`.md-code-block`、`[class*="_markdown_"] :not(pre) > code`、
`p2k40q_guide`、`bZwPEG_root`、`_70dcBq_screen`、`HOHHba_card` / `HOHHba_header`、`V4vHZW_older > button`、
`K5rwea_root` / `K5rwea_file`、`F07MqG_row` / `F07MqG_panel`、`[role="dialog"],[aria-modal="true"]`。

### 4. 选择器列表的作用域修复（`glassCss()`）

顺带修掉一个上游就存在的 bug：`glassCss()` 一直用 `'html ' + target.sel` 拼前缀，而 `sel` 允许逗号列表。
只有第一段会带上 `html ` 前缀，后面的段会「裸奔」——在深色规则里就变成
`html body[data-ds-dark-theme] [role="dialog"],[aria-modal="true"]{…深色填充…}`，
后半段脱离深色作用域，于是**浅色主题下 `aria-modal` 元素被刷成深色**。原来没人注意，是因为那份
`[role="dialog"],[aria-modal="true"]` 的元素大多同时带 `role="dialog"`；这次把代码块标题行扩成两段选择器后
它一定会暴露出来，所以改成逐段加前缀：

```js
function selectors(prefix, selector, suffix) {
  return selector.split(',').map((part) => part.trim()).filter(Boolean)
    .map((part) => prefix + part + (suffix || '')).join(',');
}
```

`html[data-cb-noblur]` 那条 kill-switch 规则、以及 `:hover` / `:focus-visible` 变体也一并改成展开列表。

### 5. 构建标记

`--cb-build-236` → `--cb-build-240`，方便在 DevTools 里一眼确认跑的是哪份代码。

### 6. 内容区不再盖「纸」，改成完全透明（1.1.2）

原版在内容列 / 右栏的父节点上铺一层近白面（浅色 `rgba(255,255,255,0.82)`、深色 `rgba(30,30,34,0.8)`），
README 里叫 frosted sheet。壁纸只从侧栏和列缝里透出来，正文区看起来是一整块灰。1.1.2 改成：

```js
'html ' + FRAME + ' > [class*="centerCol"] > *,html ' + FRAME + ' > [class*="rightbarCol"] > *{',
'background-color:transparent !important;',
'background-image:none !important;',
'box-shadow:none !important;',
'}',
```

也就是壁纸一直透到正文底下，只留气泡 / 卡片自己的玻璃材质。之后如果觉得字压在花壁纸上不好读，
把设置里的「文字可读性」往上调——它给整张壁纸加一层纱幕（`veil = readability/100 * 0.5`，
画在 `FRAME` 的 background stack 上，视频壁纸则是一个独立的 scrim 元素），比内容区糊白纸更均匀。

## 三、没动的东西（仍然正确）

- `html body[data-ds-dark-theme] …` 深色分支：`ThemePresenter` 仍然把 `data-ds-dark-theme` 写在 `body` 上。
- `--dsw-alias-bg-base` / `--dsw-specific-sidebar-fill` 置为 `transparent`：这两个 token 仍在，而且是被 `body` 的
  inline style 覆盖后才轮到样式表，所以插件这一层优先级依然最高。
- 圆角 / 阴影 token（`--dsw-radius-*`、`--dsw-shadow-lv1..3`）：名字都在，只是默认值不同（4/8/12/16/20/28px），
  插件给的是自己的 Apple 风格档位，属于有意覆盖。
- 设置行注册、IndexedDB 壁纸存储、视频壁纸、裁剪对话框、Alt 快捷键诊断：全部与宿主结构无关，未改动。

## 四、验证

`.probe\smoke.cjs`（工作区里）是一个 DOM shim 冒烟测试，直接把 `client.js` 放进 `vm` 里跑：

```
module id        : @local/dsh-custom-background_by_nagisa
exports          : apply,inject
exports.inject   : ["slots","theme"]
slot registrations:  {name:"settings.general.item", id:"custom-background", order:9}
theme layers     : source=@local/… | tokens=17（全部 {light,dark}，无畸形项）
effects          : element probe / file card dump / css toggle / node capture / hover mirror /
                   guide entry appearance / material
styles emitted   : 3 张 style 表，括号全部配平（wallpaper / shell+glass / hover mirror）
dispose          : ok
```

也就是说：模块形状、槽位注册、token 层、7 个 effect、三张样式表、清理函数全部走通，且没有任何异常抛出。
剩下的只有在真实 GUI 里看效果——那需要重启 DSH。

## 五、安装

本目录的 `install.ps1` 可以直接用（它从 `package.json` 读包名，所以目录名怎么改都行）：

```powershell
powershell -ExecutionPolicy Bypass -File .\install.ps1 -Profile desktop
```

装完重启 DSH，设置 → 通用 → 背景。

## 六、插件管理界面的名字与简介（1.1.2 追加）

上游把插件管理页的文案交给「包名 + package.json.description」，所以页面上一律是
`@local/dsh-custom-background_by_nagisa` 和那句英文描述。0.2.2-rc.5 的宿主支持本地化元数据，
于是本版不改包名（它同时被 profile 依赖、junction、cordis patch 行和 client bundle id 绑定），
改用 `locale/*.json` 提供展示文案：

- `locale/en.json` / `locale/zh.json`：`meta.title` 固定为 `dsh-custom-background`（去掉包名里的
  作者后缀与 scope），`meta.description` 为中文简介；
- `meta.detail` 指向详情页正文：中文界面 `README.zh.md`，其它语言 `README.md`；
- `package.json` 的 `exports` 增加 `"./locale/*": "./locale/*"` —— 宿主用
  `import.meta.resolve(specifier + "/locale/en.json")` 找字典，**走的就是 exports**，不导出就等于没有字典。

校验方式（与本机 0.2.2-rc.5 行为一致）：

```
resolve : @local/dsh-custom-background_by_nagisa/locale/en.json  →  <包>/locale/en.json
dicts   : en {title:dsh-custom-background, detail:README.md}
          zh {title:dsh-custom-background, detail:README.zh.md}
title   : dsh-custom-background          （所有语言一致）
desc    : 为 DeepSeek Harness 的 Web 界面提供自定义渐变或图片背景，并叠加 Apple 风格的毛玻璃材质；
          在「设置 → 通用」中提供独立入口。 （所有语言一致）
```

英文文档 `README.md` 因此也补上了指向 `README.zh.md` 的说明；插件列表里点进去的详情页在中文界面下
显示的就是 `README.zh.md`。
## 七、插件头像（1.1.2 追加）

插件页原来没有图标，现在有：

- 新增 `icon.png`（256×256 调色板 PNG，40,211 B），放在包根目录；
- `package.json` 增加 `"icon": "icon.png"`。宿主（`dsh-app-boot/src/package-meta.ts` 的 `iconOf`）只接受**包内相对路径**，
  扩展名必须是 `.svg` / `.png` / `.jpg` / `.jpeg` / `.webp`，必须是普通文件且 **≤ 256 KiB**（`MAX_ICON_BYTES`），
  然后把它内联成 `data:<mime>;base64,…` 交给插件页；任何一项不满足只会“没有图标”，不会让插件加载失败。
- 源图 500×500 调色板 PNG 112,041 B：LANCZOS 缩到 256×256 再 `quantize(256, MEDIANCUT)` → 40,211 B
  （直接存 RGBA 256 会涨到 113,542 B，因为它把调色板图转成了真彩）。
- 验证（走 junction 读实际安装位置）：`icon bytes : 40211 <= 262144 ? true`，
  `data URI : data:image/png;base64,iVBORw0KGgo… length 53638`。
- 安装包同步：`Setup.cs` 的 `Payload.Files` 与 `.probe/setup/build-exe.ps1` 的 `$files` 都加了 `icon.png`，
  exe 由 177,664 B 变为 **218,624 B**，静默重装日志 `copied : 15 files`、`exit=0`。
- 文档：`README.md` 新增「## Plugin metadata」段；`README.zh.md` / `AGENT_INSTALL.md` 的文件表都加了 `icon.png` 行；
  `SHA256SUMS.txt` 重算为 12 项（含 `icon.png`）。

## 八、安装器自诊断（1.1.2 追加）

有人反馈 exe 安装报 `exit code 1`，但旧版只显示一句 "the log above has the details"。现在：

- `Installer.Run()` 分阶段打点（`target` → `extract` → `language` → `patch` → `link`），
  异常时把 `stage`、异常类型与消息一起写进日志；
- 目标文件夹先做写权限探针，不可写直接返回 **3**（不再伪装成异常）；
- 失败窗口直接显示 `Reason:` 与完整日志路径，截图即可定位；
- 每次安装都把完整日志落盘到 `%LOCALAPPDATA%\dsh-custom-background-setup\setup-<时间戳>.log`，
  静默模式额外打印 `log     : <路径>`；
- 返回码语义固定为：`0` 成功、`1` 异常、`2` 低完整性写不进 profile、`3` 目标文件夹不可写。
- 进一步把低完整性判定前移到最前：进程一旦带 Low 标签（放在 DSH 工作区里就会这样）直接返回 **4** 并提示把 exe 挪到桌面/下载，不再出现「目标文件夹不可写」这种误导性提示；目标不可写时日志与窗口都会给出 `cannot create …` / `cannot write inside …` 的真实异常。
