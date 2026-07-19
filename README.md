# feishu-docs Skill

Claude Code Skill: 飞书云端文档通用管理

基于 [larksuite/cli](https://github.com/larksuite/cli) 官方工具，覆盖 docx/sheet/bitable/slides/mindnote/file/folder 全部文件类型的创建、读取、更新、删除、备份、恢复。

## 安装

```bash
cp SKILL.md ~/.claude/skills/feishu-docs/SKILL.md
```

## 前置依赖

- Node.js (larksuite/cli 运行环境)
- 飞书应用凭证 (FEISHU_APP_ID / FEISHU_APP_SECRET)

## 使用

在 Claude Code 对话中输入 `/feishu-docs` 或提及飞书文档相关关键词自动激活。

## 功能

| 流程 | 说明 |
|------|------|
| 创建文档 | Markdown->docx, CSV->bitable, XLSX->sheet 等 |
| 读取导出 | 导出为 markdown/pdf/txt |
| 更新文档 | 10种编辑模式 (overwrite/append/replace/block_*) |
| 删除文档 | 安全删除（备份+确认+快照） |
| 复制移动 | 跨文件夹/跨空间操作 |
| 批量操作 | 安全限制的批量处理 |
| 紧急恢复 | 决策树引导的恢复流程 |

## 安全

- 高风险操作前强制备份
- 凭证只用环境变量
- 删除操作需二次确认
- --as user 权限分离
