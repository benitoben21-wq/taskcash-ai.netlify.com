[README.md](https://github.com/user-attachments/files/28918730/README.md)
# TaskCash AI — Secure Backend

This Node.js server acts as a **secure proxy** between your frontend app and the Anthropic API.
Your API key lives only here — users never see it.

## Quick Start

### 1. Install dependencies
```bash
npm install
```

### 2. Set up environment variables
```bash
cp .env.example .env
```
Open `.env` and paste your Anthropic API key from https://console.anthropic.com

### 3. Run locally
```bash
npm run dev      # development (auto-restart on changes)
npm start        # production
```

Server starts at: http://localhost:3001

---

## API Endpoints

### POST /api/task
Proxies a request to Claude with a whitelisted system prompt.

**Request body:**
```json
{
  "taskId": "trivia",
  "messages": [
    { "role": "user", "content": "Generate a task for me now." }
  ]
}
```

**Response:**
```json
{
  "result": {
    "question": "What is the capital of Kenya?",
    "options": ["A) Lagos", "B) Nairobi", "C) Cairo", "D) Accra"],
    "answer": "B",
    "explanation": "Nairobi is the capital and largest city of Kenya."
  }
}
```

### GET /health
Returns server status.

---

## Deploying to Production

### Option A: Railway (easiest, free tier)
1. Push this folder to a GitHub repo
2. Go to https://railway.app → New Project → Deploy from GitHub
3. Add environment variables in the Railway dashboard
4. Copy the generated URL (e.g. https://taskcash-backend.railway.app)

### Option B: Render
1. Push to GitHub
2. Go to https://render.com → New Web Service
3. Set build command: `npm install`
4. Set start command: `npm start`
5. Add environment variables

### Option C: Heroku
```bash
heroku create taskcash-backend
heroku config:set ANTHROPIC_API_KEY=sk-ant-your-key
heroku config:set FRONTEND_URL=https://your-frontend.netlify.app
git push heroku main
```

---

## Update Your Frontend

In **TaskCashAI.html**, replace the `callClaude` function with this:

```javascript
async function callClaude(messages, taskId) {
  try {
    const res = await fetch("https://https://railway.com/project/8bd5783c-e079-45ea-9582-3e9188c33f6f/settings?environmentId=d8d52a27-f0f1-4576-b874-05ae6a6d9aac)", {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ taskId, messages }),
    });
    const data = await res.json();
    return data.result;
  } catch (e) {
    return { error: true };
  }
}
```

Replace `https://YOUR-BACKEND-URL` with your actual deployed backend URL.

---

## Security Features Built In
- ✅ API key stored in `.env`, never sent to the client
- ✅ CORS restricts requests to your frontend domain only
- ✅ Rate limiting (20 req/min per IP by default)
- ✅ Input validation and sanitization
- ✅ Task ID whitelist (only valid task types accepted)
- ✅ Content length capped at 2000 characters per message
