# Typecho 1.3.0 + VOID（适配版）

个人博客 fx7.top 从 Typecho 1.1 升级到 1.3.0 的适配成果：VOID 主题、VOID 插件，以及旧站 6 个插件的 1.3.0 适配。已在测试服务器上验证通过（Typecho 1.3.0 + PHP 8.3 + MySQL 8.0）。

## 目录

| 目录 / 文件 | 说明 |
| --- | --- |
| `VOID/` | VOID 主题 3.5.1（上游 commit `a70bbc9`）适配 1.3.0，见 `CHANGES.md` |
| `VOID-Plugin/` | VOID 插件 1.2 适配 1.3.0，见 `PLUGIN-CHANGES.md`、`PLUGIN-AUDIT.md` |
| `old-plugins-adapted/` | 旧站 6 个插件的 1.3.0 适配：CommentFilter、CommentToMail、WeTypecho、MenuTree、Meting、DPlayer，各自见 `CHANGES-*.md` |
| `UPGRADE.md` | 1.1 → 1.3.0 升级流程与注意事项 |
| `CHANGES.md` | 主题改动记录 |
| `PLUGIN-CHANGES.md` / `PLUGIN-AUDIT.md` | VOID 插件改动记录与审计 |

## 注意：本仓库只有代码和文档

GitHub 推送限制，本仓库不含二进制文件。直接克隆下来还跑不起来，需要从上游原版补回以下文件：

- `VOID/screenshot.png`（主题截图）
- `VOID/assets/libs/owo/biaoqing/` 下的表情图片（`.png`）
- `VOID-Plugin/libs/17monipdb.dat`（IP 地址库，约 8.3 MB；评论 IP 归属功能已在适配中移除，该文件目前未被使用）

另有两份打包好的 zip（主题与插件）未收入仓库，需要时本地重新打包。

## 部署

1. 把 `VOID/` 复制到 Typecho 的 `usr/themes/`，把 `VOID-Plugin/` 和 `old-plugins-adapted/` 下的插件分别复制到 `usr/plugins/`。
2. 升级数据库前，先按 `UPGRADE.md` 备份并执行 1.1 → 1.3 的预处理（加宽评论表字段等）。
3. 在后台启用 VOID 主题和需要的插件；插件配置会保留数据库里已有的设置。

## 来源

- VOID 主题：[AlanDecode/Typecho-Theme-VOID](https://github.com/AlanDecode/Typecho-Theme-VOID) 3.5.1
- Typecho：[typecho/typecho](https://github.com/typecho/typecho) 1.3.0
- 其余 6 个插件来自旧站 1.1 时代的自有安装，原作者信息见各插件文件头。
