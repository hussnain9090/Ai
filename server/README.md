# AI Girlfriend - Backend Server

This is the backend server for the AI Girlfriend application. It provides API endpoints to proxy requests to Google's Gemini AI API.

## Setup

1. Install dependencies:
```bash
npm install
```

2. Create a `.env` file based on `.env.example`:
```bash
cp .env.example .env
```

3. Add your Gemini API key to the `.env` file:
```
API_KEY=your_actual_gemini_api_key
PORT=3001
```

## Running the Server

### Development Mode
```bash
npm run dev
```

### Production Mode
```bash
npm start
```

The server will run on `http://localhost:3001` by default.

## API Endpoints

### Health Check
- **GET** `/health`
- Returns server status

### Generate Content
- **POST** `/api/generate`
- Body: `{ "prompt": "your prompt here", "model": "gemini-2.5-flash" }`
- Returns AI-generated text response

### Live API Connection
- **POST** `/api/live/connect`
- Body: `{ "systemInstruction": "...", "config": {...} }`
- For real-time audio/text streaming (WebSocket implementation needed)

## Deployment on Render

1. Push your code to GitHub
2. Create a new Web Service on Render
3. Connect your GitHub repository
4. Set the following:
   - **Build Command**: `npm install`
   - **Start Command**: `npm start`
   - **Environment Variables**: Add `API_KEY` with your Gemini API key
5. Deploy!

## Environment Variables

- `API_KEY` - Your Google Gemini API key (required)
- `PORT` - Server port (default: 3001)
