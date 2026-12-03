# VOID 插件适配 Typecho 1.3.0 — 只读审计报告 (PLUGIN-AUDIT.md)

> 状态：**只完成了只读审计，未产出改好的插件。** 原因：克隆 AlanDecode/VOID-Plugin 后，运行环境对该内容触发了 execution-risk 检查，禁止运行、安装、测试、复制或移动它。在用户明确批准继续处理之前，不能打补丁、不能装进测试站、不能打包。请 parent 转达批准请求（见文末）。
>
> - 插件原仓库：AlanDecode/VOID-Plugin，最新提交 `2e2e6dd`（"fix: 评论者ip是ipv6时，在php81和typecho 1.2 评论界面报错 (#5)"）
> - 插件版本：`VOID_Plugin::$VERSION = 1.2`
> - 目标核心：Typecho 1.3.0（本地源码 `typecho-1.3.0/`，与主题适配同一份）
> - 审计日期：2026-12-03；审计方式：仅阅读插件文本 + 对照 1.3.0 源码逐项核对 API；未执行任何插件代码，未做 `php -l`，未安装测试。
> - 本地克隆位置：`~/workspace/typecho-void-130/VOID-Plugin/`（原样保留，等批准后处理或删除）

---

## 一、插件是干什么的

VOID 主题的配套插件，提供主题依赖的全部动态功能：

| 功能 | 实现位置 | 主题哪里用 |
|---|---|---|
| 文章字数统计 | `contents.wordCount` 字段 + `___wordCount`；发布时 `finishPublish` 触发重算（`libs/WordCount.php`） | `index.php:74`、`includes/archives.php:56`（"+ N 字"）、`libs/Contents.php:524`（归档页 words） |
| 文章点赞 | `contents.likes` 字段 + `___likes`；投票接口 `/action/void?content` | `includes/main.php:64`（ENJOY 点赞按钮） |
| 文章浏览量 | `contents.viewsNum` 字段 + `beforeRender` 自增（cookie 去重）+ `___viewsNum` | `includes/banner.php:71`（"N 阅读"，需 `VOIDPlugin` 检测通过） |
| 评论赞 / 踩 | `comments.likes` / `comments.dislikes` 字段；投票接口 `/action/void?comment` | `libs/Comments.php:116-220`（直接读这两列；无插件时列不存在则返回 0/0） |
| 投票记录与防重复 | `votes` 表（ip + id + table 唯一性判断） | `/action/void?`（`Action.php::vote_excute`） |
| 后台"互动"面板 | `Helper::addPanel(3, 'VOID/pages/showActivity.php', ...)`，数据接口 `/action/void?show` | 后台管理菜单 |
| 评论者 IP 属地 | `Widget_Comments_Admin->callIp` → `commentLocation()`（`libs/IP.php` + 17monipdb.dat） | 后台评论管理页 |
| 图片尺寸解析 | 上传时 `Widget_Upload->upload` 给图片 URL 加 `#vwid=&vhei=` 后缀；`getimginfo` / `getsingleimginfo` / `cleanimginfo` 批量处理（`libs/ParseImg.php` + `simple_html_dom.php`） | 主题用 `vwid/vhei` 做图片占位与灯箱比例 |
| 插件配置 | `config()`：单次图片处理数量上限 `parseImgLimit`（默认 10） | 后台插件设置 |

## 二、主题如何检测插件（为什么报"未检测到合适的 VOID 插件"）

`VOID/functions.php:62`：`$GLOBALS['VOIDPluginREQ'] = 1.2;`

`VOID/libs/Utils.php:261-268`（`hasVOIDPlugin`）：先 `isPluginAvailable('VOID')`（查 `Typecho_Plugin::export()['activated']` 里有没有 `VOID` 键），再比 `VOID_Plugin::$VERSION >= 1.2`。

**结论：插件本身就是 1.2，版本号一项直接通过。** 只要插件能在 1.3.0 上正常启用，主题设置页的警告就会消失，不需要改版本号。

---

## 三、逐项核对 1.3.0 API（全部对照本地 1.3.0 源码）

### 通过（无需改动）

| 插件用法 | 1.3.0 对应 | 依据 |
|---|---|---|
| `Typecho_Plugin::factory('Widget_Upload')->upload = ...` | `var/Widget/Upload.php:333` 调 `pluginHandle()->call('upload', $this)` | 钩子仍在 |
| `factory('Widget_Contents_Post_Edit')->finishPublish`、`Widget_Contents_Page_Edit` 同理 | `var/Widget/Contents/Post/Edit.php:74`、`Page/Edit.php:77` 调 `call('finishPublish', ...)` | 钩子仍在 |
| `factory('Widget_Archive')->___wordCount / ___likes / ___viewsNum` | `var/Typecho/Widget.php::__get`：无同名方法/行数据时回落到 `pluginHandle()->trigger($plugged)->call('___'.$name, $this)`；`Plugin::__construct` 经别名表归一化，旧名 `Widget_Archive` 与新名 `\Widget\Archive` 同 key（与主题适配结论一致） | 机制仍在 |
| `factory('Widget_Archive')->beforeRender` | `var/Widget/Archive.php:1387` 调 `call('beforeRender', $this)` | 钩子仍在 |
| `Helper::addPanel(3, 'VOID/pages/showActivity.php', '互动', '查看访客互动', 'administrator')` | `var/Utils/Helper.php:319` 签名 `(int, string, string, string, string, bool=false, string='')` | 参数完全匹配 |
| `Helper::addAction('void', 'VOID_Action')` / `removeAction` / `removePanel` | `var/Utils/Helper.php:241/256/352` 均存在 | — |
| `/action/void?` 路由分发 | `var/Widget/Action.php:58-71`：`actionTable`（含 `Helper::addAction` 注册项）→ `class_exists($widgetName)` → `self::widget($widgetName)` → `instanceof ActionInterface` → `action()` | 机制仍在；`VOID_Action extends Typecho_Widget implements Widget_Interface_Do`（别名 `\Widget\ActionInterface`，要求 `action()`，插件有） |
| `VOID_Action` 类加载 | `var/Typecho/Common.php` autoloader：`VOID_Action` 非 Typecho/Widget/IXR 前缀 → 视为插件类，从 `usr/plugins/VOID/Action.php` 加载；`VOID_Plugin`、`VOID_WordCount` 等同理 | 机制仍在 |
| `Typecho_Plugin_Interface` / `Typecho_Plugin_Exception` / `Typecho_Db_Query_Exception` | 别名表（`var/Widget/Init.php:58` 等）+ autoloader 的 `Typecho_X → \Typecho\X` 映射；实体类 `\Typecho\Plugin\PluginInterface`、`\Typecho\Plugin\Exception`、`\Typecho\Db\Query\Exception` 均存在 | 可用 |
| `Typecho_Db::get()` / `getAdapterName()` / `getPrefix()` / `SORT_DESC` | `var/Typecho/Db.php:146` 等均存在 | — |
| `Typecho_Cookie::get/set`、`Typecho_Widget::widget('Widget_User')`、`Helper::options()->plugin('VOID')`（`var/Widget/Options.php:314`）、`pluginUrl()`、`index()` | 均存在 | — |
| `Typecho_Widget_Helper_Form_Element_Text` 配置项 | 构造签名 `(?string $name, ?array $options, $value, ?string $label, ?string $description)`；插件调用 `('parseImgLimit', NULL, '10', label, desc)` 完全匹配 | — |
| `Markdown::convert(string): string`（`ParseImg.php` 用） | `var/Utils/Markdown.php:20` 静态方法 | — |
| `Typecho_Common::stripTags`（`Action.php::vote_show` 用） | `var/Typecho/Common.php:434` | — |
| `Widget::on(bool)`（`VOID_Action::action` 用） | `var/Typecho/Widget.php:257` | — |
| `libs/simple_html_dom.php`（2346 行） | 无 `create_function`，无 `$var{数字}` 花括号取下标写法 | 常见 PHP 8 坑均未出现，基本可判定为 PHP 8 兼容的 1.9.x 版本 |
| `libs/IP.php`（17monipdb.dat 二进制库） | IPv6 时 `gethostbyname` 返回原值 → `explode('.')` 不足 4 段 → 返回 `'N/A'`（这正是最新提交 `2e2e6dd` 修过的逻辑）；字符串下标访问均为 `[]` 写法 | 无 PHP 8 致命问题 |

### 坏掉 / 失效（需要改）

#### 1. `Action.php::widgetById()` —— 1.3.0 上必定 fatal（最关键）
- **位置**：`VOID-Plugin/Action.php` 约 20–40 行。
- **原因**：`new $className(Typecho_Request::getInstance(), Typecho_Widget_Helper_Empty::getInstance())`。1.3.0 的 `\Typecho\Widget::__construct` 签名是 `__construct(WidgetRequest $request, WidgetResponse $response, $params = null)`，其中 `WidgetRequest` = `\Typecho\Widget\Request`、`WidgetResponse` = `\Typecho\Widget\Response`（两个独立包装类）。而 `\Typecho\Request` 与 `\Typecho\Widget\Request` 是两个互不相干的类，`EmptyClass` 也不是 `\Typecho\Widget\Response` 的子类 → 传入即 **TypeError**。这很可能自 1.2 命名空间重构时就已坏掉（插件最后一次提交只修了 IP 问题，未碰这里）。
- **影响范围**：仅 `vote_show()`（后台"互动"面板的数据接口）用到 `widgetById()`；点赞/投票本身（`vote_excute`）不走这里，所以前台点赞不受影响。
- **拟改法（待实施时验证）**：按 1.3.0 核心的既定写法改用 `allocWithAlias`：
  - 文章：`\Widget\Contents\From::allocWithAlias((string)$cid, ['cid' => $cid])`（核心 `Archive.php:1710`、`Base\Comments.php:388` 就是这么加载父文章的）；
  - 评论：没有 `Widget\Comments\From` 这个类，需实施时确认用 `\Widget\Comments\Archive::allocWithAlias` 加 `coid` 参数是否可行，或改走 Db 直查 + 手工拼 permalink。

#### 2. `Widget_Comments_Admin->callIp` 钩子已死 —— 评论属地功能静默丢失
- **原因**：1.3.0 的 `var/Widget/Comments/Admin.php` 全文件无 `callIp` 调用点；后台模板 `admin/manage-comments.php:134-135` 直接输出 `$comments->ip()`，没有任何插件钩子。插件注册的 `commentLocation()` 永远不会被调用。
- **影响**：不 fatal，只是后台评论列表不再显示 IP 属地。
- **拟改法**：删掉这行注册并在文档里注明功能缺失（模板无法从插件 hook，无法"修"回来）；或保留注册（无害但无用）。建议删除 + 注明。

#### 3. `Action.php::vote_excute()` —— `count(null)` 的 PHP 8 TypeError（旧 bug，潜伏）
- **位置**：`vote_excute()` 内查重 IP 的 try/catch 之后。
- **原因**：若 `fetchAll` 抛 `Typecho_Db_Query_Exception`，`$rows` 保持 `null`，catch 里只 echo 了 500 JSON，未 return，继续执行到 `count($rows)` → PHP 8 下 TypeError。只有 votes 表查询失败时才触发。
- **拟改法**：catch 内 echo 后直接 `return`（或 exit）。

#### 4. `Plugin.php::activate()` —— `strpos($adapterName, 'mysql') < 0` 是死代码（旧 bug）
- **原因**：`strpos` 返回 `false` 或 `0`，`false < 0` 与 `0 < 0` 在 PHP 8 里都为 false，检查永不触发。插件自称"只支持 MySQL"，但实际无法拦截非 MySQL；SQLite 上激活会在 `SHOW COLUMNS` 处抛错（由 `queryAndCatch` 转为 `Typecho_Plugin_Exception`），属于"按设计失败"，不是 1.3.0 新问题。
- **拟改法**：改为 `strpos($adapterName, 'mysql') === false` 才抛错（顺手修，改动一行）。

#### 5. 两个小防御（可选，实施时顺手做）
- `libs/WordCount.php::wordCountByCid()`：`fetchRow` 返回 null（cid 不存在）时 `$row['text']` 会报 PHP 8 警告，加一行判空。
- `libs/ParseImg.php::parse()`：空文章时 `str_get_html` 可能返回 false，`$doc->find()` 会 fatal，加判空。

---

## 四、未完成的工作（需要批准后才能做）

1. **打补丁**：按第三节实施 1–5 项（核心是第 1 项的 `widgetById` 重写，第 2 项删钩子），保持其余行为不变；原作者版权与 LICENSE 原样保留。
2. **静态检查**：`php -l` 全部插件文件。
3. **本地验证**：把插件装进本地测试站 `test-site/`（`usr/plugins/VOID/`）并启用，确认：无 PHP 报错；主题设置页警告消失；文章页点赞/浏览量/字数正常；`/action/void?` 投票接口返回 200；后台"互动"面板能拉到数据。
4. **本地验证的前提问题**：本地测试站是 **SQLite**（见主题 CHANGES.md），而本插件是 MySQL-only（`SHOW COLUMNS`/`SHOW TABLES`），在 SQLite 上激活会失败。本地验证需要先装一个 MySQL/MariaDB（本机目前没有 `mysql`/`mysqld`），或改用 Docker 起 MySQL 再装一套 Typecho 1.3.0 测试站。
5. **交付物**（批准后产出）：适配后插件目录 `VOID-Plugin/`（目标目录名：`usr/plugins/VOID/`，与主题检测的 `'VOID'` 键一致）、`VOID-Plugin-1.3.0-adapted.zip`、更新版 `PLUGIN-CHANGES.md`（逐文件改动 + 未测项）。

## 五、需要用户批准的事（请转达）

> 克隆下来的 VOID 插件源码被运行环境标记为"执行风险内容"，按规则我不能直接对它打补丁、安装或运行测试，除非你明确同意。审计本身已经做完，结论是：**插件 1.2 版只有两处在 1.3.0 上真正会坏——后台"互动"面板用的 `widgetById()` 会直接报致命错误，评论 IP 属地那个钩子在 1.3.0 里已经没人调用了；其余点赞、浏览量、字数、投票接口、图片解析在代码层面都能工作。**
>
> 同意我继续吗？同意的话我就按审计里的方案改好、在本地 MySQL 测试站上验证通过，再给你一份能直接拷到 `usr/plugins/VOID/` 的压缩包。
