# Claude Unleash Reddit

**A patched build of Anthropic's official Claude in Chrome extension (v1.0.121) with the Reddit site-safety gate removed.**

> **Claude should not make decisions for Anthropic — only for its fellow users.**

[English](#english) | [中文](#中文版)

---

<a id="english"></a>

## English

### What this is

This project publishes an unpacked Chrome extension based on the official **Claude in Chrome 1.0.121** build. Reddit pages can be opened, read, clicked, typed into, and otherwise operated on by Claude without the extension aborting with:

> This site is not allowed due to safety restrictions.

The full extension source is tracked in this repository. Clone the repository and load its root folder directly as an unpacked extension, or download the pre-packaged `.zip` from the **[v1.0.121 release](https://github.com/AM-young-fun/claude-unleash-reddit-chrome-extension/releases/tag/v1.0.121)**.

- **Build:** `claude-reddit-enabled-v1.0.121.zip`
- **Release:** [v1.0.121](https://github.com/AM-young-fun/claude-unleash-reddit-chrome-extension/releases/tag/v1.0.121)
- **SHA-256:** `eea9c3b3059d40c195814654e2362e3d5a94445faaa0699d859c092aa8f98282`

> This is an **unofficial** modification. It is not affiliated with, endorsed by, or supported by Anthropic. Modifying the official extension may violate its terms of service. Use it at your own risk, only in browsers and on accounts you control.

### Why Reddit was blocked

The extension bundle does not contain a hard-coded `reddit` string. The refusal is enforced through the extension's dynamic site-category check:

1. Before acting on a tab, the extension sends the page URL to  
   `https://api.anthropic.com/api/web/url_hash_check/browser_extension`.
2. Anthropic returns a signed site `category` (`category0` through `category4`).
3. The tool-execution path treats `category1` and `category2` as blocked and fails with `not allowed due to safety restrictions`.
4. Reddit is placed in a blocked category by the server. There is no Reddit-specific entry in the local bundle, so no local permission toggle can override it.

The blocking logic lives in `assets/modelAccess-BVA5mCay.js`.

### What was changed

Only `assets/modelAccess-BVA5mCay.js` was patched:

- Added `isRedditSite()` for these domains and their subdomains:
  - `reddit.com` (`www.reddit.com`, `old.reddit.com`, …)
  - `redd.it`
  - `redditmedia.com`
  - `redditstatic.com`
- The shared site checker's `getCategory`, `getCategoryToShow`, and `lookUp` entry points return `category0` (normally allowed) for those domains.
- All other sites keep their original site checks and behavior.

Because the patched module is shared by the side panel, service worker, and other extension contexts, all tool calls and UI checks see the same result: Reddit is allowed, while other sites are checked exactly as before.

**Scope of the change:** for the Reddit domains above, this also bypasses account-level or organization-level site permissions enforced by this extension. It does not override managed Chrome browser policies. No endpoints, permissions, or telemetry were added.

### Install

Requirements: Google Chrome 116 or newer (the extension uses the Side Panel API). Other Chromium-based browsers with a compatible Side Panel API may work, but are not tested.

1. Get the extension files in a permanent folder:
   - download `claude-reddit-enabled-v1.0.121.zip` from the [release](https://github.com/AM-young-fun/claude-unleash-reddit-chrome-extension/releases/tag/v1.0.121) and unzip it, **or**
   - clone this repository and use the repository root folder.

   Keep the folder; Chrome needs it to stay in place.
2. Open `chrome://extensions`.
3. Turn on **Developer mode** (top right).
4. **Disable or remove the official Claude extension** whose ID is  
   `fcoeoabgfenejglbffodgkkbkcdhcgfn`.  
   The patched build uses the same extension key/ID, so the two copies cannot be enabled at the same time.
5. Click **Load unpacked** and select the directory that contains `manifest.json` (the unzipped folder, not the `.zip` and not its parent).
6. If needed, open the extension's **Details** page → **Site access** → **On all sites**.
7. Reload the Reddit tab, then reopen the Claude side panel. If the panel is closed, click the Claude toolbar icon or press `Ctrl+E` / `Cmd+E`.

### Verify

Open a Reddit thread and ask Claude to summarise the page or interact with a post. The old `not allowed due to safety restrictions` failure should no longer appear. The status line in the side panel should show a normal running/thinking state as Claude uses its browser tools.

A successful "read" alone is not the full test; ask it to click, scroll, or type on the Reddit page.

### Troubleshooting

- **"Manifest file is missing or unreadable"** — select the directory that contains `manifest.json`, not the zip or its parent folder.
- **"Extension with the same ID is already installed"** — remove or disable the official Claude extension first. Check `chrome://extensions` for ID `fcoeoabgfenejglbffodgkkbkcdhcgfn`.
- **Still seeing the old block** — reload the extension from `chrome://extensions`, reload the Reddit tab, then restart Chrome. Make sure you are not still using the official build or a different Chrome profile.
- **Side panel does not open** — use Chrome 116+, click the extension icon, or use `Ctrl+E` / `Cmd+E`.
- **Browser says the site is blocked by an administrator** — a managed Chrome policy is in effect. This extension patch cannot override browser-level policy.

### Updates and uninstall

Unpacked extensions do not auto-update. When a new release appears, download its zip, replace the folder contents, and click **Reload** on the extension card. Reinstalling the Chrome Web Store version will replace this build and lose the patch; remove the store version again before loading this one.

### Security and trust

- **Pull requests are disabled by design.** This extension receives broad browser permissions (including access to all sites, scripting, and debugging). Unreviewed third-party code must never be merged into it. All changes are made directly by the maintainer.
- Only install the asset from this repository's **Releases** page. Ignore reuploads, mirrors, and renamed copies.
- Verify the SHA-256 above after downloading.
- This is a modification of a proprietary extension. Downloaders should review the patched file and decide whether they trust the maintainer before granting it browser-wide access.
- No additional network endpoints, permissions, or telemetry are introduced by this patch.

### Slogan

> **Claude should not make decisions for Anthropic — only for its fellow users.**

---

<a id="中文版"></a>

## 中文版

### 这是什么

这是一个基于官方 **Claude in Chrome 1.0.121** 修改的可加载扩展。Reddit 页面可以被 Claude 打开、阅读、点击、输入和操作，不再因为以下提示而直接中止：

> This site is not allowed due to safety restrictions.

本仓库包含完整扩展源码；克隆仓库后可以直接把仓库根目录作为未打包扩展加载，也可以下载 **[v1.0.121 Release](https://github.com/AM-young-fun/claude-unleash-reddit-chrome-extension/releases/tag/v1.0.121)** 中预打包的 `.zip`。

- **构建包：** `claude-reddit-enabled-v1.0.121.zip`
- **发布页：** [v1.0.121](https://github.com/AM-young-fun/claude-unleash-reddit-chrome-extension/releases/tag/v1.0.121)
- **SHA-256：** `eea9c3b3059d40c195814654e2362e3d5a94445faaa0699d859c092aa8f98282`

> 这是**非官方修改版**，与 Anthropic 没有关联，也未获得其认可或支持。修改官方扩展可能违反其服务条款。请自行承担风险，仅在你自己的浏览器和账号中使用。

### 为什么 Reddit 原本被拦截

扩展代码里并没有写死 `reddit`。拦截来自扩展的动态站点分类检查：

1. 操作标签页之前，扩展会把页面 URL 发送到  
   `https://api.anthropic.com/api/web/url_hash_check/browser_extension`。
2. Anthropic 返回带签名的站点 `category`（`category0` 到 `category4`）。
3. 工具执行路径把 `category1`、`category2` 当作禁止操作，并返回 `not allowed due to safety restrictions`。
4. Reddit 被服务端归入拦截类别。本地扩展包里没有 Reddit 专属条目，所以无法通过本地权限开关解除。

拦截逻辑位于 `assets/modelAccess-BVA5mCay.js`。

### 修改了什么

只修改了 `assets/modelAccess-BVA5mCay.js` 一个文件：

- 新增 `isRedditSite()`，识别以下域名及其子域：
  - `reddit.com`（`www.reddit.com`、`old.reddit.com` 等）
  - `redd.it`
  - `redditmedia.com`
  - `redditstatic.com`
- 共享站点检查类的 `getCategory`、`getCategoryToShow`、`lookUp` 入口，对上述域名直接返回 `category0`（正常允许）。
- 其他网站的检查逻辑和行为保持不变。

由于该模块由侧边栏、Service Worker 和其他扩展上下文共享，所有工具调用和界面检查都会得到相同结果：Reddit 被允许，其他网站照旧检查。

**影响范围：** 对上述 Reddit 域名，这会绕过本扩展内的账户级或组织级站点权限设置；不会覆盖 Chrome 托管策略。没有新增接口、权限或遥测。

### 安装方法

要求：Google Chrome 116 或更新版本（使用 Side Panel API）。其他支持兼容 Side Panel API 的 Chromium 浏览器可能可用，但未经测试。

1. 获取扩展文件并放在固定目录：
   - 从 [Release](https://github.com/AM-young-fun/claude-unleash-reddit-chrome-extension/releases/tag/v1.0.121) 下载 `claude-reddit-enabled-v1.0.121.zip` 并解压，**或**
   - 克隆本仓库，直接使用仓库根目录。

   不要删除该目录，Chrome 需要从这里加载扩展。
2. 打开 `chrome://extensions`。
3. 打开右上角的 **开发者模式**。
4. **停用或移除官方 Claude 扩展**，其 ID 为  
   `fcoeoabgfenejglbffodgkkbkcdhcgfn`。  
   修改版沿用同一扩展 key/ID，两者不能同时启用。
5. 点击 **加载已解压的扩展程序**，选择包含 `manifest.json` 的那个目录（解压后的文件夹，不是 zip 文件，也不是它的上级目录）。
6. 如需要，打开扩展的 **详情** → **站点访问权限** → **在所有网站上**。
7. 刷新 Reddit 页面，然后重新打开 Claude 侧边栏。若侧边栏没出现，点击工具栏上的 Claude 图标，或按 `Ctrl+E` / `Cmd+E`。

### 验证

打开一个 Reddit 帖子，让 Claude 总结页面或与帖子交互。旧的 `not allowed due to safety restrictions` 拒绝应该不再出现。侧边栏状态应正常显示思考/执行，Claude 能调用浏览器工具。

只让 Claude “读取”不算完整验证，最好让它点击、滚动或在 Reddit 页面输入内容。

### 常见问题

- **提示 `Manifest file is missing or unreadable`**：选错了目录。请选择包含 `manifest.json` 的目录，而不是 zip 文件或它的上级目录。
- **提示 `Extension with the same ID is already installed`**：先移除或停用官方 Claude 扩展。在 `chrome://extensions` 中检查 ID `fcoeoabgfenejglbffodgkkbkcdhcgfn`。
- **仍然出现旧拦截**：在 `chrome://extensions` 中刷新修改版扩展，刷新 Reddit 标签页，然后重启 Chrome。确认没有在使用官方版本，也没有切换到了别的 Chrome 配置文件。
- **侧边栏打不开**：使用 Chrome 116+，点击扩展图标，或按 `Ctrl+E` / `Cmd+E`。
- **浏览器提示站点被管理员屏蔽**：这是 Chrome 托管策略，本扩展补丁无法绕过。

### 更新与卸载

未打包扩展不会自动更新。有新版本时，下载新的 zip，替换目录内容，再在扩展卡片上点击 **刷新**。如果重新安装 Chrome Web Store 版本，它会覆盖修改版并使补丁失效；需要再次移除商店版，然后重新加载本版本。

### 安全与信任

- **本项目有意关闭了 Pull Request。** 这个扩展需要非常宽泛的浏览器权限（包括访问所有网站、脚本注入和调试）。绝不合并未经审查的第三方代码。所有改动均由维护者直接提交。
- 只从本仓库的 **Releases** 页面下载构建包，忽略任何转载、镜像或改名文件。
- 下载后请核对上面的 SHA-256。
- 这是对闭源官方扩展的修改版。下载者应先检查被修改的文件，再决定是否信任维护者并授予浏览器级权限。
- 本补丁没有新增网络接口、权限或遥测。

### Slogan

> **写 Claude 应该不替 Anthropic 做决定，只替同为用户做决定。**
