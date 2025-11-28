# Railway Deployment Quick Checklist

## Before You Start

### 1. Get Your API Keys Ready

- [ ] **Pinata IPFS**
  - API Key: _______________
  - API Secret: _______________
  - JWT Token: _______________
  - Get from: https://app.pinata.cloud/developers/api-keys

- [ ] **Smart Contract**
  - Contract Address: _______________
  - Get from: Your Hardhat deployment on Polygon Amoy

- [ ] **Admin Key**
  - Create a secure random key: _______________
  - Use: https://randomkeygen.com/

### 2. Upload Images to IPFS (Do This First!)

```bash
cd c:\Users\Administrator\Documents\workana\Alonso\municipal-flag-nft\ai-generator
python upload_to_ipfs.py --force
```

Wait for all 64 images to upload. Note the IPFS hashes.

## Railway Deployment Steps

### Step 1: Create Railway Project

1. Go to https://railway.app
2. Click "New Project"
3. Choose "Empty Project"
4. Name it: `municipal-flag-nft`

### Step 2: Add PostgreSQL Database

1. In project, click "+ New"
2. Select "Database" → "PostgreSQL"
3. Done! Railway auto-creates `DATABASE_URL`

### Step 3: Deploy Backend

1. Click "+ New" → "GitHub Repo" (or "Empty Service")
2. Name: `backend`
3. Root Directory: `backend`
4. Add these environment variables:

```bash
DATABASE_URL=${{Postgres.DATABASE_URL}}
PORT=${{PORT}}
ADMIN_API_KEY=<paste-your-admin-key>
CORS_ORIGINS=*
PINATA_API_KEY=<paste-key>
PINATA_API_SECRET=<paste-secret>
PINATA_JWT=<paste-jwt>
CONTRACT_ADDRESS=<paste-contract-address>
POLYGON_AMOY_RPC_URL=https://rpc-amoy.polygon.technology
ENVIRONMENT=production
DEBUG=false
```

5. Deploy and wait for backend to be live
6. Copy backend URL: `https://backend-production-xxxx.railway.app`

### Step 4: Initialize Database

Use the admin endpoint to create demo data:

```bash
curl -X POST https://backend-production-xxxx.railway.app/api/admin/generate-demo-data \
  -H "X-Admin-Key: <your-admin-key>"
```

### Step 5: Deploy Frontend

1. Click "+ New" → "GitHub Repo" (or "Empty Service")
2. Name: `frontend`
3. Root Directory: `frontend`
4. Add these environment variables:

```bash
VITE_API_URL=https://backend-production-xxxx.railway.app/api
VITE_CONTRACT_ADDRESS=<paste-contract-address>
VITE_CHAIN_ID=80002
VITE_CHAIN_NAME=Polygon Amoy Testnet
VITE_RPC_URL=https://rpc-amoy.polygon.technology
VITE_BLOCK_EXPLORER=https://amoy.polygonscan.com
VITE_IPFS_GATEWAY=https://gateway.pinata.cloud/ipfs
```

5. In Settings → Build:
   - Build Command: `npm run build`
   - Start Command: `npm start`

6. Deploy and wait
7. Copy frontend URL: `https://frontend-production-xxxx.railway.app`

### Step 6: Update CORS

1. Go to backend service → Variables
2. Update `CORS_ORIGINS`:
   ```
   CORS_ORIGINS=https://frontend-production-xxxx.railway.app
   ```
3. Backend will auto-redeploy

### Step 7: Test Everything

1. Visit frontend URL
2. Connect MetaMask wallet
3. Navigate through countries/municipalities
4. Claim a free NFT
5. Create an auction
6. Test bidding

## Done! 🎉

Your app is live at:
- Frontend: `https://frontend-production-xxxx.railway.app`
- Backend API: `https://backend-production-xxxx.railway.app/api`

## Troubleshooting

### Backend won't start
```bash
# Check logs in Railway dashboard
# Common issues:
# - DATABASE_URL not set
# - Missing dependencies
```

### Frontend shows blank page
```bash
# Check browser console
# Common issues:
# - VITE_API_URL not set correctly
# - CORS not allowing frontend URL
```

### Images not loading
```bash
# Check if IPFS hashes in database
# Re-run upload script if needed
python upload_to_ipfs.py --force
```

## Using Railway CLI (Alternative Method)

```bash
# Install
npm i -g @railway/cli

# Login
railway login

# Link to project
railway link

# Deploy backend
cd backend
railway up --service backend

# Deploy frontend
cd ../frontend
railway up --service frontend

# View logs
railway logs --service backend
railway logs --service frontend
```

## Environment Variables Summary

### Backend (9 required)
1. `DATABASE_URL` - Auto from PostgreSQL
2. `PORT` - Auto from Railway
3. `ADMIN_API_KEY` - Your secure key
4. `CORS_ORIGINS` - Your frontend URL
5. `PINATA_API_KEY` - From Pinata
6. `PINATA_API_SECRET` - From Pinata
7. `PINATA_JWT` - From Pinata
8. `CONTRACT_ADDRESS` - From Hardhat deployment
9. `POLYGON_AMOY_RPC_URL` - RPC endpoint

### Frontend (7 required)
1. `VITE_API_URL` - Your backend URL + /api
2. `VITE_CONTRACT_ADDRESS` - Same as backend
3. `VITE_CHAIN_ID` - 80002
4. `VITE_CHAIN_NAME` - Polygon Amoy Testnet
5. `VITE_RPC_URL` - RPC endpoint
6. `VITE_BLOCK_EXPLORER` - Polygonscan Amoy
7. `VITE_IPFS_GATEWAY` - Pinata gateway

## Cost

Free tier: $5/month credit
Expected usage: ~$15-20/month

## Need Help?

See full guide: [DEPLOYMENT_RAILWAY.md](./DEPLOYMENT_RAILWAY.md)
