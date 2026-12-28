# Issue #51 / #52 验证报告

- 验证日期：2026-12-28（Asia/Shanghai）
- 关联 PR：[#53](https://github.com/AISBench/autoeval-platform/pull/53)
- 服务器 A：`179.181.1.2`（真实 PostgreSQL + MinIO/S3）
- 分支：`fix/issues-51-52`

![验证摘要](images/01-verification-summary.png)

## 1. 结论

- **Issue #51：** follow-up 报告读取与解析上限从 16 MB 提高到 64 MB，17 MB 以上的 Unified 输出、原始结果与合并报告对象均可正常解析/回读；超过 64 MB 仍拒绝。
- **Issue #52：** 短凭证（4 字符）出现在 `path`、`sha256`、`preview_sha256`、`digest` 等生成元数据时不再误报；长凭证（8 字符及以上）出现在实际证据正文时仍被拒绝。
- 服务器 A 上先在现有部署复现两个原始异常，再应用修复并重启后端服务；真实 PostgreSQL 与 S3 验证均通过，`/health/live` 与 `/health/ready` 正常。
- 验证使用独立临时 PostgreSQL 数据库与真实 S3 桶；验证后已清理临时数据库、测试对象与测试归档记录。

## 2. 问题与修复

| Issue | 根因 | 修复 |
| --- | --- | --- |
| #51 | DeepSWE follow-up 合并 70 + 43 个样本后超过 16 MB；`unified_outputs.parse_output()`、`read_raw_output()` 与 `catalog.datasets.read_manifest()` 固定 16 MB 限制。 | `MAX_UNIFIED_OUTPUT_BYTES = 64 MB` 用于读取/解析 Unified 输出；`MAX_MANIFEST_BYTES = 64 MB` 用于读取/校验 manifest；保留 SHA-256 校验与 64 MB 上限。 |
| #52 | `archive_native_bundle()` 对完整 JSON 做 `secret.encode() in raw` 子串检查；4 字符凭证容易命中生成的摘要或路径元数据，导致误报 `Credential found in native evidence`。 | 递归检查证据正文，跳过 `sha256` / `preview_sha256` / `digest` 纯摘要字段；长度小于 8 的短凭证跳过全文子串检查；长度 >= 8 仍检查实际证据正文。证据与分数不修改。 |

## 3. 自动化测试

- `uv run ruff check .`：通过
- `uv run pytest -q`：`357 passed, 54 skipped`
- 新增回归用例：
  - `tests/reporting/test_archive_limits.py`：17 MB 以上 `parse_output` / `read_raw_output` / `read_manifest` 可读取；超过 64 MB 或 SHA-256 不匹配仍拒绝。
  - `tests/planning/test_planning_observations.py`：短凭证出现在路径、摘要字段和元数据时不阻塞归档且证据原样保留；长凭证出现在摘要字段时不误报；长凭证出现在嵌套证据正文时仍拒绝。

## 4. 真实基础设施验证（修复前后对比）

服务器 A 当前部署代码上先运行验证脚本复现基线问题，再以最小补丁方式应用本次修复（保留该部署其他分支差异），随后在独立临时 PostgreSQL 数据库（`alembic upgrade head`，版本 `0055_target_versions`）与真实 S3 桶 `autoeval-pr11-6a9586b` 上重新运行。

| Issue | 修复前基线 | 修复后真实基础设施结果 |
| --- | --- | --- |
| #51 | 失败：`ValueError: Unified result exceeds 16 MB` | 通过：`parse_output` 解析 **17,825,970 B**；`read_raw_output` 读取 **17,825,792 B**；完整 `build_follow_up_report` 生成并回读 **17,825,990 B** 合并报告，`validity=complete`、`accuracy=100.0`、`expected_samples=1`。 |
| #52 | 失败：`ValueError: Credential found in native evidence` | 通过：4 字符凭证 `abcd` 在 `path` / `sha256` / `preview_sha256` / `digest` 中命中时 `archive_native_bundle` 成功写入并回读，证据 `files` 与输入完全一致；8 字符凭证 `abcdef12` 出现在正文时仍抛出 `Credential found in native evidence`，未写入归档记录。 |

验证输出：

```json
{
  "issue_51": {
    "status": "passed",
    "constants": {"MAX_UNIFIED_OUTPUT_BYTES": 67108864, "MAX_MANIFEST_BYTES": 67108864},
    "read_raw_output_bytes": 17825792,
    "parse_output_bytes": 17825970,
    "combined_report_bytes": 17825990,
    "validity": "complete",
    "accuracy": 100.0,
    "expected_samples": 1
  },
  "issue_52": {
    "status": "passed",
    "short_secret": "abcd",
    "short_secret_archive_succeeded": true,
    "short_secret_metadata_preserved": true,
    "long_secret_content_blocked": true
  }
}
```

## 5. 平台重启与健康检查

已重启服务器 A 平台后端容器：`api`、`planning`、`planning-execution`、`result`、`workflow`、`dispatcher`、`reconciler`、`io`、`probe`。

- `GET /health/live`：`{"status":"alive"}`
- `GET /health/ready`：`{"checks":{"database":"ready","temporal":"ready","storage":"ready"}}`
- API 启动日志无异常，服务已重新监听 8000 端口。

## 6. 证据文件

- [after_result.json](after_result.json)：修复后真实 PostgreSQL + S3 验证输出。
- [baseline_result.json](baseline_result.json)：修复前基线异常输出。
- [server_health.json](server_health.json)：重启后服务与健康检查结果。
- [report.html](report.html)：HTML 版本报告。

> 本次验证未执行真实模型调用，覆盖范围为报告大小上限、follow-up 报告构建回读、归档凭证检查与平台服务健康。
