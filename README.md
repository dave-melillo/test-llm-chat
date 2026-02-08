# LLM Chat Test App

A lightweight, ChatGPT-style web application built with Next.js and OpenAI's GPT-3.5 Turbo.

## 🚀 Live Demo

**Production URL:** https://test-llm-chat.vercel.app

## ✨ Features

- 💬 Real-time chat interface with OpenAI GPT-3.5 Turbo
- 🎨 Clean, responsive UI built with Tailwind CSS
- 🔒 Secure API key management (server-side only)
- ⚡ Fast and optimized with Next.js 14
- 📱 Mobile-friendly responsive design
- ⌨️ Keyboard shortcuts (Enter to send, Shift+Enter for newline)
- 🔄 Auto-scrolling conversation history
- 💡 Loading states and error handling

## 🛠️ Tech Stack

- **Framework:** Next.js 14 (App Router)
- **Language:** TypeScript
- **Styling:** Tailwind CSS
- **LLM Provider:** OpenAI (GPT-3.5 Turbo)
- **Deployment:** Vercel
- **Version Control:** GitHub

## 🏗️ Architecture

```
/app
  /api
    /chat
      route.ts          # OpenAI API proxy endpoint
  page.tsx              # Main chat interface
  layout.tsx            # Root layout
  globals.css           # Global styles
```

### How It Works

1. User types a message in the input field
2. Frontend sends POST request to `/api/chat` with conversation history
3. API route proxies the request to OpenAI with secure API key
4. OpenAI returns the assistant's response
5. Frontend appends the response to the conversation

## 🔧 Local Development

### Prerequisites

- Node.js 18+ or Bun
- OpenAI API key

### Setup

1. Clone the repository:
```bash
git clone https://github.com/dave-melillo/test-llm-chat.git
cd test-llm-chat
```

2. Install dependencies:
```bash
npm install
# or
bun install
```

3. Create `.env.local` and add your OpenAI API key:
```bash
OPENAI_API_KEY=your_openai_api_key_here
```

4. Run the development server:
```bash
npm run dev
# or
bun dev
```

5. Open [http://localhost:3000](http://localhost:3000) in your browser

## 🚢 Deployment

This app is deployed on Vercel. To deploy your own:

1. Push code to GitHub
2. Import the repository in Vercel
3. Add `OPENAI_API_KEY` environment variable in Vercel dashboard
4. Deploy!

Or use Vercel CLI:
```bash
vercel --prod
```

## 🔐 Security

- API keys are **never** exposed to the client
- All OpenAI requests are proxied through Next.js API routes
- Environment variables are managed securely via Vercel

## 📝 API Routes

### POST `/api/chat`

Proxies chat requests to OpenAI.

**Request Body:**
```json
{
  "messages": [
    { "role": "user", "content": "Hello!" },
    { "role": "assistant", "content": "Hi! How can I help?" }
  ]
}
```

**Response:**
```json
{
  "message": {
    "role": "assistant",
    "content": "Response from OpenAI"
  }
}
```

## 🧪 Test Scenarios

- ✅ Send message → Receive response
- ✅ Multi-turn conversation → Context maintained
- ✅ Empty input → Button disabled
- ✅ Loading states → Visual feedback
- ✅ Error handling → User-friendly messages
- ✅ Mobile responsive → Works on all devices

## 📊 Project Info

- **Item ID:** XM-MLE5WRI4
- **Version:** 1.0
- **Status:** TEST 3 of 3 - X-Men Validation
- **Author:** Beast (Hank McCoy) - PRD
- **Implementer:** Wolverine (Logan) - Code

## 🔮 Future Enhancements

- Conversation persistence (localStorage/database)
- Multiple conversation threads
- Model selection (GPT-4 vs GPT-3.5)
- Streaming responses
- Markdown rendering
- Token usage tracking
- User authentication

## 📜 License

MIT

## 🔗 Links

- **GitHub:** https://github.com/dave-melillo/test-llm-chat
- **Live App:** https://test-llm-chat.vercel.app
- **OpenAI API:** https://platform.openai.com/docs

---

*Built as part of the X-Men agent validation framework*
