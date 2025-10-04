# Quick Start Guide: Deploy to Vercel in 5 Minutes

## What You Need
- GitHub account
- Vercel account (free)
- Your project files ready

## Step 1: Organize Your Files

Make sure your project has this exact structure:

```
your-project-folder/
├── index.py
├── vercel.json
├── requirements.txt
├── .gitignore
├── README.md
└── templates/
    ├── base.html
    ├── index.html
    ├── algebra.html
    ├── matrices.html
    ├── trigonometry.html
    ├── calculus.html
    ├── physics.html
    ├── statistics.html
    └── advanced.html
```

## Step 2: Upload to GitHub

### Option A: GitHub Desktop (Easiest)
1. Download GitHub Desktop from [desktop.github.com](https://desktop.github.com)
2. Click "File" → "Add Local Repository"
3. Select your project folder
4. Click "Publish repository"
5. Uncheck "Keep this code private" if you want it public
6. Click "Publish repository"

### Option B: Command Line
```bash
# Open terminal in your project folder
git init
git add .
git commit -m "Initial commit"

# Create new repo on github.com, then:
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
git branch -M main
git push -u origin main
```

## Step 3: Deploy to Vercel

1. **Sign up for Vercel**
   - Go to [vercel.com/signup](https://vercel.com/signup)
   - Choose "Continue with GitHub"
   - Authorize Vercel to access your repositories

2. **Import Your Project**
   - Click "Add New..." → "Project"
   - Select your GitHub repository from the list
   - Click "Import"

3. **Configure (Usually Automatic)**
   - Vercel auto-detects Python/Flask
   - Framework Preset: Other
   - Root Directory: ./
   - Click "Deploy"

4. **Wait for Deployment**
   - Takes 1-3 minutes
   - You'll see a progress screen
   - When done, you'll get a live URL!

## Step 4: Test Your App

Click the provided URL (something like `https://your-project.vercel.app`)

Test these features:
- ✅ Homepage loads
- ✅ Algebra solver works
- ✅ Matrix calculator functions
- ✅ Plots display correctly
- ✅ Statistics module accepts data

## Step 5: Set Custom Domain (Optional)

1. In Vercel dashboard, go to your project
2. Click "Settings" → "Domains"
3. Add your domain (e.g., mathsuite.com)
4. Follow DNS configuration instructions
5. Wait for DNS propagation (5-30 minutes)

## Common First-Time Issues

### ❌ Build Failed: "No module named 'X'"
**Fix**: Check that `requirements.txt` includes all dependencies
```txt
Flask==2.3.3
numpy==1.24.3
sympy==1.12
pandas==2.0.3
matplotlib==3.7.2
plotly==5.17.0
Werkzeug==2.3.7
```

### ❌ 404 Error on All Pages
**Fix**: Make sure your main file is named `index.py` (not `app.py`)

### ❌ Templates Not Found
**Fix**: Ensure `templates/` folder is in the root directory with all HTML files

### ❌ Function Timeout
**Fix**: This happens with heavy computations on free tier
- Reduce dataset size
- Use fewer Fourier terms
- Simplify 3D plots
- Or upgrade to Vercel Pro

## Updating Your Deployed App

Every time you push to GitHub, Vercel automatically redeploys:

```bash
# Make your changes
# Then commit and push:
git add .
git commit -m "Updated algebra solver"
git push

# Vercel automatically detects and redeploys
# Check your Vercel dashboard for deployment status
```

## Environment Variables (If Needed)

1. Go to Vercel dashboard → Your project
2. Click "Settings" → "Environment Variables"
3. Add variables:
   - Name: `SECRET_KEY`
   - Value: `your-secret-key-123`
4. Click "Save"
5. Redeploy for changes to take effect

## Getting Your App URL

Your app will be available at:
- **Production**: `https://your-repo-name.vercel.app`
- **Custom Domain**: `https://yourdomain.com` (if configured)

Every branch gets a preview URL:
- `https://your-repo-name-git-branchname.vercel.app`

## Monitoring Your App

### View Analytics
1. Vercel Dashboard → Your Project
2. Click "Analytics" tab
3. See visitor stats, performance metrics

### Check Logs
1. Vercel Dashboard → Your Project
2. Click "Functions" tab
3. Click any function to see logs
4. Debug errors here

### Usage Limits (Free Tier)
- ✅ 100 GB bandwidth/month
- ✅ Unlimited projects
- ⏱️ 10 second function timeout
- 💾 1024 MB memory per function

## Pro Tips

1. **Test locally first**: Run `python index.py` before deploying
2. **Use Git branches**: Create feature branches for testing
3. **Check logs**: Always review function logs after deployment
4. **Monitor bandwidth**: Keep eye on usage in dashboard
5. **Enable comments**: Use Vercel's comment feature for collaboration

## Next Steps

- Add custom domain
- Set up environment variables
- Enable password protection (Vercel Pro)
- Add analytics tracking
- Create preview environments for testing
- Set up webhook notifications

## Need Help?

- Check [Vercel Docs](https://vercel.com/docs)
- Read full [DEPLOYMENT_GUIDE.md](./DEPLOYMENT_GUIDE.md)
- Visit [Vercel Discord](https://vercel.com/discord)
- Open GitHub issue in your repo

## Congratulations! 🎉

Your Math-Physics Suite is now live and accessible worldwide!