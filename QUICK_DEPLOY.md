# Quick Deployment Reference

## 🚀 Deploy Frontend to Vercel

1. Push code to GitHub
2. Go to vercel.com → New Project
3. Import repository
4. Settings:
   - Root: `client`
   - Framework: Vite
   - Build: `npm run build`
   - Output: `dist`
5. Add env var: `API_KEY`
6. Deploy!

**URL**: `https://your-app.vercel.app`

---

## 🔧 Deploy Backend to Render

1. Go to render.com → New Web Service
2. Connect GitHub repo
3. Settings:
   - Root: `server`
   - Build: `npm install`
   - Start: `npm start`
4. Add env var: `API_KEY`
5. Deploy!

**URL**: `https://your-app.onrender.com`

---

## 📝 Environment Variables

Both need:
```
API_KEY=your_gemini_api_key_here
```

Get API key: https://aistudio.google.com/app/apikey

---

## ✅ Test Deployment

**Frontend**: Visit Vercel URL, try voice chat

**Backend**: Visit `https://your-app.onrender.com/health`

---

## 🔄 Update App

```bash
git add .
git commit -m "Update"
git push
```

Auto-deploys on both platforms!

---

## 🆘 Common Issues

- **Build fails**: Check env vars are set
- **API errors**: Verify API_KEY is correct
- **CORS errors**: Backend has CORS enabled
- **Slow backend**: Free tier spins down after 15min

---

See [DEPLOYMENT.md](./DEPLOYMENT.md) for detailed guide.
