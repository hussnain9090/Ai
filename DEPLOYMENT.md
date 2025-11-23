# Deployment Guide

This guide will walk you through deploying your AI Girlfriend application to Vercel (frontend) and Render (backend).

## Prerequisites

- GitHub account
- Vercel account (free tier available)
- Render account (free tier available)
- Google Gemini API key

## Step 1: Prepare Your Repository

1. Make sure all your code is committed to Git:
```bash
git add .
git commit -m "Organized project structure for deployment"
```

2. Push to GitHub:
```bash
git remote add origin https://github.com/yourusername/ai-girlfriend.git
git branch -M main
git push -u origin main
```

## Step 2: Deploy Frontend to Vercel

### Method 1: Vercel Dashboard (Recommended)

1. Go to [vercel.com](https://vercel.com) and sign in
2. Click **"Add New Project"**
3. Import your GitHub repository
4. Configure the project:
   - **Project Name**: ai-girlfriend-client (or your choice)
   - **Framework Preset**: Vite
   - **Root Directory**: `client`
   - **Build Command**: `npm run build`
   - **Output Directory**: `dist`
   - **Install Command**: `npm install`

5. Add Environment Variables:
   - Click **"Environment Variables"**
   - Add: `API_KEY` = `your_gemini_api_key_here`

6. Click **"Deploy"**

7. Wait for deployment to complete (usually 1-2 minutes)

8. Your app will be live at: `https://your-project-name.vercel.app`

### Method 2: Vercel CLI

```bash
# Install Vercel CLI
npm install -g vercel

# Navigate to client folder
cd client

# Deploy
vercel

# Follow the prompts:
# - Set up and deploy? Yes
# - Which scope? Your account
# - Link to existing project? No
# - Project name? ai-girlfriend-client
# - Directory? ./
# - Override settings? No

# Add environment variable
vercel env add API_KEY

# Deploy to production
vercel --prod
```

## Step 3: Deploy Backend to Render

1. Go to [render.com](https://render.com) and sign in

2. Click **"New +"** → **"Web Service"**

3. Connect your GitHub repository

4. Configure the service:
   - **Name**: ai-girlfriend-server (or your choice)
   - **Region**: Choose closest to your users
   - **Root Directory**: `server`
   - **Runtime**: Node
   - **Build Command**: `npm install`
   - **Start Command**: `npm start`
   - **Instance Type**: Free (or paid for better performance)

5. Add Environment Variables:
   - Click **"Advanced"**
   - Add: `API_KEY` = `your_gemini_api_key_here`

6. Click **"Create Web Service"**

7. Wait for deployment (usually 2-5 minutes)

8. Your API will be live at: `https://your-service-name.onrender.com`

## Step 4: Update Frontend to Use Backend API (Optional)

If you want the frontend to use your backend API instead of calling Gemini directly:

1. Update `client/.env.local`:
```
API_KEY=your_gemini_api_key_here
VITE_API_URL=https://your-service-name.onrender.com
```

2. Update Vercel environment variables:
   - Go to your Vercel project settings
   - Add: `VITE_API_URL` = `https://your-service-name.onrender.com`

3. Modify your frontend code to use the backend API endpoints

4. Redeploy on Vercel

## Step 5: Test Your Deployment

### Test Frontend
1. Visit your Vercel URL
2. Try the voice chat feature
3. Check browser console for errors

### Test Backend
1. Visit `https://your-service-name.onrender.com/health`
2. Should see: `{"status":"ok","message":"AI Girlfriend Server is running"}`

## Troubleshooting

### Frontend Issues

**Build fails on Vercel:**
- Check that `API_KEY` environment variable is set
- Verify `Root Directory` is set to `client`
- Check build logs for specific errors

**App loads but API calls fail:**
- Check browser console for CORS errors
- Verify API_KEY is correctly set in environment variables
- Check that the API key is valid

### Backend Issues

**Server fails to start on Render:**
- Check that `Root Directory` is set to `server`
- Verify `Start Command` is `npm start`
- Check deployment logs for errors

**API endpoints return errors:**
- Verify API_KEY environment variable is set correctly
- Check server logs in Render dashboard
- Test API endpoints using Postman or curl

### Common Issues

**"API key not configured" error:**
- Make sure you've added the `API_KEY` environment variable
- Restart the service after adding environment variables

**CORS errors:**
- Backend server has CORS enabled by default
- If issues persist, check the CORS configuration in `server/index.js`

## Monitoring

### Vercel
- View deployment logs in Vercel dashboard
- Check Analytics for usage statistics
- Monitor function execution times

### Render
- View logs in Render dashboard
- Check metrics for CPU/memory usage
- Set up alerts for downtime

## Updating Your App

### Update Frontend
```bash
git add .
git commit -m "Update frontend"
git push
```
Vercel will automatically redeploy.

### Update Backend
```bash
git add .
git commit -m "Update backend"
git push
```
Render will automatically redeploy.

## Cost Considerations

### Vercel (Free Tier)
- 100 GB bandwidth/month
- Unlimited deployments
- Serverless function execution limits

### Render (Free Tier)
- 750 hours/month
- Service spins down after 15 minutes of inactivity
- Slower cold starts

### Gemini API
- Check current pricing at [Google AI Studio](https://ai.google.dev/pricing)
- Monitor your usage in Google Cloud Console

## Security Best Practices

1. **Never commit `.env` files** - They're in `.gitignore`
2. **Use environment variables** for all sensitive data
3. **Rotate API keys** regularly
4. **Monitor API usage** to detect unusual activity
5. **Set up rate limiting** if needed
6. **Use HTTPS** (automatic on Vercel and Render)

## Next Steps

- Set up custom domain on Vercel
- Configure CDN for better performance
- Add monitoring and analytics
- Implement error tracking (e.g., Sentry)
- Set up CI/CD pipelines
- Add automated tests

## Support

If you encounter issues:
- Check Vercel documentation: https://vercel.com/docs
- Check Render documentation: https://render.com/docs
- Check Gemini API docs: https://ai.google.dev/docs

---

**Congratulations! Your AI Girlfriend app is now live! 🎉**
