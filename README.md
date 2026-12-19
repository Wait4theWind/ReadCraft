# ReadCraft

一个用来读英语文章的小工具。把文章粘进去，它会调用大模型生成逐段翻译、核心词汇、考点和长难句分析，还能把原文朗读出来。主要是给准备四六级、考研的人用的。

在线版：<https://read-craft-client.vercel.app>

## 功能

- 粘贴英文文章，一次生成逐段英汉对照、摘要、难度等级、核心词汇、考点和长难句解析
- 原文和译文逐段并排显示，不是整篇翻成一大块
- 朗读原文，支持播放、暂停、继续、停止，速度 0.5x – 2x
- 朗读前会把小数转成英文读法（`7.8` → `seven point eight`），页面上的文字不变
- 阅读页分五个标签：原文 / 词汇 / 考点 / 长难句 / 总结
- 网页版和安卓 App 共用一套前端，App 用 Capacitor 打包

## 技术栈

- 前端：React 18、TypeScript、Vite、Tailwind CSS
- 后端：Express，只做一层转发，API Key 留在服务端
- 模型：任意 OpenAI 兼容接口，默认 DeepSeek（`deepseek-chat`）
- 安卓：Capacitor 8，朗读走系统 TTS
- 存储：`localStorage`，只保留最近分析的一篇文章，没有账号和数据库

## 目录结构

```
ReadCraft/
├── client/                  # React + Vite + TypeScript + Tailwind
│   └── src/
│       ├── types/           # 分析结果的数据类型
│       ├── lib/             # api、storage、speech（web / native 两套朗读实现）
│       ├── hooks/           # useSpeech
│       ├── pages/           # Home、Reader
│       └── components/      # 页面组件
├── server/                  # Express 后端
│   └── src/
│       ├── index.ts         # POST /api/analyze、CORS、托管前端静态文件
│       ├── analyze.ts       # 调用 OpenAI 兼容接口，失败重试
│       ├── prompt.ts        # 系统提示词，要求返回严格 JSON
│       └── types.ts         # Zod 校验
├── api/                     # Vercel Serverless 版本的 /api/analyze
├── public/                  # Vercel 静态目录（目前是空的）
├── android/                 # Capacitor 生成的安卓工程
├── assets/                  # 图标和启动图源文件
├── capacitor.config.ts
├── vercel.json
├── .env.example
└── package.json             # npm workspaces + 脚本
```

## 本地运行

需要 Node.js 20+，以及一个 OpenAI 兼容服务的 API Key（默认用 DeepSeek）。

```bash
npm install
cp .env.example .env.local
# 打开 .env.local，把 OPENAI_API_KEY 换成你自己的
npm run dev
```

- 前端：<http://localhost:5173>
- 后端：<http://localhost:3001>，开发时 Vite 会把 `/api` 代理过去

生产模式：

```bash
npm run build
npm start
```

后端会直接托管 `client/dist`，打开 <http://localhost:3001> 即可。

## 环境变量

### 后端（根目录 `.env.local`）

| 变量 | 必填 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `OPENAI_API_KEY` | 是 | — | API Key |
| `OPENAI_BASE_URL` | 否 | `https://api.openai.com/v1` | OpenAI 兼容接口地址 |
| `OPENAI_MODEL` | 否 | `deepseek-chat` | 模型名 |
| `PORT` | 否 | `3001` | 后端端口 |
| `CORS_ORIGIN` | 否 | `*` | 允许跨域的来源，线上建议改成自己的域名 |

其他服务商示例：

- DeepSeek：`https://api.deepseek.com`，模型 `deepseek-chat`
- OpenAI：`https://api.openai.com/v1`，模型 `gpt-4o-mini`
- Moonshot：`https://api.moonshot.cn/v1`，模型 `moonshot-v1-8k`

### 前端（`client/.env.local` 或 `client/.env.production`）

| 变量 | 必填 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `VITE_API_BASE_URL` | 否 | 空 | 后端地址。留空时用相对路径 `/api`；打包安卓或前后端分开部署时填公网 HTTPS 地址 |

模板见 `client/.env.example`。

## 接口

`POST /api/analyze`

请求：

```json
{ "text": "English article..." }
```

返回：

```json
{
  "analysis": {
    "paragraphs": [
      { "english": "Original paragraph...", "translation": "段落中文翻译" }
    ],
    "summary": { "english": "...", "chinese": "..." },
    "difficulty": "CET-6",
    "vocabulary": [
      { "word": "significant", "partOfSpeech": "adj.", "meaning": "重要的", "example": "..." }
    ],
    "keyPoints": [
      { "type": "grammar", "title": "...", "content": "..." }
    ],
    "sentences": [
      { "original": "...", "analysis": "...", "translation": "..." }
    ]
  }
}
```

出错时返回 `{ "error": { "code", "message" } }`，HTTP 状态码为 4xx 或 5xx。文章长度上限 10,000 字符。模型返回的内容会先过一遍 Zod 校验，不合格就重试，最多 2 次。

## 部署

### Vercel

仓库里的 `vercel.json` 已经把 `api/analyze.ts` 配成 Serverless Function（超时 60 秒），静态目录是 `public/`，前端目前单独部署在 `read-craft-client.vercel.app`。在 Vercel 项目里配置好 `OPENAI_API_KEY`、`OPENAI_BASE_URL`、`OPENAI_MODEL`、`CORS_ORIGIN` 即可。

### 安卓 App

```bash
# 先写好 client/.env.production，指向可公网访问的后端
VITE_API_BASE_URL=https://your-backend.example.com

npm run android:apk
```

`android:apk` 会依次执行构建前端、`cap sync android`、`gradlew.bat assembleDebug`。Linux / macOS 没有 `gradlew.bat`，手动来：

```bash
npm run build
npm run cap:sync
cd android && ./gradlew assembleDebug
```

生成的 APK 在 `android/app/build/outputs/apk/debug/app-debug.apk`，可以传到手机上装，或者：

```bash
adb install android/app/build/outputs/apk/debug/app-debug.apk
```

需要 JDK 17/21 和 Android SDK（`ANDROID_HOME` 或 `android/local.properties`）。Gradle wrapper 默认走腾讯云镜像，想用官方源就改 `android/gradle/wrapper/gradle-wrapper.properties` 里的 `distributionUrl`。

APK 里不包含 API Key，所有请求都发给远程后端，再由后端去调模型。

改完图标后重新生成资源（源文件在 `assets/logo.png` 和 `assets/logo-dark.png`）：

```bash
npx @capacitor/assets generate --android \
  --iconBackgroundColor "#4f46e5" --iconBackgroundColorDark "#4f46e5" \
  --splashBackgroundColor "#4f46e5" --splashBackgroundColorDark "#1e1b4b"
```

## 朗读说明

网页端用浏览器的 Web Speech API，安卓端用 `@capacitor-community/text-to-speech` 调系统 TTS，都不需要付费服务。

- Chrome / Edge / Android WebView 支持最完整，暂停、继续都正常
- Safari / iOS 的 `pause()` 不可用，暂停会退化成停止；另外需要用户先点一下页面才能出声
- 朗读按句切分，每句带一个 watchdog 定时器，防止 Chrome 长句不触发 `onend` 卡住
- 安卓设备如果没装英文语音包，页面会提示并提供跳转安装的按钮
- 变速是近似值，不同引擎的实际语速会有出入

## 待办

- [x] 粘贴、分析、阅读、朗读的完整流程
- [x] 逐段翻译，变速续读，小数读法处理
- [x] 安卓 App（Capacitor）
- [ ] 在 GitHub Releases 放可下载的 APK
- [ ] 保存多篇文章 / 阅读历史
- [ ] 朗读时同步高亮当前句子
- [ ] 单词卡片和间隔重复
- [ ] 流式返回
- [ ] 账号和云同步

## License

[MIT](./LICENSE)
