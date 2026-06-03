---
name: ed-shopline-theme-rules
description: Shopline Online Store 3.0 主题开发规则、命令速查、Sline 编辑约定、CLI inquirer 菜单的 -x bypass。Use when editing Shopline theme files (sections/, blocks/, templates/, layout/), running `sl theme` commands, debugging Sline rendering issues, or onboarding to a Shopline OS 3.0 store.
---

# ed-shopline-theme-rules

Shopline **Online Store 3.0** 主题开发的通用规则、命令速查、坑位汇总。

> 适用范围：所有 OS 3.0 店铺，全程 CLI 走 `@shoplineos/cli`（`sl`）。
> 不覆盖 Themes 2.0（OS 2.x）。
>
> **参考路径**：本规则集所有具体示例以 `D:\shopline_try\fashion_theme` 为参考主题目录。
> 其他项目把路径换成自己的主题目录即可，结构都是标准 OS 3.0 layout。

---

## 0. 前置环境

| 依赖 | 要求 | 验证 |
|---|---|---|
| Node.js | LTS ≥ 18 | `node -v` |
| npm | 跟随 Node | `npm -v` |
| 默认浏览器 | 系统装好即可（OAuth 用） | — |
| 端口 3456 | 空闲（OAuth 回调监听） | Win: `Get-NetTCPConnection -LocalPort 3456` |
| 代理 / VPN | 关闭，或对 `*.myshopline.com` 加白名单 | — |

### 安装 CLI

```powershell
npm i -g @shoplineos/cli
sl --version   # 应为 v1.5.x
```

> ⚠️ **不要装** `@shoplinedev/cli`（二进制叫 `shopline`）—— 那是给老版本 Themes 2.0 用的，本规则集仅覆盖 OS 3.0。

---

## 1. 登录店铺

```powershell
sl login --store <store>.myshopline.com
```

流程：弹默认浏览器 → Shopline 账号登录 → 同意授权 → 浏览器回跳 `http://localhost:3456/...` → 终端打印登录成功。

### 验证登录态

```powershell
sl theme list
```

能正常返回主题列表 = 登录 + 协作权限都 OK。

> ⚠️ **不要用** `sl whoami` 验证 —— v1.5.2 有 timeout bug，会假装失败。

### 登录失败排查

| 现象 | 原因 | 处理 |
|---|---|---|
| 浏览器停在 `localhost:3456` 转圈 | 端口被占 / 防火墙拦 | 杀占用进程；关 VPN |
| 回跳成功但 `sl theme list` 空或 403 | 店铺未授予协作权限 | 找店主在 Admin 加协作员 + 主题权限 |
| `Raw mode is not supported` | 在非 TTY 环境跑了交互命令 | 换真终端 CMD / PowerShell / Terminal |

---

## 2. 关键 workaround：用 `-x` 跳过 inquirer 菜单

v1.5.2 的 `sl theme push` 默认会在推送前弹一个 inquirer 选择菜单（"Push all static files (safe mode)" vs "Push all files (overwrite existing ones)"），沙箱里没 TTY 必报 `Error: readline was closed`。

**源码里有一个早返回**（`dist/services/theme/3.0/push.js` 的 `confirmPushMode`）：

```javascript
async confirmPushMode(){
  if(this.includes.length>0||this.ignores.length>0)return;  // ← 这一行
  // 否则弹菜单
}
```

意思是：**只要给 push 传了任意 `-o`（only）或 `-x`（ignore）值，菜单就被跳过**，行为等同 overwrite 模式（全量覆盖）。

**约定写法**：所有 push 命令一律加 `-x .DS_Store`。

```powershell
# .DS_Store 是 macOS 元数据文件，theme 里本来就不该有；
# 写它是为了触发 ignores.length > 0 的 early return。
# 实际副作用为零，但菜单被跳过，沙箱直接跑通。
sl theme push -d -x .DS_Store --path D:/shopline_try/fashion_theme/
```

这是把 push 命令从"必须真终端"降级为"沙箱可跑"的**关键一招**。下面所有命令都默认带 `-x .DS_Store`。

---

## 3. 推荐工作流（**全自动**：Claude 改 → Claude 推 → 你看预览）

不使用本地 dev server，直接推到你账号专属的隐藏 dev 主题（`-d` flag），Claude 沙箱里全程自动。

1. **编辑** `sections/` / `blocks/` / `templates/` 等文件（Claude 改）。
2. **lint**：
   ```powershell
   sl theme check --path D:/shopline_try/fashion_theme/
   ```
3. **推到 dev 主题**：
   ```powershell
   sl theme push -d -x .DS_Store --path D:/shopline_try/fashion_theme/
   ```
   sl 自己输出**预览 URL**：
   ```
   View your theme:
   https://himaxtec.myshopline.com/?preview=1&themeId=<dev-theme-id>

   Customize this theme in the Theme Editor:
   https://himaxtec.myshopline.com/admin/theme/editor/editing/Home?themeId=<dev-theme-id>
   ```
4. **你点开预览 URL** → 眼睛验收。
5. **满意后两条路**：
   - 让店主在 Admin 把 dev 主题"复制到 Test/Fashion 再发布"。
   - 或经明确授权后由 Claude 直接覆盖 live（见 §7）。

> **dev 主题特点**：
> - 自动建在远程，每个登录账号一份独立的（id 存在 `~/.config/configstore/shopline.json` 的 `developmentThemeId`）。
> - 不出现在 `sl theme list` 输出里（隐藏）。
> - 多人协作时**各自的 dev 主题互不干扰**——同事用 Claude Code 时每人推自己的 dev 主题。
> - 预览链接走真实店铺管线（CDN / API / 主题引擎 / 第三方 app），所见即所得。

> **为什么不用 `sl theme serve`**：serve 是本地 dev server（端口热重载），在某些 CDN 或 app 集成场景下渲染与 live 不一致。`push -d` 是把文件真实推到远程，预览走真路径，比 serve 更可靠。

---

## 4. CLI 命令速查

> **沙箱安全** = 非交互终端（Claude Code / 脚本 / CI）里可以跑。
> **TTY 必需** = 必须真终端手跑，沙箱必报 `Raw mode is not supported`。
>
> 命令里 `<theme>` 占位符在 himaxtec 项目中代入 `D:/shopline_try/fashion_theme/`。
> push 命令一律带 `-x .DS_Store` 跳过 inquirer 菜单（见 §2）。

| 命令 | 沙箱 | 用途 |
|---|---|---|
| `sl login --store <store>.myshopline.com` | ✅ | OAuth 登录（浏览器交互仍需人来点） |
| `sl logout` | ✅ | 清空本机所有店铺凭证 |
| `sl whoami` | ⚠️ v1.5.2 timeout，别用 | — |
| `sl theme list` | ✅ | 列远程主题 + id + 状态 |
| `sl theme init <name>` | ✅ | 克隆 starter 到本地 |
| `sl theme serve --path <theme>` | ✅ | 本地 dev server（**非推荐工作流，见 §3**） |
| `sl theme push -d -x .DS_Store --path <theme>` | ✅ | **推荐**：推到账号专属 dev 主题 |
| `sl theme push --theme <id> -x .DS_Store --path <theme>` | ✅ | 推到指定未发布主题（团队共享 staging） |
| `sl theme push --theme <live-id> -a -x .DS_Store --path <theme>` | ✅ | 覆盖 live 主题（**`-a` 标记高风险，需用户授权**） |
| `sl theme push --theme <id> -p -x .DS_Store --path <theme>` | ✅ | 推上去后**发布为 live**（unpublished → live 晋升，**需授权**） |
| `sl theme push -u --path <theme>` | ❌ TTY | 新建未发布主题（Ink 交互，无法 bypass） |
| `sl theme push --theme <id> --path <theme>`（**不带 -x**） | ❌ TTY | 沙箱报 `readline was closed`；务必加 `-x .DS_Store` |
| `sl theme pull --theme <id> --path <theme>` | ✅ | 拉远程覆盖本地 |
| `sl theme pull -l --path <theme>` / `-d` | ✅ | 拉 live / 拉 dev 主题 |
| `sl theme check --path <theme>` | ✅ | lint |
| `sl theme package --path <theme>` | ✅ | 打包 zip |

### `-x` bypass 的注意点

- `-x` 接受任意值，写 `.DS_Store` 只是约定（无实际副作用）。也可以 `-x __skip_menu__`、`-o **/*` 等，效果一样。
- bypass 后默认行为 = overwrite 模式（全量同步，会删远程多余文件）。想要 safe 模式（不动 .json），用 `-x "**/*.json"` 加上其它真要忽略的文件。
- bypass **仅跳过** push 模式选择菜单。`sl theme push -u` 的"输入主题名"prompt 是 Ink 实现的，**不能** bypass。

---

## 5. 凭证与配置文件位置

跨平台一致：`~/.config/configstore/shopline.json`

Windows: `C:\Users\<你>\.config\configstore\shopline.json`

结构：

```json
{
  "loginInfo": {
    "https://<store>.myshopline.com": {
      "a_osudb_*": "...",           // 会话 cookie
      "a_ste": "...",               // session token
      "store_id": 0,
      "developmentThemeId": "...",   // sl theme serve / push -d 首次跑时写入
      "developmentThemeName": "Development (...)"
    }
  },
  "currentStore": "https://<store>.myshopline.com"
}
```

要点：
- 多店切换：`sl login --store <other>` 切换 `currentStore`，旧店 token 保留。
- `developmentThemeId` 是 `sl theme serve` 或 `push -d` 首次跑时在远程自动建的隐藏主题，**只你本机/账号可见**。多次 `push -d` 会推到同一个 id，不会重复创建。**不要手动改这个字段**。
- 想彻底重置：`sl logout` 一键清空。

---

## 6. 工作区结构与 `--path` 规则

OS 3.0 主题目录结构（以 `fashion_theme` 为例）：

```
D:\shopline_try\fashion_theme\
├── theme.config.json     # 主题元信息 + presets
├── theme.schema.json     # 主题级 settings_schema
├── layout/               # theme.html
├── sections/<name>/
│   ├── <name>.html       # section 主模板
│   ├── <name>.css
│   ├── <name>.js
│   └── blocks/
│       └── <type>.html   # 每种 block 一个文件（见 §7）
├── blocks/               # 全局共享 block
├── components/           # 可复用片段
├── templates/            # JSON 模板（index.json 等）
├── i18n/                 # locales
└── public/               # 静态资源
```

### `--path` 是硬性规则

所有 `sl theme <cmd>` 必须显式带 `--path <theme-dir>`。

原因 1：非交互终端（Claude Code 沙箱 / CI / 后台脚本）里 cwd 不持久跨调用，省了就报 `theme.schema.json: ENOENT`。

原因 2：CLI 的 `--path` 默认值是**当前 cwd 的父目录**（实测 v1.5.2，help 里写死了路径），不带 `--path` 几乎一定指向错的目录。

```powershell
# ✅ 正确
sl theme push -d -x .DS_Store --path D:/shopline_try/fashion_theme/
sl theme check --path D:/shopline_try/fashion_theme/

# ❌ 错（沙箱里 ENOENT；或者推到了一个意外的目录）
cd D:/shopline_try/fashion_theme && sl theme push -d
sl theme check
```

---

## 7. Sline 编辑约定（**核心规则，违反会静默失败**）

### Section blocks 必须有独立模板文件

每种 block 类型独立成 `sections/<section>/blocks/<type>.html`：

```liquid
{{!-- sections/feature/blocks/card.html --}}
<div class="card">
  <img src="{{block.settings.image}}">
  <h3>{{block.settings.title}}</h3>
</div>

{{#schema}}
{
  "name": "Card",
  "settings": [
    { "type": "image_picker", "id": "image", "label": "Image" },
    { "type": "text",         "id": "title", "label": "Title" }
  ]
}
{{/schema}}
```

block 文件内用 **`block.settings.X`**，**不是** `forblock.settings.X`。

### Section 主模板渲染 blocks 的两种方式

```liquid
{{!-- 方式 1：交给引擎，最常用 --}}
{{#content "blocks" /}}

{{!-- 方式 2：需要自定义外层 wrapper 时 --}}
<div class="cards">
  {{#blocks}}
    {{#block /}}
  {{/blocks}}
</div>
```

### Section 自身的 schema 要声明允许的 block 类型

```json
{{#schema}}
{
  "name": "Feature",
  "blocks": [
    { "type": "card", "limit": 14 }
  ]
}
{{/schema}}
```

### ❌ 反例：内联渲染 + `forblock.settings.X`

```liquid
{{!-- 静默失败 --}}
{{#blocks}}
  <div class="card">
    <img src="{{forblock.settings.image}}">
    <p>{{forblock.settings.title}}</p>
  </div>
{{/blocks}}
```

症状：
- `sl theme check` 不报错
- 页面渲染不报错
- 但 DOM 里**完全没有** card 节点
- `<img src="">` 全空，所有图变黑
- 下游 JS 拿 `slides.length` → `NaN`，计数器显示 `NaN / 06`

原因：`{{#blocks}}` 迭代能跑，但**没有对应 block 模板文件时**，`forblock.settings.X` 取不到值。`forblock.index0` / `index1` 这类**迭代元属性**仍可用——这正是反例容易迷惑人的地方。

### 多位置渲染怎么办

同一个 block 数据要同时驱动 3 个 DOM 位置（如：轮播大图 + 缩略图 + 文字标题），canonical 范式撑不住，三选一：

1. **拆 3 种 block 类型**（slide-img / slide-thumb / slide-meta）—— 编辑体验差，编辑要改 3 次。
2. **单 block 类型**模板内同时输出 3 段标记 + CSS 绝对定位重排 —— 脆弱。
3. **放弃 block 化**，section 内写静态标记 —— 失去编辑性但页面稳。

### 参考样板（写代码前先看）

OS 3.0 官方文档大量 404，**最权威的参考是主题里自带的现成 section**：

- `fashion_theme/sections/slideshow/` —— 标准带 block 的轮播
- `fashion_theme/sections/faq/` —— 标准带 block 的列表
- `fashion_theme/sections/featured-collection/` —— 标准带 block 的产品卡片网格

改任何新 section 前**先扫这三个目录**对照写法。

> 注意：`fashion_theme/sections/recommended-product/` **不是** block-based section（没有 `blocks/` 子目录），不要拿它做 block 参考。

---

## 8. 推送安全策略

### 推送目标分层

| 层 | 目标 | 命令 | 风险 |
|---|---|---|---|
| 1 | 个人 dev 主题 | `push -d -x .DS_Store --path <theme>` | **最低**，仅本账号可见，**日常默认走这条** |
| 2 | 团队共享未发布主题 | `push --theme <unpub-id> -x .DS_Store --path <theme>` | 低，同事会看到 |
| 3 | 把未发布主题晋升为 live | `push --theme <unpub-id> -p -x .DS_Store --path <theme>` | **高**，相当于上线，需用户每次明确授权 |
| 4 | 覆盖 live 主题 | `push --theme <live-id> -a -x .DS_Store --path <theme>` | **极高**，直接动 live，需用户每次明确授权 + 复核 live id |

### live 覆盖的强制流程

任何动 live 的操作（层 3 / 层 4）必须满足：

1. 跟相关方对齐（书面 / 口头）。
2. 推送前**当场** `sl theme list` 复核 live id 没变。
3. 命令显式带 `-a` 作为"我知道这是 live"的人工标志。
4. 用户**口头/书面**明确授权这条具体命令。

### 自动化 / Claude Code 场景

- 层 1（dev）：自动跑安全，是 Claude 的默认推送目标。
- 层 2（共享未发布）：自动跑安全，但要先确认目标 id 不是 live。
- 层 3 / 层 4：Claude **绝不**自己发起，必须用户明确说"现在覆盖 live"才执行。
- `push -u`：永远不要在沙箱里跑（TTY 必需，且不需要——能用 dev 主题或让人在 Admin 手建）。

---

## 9. 已知 bug 与版本注记

当前以 `@shoplineos/cli` v1.5.2 验证（2026-06）。

| 现象 | 状态 | 处理 |
|---|---|---|
| `sl whoami` timeout 5s | 未修 | 用 `sl theme list` 代替 |
| `sl theme push` 默认弹"safe vs overwrite"菜单 | **已发现 bypass**（见 §2）：加 `-x .DS_Store` 任意 ignore 值即可跳过 | 一律加 `-x .DS_Store` |
| `sl theme push -u` 需 TTY（输入主题名） | 永久（Ink 实现，无 bypass） | 用 `-d` 推 dev 主题，或 Admin UI 手建空主题 |
| `sl theme push` 默认 `--path` 是 cwd 的父目录 | 未修 | 永远显式 `--path <theme-dir>` |

升级：`npm i -g @shoplineos/cli@latest`。新版有问题回退：`npm i -g @shoplineos/cli@1.5.2`。

---

## 10. 故障排除速查

| 现象 | 原因 | 处理 |
|---|---|---|
| `Raw mode is not supported on the current process.stdin` | 在非 TTY 环境跑了交互命令（如 `push -u`） | 换真终端；或换 `-d` 推 dev 主题 |
| `Error: readline was closed`（跑 push 时） | 忘了加 `-x` 触发了 inquirer 菜单 | 命令加 `-x .DS_Store` |
| `theme.schema.json: ENOENT` | 没带 `--path` | 所有 `sl theme <cmd>` 加 `--path D:/shopline_try/fashion_theme/` |
| `sl theme list` 返空或 403 | 没拿到店铺协作权限 | 找店主在 Admin 加权限 |
| `sl whoami` 超时 | v1.5.2 已知 bug | 忽略，用 `sl theme list` 验证 |
| 浏览器停在 `localhost:3456` 转圈 | 端口被占 / 防火墙 / VPN | 查端口；关 VPN；防火墙白名单 |
| 改了 `{{#blocks}}` 后 DOM 没节点 | 缺 block 模板文件 | 看 §7，建 `sections/<x>/blocks/<type>.html` |
| 图片 `<img src="">` 全黑 | block 模板缺失 → settings 取空 | 同上 |
| 下游 JS 拿到 `NaN` 计数 | block 没渲染 → `length === 0` | 先修上面那条 |
| 本地改动消失 | `sl theme pull` 覆盖了未提交改动 | 先 `git stash` 再 `pull`；养成 commit 习惯 |
| Admin 预览页和预期不一致 | CDN 缓存 / 浏览器缓存 | 强刷（Ctrl+F5）；等 30s 再刷一次 |

---

## 11. 参考资料

- Shopline 开发者文档（多 404，谨慎参考）：https://developer.shopline.com/
- `@shoplineos/cli` npm 页：https://www.npmjs.com/package/@shoplineos/cli
- `-x` bypass 源码位置：`<global npm>/node_modules/@shoplineos/cli/dist/services/theme/3.0/push.js` 的 `confirmPushMode`

---

## 附：给 Claude Code 的协作约定

本规则作为 skill 加载时，Claude Code 在 Shopline 主题项目中应：

1. 所有 `sl theme <cmd>` **自动带 `--path <theme-dir>`**（在 himaxtec 项目中即 `D:/shopline_try/fashion_theme/`），不要省略。
2. 验证登录态用 `sl theme list`，**不要用** `sl whoami`。
3. **所有 push 命令一律带 `-x .DS_Store`** 跳过 inquirer 菜单（见 §2）。
4. **默认推送目标是 `push -d`**（个人 dev 主题，对应 §8 层 1）—— Claude 沙箱可全自动跑通，结束后把 sl 输出的预览 URL 给用户。
5. 推送目标若不是 dev 主题：层 2（共享未发布）自动安全可推；层 3 / 层 4（晋升或覆盖 live）**必须用户明确授权当次操作**。
6. 推 live 前必须 `sl theme list` 复核 live id 没变。
7. **绝不在沙箱里跑 `sl theme push -u`**（TTY 必需）。需要新主题时用 dev 主题（`-d`）或让用户在 Admin 手建、把 id 给 Claude。
8. 改 section 前先读 `fashion_theme/sections/slideshow|faq|featured-collection` 任一对照范式。
9. 不要写 `{{#blocks}}<html with {{forblock.settings.X}}>{{/blocks}}` 内联标记 —— 用独立 block 模板文件。
10. 不主动 `git push`；commit 后让用户决定推远程。
