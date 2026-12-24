# UploadCheck

针对**已确认存在的 Web 文件上传接口**，按「基础检测 → 绕过检测 → 深化检测」三阶段、单线程串行执行的 upload 安全检测技能（Skill）与命令行工具。

> ⚠️ **免责声明**
> 本项目仅用于**你拥有或已获得书面授权**的目标的安全测试、教育与研究。
> 未经授权对目标系统进行探测可能违反法律法规及平台条款，使用者需自行承担全部责任。
> 脚本只发送无害的 nonce 回显探针，不生成或投放任何攻击性 WebShell。

## 特性

- **不发现接口，只验证接口**：调用方需先确认上传接口地址与字段名，工具负责验证上传行为与过滤规则。
- **严格三阶段递进**：阶段 1 确认上传行为并形成基线；阶段 2 探测 4 类绕过；阶段 3 仅在满足前置条件时触发深化探测。
- **单线程串行**：逐条发送请求、单请求 15s 超时、连续 3 次网络失败熔断，不引入并发。
- **证据驱动判定**：响应先记为 `pending` 候选，只有经同源 GET 回读命中上传内容中的 nonce 才确认为成功。
- **同源门禁**：回读仅允许与检测地址严格同源，阻止跳转至其他私网/回环主机。
- **日志脱敏**：Cookie、Authorization 等认证信息不在日志中输出明文。

## 目录结构

```text
.
├── SKILL.md                     # Skill 主说明（流程与执行原则）
├── agents/
│   └── openai.yaml              # Skill 展示元数据
├── assets/
│   ├── icon-small.svg
│   └── icon-large.svg
├── references/
│   └── bypass-techniques.md     # 文件上传绕过技术速查表
├── scripts/
│   ├── payload_generator.py     # 按阶段生成探针载荷（不发请求）
│   ├── response_analyzer.py     # 响应证据打分与同源判定
│   └── uploadcheck_stage.py     # 单线程分阶段主检测脚本
├── requirements.txt
├── LICENSE
├── SECURITY.md
├── CONTRIBUTING.md
└── README.md
```

## 环境要求

- Python 3.8+
- 依赖：`requests`

```bash
pip install -r requirements.txt
```

## 快速开始

先在授权目标上确认上传接口与字段名，然后运行：

```bash
python scripts/uploadcheck_stage.py https://target.example.com/upload \
  --field file \
  --cookie "SESSION=..." \
  --ext php \
  --stage 1 \
  --verbose
```

只跑阶段 1 观察基线，确认上传行为正常后，再逐步放开到阶段 2 / 阶段 3。

### 参数说明

| 参数 | 说明 | 默认值 |
| --- | --- | --- |
| `target` | 上传接口 URL（位置参数，必填） | — |
| `--field` | 文件字段名 | `file` |
| `--cookie` | 登录态 Cookie | 无 |
| `--header "K: V"` | 附加请求头，可多次传入 | 无 |
| `--proxy` | 代理地址，如 `http://127.0.0.1:8080` | 无 |
| `--ext` | 阶段 2 主要探测的扩展名（`php`/`asp`/`jsp`/`py`/`pl`） | `php` |
| `--stage` | 只跑指定阶段（`1`/`2`/`3`） | 全流程 |
| `--timeout` | 单请求超时（秒） | `15` |
| `--oob-domain` | OOB 回调域，未配置则跳过 3C | 无 |
| `--verbose` | 输出详细判定 JSON | 关闭 |

## 检测流程

### 阶段 1：基础检测

1. 上传带唯一 nonce 的无害 `.txt` 探针。
2. 采集状态码、响应头、响应体，由 `response_analyzer.py` 判定成功/失败/候选。
3. 若响应暴露上传路径或文件名，进行同源 GET 回读，命中 nonce 才确认上传成功。
4. 记录成功响应特征作为后续阶段基线；阶段 1 无法确认时终止后续检测。

### 阶段 2：绕过检测

四个小阶段依次串行执行，每类命中并回读确认后即提前停止该类：

| 小阶段 | 内容 |
| --- | --- |
| 2A 扩展名变体 | `php5` / `phtml` / `pht` / `phar` / `php3` 等 |
| 2B 文件名变换 | 大小写、双写、`%00`、尾部点/空格、`::$DATA`、Unicode RTL、分号截断等 |
| 2C Content-Type 伪造 | 将 multipart 中的 MIME 改为 `image/png`、`image/gif`、`application/pdf` 等 |
| 2D 内容魔数 | `GIF89a`、PNG、JPEG、PDF 文件头 + 探针内容 |

### 阶段 3：深化检测（条件触发）

| 小阶段 | 触发条件 | 状态 |
| --- | --- | --- |
| 3A 路径穿越/参数注入 | 上传页或响应中确认存在附加字段（隐藏 `save_path` 等） | 已实现 |
| 3B PUT/WebDAV | `OPTIONS` 响应的 `Allow` 头包含 `PUT` | 已实现 |
| 3C OOB 带外验证 | 需显式配置 `--oob-domain` | 已实现发送，回调确认需人工在回调域侧核查 |
| 3D 二次渲染/竞态 | 需逐字节比较 | 默认保守跳过，留待人工确认 |

## 脚本说明

三个脚本也可单独使用（均不产生网络请求，主脚本除外）：

```bash
# 查看各阶段载荷生成结果
python scripts/payload_generator.py

# 响应分析器自检
python scripts/response_analyzer.py
```

- `payload_generator.py`：生成阶段 1 基础探针、阶段 2 四类绕过载荷、阶段 3 条件探测载荷；所有内容为无害探针。
- `response_analyzer.py`：对上传响应做结构化 JSON、关键词、路径泄露、状态码等分层打分，并判定同源/私网地址。
- `uploadcheck_stage.py`：串行发送请求、执行三阶段流程、回读验证并输出 JSON 摘要。

## 输出示例

检测结束时打印摘要：

```json
{
  "status": "done",
  "target": "https://target.example.com/upload",
  "field": "file",
  "baseline_success_marker": "/uploads/",
  "findings": [],
  "log": ["[10:00:00] == 阶段 1：基础检测（确认上传行为）=="]
}
```

## 已知限制

- 不负责发现上传接口及字段名，调用前需自行确认。
- 3C 的 OOB 实际命中需人工在回调域侧查看记录。
- 3D 二次渲染/竞态未自动化，默认跳过。
- 仅支持 `requests` 可发送的常规 HTTP 请求，不处理需要特殊签名或非标准协议的接口。

## 安全与合规

使用前请阅读 [SECURITY.md](SECURITY.md)。请仅在合法授权范围内使用，并对测试数据与日志妥善保管。

## 许可证

[MIT License](LICENSE)
