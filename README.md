# 续聊前 · Codex Resume Check

[下载单文件工具](https://raw.githubusercontent.com/ymzhng/codex-resume-check/main/index.html) · 中文界面 · 离线运行 · MIT

A local, single-file Codex session estimator. Compare uncached input token scenarios before resuming a long conversation, then draft a handoff for a fresh one. No service, account, API key or install.

隔了一晚，旧对话很长。接着聊还是新开一条？这份小工具用你自己选中的一份本地 Codex 日志，估算下一次请求可能产生的未缓存输入量，并帮你写一张交接卡。

## 先试一次

1. 将仓库里的 [index.html](index.html) 下载到电脑。若看见源码，在文件页点下载原始文件，或将原始页面另存为 HTML。
2. 用近期版本的 Chrome 或 Safari 打开，先看内置虚构示例。无需运行命令。
3. 改动新增输入、启动量、单次预算，再看四个情景。切换会话时，可以填写下一步目标，复制交接卡或保存为 TXT。

## 使用自己的日志

在个人主目录的 `.codex/sessions/` 下，按日期找一条会话。若使用自定义 Codex 主目录，在对应的 `sessions` 下找。只选择本人有权读取的文件。支持 JSONL、NDJSON 和对应的 Zstandard 压缩文件。解码后限 512 MiB，超长单行会被跳过。压缩文件无法解码时，可以在本地先解压再选普通 JSONL。

识别 `token_usage_record`，兼容旧版 `event_msg / token_count`。同一份日志中有有效新版记录时优先采用新版。只纳入最后一条有效记录所属的线程。日志格式、缓存字段及会话存储方式可能随版本变化。

**请勿将原始会话、交接内容或个人路径提交到这个仓库或公开问题区。** 工具在页面内处理文件，无服务器、无遥测、无自动发送。交接卡只使用手填内容。常见敏感格式会被遮盖，仍需自行检查。

## 怎么理解数字

| 情景 | 计算方式 |
| --- | --- |
| 续聊，保留上次缓存量 | 上次输入 − 上次缓存命中量 ＋ 新增输入 |
| 续聊，类似停顿 | 用可比样本缓存命中率的中位数估算未命中量，再加新增输入 |
| 续聊，缓存全部失效 | 上次输入 ＋ 新增输入 |
| 新开，携带交接卡 | 自设启动量 ＋ 新增输入 |

相似停顿按不足 15 分钟、15 分钟至不足 2 小时、2 小时至不足 8 小时、8 小时以上分组。仅统计相同模型、两次输入量都至少为最新输入量一半的相邻请求，至少 3 个样本才展示估算。

示例中，上次输入为 96,000，命中 93,120，新增 350，启动量设为 12,000。沿用上次缓存量时估算为 3,230，缓存全部失效为 96,350，新开为 12,350。

这些是首个请求的情景估算。工具无法探测服务器缓存，也不预测实际账单、积分或额度重置。输出、后续工具调用、压缩、模型切换和重新读文件都可能影响实际使用量。预算只作提醒。项目与 OpenAI 无官方关联。

## 开发验证

使用 Node.js 22.15 或更新版本、本机 Chrome 和 Playwright。以下命令仅供开发者验证，日常使用直接打开 HTML 即可。

```sh
npm install --no-save --package-lock=false playwright
node test.cjs
```

测试在离线浏览器中用内存构造的虚拟记录，覆盖去重、线程选择、压缩解码、输入校验、敏感信息遮盖和交接卡导出。测试不会读取你的 Codex 目录。

## License

本项目以 [MIT](LICENSE) 发布。内嵌的 [fzstd 0.1.1](https://github.com/101arrowz/fzstd) 采用 MIT 许可，版权归 Arjun Barrett，声明保留在 HTML 源码中。
