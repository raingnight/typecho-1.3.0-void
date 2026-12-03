# CommentToMail 2.3.3 适配 Typecho 1.3.0 — 改动记录

> 基础：旧站 `/home/docker/lnmp/html/usr/plugins/CommentToMail/` 原样复制，版本 2.3.3 保持不变；
> `.git` 目录与旧缓存文件 `cache/W5ELn1p` 未复制。目标：Typecho 1.3.0 + PHP 8.3。
> Fang 于 2026-12-03 11:00 明确批准迁移两个插件。
> 旧站配置已随数据库导入测试站（`plugin:CommentToMail`，JSON 转换后，SMTP 为 smtp.qq.com:465/SSL），
> 激活时保留原配置，不覆盖。

## 审计结果（对照 `typecho-1.3.0` 源码）

| 检查项 | 结论 |
|---|---|
| `Widget_Feedback->finishComment` 与 `Widget_Comments_Edit->finishComment` | 均存在，`call('finishComment', $this)`；Feedback 挂件在插入评论后会把行数据 push 进自身，`parseComment()` 用到的 `cid/coid/created/author/authorId/ownerId/mail/ip/text/status/parent/title/permalink` 均可取（`title`/`permalink` 来自 `Widget\Base\Comments` 的魔术方法） |
| `Helper::addAction/addPanel/removeAction/removePanel` | 签名与插件调用一致 |
| `Widget_Users_Author` / `Widget_Archive@404` / `simpleLogin` / `Widget_Notice` / `Widget_Interface_Do` / `Typecho_Common::randString/url` / `Typecho_Date` / `Typecho_Db` | 均存在或有别名 |
| `lib/class.phpmailer.php`（PHPMailer 5.2.7） | 见改动 1 |
| `lib/class.smtp.php` | 见改动 2 |
| `Plugin.php::socket()` 自请求 | 见改动 3 |

## 改动（5 处）

1. **`lib/class.smtp.php:565`（发信路径上必定 fatal）**：`data()` 方法里
   `while (list(, $line_out) = @each($lines_out))`，`each()` 在 PHP 8.0 已移除，
   走 SMTP 发信时必定报 `Call to undefined function each()`。改为
   `foreach ($lines_out as $line_out)`，语义相同（按顺序遍历）。
2. **`lib/class.phpmailer.php:2175`（潜在 fatal）**：`encodeFile()` 里
   `$magic_quotes = get_magic_quotes_runtime();`，该函数在 PHP 8.0 已移除。
   magic quotes 自 PHP 5.4 起恒为 false，改为 `$magic_quotes = false;`。
   `encodeFile()` 只在邮件带附件或内嵌图片时调用，当前模板无图片，属防御性修复。
3. **`Plugin.php::socket()`（测试站上必定失败）**：旧代码写死端口 80/443，忽略 URL 里的
   端口；测试站用 18080，自请求会打到 80 端口（另一台 Go 博客程序），邮件动作永远
   跑不到。改为 URL 里有端口时用 URL 的端口。标准端口的线上站行为不变。

4. **`Action.php::testMail()`（测试发信必定 500，2026-12-03 修复）**：`$this->_email`
   从未初始化（`private $_email;` 即 null），随后直接 `$this->_email->from = ...` 等
   7 处赋值。PHP 7.4 下给 null 赋值属性只警告并自动生成 stdClass；PHP 8.0+ 改为直接
   抛 `Error: Attempt to assign property "from" on null`（已在容器 PHP 8.3.37 上复现验证）。
   Fang 于 2026-12-03 14:05:56 在控制台点「发送邮件」，POST
   `/index.php/action/comment-to-mail` 返回 HTTP 500（1373 字节），`mailer_log.txt`
   无任何测试发信记录（异常发生在 `sendMail()` 之前）。修复：在 `testMail()` 中
   `$this->init()` 之后加一行 `$this->_email = new stdClass();`（1 行）。
   真实评论走的 `process()` 不受影响（`_email` 来自 `unserialize()` 的对象）。
5. **`page/console.php` 控制台页布局（2026-12-03 修复）**：控制台页在 1.3.0 下
   「缩到了左边」。根因是 1.1 时代的浮动栅格模板与 1.3.0 的 flex 栅格不兼容：
   `.row` 在 1.3.0 是 `display:flex`，旧模板里包着表单的
   `<div class="typecho-edit-theme">` 没有任何 `col-*` 类，作为 flex 子项按内容
   收缩（shrink-to-fit），里面的 `col-9` 又是块级子元素（`flex:0 0 75%` 不生效，
   只剩 `max-width:75%`），整个表单就缩成窄条贴在左边；模板编辑页同理，两列
   （编辑区 + 文件列表）也无法并排。修复：按 1.3.0 核心 `admin/theme-editor.php`
   的同款结构改写——去掉 `typecho-edit-theme` 包裹层，表单列与文件列表列改为
   `.row` 的直接子项；模板编辑页把 `typecho-edit-theme` 类移到 `.row` 本身上
   （这样 textarea 500px 高与文件列表样式仍生效），并把 `<div class="main">`
   改为核心同款 `<main class="main">`。只改结构与 class，不改任何逻辑与文案。

## 部署时补充（非代码改动）

- 插件包里原来没有 `log/` 目录，`mailLog()`（`log/mailer_log.txt`）与 `ban()`
  （`log/ban_*.list`）写日志需要它；部署时新建空 `log/` 目录。
- `cache/` 目录必须存在且可被 www-data（uid 33）写入，激活时会检查。
- 旧缓存文件 `cache/W5ELn1p`（旧站遗留的序列化评论）未复制。

## 未改动

邮件模板（`owner.html`/`guest.html`）、`Console.php`、
`Action.php` 的收发流程（除上面改动 4 的一行初始化外）、`parseComment()` 的异步自请求机制、配置表单。
PHPMailer 其余代码未动（5.2.7 在 PHP 8.3 上除上述两处外无已知的致命调用；
`each()` 全库仅此一处，`create_function`/花括号取下标均无）。

## 待验证项

- 后台“评论邮件提醒”控制台面板（需 Fang 登录后查看；注册已随激活完成）。
- `testMail` 测试发信：2026-12-03 修复了 PHP 8 下的 500（改动 4），并修复了容器无外网
  导致的 SMTP 连接失败（见下「服务器侧修复」）。修复后以管理员身份重新提交测试表单，
  `log/mailer_log.txt` 记录「向 1***qq.com 发送邮件成功！」，**测试发信已验证通过**。
  注意：修复前（11:05、11:13）两次真实评论触发的异步发信因容器无外网而失败，
  且异步路径不记日志（`$_isMailLog` 未同步的老问题），所以那封「[地震知识学习] 一文
  有新的评论」测试邮件从未发出——不是 SMTP 配置问题。

## 服务器侧修复（非插件代码，2026-12-03）

测试站容器 `typecho-web` 完全没有外网（DNS 解析失败、TCP 直连超时），原因是宿主机
iptables 里 Docker 的 MASQUERADE 规则全部丢失（空表；极可能是 12-02 配 firewalld
放行 18080 时 firewalld 重载冲掉了 Docker 的规则，Docker 不会自动补回）。
入站 18080 能通是靠 docker-proxy，与 iptables 无关。
修复：手动加回一条规则（不重启 Docker、不动任何容器）：
`iptables -t nat -A POSTROUTING -s 172.23.0.0/16 ! -o br-1608da036566 -j MASQUERADE`
加完后容器内 DNS（127.0.0.11 内嵌 DNS）与 smtp.qq.com:465 SSL 均通。
**注意**：这条规则是手动补的，下次 firewalld 重载或 Docker 重启后会再次丢失，
届时重加这条规则即可（或重启 Docker 让它重建全部规则）。
