# 回滚方案

## 1. 回滚触发条件

出现以下任一情况，应回滚本次变更：

- 关键质量检查失败。
- 写入后发现主笔记或 GitBook 文件损坏。
- 合并内容与原文冲突且未正确进入待审区。
- 未能生成完整备份。
- 输入处理失败但已发生部分写入。
- 版本清单与实际文件不一致。

## 2. 回滚步骤

1. 读取本次运行的 `MANIFEST.md`，确定备份目录。
2. 从 `backups/YYYYMMDD_HHMMSS/` 恢复以下文件：
   - `深度学习 & 计算机视觉.md`
   - `gitbook/` 目录
   - `CHANGELOG.md`
   - `PENDING_REVIEW.md`
   - `ERROR_LOG.md`
3. 检查恢复后的文件哈希是否与 `MANIFEST.md` 一致。
4. 将 `inbox/processed/YYYY-MM-DD/` 中本次输入移回 `inbox/` 或 `inbox/quarantine/YYYY-MM-DD/`。
5. 在 `ERROR_LOG.md` 追加回滚记录。
6. 在 `CHANGELOG.md` 追加“回滚”条目，注明原因与备份目录。
7. 释放运行锁。

## 3. 回滚原则

- 回滚不改变原始输入内容。
- 回滚记录不可删除。
- 回滚后不得自动重试同一批输入，需人工确认原因。
