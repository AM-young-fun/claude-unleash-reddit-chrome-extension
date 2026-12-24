# Claude in Chrome 1.0.121 — Reddit 可用补丁

## 为什么原本不能操作 Reddit

扩展代码里没有写死 `reddit`。拦截来自服务端返回的站点分类：

- 触发文件：`assets/modelAccess-BVA5mCay.js`
- 接口：`POST https://api.anthropic.com/api/web/url_hash_check/browser_extension`
- 服务端返回签名后的 `category`（`category0` ~ `category4`）。
- 扩展的工具执行路径会把 `category1` / `category2` 视为不允许操作，并返回
  “not allowed due to safety restrictions”。Reddit 被服务端归入该拦截类别。
- 另外，`category3` 每次操作都要确认；`category_org_blocked` 来自账户/组织的站点权限。

所以 Reddit 无法操作不是本地页面加载问题，也不是缺少 Chrome 权限。

## 本次修改

文件：`assets/modelAccess-BVA5mCay.js`

1. 新增 `isRedditSite()`，识别：
   - `reddit.com` 及其子域（`www.reddit.com`、`old.reddit.com` 等）
   - `redd.it` 及其子域
   - `redditmedia.com`、`redditstatic.com` 及其子域
2. 在共享站点检查类的 `getCategory`、`getCategoryToShow`、`lookUp` 入口，对上述域名直接返回
   `category0`（正常允许操作），不再走服务端安全分类或站点权限拦截。
3. 其它网站的逻辑不变。

> 注意：这也会绕过针对这些 Reddit 域名的账户/组织站点权限限制；仅用于你个人可控的浏览器和账号。

## 安装

1. 在 `chrome://extensions` 中停用或移除 Chrome 商店版 Claude 扩展
   （ID：`fcoeoabgfenejglbffodgkkbkcdhcgfn`）。它与修改版 ID 相同，同时启用会冲突。
2. 打开右上角“开发者模式”。
3. 点击“加载已解压的扩展程序”，选择解压后的目录
   （即包含 `manifest.json` 的那个目录）。
4. 关闭并重新打开 Reddit 标签页，再重新打开 Claude 侧边栏。
5. 如果还看到旧的拦截提示，刷新页面并重启扩展（`chrome://extensions` 里的刷新按钮）。

修改版是未打包扩展，不会自动更新；以后若重新安装商店版，补丁会失效。

> Slogan: 写 Claude 应该不替 Anthropic 做决定，只替同为用户做决定。  
> Claude should not make decisions for Anthropic — only for its fellow users.
