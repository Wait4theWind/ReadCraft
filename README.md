# ReadCraft

English reading tool for CET-4, CET-6 and 考研 prep. Paste an article and it gives you a paragraph-by-paragraph translation, vocabulary, exam points and long-sentence analysis. The article can also be read aloud. Available as a web app and an Android app built with Capacitor.

Web: https://read-craft-client.vercel.app

## Features

- Paste an article and analyze it in one click
- Paragraph-by-paragraph English/Chinese side by side
- Summary, difficulty level, core vocabulary, exam points and difficult-sentence analysis
- Read aloud with play, pause, resume, stop, and speed from 0.5x to 2x
- Decimals are read naturally (`7.8` → "seven point eight") without changing the on-screen text; changing speed resumes from the current position
- Reader tabs: 原文 / 词汇 / 考点 / 长难句 / 总结
- Same frontend packaged as an Android APK with Capacitor

## Tech Stack

- Frontend: React 18, TypeScript, Vite, Tailwind CSS
- Backend: Express, keeps the API key server-side
- AI: any OpenAI-compatible API (DeepSeek by default)
- Mobile: Capacitor 8 (Android)
- Storage: localStorage, latest article only

## Project Structure

```
ReadCraft/
├── client/                  # React + Vite + TypeScript + Tailwind
│   └── src/
│       ├── types/           # analysis result types
│       ├── lib/             # api, storage, speech
│       ├── hooks/           # useSpeech
│       ├── pages/           # Home, Reader
│       └── components/      # UI components
├── server/                  # Express backend
│   └── src/
│       ├── index.ts         # POST /api/analyze, CORS, static files
│       ├── analyze.ts       # OpenAI-compatible call with retry
│       ├── prompt.ts        # system prompt
│       └── types.ts         # Zod schema
├── api/                     # Vercel serverless version of /api/analyze
├── public/                  # Vercel static directory
├── android/                 # Capacitor Android project
├── assets/                  # app icon / splash source images
├── capacitor.config.ts
├── vercel.json
├── .env.example
├── package.json             # npm workspaces + scripts
├── LICENSE
└── README.md
```

## Getting Started

Needs Node.js 20+ and an API key from an OpenAI-compatible provider (DeepSeek recommended).

### Install

```bash
npm install
```

### Configure

```bash
cp .env.example .env.local
```

Fill in your key:

```env
OPENAI_BASE_URL=https://api.deepseek.com
OPENAI_API_KEY=your-api-key-here
OPENAI_MODEL=deepseek-chat
PORT=3001
```

`.env.local` is gitignored.

### Develop

```bash
npm run dev
```

- Frontend: http://localhost:5173
- Backend: http://localhost:3001 (Vite proxies `/api` to it)

### Build

```bash
npm run build
npm start
```

The server serves the built frontend from `client/dist` and the API on the same origin.

## Environment Variables

Server (root `.env.local`):

| Variable          | Required | Default                      | Description                    |
| ----------------- | -------- | ---------------------------- | ------------------------------ |
| `OPENAI_API_KEY`  | Yes      | —                            | API key                        |
| `OPENAI_BASE_URL` | No       | `https://api.openai.com/v1`  | OpenAI-compatible base URL     |
| `OPENAI_MODEL`    | No       | `deepseek-chat`              | Model name                     |
| `PORT`            | No       | `3001`                       | Backend port                   |
| `CORS_ORIGIN`     | No       | `*`                          | Allowed CORS origin            |

DeepSeek uses `https://api.deepseek.com` and `deepseek-chat`. OpenAI and Moonshot work the same way (`https://api.openai.com/v1` / `gpt-4o-mini`, `https://api.moonshot.cn/v1` / `moonshot-v1-8k`).

Frontend (`client/.env.local` or `client/.env.production`):

| Variable            | Required | Default | Description                                                                                   |
| ------------------- | -------- | ------- | --------------------------------------------------------------------------------------------- |
| `VITE_API_BASE_URL` | No       | empty   | API base URL. Empty uses relative `/api`; set to a public HTTPS URL for the Android build or a separately deployed backend |

## API

`POST /api/analyze`

Request:

```json
{ "text": "Your English article..." }
```

Response:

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

Errors return `{ "error": { "code", "message" } }` with a 4xx/5xx status.

Responses are validated with Zod and retried on failure. Articles are limited to 10,000 characters.

## Android App

The same React frontend runs in an Android WebView via Capacitor. The API key stays on the server; the APK sends requests to the remote backend configured in `VITE_API_BASE_URL`.

### Prerequisites

- JDK 17 or 21
- Android SDK (Android Studio), with `ANDROID_HOME` set or `android/local.properties` containing `sdk.dir`
- A deployed HTTPS backend

### Build

Create `client/.env.production`:

```env
VITE_API_BASE_URL=https://your-backend.example.com
```

Then:

```bash
npm run android:apk
```

Or step by step:

```bash
npm run build
npm run cap:sync
cd android && gradlew.bat assembleDebug
```

APK: `android/app/build/outputs/apk/debug/app-debug.apk`

```bash
adb install android/app/build/outputs/apk/debug/app-debug.apk
```

Icons and splash screens come from `assets/logo.png` and `assets/logo-dark.png`:

```bash
npx @capacitor/assets generate --android \
  --iconBackgroundColor "#4f46e5" --iconBackgroundColorDark "#4f46e5" \
  --splashBackgroundColor "#4f46e5" --splashBackgroundColorDark "#1e1b4b"
```

The Gradle wrapper uses a Tencent Cloud mirror by default; edit `distributionUrl` in `android/gradle/wrapper/gradle-wrapper.properties` if you prefer the official source.

## Text-to-Speech

Web uses the browser's Web Speech API; Android uses `@capacitor-community/text-to-speech` with the system TTS.

- Chrome / Edge / Android WebView support pause and resume
- Safari / iOS does not support `pause()`; Stop cancels playback and audio needs a user gesture
- Playback goes sentence by sentence with a watchdog fallback for Chrome's unreliable `onend` event
- On Android, if no English voice is installed the app shows a prompt to install one
- Speech rate is approximate and varies by engine

## License

[MIT](./LICENSE)
