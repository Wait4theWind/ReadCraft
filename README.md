# ReadCraft

AI 英语阅读辅助工具，面向准备四六级和考研的学生。粘贴英文文章后，可以查看逐段翻译、词汇、考点和长难句解析，也可以朗读文章。提供网页版和安卓 App。

## 功能

- 粘贴文章一键分析：逐段英汉对照翻译、中英文摘要、难度等级、核心词汇、考点、长难句解析
- 朗读文章，支持播放、暂停、继续、停止，语速 0.5x–2x（默认 1x）
- 朗读前将小数转成英文读法（`7.8` → "seven point eight"），不改变页面原文；切换语速时从当前位置继续
- 阅读页五个页签：原文 / 词汇 / 考点 / 长难句 / 总结
- 安卓 App 使用 Capacitor 打包，与网页版共用前端

## 技术栈

- 前端：React 18、TypeScript、Vite、Tailwind CSS
- 后端：Express（API Key 保存在服务端）
- AI：OpenAI 兼容接口，默认 DeepSeek
- 移动端：Capacitor 8（Android）
- 存储：`localStorage`，只保存最新一篇文章

## 目录结构

```
client/    前端（React + Vite + TypeScript）
server/    Express 后端
android/   Capacitor 安卓工程
assets/    图标与启动图源文件
```

## 本地运行

需要 Node.js 20+ 和一个 OpenAI 兼容服务的 API Key（推荐 DeepSeek）。

```bash
npm install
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

后端会托管构建后的前端（`client/dist`）。

## 环境变量

后端（根目录 `.env.local`）：

| 变量 | 必填 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `OPENAI_API_KEY` | 是 | — | API Key |
| `OPENAI_BASE_URL` | 否 | `https://api.openai.com/v1` | OpenAI 兼容接口地址 |
| `OPENAI_MODEL` | 否 | `deepseek-chat` | 模型名称 |
| `PORT` | 否 | `3001` | 后端端口 |
| `CORS_ORIGIN` | 否 | `*` | 允许跨域的来源 |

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
    "paragraphs": [{ "english": "...", "translation": "..." }],
    "summary": { "english": "...", "chinese": "..." },
    "difficulty": "CET-6",
    "vocabulary": [{ "word": "...", "partOfSpeech": "...", "meaning": "...", "example": "..." }],
    "keyPoints": [{ "type": "...", "title": "...", "content": "..." }],
    "sentences": [{ "original": "...", "analysis": "...", "translation": "..." }]
  }
}
```

出错时返回 `{ "error": { "code", "message" } }`，状态码 4xx/5xx。文章上限 10,000 字符，模型返回会用 Zod 校验，失败时重试。

## 安卓 App

安卓 App 通过 Capacitor 打包，API Key 不放在 App 中，请求发往远程后端。

需要 JDK 17 或 21、Android SDK（配置 `ANDROID_HOME` 或 `android/local.properties`），以及一个已部署的 HTTPS 后端。

创建 `client/.env.production`：

```env
VITE_API_BASE_URL=https://your-backend.example.com
```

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

APK 输出在 `android/app/build/outputs/apk/debug/app-debug.apk`，可用 `adb install` 安装。

## 朗读说明

网页端使用浏览器 Web Speech API，安卓端使用 `@capacitor-community/text-to-speech` 调用系统 TTS。

- Safari / iOS 不支持 `pause()`（停止即取消），播放需要用户先操作页面
- 网页端按句朗读，带 watchdog 兜底，避免 Chrome 长句不触发 `onend` 事件
- 安卓设备缺少英文语音包时会提示安装
- 实际语速与设定值可能有轻微差异

## License

[MIT](./LICENSE)
