# Deployment Guide

This project supports multiple deployment strategies: Vercel + Railway, Docker, or Docker Compose.

## 🚀 Option 1: Vercel (Frontend) + Railway (Backend)

### Frontend Deployment (Vercel)

1. **Push to GitHub** (if not already done)
   ```bash
   git add .
   git commit -m "Add deployment configs"
   git push origin main
   ```

2. **Deploy to Vercel**
   - Go to [vercel.com](https://vercel.com)
   - Import your repository
   - Vercel will auto-detect the `frontend` directory
   - Add environment variable:
     - `VITE_API_URL`: Your Railway backend URL (e.g., `https://your-app.railway.app/graphql`)
   - Deploy!

### Backend Deployment (Railway)

1. **Deploy to Railway**
   - Go to [railway.app](https://railway.app)
   - Create new project → Deploy from GitHub
   - Select your repository
   - Railway will auto-detect the `backend` directory

2. **Add Environment Variables** in Railway dashboard:
   ```
   NODE_ENV=production
   PORT=3000
   POSTGRES_HOST=<from Railway PostgreSQL plugin>
   POSTGRES_PORT=5432
   POSTGRES_USER=<from Railway PostgreSQL plugin>
   POSTGRES_PASSWORD=<from Railway PostgreSQL plugin>
   POSTGRES_DB=<from Railway PostgreSQL plugin>
   MONGODB_URI=<your MongoDB Atlas URI>
   JWT_SECRET=<generate with: node -e "console.log(require('crypto').randomBytes(32).toString('hex'))">
   JWT_EXPIRES_IN=24h
   FRONTEND_URL=<your Vercel URL>
   CLOUDINARY_CLOUD_NAME=<your value>
   CLOUDINARY_API_KEY=<your value>
   CLOUDINARY_API_SECRET=<your value>
   ADMIN_WHITELIST_IPS=<optional>
   ```

3. **Add PostgreSQL Plugin** (optional if using Neon)
   - In Railway dashboard, click "New" → "Database" → "PostgreSQL"
   - Railway will auto-populate connection variables

4. **Deploy**
   - Railway will automatically deploy on push
   - Get your backend URL from Railway dashboard
   - Update `VITE_API_URL` in Vercel with this URL

## 🐳 Option 2: Docker (Production Build)

### Build and Run

```bash
# Build the image
docker build -t portfolio-app .

# Run the container
docker run -p 3000:3000 \
  -e POSTGRES_HOST=your_postgres_host \
  -e POSTGRES_PORT=5432 \
  -e POSTGRES_USER=your_user \
  -e POSTGRES_PASSWORD=your_password \
  -e POSTGRES_DB=portfolio_db \
  -e MONGODB_URI=your_mongodb_uri \
  -e JWT_SECRET=your_jwt_secret \
  -e FRONTEND_URL=your_frontend_url \
  -e CLOUDINARY_CLOUD_NAME=your_cloud_name \
  -e CLOUDINARY_API_KEY=your_api_key \
  -e CLOUDINARY_API_SECRET=your_api_secret \
  portfolio-app
```

## 🐳 Option 3: Docker Compose (Full Stack with Databases)

Perfect for self-hosting or development environments with local databases.

### Setup

1. **Copy environment file**
   ```bash
   cp .env.docker .env
   ```

2. **Edit `.env` file** with your values:
   - Generate JWT_SECRET: `node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"`
   - Add your Cloudinary credentials
   - Set secure database passwords

3. **Build frontend first**
   ```bash
   cd frontend
   pnpm install
   pnpm run build
   cd ..
   ```

4. **Start all services**
   ```bash
   docker-compose up -d
   ```

5. **Check status**
   ```bash
   docker-compose ps
   docker-compose logs -f backend
   ```

### Access

- Frontend: http://localhost
- Backend API: http://localhost:3000
- GraphQL Playground: http://localhost:3000/graphql
- Health Check: http://localhost:3000/health

### Useful Commands

```bash
# Stop all services
docker-compose down

# Stop and remove volumes (WARNING: deletes data)
docker-compose down -v

# View logs
docker-compose logs -f [service_name]

# Restart a service
docker-compose restart backend

# Rebuild after code changes
docker-compose up -d --build
```

## 📋 Post-Deployment Checklist

### Security
- [ ] Remove `backend/production.env` from repository (contains secrets!)
- [ ] Add `production.env` to `.gitignore`
- [ ] Generate new JWT_SECRET for production
- [ ] Set up ADMIN_WHITELIST_IPS if needed
- [ ] Enable HTTPS/SSL on your domain
- [ ] Review CORS settings (FRONTEND_URL)

### Database
- [ ] Run database migrations if any
- [ ] Create admin user via GraphQL mutation
- [ ] Set up database backups
- [ ] Configure connection pooling

### Monitoring
- [ ] Set up error tracking (Sentry, LogRocket)
- [ ] Configure uptime monitoring
- [ ] Set up log aggregation
- [ ] Monitor health endpoint: `/health`

### Performance
- [ ] Enable CDN for static assets
- [ ] Configure caching headers
- [ ] Optimize images in Cloudinary
- [ ] Set up database indexes

## 🔧 Troubleshooting

### Railway Issues
- Check build logs in Railway dashboard
- Verify all environment variables are set
- Ensure PORT is set to 3000
- Check health endpoint: `https://your-app.railway.app/health`

### Vercel Issues
- Verify `VITE_API_URL` points to Railway backend
- Check build logs for errors
- Ensure SPA routing works (vercel.json handles this)

### Docker Issues
- Check logs: `docker-compose logs -f`
- Verify databases are healthy: `docker-compose ps`
- Ensure ports aren't already in use
- Check environment variables in `.env`

### Database Connection Issues
- Verify connection strings are correct
- Check firewall rules (Railway/MongoDB Atlas)
- Ensure IP whitelist includes your server IP
- Test connection with health endpoint

## 🔐 Environment Variables Reference

### Required for Backend
- `NODE_ENV`: production
- `PORT`: 3000
- `POSTGRES_*`: Database connection
- `MONGODB_URI`: MongoDB connection
- `JWT_SECRET`: Strong random string (32+ chars)
- `FRONTEND_URL`: Your frontend domain
- `CLOUDINARY_*`: Image upload credentials

### Required for Frontend
- `VITE_API_URL`: Backend GraphQL endpoint

### Optional
- `JWT_EXPIRES_IN`: Token expiration (default: 24h)
- `ADMIN_WHITELIST_IPS`: Restrict admin access by IP

## 📚 Additional Resources

- [Vercel Documentation](https://vercel.com/docs)
- [Railway Documentation](https://docs.railway.app)
- [Docker Documentation](https://docs.docker.com)
- [NestJS Deployment](https://docs.nestjs.com/deployment)
- [Vite Deployment](https://vitejs.dev/guide/static-deploy.html)
