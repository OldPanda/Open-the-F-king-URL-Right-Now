# Open-the-F-king-URL-Right-Now

自动跳转某些网站不希望用户直达的外链。

这个仓库是油猴插件 [Open the F**king URL Right Now](https://greasyfork.org/zh-CN/scripts/412612-open-the-f-king-url-right-now) 的源码。

## 目录

- [简介](#简介)
- [安装](#安装)
- [项目结构](#项目结构)
- [开发](#开发)
- [添加站点支持](#添加站点支持)
- [QQ 中转页参数边界](#qq-中转页参数边界)
- [2libra 站内外链确认](#2libra-站内外链确认)
  - [阿里云帮助文档](#阿里云帮助文档)
- [Star History](#star-history)

## 简介

很多时候，在网上读到一篇好文章，我们会被作者思想的深度、逻辑论证的缜密和内容的旁征博引所折服。这时，我们往往也想去作者给出的相关链接上看看，是怎样的奇文给了作者启发，写出了这样一篇振聋发聩的好文。

于是点击链接。但很多时候，页面会突然跳出一行字，要求用户手动复制链接、再粘贴到地址栏访问。被网站这样一折腾，刚刚提起来的求知欲一下子就烟消云散了。

一次两次也倒罢了，但最近此风甚长，还有愈演愈烈之势。好好的超链接变成了一个个的“超不链接”。其他网站为了留存用户、延长停留时间，不惜以暴制暴，进行恶性竞争，结果就是互联网的用户体验变成了各大公司利益的牺牲品，在夹缝中艰难地生存，昔日的信息高速公路上就这样被人为地挖了许多坑。

为了把互联网体验变回我们熟悉的样子，为了让超链接能痛快地把用户送到终点，就写了这样一个简单的脚本。欢迎大家试用。

## 安装

在 Tampermonkey 中安装 [Greasy Fork 发布版本](https://greasyfork.org/zh-CN/scripts/412612-open-the-f-king-url-right-now)，或将仓库根目录的 [`userscript.js`](userscript.js) 内容复制到新建脚本中。

## 项目结构

```text
src/
  index.js                  # 浏览器入口：URL 规则立即执行，DOM 规则等待就绪
  userscript.meta.txt       # Tampermonkey 元数据、站点范围及版本号
  core/
    url.js                  # URL 提取、校验、Base64 解码及文本 URL 拆分
    runner.js               # 规则匹配及可注入的浏览器上下文
  rules/
    query.js                # 从查询参数提取目标地址的规则
    custom.js               # DOM、路径编码及站点交互规则
    index.js                # 统一规则注册表
  handlers/
    redirects.js            # 特殊跳转页处理
    forums.js               # 论坛及问卷外链处理
    wechat.js               # 微信文章链接与图片处理
scripts/
  build.js                  # 将模块打包为单文件 userscript
test/
  helpers/browser.js        # jsdom + jQuery 浏览器环境及导航记录
  *.test.js                 # URL、规则、DOM 和构建产物测试
.github/workflows/ci.yml    # 自动测试及构建一致性检查
userscript.js               # 提交到仓库的安装产物，由构建生成
```

## 开发

需要 npm；默认使用 `.node-version` 中固定的 Node.js 22.23.4。支持 22.23.4+、24.22.1+ 和 26.12.1+（各自大版本内），安装依赖时会拒绝较旧或不受支持的 Node.js。这些最低版本包含 [CVE-2026-111497 Brotli 解码器安全修复](https://nodejs.org/en/blog/vulnerability/october-2026-security-releases)。Node.js 仅用于开发、测试和构建；安装后的油猴脚本运行在浏览器中。

```bash
npm ci
npm test
npm run build
npm run check
```

修改 `src/` 下的源码后，运行 `npm run build`，再将源码和生成的 `userscript.js` 一起提交。根目录的安装文件路径保持不变，请勿直接编辑生成文件。

脚本在 `document-start` 启动，无运行时外部依赖。带 `param` 的查询参数规则及标记 `runAt: 'start'` 的纯 URL 自定义规则立即执行；依赖页面内容的规则在 `DOMContentLoaded` 后通过定时任务执行，让站点自身的就绪监听和微任务先初始化页面对象。

晚注入时，脚本通过 Navigation Timing 区分就绪事件是否已触发；无法确认时，等待事件或 `complete` 状态，同样异步执行。新增自定义规则默认等待 DOM，仅在完全不读取页面内容时标记提前执行。npm 中的 jQuery 和 jsdom 仅用于测试，包括模拟站点自身的点击处理器。

这能消除可避免的页面就绪等待和外部依赖加载，但不能消除中转页网络请求、浏览器和脚本管理器自身的注入延迟。需要从页面文字提取目标的规则，仍需等待 DOM。

`npm run check` 运行所有测试、检查覆盖率，并确认安装产物与源码一致；产物过期时会失败，不会覆盖文件。`npm run test:coverage` 只统计 `src/**/*.js` 的覆盖率，要求整体行覆盖率、分支覆盖率和函数覆盖率均达到 95%，任何一项不足都会返回非零退出码。CI 使用相同的覆盖率检查及构建一致性检查。测试不访问真实站点，所有导航及新窗口操作均通过记录调用验证。

## 添加站点支持

1. 在 `src/userscript.meta.txt` 中添加 `@match`。查询参数可能改变顺序，使用 `?*target=*` 等模式；语法参考 [Tampermonkey 官方文档](https://www.tampermonkey.net/documentation.php?q=include)。
2. 普通跳转在 `src/rules/query.js` 中添加唯一的 `id`、`host`、`path` 和 `param`；Base64 参数加上 `base64: true`。`host` 支持一个域名或域名数组，`path` 支持精确路径或带首尾锚点的正则表达式。
3. 特殊行为放在 `src/handlers/`，并在 `src/rules/custom.js` 注册。处理函数接收 `{ window, document, url, $, navigate, logger }`；通过 `navigate()` 跳转，无法处理时返回 `false`。匹配器仅执行第一个匹配规则。
4. 在 `test/` 添加真实 URL 格式或 DOM 样例，覆盖正常情况和缺失/无效输入，然后运行 `npm run build` 和 `npm run check`。

发布时同步修改 `package.json` 和 `src/userscript.meta.txt` 的版本号，再重新构建。构建会检查两个版本是否一致。

## QQ 中转页参数边界

`c.pc.qq.com` 的 `ios.html`、`pc.html` 和 `android.html` 支持两种 `url=` 格式：

- 已编码目标地址按外层查询参数解析，保留目标内部的编码，忽略其后的外层参数。
- 以 `http://` 或 `https://` 开头的未编码目标地址，从 `url=` 起保留完整剩余内容，包括 `&`、`+`、百分号编码和片段。未编码格式无法可靠区分目标参数与中转页尾部参数，因此不猜测删除 `level`、`sublevel` 等字段。

目标地址的尾斜杠保持原样；不会按域名或路径猜测删除，以免改变合法地址。

## 2libra 站内外链确认

`2libra.com` 的帖子与评论直接使用目标地址作为 `href`，由页面点击事件弹出站外链接确认框。脚本在捕获阶段阻止外部 HTTP(S) 链接进入该处理，保留浏览器原生打开行为以及链接的查询参数、片段、`target` 和 `rel`。委托监听也适用于动态加载的评论和站内切换后的内容；站内链接及非 HTTP(S) 链接仍交给页面处理。

### 阿里云帮助文档

支持 `https://help.aliyun.com/*` 正文（`.markdown-body`）中的外部 HTTP(S) 链接。
在 document-start 注册捕获监听，阻止正文链接点击处理器打开二次确认页，保留原始 `href`、`target`、`rel` 和浏览器默认操作（含修饰键）。委托监听也支持后来加载的文档内容；站内链接、非 HTTP(S) 链接和正文之外的链接仍由页面处理。

该适配另有 `Aliyun issue 183 verification` 工作流，仅在修复分支推送或显式手动触发时运行。GitHub 托管 Linux runner 的离线容器先验证旧实现的关键测试确实失败，再构建修复并执行 `npm run check`；容器限制网络、内存、进程、CPU、文件大小、临时磁盘与执行时间，并记录实际控制值。

独立的联网任务使用锁定版本 Playwright Chromium，只点击上述公开示例中的 gov.cn 外链，对比无脚本时的确认中转和运行当前 userscript 后的直接导航。脚本通过 `addInitScript` 注入，不能代替 Tampermonkey 安装验证。截图、trace 和 JSON 作为 Actions artifacts 保留 14 天。外站不可达、验证码、机制变化或行为不符都会使任务失败，无自动重试或跳过。普通单元测试仍不访问外网；联网任务不属于无网络安全审计。

## Star History

<a href="https://www.star-history.com/?repos=oldpanda%2Fopen-the-f-king-url-right-now&type=date&legend=top-left">
 <picture>
   <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/chart?repos=oldpanda/open-the-f-king-url-right-now&type=date&theme=dark&legend=top-left" />
   <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/chart?repos=oldpanda/open-the-f-king-url-right-now&type=date&legend=top-left" />
   <img alt="Star History Chart" src="https://api.star-history.com/chart?repos=oldpanda/open-the-f-king-url-right-now&type=date&legend=top-left" />
 </picture>
</a>
