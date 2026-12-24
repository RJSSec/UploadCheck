# 贡献指南

感谢你考虑为 UploadCheck 做出贡献。

## 基本原则

1. **遵守授权边界**：新增检测能力必须保持无害探针原则，不引入真实 WebShell 或破坏性载荷。
2. **保持单线程串行**：不得引入线程池、异步并发或多连接并行。
3. **阶段递进**：新探测项需明确归属阶段与触发条件，不盲发、不越级。
4. **证据驱动**：结果判定保持 `pending` 候选与同源回读确认分离，不凭状态码或关键词直接判成功。

## 提交前检查

- 在授权靶场或本地环境中验证改动；
- 运行基础自检：

```bash
python scripts/payload_generator.py
python scripts/response_analyzer.py
```

- 确认未提交任何目标地址、Cookie、扫描日志等敏感信息；
- 更新相关文档（`README.md`、`SKILL.md`、`references/bypass-techniques.md`）。

## 提交信息

建议使用清晰的提交信息，例如：

```text
feat: 新增 xxx 绕过载荷
fix: 修复回读验证同源判断
docs: 补充阶段 3 使用说明
```

## 问题反馈

提交 Issue 时请说明：

- 复现环境与 Python 版本；
- 最小复现步骤；
- 预期行为与实际行为；
- 相关日志（请先脱敏）。
