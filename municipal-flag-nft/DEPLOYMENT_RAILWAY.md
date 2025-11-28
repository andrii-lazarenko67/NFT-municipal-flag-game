# Railway Deployment Guide - Municipal Flag NFT Game

This guide will help you deploy the complete Municipal Flag NFT Game on Railway.

## Overview

Railway will host:
- **Backend**: FastAPI server
- **Frontend**: React/Vite static site
- **Database**: PostgreSQL (Railway-provided)

## Prerequisites

1. Railway account: https://railway.app
2. GitHub repository (optional but recommended)
3. All environment variables ready (see below)

## Deployment Steps

### Step 1: Prepare Your Project

1. Make sure all files are committed to git:
```bash
cd c:\Users\Administrator\Documents\workana\Alonso\municipal-flag-nft
git add .
git commit -m "Prepare for Railway deployment"
```

2. Push to GitHub (if using):
```bash
git remote add origin <your-github-repo-url>
git push -u origin main
```

### Step 2: Create Railway Project

1. Go to https://railway.app
2. Click "New Project"
3. Select "Deploy from GitHub repo" (or "Empty Project" if deploying manually)
4. Select your repository

### Step 3: Deploy Backend

#### A. Create Backend Service

1. In your Railway project, click "+ New"
2. Select "GitHub Repo" or "Empty Service"
3. Name it: `backend`
4. Set Root Directory: `backend`

#### B. Configure Backend Environment Variables

Go to the backend service → Variables → Add the following:

```bash
# Database (Railway will auto-provide DATABASE_URL for PostgreSQL)
DATABASE_URL=${{Postgres.DATABASE_URL}}

# Backend Settings
BACKEND_HOST=0.0.0.0
PORT=${{PORT}}
BACKEND_RELOAD=false
ENVIRONMENT=production
DEBUG=false

# CORS Origins (add your frontend URL after deployment)
CORS_ORIGINS=https://your-frontend-url.railway.app,https://your-domain.com

# Admin
ADMIN_API_KEY=<your-secure-admin-key>

# IPFS
PINATA_API_KEY=<your-pinata-api-key>
PINATA_API_SECRET=<your-pinata-api-secret>
PINATA_JWT=<your-pinata-jwt>

# Blockchain
CONTRACT_ADDRESS=<your-deployed-contract-address>
POLYGON_AMOY_RPC_URL=https://rpc-amoy.polygon.technology
POLYGON_AMOY_CHAIN_ID=80002

# Game Config
FLAGS_PER_MUNICIPALITY=8
DEFAULT_STANDARD_PRICE=0.01
DEFAULT_PLUS_PRICE=0.02
DEFAULT_PREMIUM_PRICE=0.05
PLUS_DISCOUNT_PERCENT=50
PREMIUM_DISCOUNT_PERCENT=75
```

#### C. Add PostgreSQL Database

1. In Railway project, click "+ New"
2. Select "Database" → "PostgreSQL"
3. Railway will automatically create `DATABASE_URL` variable
4. Reference it in backend with: `${{Postgres.DATABASE_URL}}`

**IMPORTANT**: Update `backend/database.py` to use PostgreSQL:

```python
# Change from SQLite to PostgreSQL
# Old: DATABASE_URL = "sqlite:///./nft_game.db"
# New: Use environment variable
import os
DATABASE_URL = os.getenv("DATABASE_URL", "sqlite:///./nft_game.db")
```

#### D. Backend Build Settings

Railway will auto-detect Python and use the `Procfile` we created.

Verify in Settings → Build:
- Build Command: (auto)
- Start Command: `uvicorn main:app --host 0.0.0.0 --port $PORT`

### Step 4: Deploy Frontend

#### A. Create Frontend Service

1. In Railway project, click "+ New"
2. Select "GitHub Repo" or "Empty Service"
3. Name it: `frontend`
4. Set Root Directory: `frontend`

#### B. Configure Frontend Environment Variables

Go to frontend service → Variables → Add:

```bash
# API URL (use your backend Railway URL)
VITE_API_URL=https://your-backend-url.railway.app/api

# Blockchain
VITE_CONTRACT_ADDRESS=<your-deployed-contract-address>
VITE_CHAIN_ID=80002
VITE_CHAIN_NAME=Polygon Amoy Testnet
VITE_RPC_URL=https://rpc-amoy.polygon.technology
VITE_BLOCK_EXPLORER=https://amoy.polygonscan.com

# IPFS
VITE_IPFS_GATEWAY=https://gateway.pinata.cloud/ipfs
```

#### C. Frontend Build Settings

In Settings → Build:
- Build Command: `npm run build`
- Start Command: (leave empty for static site)

In Settings → Deploy:
- Output Directory: `dist`

**OR** use a simple static server. Create `frontend/server.js`:

```javascript
import express from 'express';
import path from 'path';
import { fileURLToPath } from 'url';

const __filename = fileURLToPath(import.meta.url);
const __dirname = path.dirname(__filename);

const app = express();
const PORT = process.env.PORT || 3000;

app.use(express.static(path.join(__dirname, 'dist')));

app.get('*', (req, res) => {
  res.sendFile(path.join(__dirname, 'dist', 'index.html'));
});

app.listen(PORT, () => {
  console.log(`Frontend server running on port ${PORT}`);
});
```

Update `frontend/package.json`:
```json
{
  "scripts": {
    "start": "node server.js",
    "build": "vite build"
  },
  "dependencies": {
    "express": "^4.18.2"
  }
}
```

Set Start Command: `npm start`

### Step 5: Update CORS

After both services are deployed:

1. Copy your frontend Railway URL (e.g., `https://frontend-production-xxxx.railway.app`)
2. Go to backend service → Variables
3. Update `CORS_ORIGINS` to include your frontend URL:
   ```
   CORS_ORIGINS=https://frontend-production-xxxx.railway.app
   ```
4. Redeploy backend

### Step 6: Initialize Database

After backend is deployed, you need to populate the database:

**Option A: Use Railway CLI**

```bash
# Install Railway CLI
npm i -g @railway/cli

# Login
railway login

# Link to your project
railway link

# Run database initialization
railway run --service backend python -c "from database import init_db; init_db()"
```

**Option B: Add an admin endpoint**

The backend already has admin endpoints. Use the `/admin/generate-demo-data` endpoint:

```bash
curl -X POST https://your-backend-url.railway.app/api/admin/generate-demo-data \
  -H "X-Admin-Key: <your-admin-api-key>"
```

### Step 7: Upload Images to IPFS

From your local machine:

```bash
cd c:\Users\Administrator\Documents\workana\Alonso\municipal-flag-nft\ai-generator
python upload_to_ipfs.py --force
```

This will upload all images and update the database.

### Step 8: Test Your Deployment

1. Visit your frontend URL
2. Connect MetaMask
3. Test flag exploration
4. Test claiming NFTs
5. Test creating auctions
6. Test bidding

## Environment Variables Checklist

### Required for Backend:
- ✅ `DATABASE_URL` (auto-provided by Railway PostgreSQL)
- ✅ `PORT` (auto-provided by Railway)
- ✅ `ADMIN_API_KEY`
- ✅ `CORS_ORIGINS`
- ✅ `PINATA_API_KEY`
- ✅ `PINATA_API_SECRET`
- ✅ `PINATA_JWT`
- ✅ `CONTRACT_ADDRESS`

### Required for Frontend:
- ✅ `VITE_API_URL`
- ✅ `VITE_CONTRACT_ADDRESS`
- ✅ `VITE_CHAIN_ID`
- ✅ `VITE_RPC_URL`
- ✅ `VITE_IPFS_GATEWAY`

## Troubleshooting

### Backend won't start
- Check Railway logs: Service → Deployments → View Logs
- Verify `DATABASE_URL` is set correctly
- Ensure all required dependencies in `requirements.txt`

### Frontend shows API errors
- Verify `VITE_API_URL` points to backend Railway URL
- Check backend CORS settings include frontend URL
- Rebuild frontend after changing env vars

### Database is empty
- Run admin endpoint to generate demo data
- Or use Railway CLI to run initialization script

### Images not loading
- Verify IPFS hashes are in database
- Check `VITE_IPFS_GATEWAY` is correct
- Run `upload_to_ipfs.py` if images not uploaded

## Custom Domain (Optional)

### For Frontend:
1. Go to frontend service → Settings → Domains
2. Click "Generate Domain" or "Custom Domain"
3. Follow Railway's DNS instructions

### For Backend:
1. Go to backend service → Settings → Domains
2. Add custom domain
3. Update frontend's `VITE_API_URL`
4. Update backend's `CORS_ORIGINS`

## Cost Estimation

Railway free tier includes:
- $5 of usage per month
- Unlimited services
- 500GB outbound bandwidth

Estimated monthly cost (paid plan):
- Backend: ~$5-10/month
- Frontend: ~$5/month
- PostgreSQL: ~$5/month
- **Total: ~$15-20/month**

## Security Recommendations

1. **Never commit** `.env` files
2. **Use strong** `ADMIN_API_KEY`
3. **Rotate** Pinata API keys periodically
4. **Enable** Railway's built-in security features
5. **Monitor** Railway logs for suspicious activity
6. **Backup** database regularly (Railway provides automatic backups)

## Maintenance

### Updating Code:
1. Push changes to GitHub
2. Railway auto-deploys on push

### Database Backup:
1. Go to PostgreSQL service → Data
2. Railway provides automatic daily backups
3. Can manually export via Railway CLI

### Monitoring:
- Railway provides metrics dashboard
- Set up alerts for downtime
- Monitor database size

## Support

If you encounter issues:
- Railway Docs: https://docs.railway.app
- Railway Discord: https://discord.gg/railway
- Project GitHub Issues: <your-repo-url>/issues

---

## Quick Deploy Commands

```bash
# 1. Install Railway CLI
npm i -g @railway/cli

# 2. Login
railway login

# 3. Create new project
railway init

# 4. Link existing project (if already created in UI)
railway link

# 5. Deploy backend
cd backend
railway up

# 6. Deploy frontend
cd ../frontend
railway up

# 7. View logs
railway logs

# 8. Open deployed app
railway open
```

That's it! Your Municipal Flag NFT Game should now be live on Railway! 🚀
