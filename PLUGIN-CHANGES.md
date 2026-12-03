# VOID 插件适配 Typecho 1.3.0 — 改动记录 (PLUGIN-CHANGES.md)

> 基础：AlanDecode/VOID-Plugin，提交 `2e2e6dd`，版本 1.2（`VOID_Plugin::$VERSION = 1.2` 保持不变，
> 主题检测 `$VOIDPluginREQ = 1.2` 直接通过）。
> 审计依据：`PLUGIN-AUDIT.md`（2026-12-03 只读审计）。用户 Fang 于 2026-12-03 09:03 CST 明确批准继续处理。
> 目标核心：Typecho 1.3.0 + PHP 8.3。原作者版权与 LICENSE 原样保留，未改版本号、未改功能行为。

## 插件提供什么（主题依赖项）

| 功能 | 说明 |
|---|---|
| 文章字数统计 | `contents.wordCount` 字段，发布时重算；前台显示“+ N 字” |
| 文章点赞 | `contents.likes` 字段，接口 `/action/void?content` |
| 文章浏览量 | `contents.viewsNum` 字段，`beforeRender` 自增（cookie 去重） |
| 评论赞 / 踩 | `comments.likes` / `comments.dislikes` 字段，接口 `/action/void?comment` |
| 投票记录与防重复 | `votes` 表（IP + id + table 查重） |
| 后台“互动”面板 | `Helper::addPanel`，数据接口 `/action/void?show` |
| 图片尺寸解析 | 上传/批量给图片 URL 加 `#vwid=&vhei=` 后缀 |
| 插件配置 | 单次图片处理数量上限 `parseImgLimit`（默认 10） |

**确认缺失的功能**：评论者 IP 属地。1.3.0 的后台评论管理页已不再提供 `callIp` 钩子
（`admin/manage-comments.php` 直接输出 `$comments->ip()`），插件无法再从 hook 接入，
注册已移除（见下），`commentLocation()` 方法保留备用。此功能无法“修”回来，除非改核心模板。

## 改动逐文件

### `Action.php`（3 处，核心修复）

1. **`widgetById()` 重写（1.3.0 上必定 fatal 的问题）**
   旧写法 `new Widget_Abstract_Xxx(Typecho_Request::getInstance(), Typecho_Widget_Helper_Empty::getInstance())`，
   但 1.3.0 的 `\Typecho\Widget::__construct` 要求 `\Typecho\Widget\Request` / `\Typecho\Widget\Response`，
   传入即 TypeError。只影响后台“互动”面板的数据接口 `vote_show()`，前台点赞不走这里。
   - 文章：改用 `\Widget\Contents\From::allocWithAlias((string)$cid, ['cid' => $cid])`（核心 `Archive.php:1710`、
     `Base\Comments.php:388` 就是这么加载文章的），返回真 Widget，`have()` / `title` / `permalink` 均可用。
   - 评论：1.3.0 没有按 `coid` 单条加载的 Widget（`Widget\Comments\Archive` 只能按 `parentId` 整贴加载），
     改走 Db 直查行数据 + 新增轻量包装类 `VOID_CommentRow`（同一文件内），提供与 Widget 相同的
     `have()` / `content` / `title` / `permalink` 访问方式；permalink 拼法与
     `\Widget\Base\Comments::___permalink()` 一致（父文章 permalink + `#comment-{coid}`，父文章不存在时
     回落到站点首页 + `#comment-{coid}`）。
   - `Metas` / `Users` 分支删除：`votes` 表只写 `contents` / `comments` 两类，旧分支从未被调用。
2. **`vote_show()` 加空值保护**：`widgetById()` 可能返回 `null`（文章/评论已被删除），
   原 `if (!$instance->have())` 会在 null 上 fatal，改为 `if (!$instance || !$instance->have()) continue;`。
3. **`action()` 分发条件改写（审计时漏掉的第 3 处 1.3.0 损坏，验证时发现）**
   旧写法 `$this->request->is('content')` 等依赖无值 query 参数（主题调用 `/action/void?content`），
   但 1.3.0 的 `Request::get()` 会把空字符串值当作参数不存在（`$exists = false`），
   导致六个分支全不触发，投票接口返回空 200、点赞数永远不变。改为直接判断 query 键是否存在
   （新增 `hasQuery()`，`isset($_GET[$key])`），与主题的调用方式一致，六个分支共用同一改法。
4. **`vote_excute()` 旧 bug**：`fetchAll` 抛错后 `$rows` 保持 `null`，catch 只 echo 了 500 JSON 未 return，
   继续执行到 `count($rows)` 在 PHP 8 下 TypeError。catch 内 echo 后直接 `return`。

### `Plugin.php`（2 处）

1. **`activate()` 的 MySQL 检查死代码修复**：`strpos($adapterName, 'mysql') < 0` 永不触发
   （`strpos` 返回 `false` 或 `0`，两者 `< 0` 都为 false），改为 `=== false` 才抛错。
   插件仍是 MySQL-only（`SHOW COLUMNS`），SQLite 上激活会按设计失败。
2. **删除已死的 `callIp` 钩子注册**：`Typecho_Plugin::factory('Widget_Comments_Admin')->callIp`，
   1.3.0 里已无调用点，注册无用。`commentLocation()` 方法保留，见上文“确认缺失的功能”。

### `libs/WordCount.php`（1 处）

- `wordCountByCid()`：`fetchRow` 返回 null（cid 不存在）时加判空 return，避免 `$row['text']` 报 PHP 8 警告。

### `libs/ParseImg.php`（2 处）

- `parse()` / `clean()`：文章不存在时 `fetchRow` 返回 null，加判空（分别返回 `array(0,0,0,0)` / `0`），
  `text` 取值加 `(string)` 转换；`parse()` 里 `str_get_html` 返回 `false` 时直接返回，避免 `$doc->find()` fatal。

### 未改动（审计核对通过）

`upload` / `finishPublish` / `beforeRender` / `___wordCount` / `___likes` / `___viewsNum` 钩子、
`addPanel` / `addAction` 签名、`/action/void?` 路由分发、配置表单、`Markdown::convert`、
Cookie/Db/Options API、`libs/IP.php`、`libs/simple_html_dom.php`（无 `create_function`、无花括号取下标）。

## 本地验证（MySQL 测试站，2026-12-03）

测试站：`test-site-mysql/`（Typecho 1.3.0 全新安装，MariaDB 10.11.14，本机安装仅供测试，
库 `typecho_test`，测试账号 admin / test-local-only-123，仅本地有效），
PHP 8.3.6 内置服务器 `http://127.0.0.1:18081`（已停止，重启命令见下）。
VOID 主题与插件均已装入该站；测试文章为安装自带的“欢迎使用 Typecho”（cid 1）及 1 条示例评论。

| 检查项 | 结果 |
|---|---|
| `php -l` 全部 8 个 PHP 文件 | 通过 |
| 插件启用 | 成功；`contents` 表新增 `wordCount` / `likes` / `viewsNum` 列，`comments` 表新增 `likes` / `dislikes` 列，`typecho_votes` 表创建 |
| 主题设置页警告 | “未检测到合适的 VOID 插件”已消失（0 次出现） |
| 文章页字数 / 浏览量 / 点赞 | 字数 21（库内 `wordCount=21`，首页显示“21 字”）；浏览量每次访问 +1（库内 `viewsNum` 从 0 涨到 12，页内显示“11 阅读”）；点赞按钮 ENJOY 显示 0 |
| 文章投票 `POST /action/void?content {"id":1,"type":"up"}` | `{"code":200,"msg":"done"}`，`likes` 0→1，`votes` 表新增 1 行；同一 IP 再投返回 `{"code":302}`（防重复正常） |
| 评论投票 `POST /action/void?comment {"id":1,"type":"up"}` | `{"code":200,"msg":"done"}`，评论 `likes` 0→1，`votes` 表新增 1 行 |
| 后台“互动”面板 | 面板页 200；`/action/void?show` 返回 200，含 2 条投票记录（文章 1 条、评论 1 条），评论链接为 `…/archives/1/#comment-1`，内容摘要、时间、IP 属地（本机地址）均正常 |
| 图片接口 `GET /action/void?getsingleimginfo&cid=1` | 正常返回 `Array([0]=>0 …)`（该文章无图片） |
| 插件配置页 | 200，`parseImgLimit` 设置项正常 |
| PHP 错误日志 | 干净（仅有验证过程中我自己写的临时探针脚本的报错，该脚本已删除；插件与主题无任何报错/警告） |

## 验证中发现并顺手修好的主题问题（不在插件内）

**主题 `VOID/libs/Comments.php` 的 `VOID_Widget_Comments_Archive::execute()` 有一处 1.3.0 适配遗漏：**
只有评论分页开启时才执行 `$this->row = current($this->stack)` 置位。Typecho 默认 `commentsPageBreak = 0`
（分页关闭）时，`$this->row` 始终为空，`$this->cid` 取不到，`cancelReply()` 里
`$this->parentContent->permalink` 触发 `Router::url(null)` TypeError，**所有文章页直接 500**。
已修复（在分页分支后无条件补上置位，与 1.3.0 核心 `Widget\Comments\Archive::execute()` 结尾行为一致），
并同步重打了主题压缩包 `VOID-1.3.0-adapted.zip`（633 文件，5,680,125 B）。
注意：线上服务器（45.64.113.47）部署的是修复前的主题包，**部署插件时需同时更新主题的这一个文件**
（或改打好的新压缩包整体重装主题），否则文章页仍会 500。临时规避办法是进后台把“评论分页”打开，
但不推荐作为长期方案。

## 交付物

- 适配后插件目录：`VOID-Plugin/`（目标目录名 `usr/plugins/VOID/`，与主题检测的 `'VOID'` 键一致；
  `.git` 已移除，为干净交付件；基础提交 `2e2e6dd`）
- 压缩包：`VOID-Plugin-1.3.0-adapted.zip`（2,902,112 B，22 文件）
- 本文件：`PLUGIN-CHANGES.md`
- 审计原文：`PLUGIN-AUDIT.md`
- 附带更新的主题包：`VOID-1.3.0-adapted.zip`（含上述 `libs/Comments.php` 修复）
- 本地 MySQL 测试站（非交付物，供复查）：`test-site-mysql/`，数据库 `typecho_test`（MariaDB 本机），
  重启测试服务器命令：`cd ~/workspace/typecho-void-130/test-site-mysql && php -S 127.0.0.1:18081 -t .`
  （测试账号 admin / test-local-only-123，仅本地有效）

## 未测试项

- PJAX / MathJax 开启状态下的点赞与评论投票（测试站默认关闭）。
- 真实图片的尺寸解析（`getimginfo` 批量处理）：测试文章无图片，只验证了空文章分支；
  含远程图片的解析未在本地跑过（`GetImageSizeCURL` 需外网）。
- 上传图片时加 `#vwid=&vhei=` 后缀（`upload` 钩子）：未在本地上传测试。
- 评论 IP 属地：功能已确认缺失（见上文），无法测试。
- 插件在 Fang 线上站（MySQL 8.0.39 + Apache）的表现未测，待部署后复查。
- 主题 `libs/Comments.php` 修复在分页开启/关闭两种设置下均已验证（关闭 200，开启 200），
  但多页评论翻页未在本地造出足够评论量测试。

## 2026-12-03 追加：线上部署与异常类修复

- Fang 决定不改 SQLite 适配，改用 10086 端口的 MySQL。线上站已从 SQLite 迁移到
  10086 的 MySQL 8.0.39（库 `typecho`，新建用户 `typecho`，密码存于服务器
  `/home/muse/lnmp/.env` 的 `MYSQL10086_TYPECHO_PASSWORD`），7 张表共 67 行全部迁入且
  计数一致；`config.inc.php` 已改为 `Pdo_Mysql`（旧 SQLite 配置备份为
  `config.inc.php.sqlite.bak`，SQLite 库文件原地保留）。迁移后首页、文章页、后台登录均为 200。
- 插件已按 Typecho 1.3.0 的真实流程启用（`VOID_Plugin::activate()` +
  `Plugin::activate('VOID')` + `plugins` 选项存入 `Plugin::export()` 的 JSON），
  不是直接改数据库标记。`wordCount`/`likes`/`viewsNum` 列与 `votes` 表均已创建。
- 部署后验证发现并修复一个新问题：`Action.php` 两处与 `Plugin.php` 一处
  `catch (Typecho_Db_Query_Exception ...)` 在 1.3.0 下永远匹配不上（该类无别名，
  1.3.0 实际抛的是 `Typecho\Db\Adapter\SQLException`，继承 `Typecho\Db\Exception`），
  导致投票时数据库一出错就直接返回 Typecho 的 “Database Query Error” 整页，
  而不是插件自己的 JSON 错误。已统一改为 `catch (\Typecho\Db\Exception ...)`。
  修复后线上实测：投票 `{"code":200,"msg":"done"}`，重复投票 `{"code":302}`，
  浏览量随访问递增，字数 21，错误日志干净。测试产生的点赞/浏览/投票记录已清零
  （`likes=0, viewsNum=0, votes=0`，`wordCount=21` 是真实值，保留）。
- 更新后的压缩包：`VOID-Plugin-1.3.0-adapted.zip`（已重打，含本节修复）。
- 未测项更新：线上“互动”面板（需登录后查看）与评论投票未在线上实测；
  `?show` 接口匿名访问返回 `Invalid Request` 是符合设计的（要求登录）。

## 2026-12-03 追加：命令行启用漏建配置行，导致设置页与发布文章 500

- 现象：插件设置页（`options-plugin.php?config=VOID`）与发布文章都报 Server Error。
- 根因：1.3.0 的 `Options::plugin('VOID')` 在 `plugin:VOID` 配置行不存在时直接抛
  `PluginException`（500）。正常从后台启用插件时，`Edit::activate()` 会先调用
  `VOID_Plugin::config()` 生成默认表单值并保存为 `plugin:VOID` 行；但这次插件是
  用命令行脚本启用的，跳过了这一步，所以配置行一直缺失。发布文章时
  `finishPublish` 钩子调 `VOID_ParseImgInfo::parse()`，其中
  `Helper::options()->plugin('VOID')->parseImgLimit` 同样抛错。
- 修复：按后台启用的同款流程补建配置行——`Form` + `VOID_Plugin::config()` 取默认值
  `{"parseImgLimit":"10"}`，存入 options 表（`plugin:VOID`，user=0）。随后 CLI 验证：
  `VOID_ParseImgInfo::parse(1)` 与 `wordCountByCid(1)` 均正常通过。插件本身未改。
- 另：线上已有一篇新文章（cid 3，slug `3`，0 评论），发布流程本身现已恢复；
  设置页需 Fang 登录后台后自行确认。
