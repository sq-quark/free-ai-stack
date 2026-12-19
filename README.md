# Free AI Stack

把「免费用 AI」这件事拆开看清楚：**哪条路真免费、哪条只是额度、哪条有合规风险**，再配一个浏览器里就能用的试用台。

纯静态单页，无后端、无构建、无埋点、无账号体系。打开即用，Key 只留在你自己的浏览器里。

**在线地址**：`https://sq-quark.github.io/free-ai-stack/`（首次需在仓库 Settings 里启用 Pages，见下）

## 三个页面

| 页面 | 作用 |
| --- | --- |
| 资源目录 | 25 个项目，按「本地自托管 / 官方免费额度 / 网关逆向 / 清单导航」四类标注，可搜索、按 star 排序 |
| 试用台 | 一个按钮跳到官方申请页，再一个按钮从剪贴板把 Key 填进来；浏览器内直连 OpenAI 兼容接口，流式输出。支持 Gemini、Groq、OpenRouter、DeepSeek、本地 Ollama、自定义 |
| 合规边界 | 三类路线的「能做 / 不能做」对照表，加五条硬规则 |

## 为什么分三类

「免费」在 AI 领域是三个完全不同的东西，混在一起谈会出事：

| 路线 | 成本 | 适合 | 风险 |
| --- | --- | --- | --- |
| 本地自托管（ollama / llama.cpp / ComfyUI） | 电费 + 硬件，真无限次 | 涉密、离线、批量 | 能力追不平顶级闭源模型 |
| 官方免费额度（Gemini / Groq / OpenRouter） | 0 元，有速率与次数上限 | 试用、原型、低频调用 | 额度随时调整，不能扛生产 |
| 网关 / 逆向（gpt4free 等） | 0 元起 | 个人学习、应急 | 违反服务条款、随时失效、prompt 过第三方 |

试用台只做第一类和第二类；第三类在目录里明确标红，不做推荐。

## 启用 GitHub Pages（一次操作）

1. 打开仓库 **Settings → Pages**
2. **Source** 选 `Deploy from a branch`
3. **Branch** 选 `main`，目录选 `/docs`，Save
4. 等约 1 分钟，访问 `https://<你的用户名>.github.io/free-ai-stack/`

`docs/` 下只放了 `index.html` 和 `.nojekyll`，Pages 会原样托管，不需要 Jekyll 构建。

## 本地运行

```bash
git clone https://github.com/sq-quark/free-ai-stack.git
cd free-ai-stack
python3 -m http.server 8000 --directory docs
# 打开 http://localhost:8000
```

也可以直接双击 `docs/index.html`，但 `localStorage` 在 `file://` 下同样可用，功能不受影响。

## 拿到 Key 只要两次点击

试用台左侧 API Key 下面有两个按钮：

1. **获取我的 Key ↗** —— 按当前选中的供应商，直接打开对应的官方申请页（Gemini → AI Studio、Groq → Console Keys、OpenRouter → Keys、DeepSeek → 控制台）。不需要自己找入口。
2. **从剪贴板填入** —— 在申请页点完复制后回到本页点它，页面读一次剪贴板，校验是不是像 Key，然后填入并保存（只显示 `AIza••••7890` 这样的掩码）。

补充说明：

- 读剪贴板需要浏览器授权，Chrome 首次会弹一次「允许读取剪贴板」，允许即可；拒绝或浏览器不支持时，页面会提示你直接按 `Ctrl+V` 粘贴。
- 前缀不匹配不会拦截，只会提醒——比如在 Gemini 下贴了 `gsk_` 开头的 Groq Key，会提示「确认供应商有没有选错」。
- 本页**无法替你申请或生成 Key**：那需要登录你的账号，静态页面没有这个权限，也不该有。
- Ollama 不需要 Key，两个按钮会自动禁用。

## 试用台的兼容性

浏览器直连第三方 API 会被 CORS 拦截，这是浏览器安全策略，不是页面 bug：

| 供应商 | 浏览器直连 | 说明 |
| --- | --- | --- |
| Google Gemini | 通常可用 | OpenAI 兼容端点支持跨域 |
| Groq | 可能被拦 | 报 `Failed to fetch` 就是 CORS |
| OpenRouter | 可能被拦 | 模型名需带 `:free` 才是免费档 |
| 本地 Ollama | 需配置 | 启动时加 `OLLAMA_ORIGINS=*` |
| 其他 | 视供应商而定 | 可填任意 OpenAI 兼容地址 |

被拦时的解法只有两个：换 Gemini，或自建一个允许跨域的转发（Cloudflare Worker 十行代码就够）。

## 目录

```
free-ai-stack/
├── docs/
│   ├── index.html   # 全部页面：HTML + CSS + JS 内联，单文件
│   └── .nojekyll    # 让 Pages 跳过 Jekyll 处理
├── README.md
└── LICENSE
```

## 数据与更新

仓库里 25 个项目的 star 数是 2026-12-18 从 GitHub REST search 拉取的快照。要更新，改 `docs/index.html` 里 `ITEMS` 数组的 `s` 字段即可，没有构建步骤。

## 边界

- star 数是热度代理指标，不等于维护质量。
- 「免费额度」的具体数值由各家供应商决定，随时会变，页面只描述机制、不承诺数字。
- 目录里的项目均为第三方开源项目，本项目只做索引，不为其安全性背书。

## License

MIT
