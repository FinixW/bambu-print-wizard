# 拓竹打印参数向导 · Bambu Print Wizard

给 3D 打印新手用的对话式打印参数向导。回答几个问题，它会生成一份可以直接导入 **Bambu Studio** 的工艺预设，还会给出摆放方向和耗材建议。如果导入失败，也可以照着参数表手动填写。

> 非拓竹（Bambu Lab）官方工具。生成的参数是新手的起点，不是万能答案。受力件请留足安全余量，并在实际使用前测试。

**在线使用：** https://finixw.github.io/bambu-print-wizard/
**离线使用：** 下载 [`index.html`](index.html)，双击用浏览器打开即可。整个工具就这一个文件，断网也能用。

## 它能做什么

- **对话收集需求：** 依次问打印机、要打印什么、承重、使用环境、软硬、材质、支撑、颜色、看重外观还是强度、尺寸和喷嘴。每个回答都可以点「改」重新选。
- **按用途判断强度和摆放方向：** 比如挂钩要侧躺打印，让层线顺着受力方向走，而不是竖着打（那样一扯就沿层线断）。墙层数、填充率、顶底层数会按承重自动加强。
- **推荐耗材：** 按承重、高温（车内）、户外日晒、潮湿和机器有没有封闭机箱来推荐 PLA / PLA Tough+ / PETG HF / PETG-CF / ASA / PAHT-CF / TPU，并给出不合适材料的警告，以及打印板、烘干和喷嘴材质的提示。
- **生成 Bambu Studio 预设：** 输出一个工艺（process）用户预设 `.json`，继承对应机型和喷嘴的官方 Standard 预设，只改动需要改的参数。
- **手动对照表：** 列出每个参数在 Studio 里的位置、该填的值和原因。

### 支持的机型和喷嘴

A1 mini、A1、P1P、P1S、X1 / X1C / X1E、P2S、H2S、H2D、H2D Pro、H2C、X2D、A2L、H3C、P3C，喷嘴可选 0.2 / 0.4 / 0.6 / 0.8 mm。

预设名称对照的是 [Bambu Studio 官方配置库](https://github.com/bambulab/BambuStudio/tree/master/resources/profiles/BBL/process)。

## 导入 Bambu Studio

1. 先在 Studio 里添加对应的打印机，**喷嘴直径要和向导里选的一致**。
2. 菜单「文件 › 导入 › 导入配置…」，选择下载的 `.json` 文件。
3. 在左侧「工艺」下拉框的用户预设里，选择名字以「向导」开头的那份预设。
4. 按向导给出的说明选耗材、转好摆放方向，然后切片，检查预览后再打印。

摆放方向没法写进预设文件，需要在 Studio 里手动调整（选中模型按 `F` 键，或者用旋转工具 `R`）。

## 可选：接入 AI 模型

不接 AI 也能完整使用，所有打印参数都由内置规则计算。接入 AI 后，它只负责：

- 读懂一句话描述（例如「挂电钻的挂钩，大约 3 公斤」），自动填好能判断的问题；
- 把随口打字的回答对应到选项上；
- 回答关于打印方案的提问，并补充设计和后处理方面的建议。

AI 不会改动任何参数数值。调用失败时，工具会自动退回逐项提问。

点页面右上角的「AI 模型」进行设置：

| 服务商 | 接口地址 | 说明 |
|---|---|---|
| Claude（Anthropic API） | `https://api.anthropic.com/v1` | 需要 API Key |
| GPT（OpenAI） | `https://api.openai.com/v1` | 需要 API Key |
| Gemini（Google） | `https://generativelanguage.googleapis.com/v1beta/openai` | 需要 API Key（在 Google AI Studio 申请） |
| Grok（xAI） | `https://api.x.ai/v1` | 需要 API Key |
| DeepSeek | `https://api.deepseek.com/v1` | 需要 API Key |
| 通义千问（阿里云百炼） | `https://dashscope.aliyuncs.com/compatible-mode/v1` | 需要 API Key |
| Kimi（月之暗面） | `https://api.moonshot.cn/v1` | 需要 API Key |
| Ollama（本机） | `http://localhost:11434/v1` | 完全离线。需要先设置环境变量 `OLLAMA_ORIGINS=*` 并重启 Ollama |
| LM Studio（本机） | `http://localhost:1234/v1` | 完全离线。在本地服务器设置里打开 CORS |
| 其他 OpenAI 兼容接口 | 自填 | 通常以 `/v1` 结尾 |

注意：

- 预填的模型名可能会过时。填好 Key 后点「获取可用模型」，可以直接从服务商那里拉取最新的模型列表来选。
- API Key 只保存在你自己的浏览器里，直接发给服务商。不要在别人能用的电脑上保存 Key。
- 有些云端接口不允许浏览器直接调用（跨域 / CORS 限制）。如果遇到这种情况，需要在中间加一个简单的转发服务。

## 开发

整个工具就是一个不依赖任何框架的 `index.html`，直接修改即可。推送到 `main` 分支后，GitHub Actions 会自动部署到 GitHub Pages。首次使用前，需要在仓库的 Settings → Pages 里把 Source 设为 **GitHub Actions**。

欢迎通过 Issue 反馈参数建议或导入问题。反馈时请附上机型、喷嘴、耗材和 Studio 版本。

## 许可证

[MIT](LICENSE)
