---
name: feishu-docs
description: 飞书云端文档通用管理 — 创建/读取/更新/删除/备份/恢复 docx/sheet/bitable 等所有文件类型。基于 @larksuite/cli 官方工具。
---

# 飞书文档管理 Skill

## 触发条件

用户提到以下任一关键词时激活：
- 飞书文档、发布到飞书、同步到飞书、lark-cli、feishu doc
- 创建/更新/删除/复制/移动/导出/导入 飞书文档
- 飞书 wiki、docx、sheet、bitable、多维表格、电子表格、幻灯片
- 文档备份、文档恢复、回滚、误操作恢复
- 飞书文档权限

## 前置检查

执行任何操作前，逐项确认：

- [ ] CLI 可用：`npx @larksuite/cli@latest --help`
- [ ] 环境变量已设置：`LARK_APP_ID` / `LARK_APP_SECRET`（larksuite/cli 标准变量），兼容 `FEISHU_APP_ID` / `FEISHU_APP_SECRET`
- [ ] OAuth 已登录：`npx @larksuite/cli@latest auth status`
- [ ] 若未登录，引导执行：`npx @larksuite/cli@latest auth login --domain docs,drive,wiki`

## 安全铁律

以下规则**不可跳过，违者必须纠正**：

1. **写操作前必须备份**：overwrite / delete / move / block_delete 前导出当前内容到 `backups/` 目录
2. **凭证不入代码**：App Secret 只用环境变量或 macOS Keychain，禁止在脚本/代码中硬编码
3. **身份区分**：权限操作和写操作用 `--as user`（用户身份），只读查询用 bot token
4. **删除前双重确认**：所有 `+delete` 操作默认要求用户显式确认
5. **永久删除前三重确认**：`--permanent` 需备份验证 + 用户确认 + 展示不可恢复警告

## 操作流程

### 流程 1：创建文档

触发：新建、发布、导入文件到飞书

**Step 1 — 确认文件类型和内容来源：**

| 场景 | 命令模板 |
|------|----------|
| Markdown 内容 -> docx | `npx @larksuite/cli@latest docs +create --doc-format markdown --title "{title}" --content "$(cat {file.md})"` |
| 空白文档 | `npx @larksuite/cli@latest docs +create --doc-format empty --title "{title}"` |
| CSV -> bitable | `npx @larksuite/cli@latest drive +import --file {data.csv} --type bitable` |
| XLSX -> sheet | `npx @larksuite/cli@latest drive +import --file {data.xlsx} --type sheet` |
| PPTX -> slides | `npx @larksuite/cli@latest drive +import --file {deck.pptx} --type slides` |
| 新建文件夹 | `npx @larksuite/cli@latest drive +create-folder --name "{name}" --folder-token {parent}` |
| 上传任意文件 | `npx @larksuite/cli@latest drive +upload --file {path} --folder-token {parent}` |

**Step 2 — 确认目标位置：**
- Wiki 子节点：`--parent-token {wiki_node_token}`
- 指定文件夹：`--parent-token {folder_token}` 或 `--folder-token {folder}`
- 个人空间：不指定 parent

**Step 3 — 执行并记录新文档 token，验证可访问。**

### 流程 2：读取/导出文档

触发：查看、搜索、导出飞书文档内容

**读取：**

| 需求 | 命令模板 |
|------|----------|
| 查看 docx 内容 | `npx @larksuite/cli@latest docs +fetch --doc {token} --doc-format markdown` |
| 查看 docx 大纲 | `npx @larksuite/cli@latest docs +fetch --doc {token} --scope outline --max-depth 3` |
| 读取 sheet 单元格 | `npx @larksuite/cli@latest sheets +cells-get --range "{A1:C10}" --spreadsheet-token {token}` |
| 列出 bitable 表 | `npx @larksuite/cli@latest base +table-list --base-token {token}` |
| 列出 bitable 记录 | `npx @larksuite/cli@latest base +record-list --table-id {table_id}` |
| 搜索所有文档 | `npx @larksuite/cli@latest drive +search --query "{关键词}" --doc-types docx,sheet,bitable` |
| 查看 Wiki 结构 | `npx @larksuite/cli@latest wiki +node-list --space {space_id}` |

**导出：**

| 需求 | 命令模板 |
|------|----------|
| docx -> markdown | `npx @larksuite/cli@latest drive +export --token {token} --doc-type docx --file-extension markdown` |
| docx -> pdf | `npx @larksuite/cli@latest drive +export --token {token} --doc-type docx --file-extension pdf` |
| sheet -> xlsx | `npx @larksuite/cli@latest sheets +workbook-export --url {url} --file-extension xlsx --output-path {./out.xlsx}` |
| sheet -> csv(单表) | `npx @larksuite/cli@latest sheets +workbook-export --url {url} --sheet-id {id} --file-extension csv --output-path {./out.csv}` |
| bitable -> xlsx | `npx @larksuite/cli@latest drive +export --token {token} --doc-type bitable --file-extension xlsx` |
| bitable -> csv(单表) | `npx @larksuite/cli@latest drive +export --token {token} --doc-type bitable --file-extension csv --sub-id {table_id}` |
| slides -> pdf/pptx | `npx @larksuite/cli@latest drive +export --token {token} --doc-type slides --file-extension {pdf\|pptx}` |

> 此流程为只读操作，无需备份或安全确认。

### 流程 3：更新文档

触发：更新、同步、修改飞书文档内容

**Step 1 — 确认目标文档 token 和更新内容。**

**Step 2 — 强制备份（overwrite / block_delete / block_replace 模式）：**
```bash
mkdir -p "backups/$(date +%Y%m%d_%H%M%S)"
npx @larksuite/cli@latest docs +fetch --doc {token} --doc-format markdown > backups/{timestamp}/pre-update.md
```

**Step 3 — 引导选择更新模式：**

| 模式 | 风险 | 命令模板 |
|------|------|----------|
| 全量覆盖 overwrite | 高 | `npx @larksuite/cli@latest docs +update --doc {token} --command overwrite --doc-format markdown --content "$(cat {file})"` |
| 末尾追加 append | 低 | `npx @larksuite/cli@latest docs +update --doc {token} --command append --doc-format markdown --content "{content}"` |
| 文本替换 str_replace | 低 | `npx @larksuite/cli@latest docs +update --doc {token} --command str_replace --pattern "{old}" --content "{new}"` |
| 块后插入 block_insert_after | 低 | `npx @larksuite/cli@latest docs +update --doc {token} --command block_insert_after --block-id {blk_id} --content "{xml}"` |
| 复制块并插入 block_copy_insert_after | 低 | `npx @larksuite/cli@latest docs +update --doc {token} --command block_copy_insert_after --block-id {anchor} --src-block-ids "{id1,id2}"` |
| 替换块 block_replace | 中 | `npx @larksuite/cli@latest docs +update --doc {token} --command block_replace --block-id {blk_id} --content "{xml}"` |
| 删除块 block_delete | 高 | `npx @larksuite/cli@latest docs +update --doc {token} --command block_delete --block-id "{id1,id2}"` |
| 移动块 block_move_after | 中 | `npx @larksuite/cli@latest docs +update --doc {token} --command block_move_after --block-id {blk_id} --target-block-id {anchor}` |
| 复杂重组 | 高 | 先 `block_insert_after` 后 `block_delete`（两步安全模式） |

**Sheet 写入：**
- 单元格写入：`npx @larksuite/cli@latest sheets +cells-set --range "{A1}" --values '[["值"]]' --spreadsheet-token {token}`
- CSV 粘贴：`npx @larksuite/cli@latest sheets +csv-put --csv "$(cat {data.csv})" --start-cell A1 --spreadsheet-token {token}`

**Bitable 写入：**
- Upsert：`npx @larksuite/cli@latest base +record-upsert --table-id {id} --records '[...]'`
- 批量更新：`npx @larksuite/cli@latest base +record-batch-update --table-id {id} --records '[...]'`

**Step 4 — 验证结果。** 用 `+fetch` 或 `+cells-get` 确认更新生效。

### 流程 4：删除文档

触发：删除、移除飞书文档

**强制步骤（不可跳过）：**

**Step 1 — 获取文档信息**，展示标题、类型、token 给用户确认。

**Step 2 — 强制备份（不可跳过）：**
```bash
BACKUP_DIR="backups/pre-delete-$(date +%Y%m%d_%H%M%S)"
mkdir -p "$BACKUP_DIR"
npx @larksuite/cli@latest docs +fetch --doc {token} --doc-format markdown > "$BACKUP_DIR/content.md"
echo "{token}" > "$BACKUP_DIR/metadata.txt"
```

**Step 3 — 确认删除模式：**
- 移到回收站（可恢复）：`npx @larksuite/cli@latest drive +delete --file-token {token} --type {docx|sheet|bitable|file|folder} --yes`
- 永久删除（不可恢复！）：需三重确认 + `--permanent` 标志

**Step 4 — 记录审计日志：**
```
[TIMESTAMP] DELETE | doc={token} | type={type} | backup={BACKUP_DIR} | result=OK
```

### 流程 5：复制/移动文档

触发：复制、移动飞书文档或 Wiki 节点

**复制：**
```bash
# 复制文档
npx @larksuite/cli@latest drive files copy --file-token {token} --type {docx|sheet|file} --folder-token {target}

# 复制 Wiki 节点
npx @larksuite/cli@latest wiki +node-copy --node-token {token} --target-space-id {space_id}

# 复制 bitable
npx @larksuite/cli@latest base +base-copy --source-token {token} --name "{副本名}"
```

**移动：**
```bash
# 移动文件
npx @larksuite/cli@latest drive +move --file-token {token} --folder-token {target} --type {docx|sheet|bitable|file|folder}

# Wiki -> Drive
npx @larksuite/cli@latest wiki +move-to-drive --node-token {token} --folder-token {target}

# Drive -> Wiki
npx @larksuite/cli@latest wiki +move --obj-token {token} --obj-type docx --target-space-id {space_id}

# Wiki 内部移动
npx @larksuite/cli@latest wiki +move --node-token {token} --target-parent-token {parent_token}
```

> 移动操作前建议备份目标位置信息，移动不丢数据但可能放错位置。

### 流程 6：批量操作

触发：批量发布、批量备份、批量删除、批量导出

**安全限制：**
- 单批最多 10 个文档
- 逐个执行，非并行
- 失败即停（`set -e`）
- 操作间隔 `sleep 1` 避免频率限制

**执行模板：**
```bash
tokens=("{token1}" "{token2}" "{token3}")
total=${#tokens[@]}
i=0
for token in "${tokens[@]}"; do
  echo "[$((++i))/${total}] 处理: $token"
  # 执行具体操作命令
  sleep 1
done
echo "完成: 成功 $i, 共 ${total}"
```

**批量前必须：**
- [ ] 列表已向用户展示并获确认
- [ ] 删除/覆盖操作已逐项备份
- [ ] 用户了解限速策略（sleep 1 间隔）

### 流程 7：紧急恢复

触发：恢复、回滚、误操作恢复

**决策树（按优先级尝试）：**

**误覆盖：**
1. 网页端恢复（最快）：引导用户在浏览器操作历史记录
2. CLI 版本回滚：
   ```bash
   npx @larksuite/cli@latest docs +history-list --doc {token}  # 查看版本
   npx @larksuite/cli@latest docs +history-revert --doc {token} --revision-id {id} --as user --yes
   ```
   或通过 Drive：
   ```bash
   npx @larksuite/cli@latest drive +version-history --file-token {token}
   npx @larksuite/cli@latest drive +version-revert --file-token {token} --version {id} --as user --yes
   ```
3. 本地备份恢复：查找 `backups/` 目录中的 pre-update 导出
4. Git 源文件恢复：从 git 重新发布原始 markdown 内容

**误删除（回收站）：**
- 网页端飞书回收站恢复（最快，30秒内）

**误永久删除：**
1. 本地备份恢复：`backups/pre-delete-*/` 重新创建
2. 无备份：联系飞书客服

**误移动：**
- CLI 移回：`npx @larksuite/cli@latest drive +move --file-token {token} --folder-token {原位置} --type {type}`

**恢复后验证：**
- [ ] 内容完整性确认（对比备份）
- [ ] 权限正常（协作者可访问）
- [ ] 位置正确

## 安全检查清单

**发布/更新前：**
- [ ] 备份已完成（overwrite 模式）
- [ ] 目标文档 token 已确认
- [ ] 用户已确认操作模式和范围

**删除前：**
- [ ] 文档信息已展示并获用户确认
- [ ] 导出备份已完成到 `backups/` 目录
- [ ] 删除模式已选择（回收站 vs 永久）
- [ ] 永久删除时已二次确认

**批量操作前：**
- [ ] 文档列表已审核确认
- [ ] 每项操作类型已标注
- [ ] 删除/覆盖项已逐项备份
- [ ] 限速策略（sleep 1）已说明

## 参考命令速查

```bash
# 创建 docx
npx @larksuite/cli@latest docs +create --doc-format markdown --title "{t}" --content "$(cat {f})"

# 读取 docx
npx @larksuite/cli@latest docs +fetch --doc {token} --doc-format markdown

# 更新 docx（8种模式）
npx @larksuite/cli@latest docs +update --doc {token} --command {overwrite|append|str_replace|block_insert_after|block_copy_insert_after|block_replace|block_delete|block_move_after}

# 导出
npx @larksuite/cli@latest drive +export --token {token} --doc-type {type} --file-extension {pdf|markdown|xlsx|csv}

# 导入
npx @larksuite/cli@latest drive +import --file {path} --type {docx|sheet|bitable|slides}

# 删除
npx @larksuite/cli@latest drive +delete --file-token {token} --type {type} --yes [--permanent]

# 版本管理
npx @larksuite/cli@latest docs +history-list --doc {token}
npx @larksuite/cli@latest docs +history-revert --doc {token} --revision-id {id} --as user --yes
npx @larksuite/cli@latest drive +version-history --file-token {token}
npx @larksuite/cli@latest drive +version-revert --file-token {token} --version {id} --as user --yes

# 搜索
npx @larksuite/cli@latest drive +search --query "{关键词}" --doc-types docx,sheet,bitable

# 权限
npx @larksuite/cli@latest drive +member-add --token {token} --member-type openid --member-id {id} --perm {view|edit|full_access}
npx @larksuite/cli@latest drive +member-add --token {token} --type docx --member-type appid --member-id {app_id} --perm full_access --as user --yes

# 复制/移动
npx @larksuite/cli@latest drive files copy --file-token {token} --type {type}
npx @larksuite/cli@latest drive +move --file-token {token} --folder-token {target} --type {type}

# Sheet 操作
npx @larksuite/cli@latest sheets +cells-get --range "{A1:C10}" --spreadsheet-token {token}
npx @larksuite/cli@latest sheets +cells-set --range "{A1}" --values '[["值"]]' --spreadsheet-token {token}
npx @larksuite/cli@latest sheets +csv-put --csv "$(cat {f})" --start-cell A1 --spreadsheet-token {token}

# Bitable 操作
npx @larksuite/cli@latest base +record-list --table-id {id}
npx @larksuite/cli@latest base +record-upsert --table-id {id} --records '[...]'
npx @larksuite/cli@latest base +data-query --table-id {id} --query '{...}'

# Wiki
npx @larksuite/cli@latest wiki +node-list --space {id}
npx @larksuite/cli@latest wiki +node-create --space-id {id} --title "{t}" --content "{c}"
```

## 关键标识
<!-- 敏感信息已移除 -->

| 项目 | 值 |
|------|-----|
| Wiki 节点 | `Bds1wqc3QiiC3Zk8Mh4cy65xnof` |
| Space ID | `7590246970275400668` |
| Doc Token（示例） | `Gm77dW8Qyot8y4xFDV0cRSYknZb` |

## 审计日志

每次写操作记录到 `audit/publish.log`：
```
[TIMESTAMP] {ACTION} | doc={token} | type={type} | backup={dir} | result={OK|FAIL}
```

## 外部参考

- 完整方案：`/Users/xfpan/claude/feishu-docs/方案设计/飞书文档管理-完整方案.md`
- 能力矩阵：`/Users/xfpan/claude/feishu-docs/方案设计/飞书文档管理-能力矩阵.md`
- 恢复方案：`/Users/xfpan/claude/feishu-docs/操作手册/飞书文档恢复方案.md`
- 使用手册：`/Users/xfpan/claude/feishu-docs/操作手册/飞书CLI-使用手册.md`
