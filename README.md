# AI Girlfriend Application

A full-stack AI girlfriend application with voice interaction, real-time chat, and multiple AI personas.

## Project Structure

This project is organized into two main folders:

```
ai-gf/
├── client/          # Frontend React application (Deploy on Vercel)
│   ├── components/
│   ├── hooks/
│   ├── services/
│   ├── public/
│   └── ...
│
└── server/          # Backend Express.js API (Deploy on Render)
    ├── index.js
    ├── package.json
    └── ...
```

## Quick Start

### Frontend (Client)

```bash
cd client
npm install
npm run dev
```

See [client/README.md](./client/README.md) for detailed setup and deployment instructions.

### Backend (Server)

```bash
cd server
npm install
npm run dev
```

See [server/README.md](./server/README.md) for detailed setup and deployment instructions.

## Deployment

### Frontend → Vercel

1. Push your code to GitHub
2. Connect your repository to Vercel
3. Set root directory to `client`
4. Add environment variable: `API_KEY`
5. Deploy!

**Note**: Currently, the frontend uses the Gemini API directly from the client. For production, you should update the frontend to use the backend API endpoints instead.

### Backend → Render

1. Push your code to GitHub
2. Create a new Web Service on Render
3. Set root directory to `server`
4. Add environment variable: `API_KEY`
5. Deploy!

## Environment Variables

Both client and server need the following environment variable:

- `API_KEY` - Your Google Gemini API key

Get your API key from: https://aistudio.google.com/app/apikey

## Features

- 🎙️ **Voice Interaction** - Real-time voice chat with AI
- 💬 **Text Chat** - Smooth chat interface with typing animations
- 🎭 **Multiple Personas** - Different AI personalities to choose from
- 🌐 **Multi-language** - Support for English and Roman Urdu
- 🎨 **Beautiful UI** - Modern glassmorphism design
- 🧠 **Context Awareness** - AI remembers conversation context

## Tech Stack

### Frontend
- React 19
- TypeScript
- Vite
- Tailwind CSS
- Google Gemini AI SDK
- Web Audio API

### Backend
- Node.js
- Express.js
- Google Gemini AI SDK
- CORS

## Development Notes

- The current implementation uses Gemini API directly from the frontend
- For better security in production, route all API calls through the backend
- The backend server is set up as a starting point for API proxying
- You may need to implement WebSocket support for real-time streaming

## License

MIT
