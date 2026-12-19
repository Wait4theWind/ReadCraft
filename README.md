# ReadCraft

一个 AI 英语阅读辅助工具，面向准备四六级和考研的中国大学生。粘贴英文文章后，可以查看逐段翻译、词汇、考点和长难句解析，也可以朗读文章。提供网页版和基于 Capacitor 的安卓 App。

## 功能

- 粘贴文章，一键分析
- 逐段英汉对照翻译
- 结构化分析结果：中英文摘要、难度等级、核心词汇、考点、长难句语法解析
- 朗读文章，支持播放、暂停、继续、停止，语速 0.5x–2x（默认 1x）
- 朗读前将小数转成英文读法（`7.8` → "seven point eight"），不影响屏幕上的原文；切换语速时从当前位置继续
- 阅读界面分页签：原文 / 词汇 / 考点 / 长难句 / 总结
- 安卓 App

## 技术栈

- 前端：React 18、TypeScript、Vite、Tailwind CSS
- 后端：Express（代理接口请求，API Key 保存在服务端）
- AI：任意 OpenAI 兼容接口（默认 DeepSeek）
- 移动端：Capacitor 8（Android）
- 存储：`localStorage`（仅保存最新一篇文章，无账号、无数据库）

## 目录结构

```
ReadCraft/
├── client/                  # React + Vite + TypeScript + Tailwind
│   └── src/
│       ├── types/           # 分析结果的数据类型
│       ├── lib/             # api、storage、speech
│       ├── hooks/           # useSpeech
│       ├── pages/           # Home、Reader
│       └── components/      # 界面组件
├── server/                  # Express 后端
│   └── src/
│       ├── index.ts         # POST /api/analyze、CORS、静态文件
│       ├── analyze.ts       # 调用 OpenAI 兼容接口，失败重试
│       ├── prompt.ts        # 系统提示词（严格 JSON）
│       └── types.ts         # Zod 校验
├── android/                 # Capacitor 安卓工程
├── assets/                  # 应用图标 / 启动图源文件
├── capacitor.config.ts      # Capacitor 配置
├── .env.example             # 后端环境变量模板
├── package.json             # npm workspaces 与脚本
├── LICENSE
└── README.md
```

## 本地运行

需要 Node.js 20+，以及一个 OpenAI 兼容服务的 API Key（推荐 DeepSeek）。

安装依赖：

```bash
npm install
```

配置环境变量：

```bash
cp .env.example .env.local
```

编辑 `.env.local`：

```env
OPENAI_BASE_URL=https://api.deepseek.com
OPENAI_API_KEY=your-api-key-here
OPENAI_MODEL=deepseek-chat
PORT=3001
```

开发模式：

```bash
npm run dev
```

- 前端：http://localhost:5173
- 后端：http://localhost:3001（Vite 将 `/api` 代理到后端）

生产模式：

```bash
npm run build
npm start
```

后端会托管构建后的前端（`client/dist`），前端与 API 同源。

## 环境变量

后端（根目录 `.env.local`）：

| 变量 | 必填 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `OPENAI_API_KEY` | 是 | — | API Key |
| `OPENAI_BASE_URL` | 否 | `https://api.openai.com/v1` | OpenAI 兼容接口地址 |
| `OPENAI_MODEL` | 否 | `deepseek-chat` | 模型名称 |
| `PORT` | 否 | `3001` | 后端端口 |
| `CORS_ORIGIN` | 否 | `*` | 允许跨域的来源 |

其他服务商：

- OpenAI：`https://api.openai.com/v1`，模型 `gpt-4o-mini`
- Moonshot：`https://api.moonshot.cn/v1`，模型 `moonshot-v1-8k`

前端（`client/.env.local` 或 `client/.env.production`）：

| 变量 | 必填 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `VITE_API_BASE_URL` | 否 | 空 | 后端地址。留空使用相对路径 `/api`；安卓 App 或前后端分开部署时填写公网 HTTPS 地址 |

## 接口

`POST /api/analyze`

请求：

```json
{ "text": "Your English article..." }
```

响应：

```json
{
  "analysis": {
    "paragraphs": [
      { "english": "Original paragraph...", "translation": "段落中文翻译..." }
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

出错时返回 `{ "error": { "code", "message" } }`，状态码 4xx/5xx。服务端会用 Zod 校验模型返回，校验失败时重试。文章长度上限为 10,000 字符。

## 安卓 App

安卓 App 使用 Capacitor 打包，直接复用同一套 React 前端。

API Key 不放在 App 中，所有请求都发往远程后端：

```
Android APK ──HTTPS──▶ Remote Express Server ──▶ DeepSeek API
```

### 环境要求

- JDK 17 或 21（推荐 JDK 21）
- Android SDK（通过 Android Studio 安装），需要设置 `ANDROID_HOME`，或在 `android/local.properties` 中写入 `sdk.dir`
- 已部署的 HTTPS 后端

### 构建调试版 APK

先创建 `client/.env.production`，指向后端地址：

```env
VITE_API_BASE_URL=https://your-backend.example.com
```

安卓 App 无法访问 localhost，必须使用公网可访问的 HTTPS 地址。

然后执行：

```bash
npm run android:apk
```

也可以分步执行：

```bash
npm run build
npm run cap:sync
cd android && ./gradlew assembleDebug   # Windows: gradlew.bat assembleDebug
```

APK 输出路径：`android/app/build/outputs/apk/debug/app-debug.apk`

安装到手机（需开启“安装未知应用”或 USB 调试）：

```bash
adb install android/app/build/outputs/apk/debug/app-debug.apk
```

### 图标与启动图

图标和启动图由 `assets/logo.png` 和 `assets/logo-dark.png` 生成。修改图标后重新生成：

```bash
npx @capacitor/assets generate --android \
  --iconBackgroundColor "#4f46e5" --iconBackgroundColorDark "#4f46e5" \
  --splashBackgroundColor "#4f46e5" --splashBackgroundColorDark "#1e1b4b"
```

### Gradle 下载

`android/gradle/wrapper/gradle-wrapper.properties` 默认使用腾讯云镜像下载 Gradle。如需使用官方源，将 `distributionUrl` 改回 `https://services.gradle.org/distributions/...`。

## 朗读说明

网页端使用浏览器 Web Speech API，安卓端使用 `@capacitor-community/text-to-speech` 调用系统 TTS，都不依赖付费服务。

- 网页端 Chrome / Edge 支持最完整，包括暂停、继续和多种英文语音
- Safari / iOS 语音较少，且不支持 `pause()`（停止即取消）；播放需要用户先进行操作
- 网页端文章按句朗读，并带有 watchdog 兜底，因为 Chrome 对长句的 `onend` 事件不可靠
- 安卓设备缺少英文语音包时，页面会提示并可以跳转安装
- 小数在朗读前转换为英文读法（`7.8` → "seven point eight"），页面显示的文字不变
- 实际语速与设定值可能有轻微差异

## License

[MIT](./LICENSE)
