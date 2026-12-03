# VOID 主题适配 Typecho 1.3.0 — 变更说明 (CHANGES.md)

- **原主题**: AlanDecode/Typecho-Theme-VOID 3.5.1, git 提交 `a70bbc9a173b7f80ebf6dcd386e4286a8a7fbcb2` (2023-04-08)
- **目标核心**: Typecho 1.3.0 (tag `v1.3.0`, 提交 `e9f23304bf20c0c355ef1df9634d42148cbc53b5`, 2026-01-19)
- **适配日期**: 2026-12-02
- **原则**: 最小改动，只修 1.3.0 上真正会坏的东西；外观、行为、配置项、JS 逻辑保持不变。原作者版权与 LICENSE 原样保留。

> 背景：VOID 3.5.1 是为 Typecho 1.1 编写的。Typecho 1.2 把核心类全部改成了命名空间（`Widget_Abstract_Contents` → `\Widget\Base\Contents` 等），1.3.0 延续了这套 API 并改了一些行为。1.3.0 要求 PHP ≥ 7.4（实测用 PHP 8.3.6）。

---

## 一、修改的文件（共 8 个，diff: +82 / -52 行，另有重新构建的资源文件见第五节）

### 1. `libs/Comments.php` —— 致命错误修复（最关键）

**1.3.0 强制改动：`___parentContent` 签名不兼容，类加载即 fatal。**

- **删除了主题的 `___parentContent()` 重写**。主题原声明为 `protected function ___parentContent(): ?array`，而 1.3.0 的父类 `Widget\Base\Comments` 声明为 `protected function ___parentContent(): Contents`，返回类型 `?array` vs `Contents` 不兼容 → PHP 加载该类时直接 fatal。现继承父类实现。
- **原因**：1.3.0 里 `parentContent` 不再是数组，而是一个 `Widget\Base\Contents` **对象**（父类通过 `From::allocWithAlias($this->cid, ...)` 加载父文章）；核心 `Widget\Comments\Archive::initParameter` 已把它默认设为 null，不再当作参数传。
- **`___permalink()` 改写**：原代码用 `$this->parentContent['pathinfo']` / `['permalink']` 做数组访问；`Typecho\Widget` 未实现 ArrayAccess，对对象做数组访问同样 fatal。改为对象属性访问 `$this->parentContent->path` / `$this->parentContent->permalink`。
- **`pageNav()` 改写**：原代码 `$pageRow = $this->parameter->parentContent; $pageRow['permalink'] = $pageRow['pathinfo'];` 同样是数组操作。现直接照抄核心 `Widget\Comments\Archive::pageNav` 的做法，传 `['permalink' => $this->parentContent->path, 'commentPage' => '{commentPage}']` 给 `Router::url('comment_page', ...)`。
- **`cancelReply()` 改写**：`$this->parameter->parentContent['permalink']` → `$this->parentContent->permalink`。
- **PHP 8 空值保护**：`getParent()` 在 `Db::fetchRow` 返回 null（无父评论）时做保护；`getLikesAndDislikes()` 在无点赞行时返回 0/0。1.3.0 的 `fetchRow` 声明返回 `?array`，PHP 8 下 `count(null)` / `->num` 空解引用会 TypeError。

### 2. `includes/comments.php` —— 评论分页参数来源 + 选项改名

- **评论分页参数改从 `$this->parameter->commentPage` 取**，不再读 `$this->request->filter('int')->commentPage`。1.3.0 的 `comment_page` 路由经 `Widget\CommentPage::action()` 重新分发，页码落在 Archive widget 的 **parameter** 里，不在 request 里。未改之前，第 2 页评论渲染出来和第 1 页完全相同（已实测确认）。
- **`commentsRequireURL` → `commentsRequireUrl`（3 处）**。1.3.0 升级脚本 `var/Utils/Upgrade.php` 在 1.1 → 1.3 升级数据库时把该选项改名；旧名在 1.3.0 上读不到，网站 URL 的“必填”判断会失效。
- **删除 `'parentContent' => $this->row`**：1.3.0 不再需要也不再接受以数组形式传 parentContent（见第 1 条）。

### 3. `functions.php` —— 插件钩子只注册一次 + 单篇文章内容缓存清理

**3a. 钩子注册改为“按版本只注册一次”（修复内容解析重复执行）。**

- 原主题在 `Typecho_Plugin::factory('Widget_Abstract_Contents')`（旧名）上注册 `contentEx` / `excerptEx` / `markdown`。
- 1.3.0 的 `Plugin::__construct` 会把旧名经别名表归一化，`Common::nativeClassName` 又把 `\` 转成 `_`，所以**旧名和新名解析到同一个 handle**。如果两个拼写都注册，同一个回调会在同一个 key 下存两份（权重 "0" 与 "0.001"），`contentEx` 会执行两次 → 实测出现重复的 `id="toc_0" id="toc_2"`、嵌套 `<figure>`、表情图被重复包成 figure。
- **修复**：按 `class_exists('Widget\Base\Contents')` 选择 handle——1.2+ 用 `Widget\Base\Contents`，1.1 用旧名 `Widget_Abstract_Contents`——只注册一次。

**3b. `themeInit($archive)` 清理被“污染”的单篇文章内容缓存（修复文章页 fancybox/TOC/表情/注音全部不生效）。**

- 这是 1.3.0 行为变化导致的最隐蔽 bug：`Widget\Archive::execute()` 里 `singleHandle()` 在 `functions.php` 加载**之前**就运行，并把 `$this->archiveDescription = $this->plainExcerpt`（`singleHandle` 约 1705 行）。`___plainExcerpt()` → `___excerpt()` → `$this->content` → `___content()` 会跑 markdown / contentEx 过滤，但此时主题的回调还没注册；`Widget::__get` 又把未过滤的结果缓存在 `$this->row['#content']`（以及 `#excerpt`、`#plainExcerpt`）里。模板稍后调用 `$this->content()` 直接返回缓存的未过滤版本，于是**文章页的 fancybox、TOC、表情、注音、photos、notice 解析全部静默失效**。1.1.0 的 `singleHandle` 没有这一步（已对照 1.1.0 源码确认），所以是 1.2/1.3 的行为变化。首页摘要不受影响（摘要在 functions.php 加载后才计算，实测已确认）。
- **修复**：`themeInit` 现在接收 Archive.php:676 传入的 `$archive` 参数；当 `$archive->is('single') && $archive->have()` 时，用 Reflection 清掉 `$row['#content']`、`#excerpt`、`#plainExcerpt`、`#summary`，再调用 `$archive->setArchiveDescription($archive->plainExcerpt)` 重新计算（`archiveDescription` 是私有属性，但有公开的 setter；`$archiveSingle` 是私有的，`is('single')` 对单篇文章/页面/附件都返回 true）。实测修复后文章页 TOC、figure、表情、ruby、photos、notice 全部正常。

**3c.** 顶部加了一行适配说明注释；作者信息、版本号、其余逻辑未动。

### 4. `includes/banner.php` —— 自定义页面统计行不显示

- `$this->template` 在 1.3.0 里已被删除（`Widget\Archive` 改为私有 `$themeFile` + `getThemeFile()` / `setThemeFile()`，没有 `template` 属性或 `___template`）。原判断 `if ($this->template == 'Archives.php')` 在 1.3.0 上 `__get('template')` 返回 null，条件静默为 false，Archives 自定义页的“X 分类 × Y 文章 × Z 标签”统计行永远不显示（不 fatal，但功能丢失）。
- **修复**：改为 `$this->getThemeFile() == 'Archives.php'`。实测 Archives 页已显示“分类 × 2 文章 × 1 标签”。

### 5. `libs/Utils.php` —— PHP 8 空值保护 + 资源引用更新

- `getBuildTime()`：`count($content)` 改为 `!empty($content)`。`Db::fetchRow` 在无已发布文章时返回 null，PHP 8 下 `count(null)` 是 TypeError。
- `getPostNum()` / `getCatNum()` / `getTagNum()`：`->fetchObject(...)->num` 改为先判空再 `(int)$row->num`，否则无行时空解引用（COUNT 查询实践中总会返回一行，仍做防御；写法保持 PHP 7.4 兼容，未用 nullsafe 运算符）。
- `getVOIDSettings()`：`json_decode` 结果先 `is_array()` 判断再 foreach（PHP 8 下 foreach(null) 会警告）。
- 资源引用改为构建后的 revved 文件名（见第五节）。

### 6. `libs/Contents.php` —— PHP 8 空值保护

- `genBluredPlaceholderSrc()`：`parse_url()` 返回的数组可能没有 `host` / `fragment` 键，访问前先判空。顺带修了一个旧 bug：无 fragment 的 URL 原来会被 strip 掉所有 `#` 字符。

### 7. `includes/head.php` / `includes/footer.php` —— 资源引用更新

- CSS/JS 引用改为 gulp 构建后的 revved 文件名（见第五节），与 `libs/Utils.php` 中的引用保持一致。无逻辑改动。

---

## 二、重新构建的静态资源（第五节）

主题 PHP 引用的 4 个主 bundle（`assets/bundle.css`、`assets/VOID.css`、`assets/bundle.js`、`assets/bundle-header.js`）是 gulp 构建产物，被 `.gitignore` 排除，**不在 git 仓库里**。2020 年发布的 VOID 3.5.1 zip 自带的 bundle 是按旧源码构建的，与当前仓库源码不一致，不能直接用。

本次用 gulp 4 + dart-sass 1.108.2 从当前仓库源码重新构建（构建在 `/tmp/void-build/VOID` 副本里完成：`package.json` 去掉了 node-sass / pre-commit / eslint / jsonfile，gulpfile 里 `require('node-sass')` → `require('sass')`；**交付目录里的 `package.json` / `gulpfile.js` 原样未动**）。构建约 6 秒，仅有 dart-sass `@import` 弃用警告（无害）。

新生成的 revved 文件（已包含在交付目录和 zip 里）：

| 文件 | 大小 | 说明 |
|---|---|---|
| `assets/VOID-80b84c7780.js` | 12,042 B | 主题 JS |
| `assets/VOID-a7beaaa552.css` | 139,950 B | 主题 CSS |
| `assets/bundle-1e9bf597b1.css` | 33,832 B | 第三方库 CSS（与 2020 版字节级 hash 相同，库未变） |
| `assets/bundle-6817ffc2b8.js` | 228,418 B | 第三方库 JS |
| `assets/bundle-header-c3f7d82f38.js` | 112,857 B | header JS（含 `toggleArchive`） |
| `assets/check_update-143d915008.js` | — | 更新检查 |
| `assets/editor-40479fd536.js` | — | 编辑器增强 |
| `assets/header-fd3209d155.js` | — | header |

另随构建复制进来的还有 fonts、OwO 表情资源（含 biaoqing 图片）、MathJax、sw-toolbox.js、VOIDCacheRule.js、screenshot.png、change-log.md。4 个主 JS 均已验证为 ES5（与 uglify 兼容）。

---

## 三、实测验证通过（本地 PHP 8.3.6 + Typecho 1.3.0 + SQLite，2026-12-02）

- 全部 PHP 文件 `php -l` 通过。
- 首页、文章页、分类页、标签页、Archives 自定义页、404 页均为 HTTP 200（404 页正确返回 404 + “页面没找到”）；PHP 错误日志全程为空。
- 文章页内容解析：2 个 TOC id（`toc_0`、`toc_1`，无重复）、4 个 `<figure>`（无嵌套）、2 张表情图、1 个 `<ruby>`、1 个 photos 集、1 个 notice 块、无残留 `[photos]` / `{{` 字面量；`vwid/vhei` 图片得到 `size-parsed` 与正确比例。
- 评论分页：默认视图显示最后一页，`/comment-page-1` 显示第一页（不同评论），导航 `<ol class="pager">` 渲染正常（上一页/1/当前 2）。
- 评论提交：POST 一条测试评论成功入库（status=approved），302 跳转到新评论的锚点；12 条种子评论（含嵌套）正常渲染，回复/取消回复链接正常。
- 后台外观设置页（`/admin/options-theme.php`，管理员登录后）：正常渲染，首页顶部大图、主题颜色模式、首页版式、超高级设置、VOID 插件检查、保存设置按钮均在。
- meta description：文章页为过滤后的纯文本摘要（未过滤前会含原始标记）。

## 四、刻意未改的东西

- **旧类名全部保留**：1.3.0 的 `var/Widget/Init.php` 有 `__TYPECHO_CLASS_ALIASES__`（`Widget_Abstract_Contents` → `\Widget\Base\Contents` 等），`var/Typecho/Common.php` 的 autoloader 也会把 `Typecho_X` → `\Typecho\X`、`Widget_X` → `\Widget\X`。旧名在 1.3.0 上仍可工作，无需批量改名。
- **`themeInit` 的选项赋值**（`commentsAntiSpam = false` 等）、`Contents::markdown` 的 `<!--markdown-->` 标记检查、`contentEx` / `excerptEx` 的解析逻辑：均未动。
- **其余模板文件**（index.php、post.php、page.php、archive.php、404.php 等）与 **全部 JS**：未动。唯一 AJAX 是评论表单自身（核心处理）与 `/action/void?`（VOID 插件接口，1.3.0 未变）。
- **`Utils::isIosSafari`**、**`parseFancyBox` 的 strpos 写法**：均为旧有写法，与 1.3.0 无关，未动。
- **VOID 插件未适配**：插件是独立仓库（AlanDecode/VOID-Plugin），点赞/阅读量/字数统计等功能依赖它；本次只适配主题，插件未动（见 UPGRADE.md 风险）。
- **测试用的重复文件**：工作过程中在主题根目录出现过一份 `includes/comments.php` 的重复副本 `comments.php`（未进 git），已移入回收站（可恢复），未包含在交付物中。

## 六、2026-12-03 补记（插件适配验证时发现并修复）

- **`libs/Comments.php` 的 `VOID_Widget_Comments_Archive::execute()` 遗漏置位**：只有评论分页开启时才执行
  `$this->row = current($this->stack)`。Typecho 默认 `commentsPageBreak = 0`（分页关闭）时，
  `$this->row` 始终为空，`$this->cid` 取不到，`cancelReply()` 里 `$this->parentContent->permalink`
  触发 `Router::url(null)` TypeError，**所有文章页直接 500**（本地 MySQL 测试站复现并确认：
  分页关闭 500、开启 200）。已在分页分支后无条件补上置位（与 1.3.0 核心
  `Widget\Comments\Archive::execute()` 结尾行为一致），两种设置下均验证为 200。
  主题压缩包 `VOID-1.3.0-adapted.zip` 已重打（含此修复）。线上站部署的是修复前的包，部署插件时需同时更新此文件。
- **上文“VOID 插件未适配”已过时**：插件已于 2026-12-03 适配完毕，见 `PLUGIN-CHANGES.md`；
  插件验证在本地 MySQL 测试站（`test-site-mysql/`）完成，点赞/浏览量/字数/投票接口/互动面板均通过。

## 五、已知限制 / 未测项

- 未在真实 Linux 主机 + MySQL 上测，只在本地 SQLite 上测过（核心的 Widget/路由/评论逻辑与数据库无关，风险低）。
- 未测试：PJAX 开启、MathJax 开启、`bluredLazyload` 开启、Service Worker、后台写文章页的编辑器按钮（`Utils::addButton`）、无 VOID 插件时的点赞/浏览量显示。
- `themeInit` 里的 Reflection 清缓存是针对 1.3.0 行为写的；若未来 Typecho 改掉 `singleHandle` 预计算摘要的行为，这段代码只是多余，不会坏（它只清缓存并重算）。
- 构建环境的 node-sass → dart-sass 替换只发生在 `/tmp/void-build` 副本里，交付目录的构建配置未动；以后如需重新构建，仍需同样处理（或直接用仓库自带的构建方式）。

## 六、2026-12-03 追加：独立页面 500 修复（线上“关于”页）

- 现象：`/index.php/start-page.html`（0 评论的独立页面）返回 Server Error，文章页正常。
- 根因分两步。第一步：`libs/Comments.php::execute()` 分页分支里 `$this->row = current($this->stack)`，
  评论为空时 `current()` 返回 `false`，而 1.3.0 的 `Widget::$row` 是 `array` 类型，赋值直接
  TypeError。已删除该分支内不安全的置位，统一由分支后的
  `$this->row = $this->length > 0 ? current($this->stack) : array();` 处理。
- 第二步（真凶）：`cancelReply()` 取 `$this->parentContent->permalink`。1.3.0 的
  `Widget\Base\Comments::___parentContent()` 按当前评论的 cid（`$this->cid`）加载父内容，
  0 评论时 cid 为空，得到空 Contents，`->permalink` 在 `Router::url(null)` 处 fatal。
  修复：`libs/Comments.php` 新增 `___parentContent()` 覆盖，按 `parentId` 加载父内容
  （并优先用主题传入的 `parentContent`）；`includes/comments.php` 传入
  `'parentContent' => $this`（与核心 `Archive::comments()` 的做法一致）。
  本地验证：关于页（0 评论）、文章页、归档页在分页开/关下均为 200，且取消回复链接正常出现；
  线上验证：关于页 200，取消回复链接正常，首页/文章页 200，错误日志干净。
- 附带说明：线上发布文章报错与插件设置页报错是另一个原因——命令行启用插件时漏掉了
  保存默认配置的步骤，`plugin:VOID` 配置行缺失，`Options::plugin('VOID')` 直接抛 500
  （见 `PLUGIN-CHANGES.md` 2026-12-03 追加节）。已在库里补建该行
  （`{"parseImgLimit":"10"}`），发布流程的 `ParseImg::parse()` 与字数统计已在线上用
  CLI 验证通过。
