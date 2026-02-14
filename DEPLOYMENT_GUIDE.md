# GitHub Pages Deployment Guide

## 📁 File Structure

Your repository should contain these files:

```
your-repository/
├── index.html                      # Main application (REQUIRED)
├── README.md                       # Project documentation
├── sample_stream_data.csv          # Sample CSV data (100 points)
├── sample_reactor_data.csv         # Sample reactor data (100 points)
├── sample_pfd.png                  # Sample PFD diagram (create using app)
└── HOW_TO_CREATE_SAMPLE_PFD.md    # Instructions for PFD creation
```

## 🚀 Quick Deployment Steps

### 1. Create GitHub Repository

1. Go to https://github.com/new
2. Repository name: `process_data_visualization` (or your choice)
3. Description: "Chemical Plant Monitor - Real-time PFD and Data Visualization"
4. Public repository (required for free GitHub Pages)
5. Click "Create repository"

### 2. Upload Files

**Option A: Web Interface (Easiest)**

1. On your new repository page, click "uploading an existing file"
2. Drag and drop all files:
   - `index.html`
   - `README.md`
   - `sample_stream_data.csv`
   - `sample_reactor_data.csv`
   - `HOW_TO_CREATE_SAMPLE_PFD.md`
3. Commit message: "Initial commit - Chemical Plant Monitor"
4. Click "Commit changes"

**Option B: Git Command Line**

```bash
# Initialize and add files
git init
git add .
git commit -m "Initial commit - Chemical Plant Monitor"

# Add remote and push
git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPO-NAME.git
git branch -M main
git push -u origin main
```

### 3. Enable GitHub Pages

1. Go to repository **Settings** (top menu)
2. Click **Pages** in left sidebar
3. Under "Source":
   - Branch: `main`
   - Folder: `/ (root)`
4. Click **Save**
5. Wait 2-3 minutes for deployment

### 4. Access Your Site

Your site will be available at:
```
https://YOUR-USERNAME.github.io/YOUR-REPO-NAME/
```

**Note:** Replace `YOUR-USERNAME` and `YOUR-REPO-NAME` with your actual values.

## 📝 Update README.md

After deployment, update the README.md file:

1. Find this line:
   ```
   Visit: **https://[your-username].github.io/[repository-name]/**
   ```

2. Replace with your actual URL:
   ```
   Visit: **https://nibinjoshy.github.io/process_data_visualization/**
   ```

## ✅ Verification Checklist

After deployment, verify:

- [ ] Repository is public
- [ ] GitHub Pages is enabled in Settings → Pages
- [ ] `index.html` exists in root directory
- [ ] Site URL is active (may take 2-3 minutes)
- [ ] Application loads in browser
- [ ] Can upload sample CSV files
- [ ] Fullscreen mode works
- [ ] All features are functional

## 🔧 Troubleshooting

### Site Not Loading

- **Wait**: GitHub Pages can take 2-3 minutes to build
- **Check**: Repository must be public
- **Verify**: `index.html` must be in root directory (not in a subfolder)
- **URL**: Make sure you're using the correct URL format

### 404 Error

- Verify GitHub Pages is enabled in Settings → Pages
- Check that `index.html` exists (not `Index.html` or `index.HTML`)
- Ensure branch is set to `main` (or `master`) in Pages settings

### Application Not Working

- Open browser console (F12) to check for errors
- Ensure `index.html` is the latest version
- Try hard refresh: Ctrl+Shift+R (Windows) or Cmd+Shift+R (Mac)

## 🎯 Optional: Custom Domain

To use a custom domain (e.g., `monitor.yourdomain.com`):

1. Add a `CNAME` file to repository root:
   ```
   monitor.yourdomain.com
   ```

2. In Settings → Pages, enter your custom domain

3. Update DNS records at your domain provider:
   ```
   Type: CNAME
   Name: monitor
   Value: YOUR-USERNAME.github.io
   ```

## 📱 Sharing Your Application

Share the link with others:
```
https://YOUR-USERNAME.github.io/YOUR-REPO-NAME/
```

They can:
- Use the application directly in their browser
- Load sample data files
- Create and save their own PFDs
- Export charts and diagrams

## 🔄 Updating Your Application

To update after initial deployment:

1. Make changes to files locally
2. Commit and push:
   ```bash
   git add .
   git commit -m "Update description"
   git push
   ```
3. GitHub Pages will automatically rebuild (1-2 minutes)

## 📊 Adding More Sample Files

To add more sample data:

1. Create CSV files following the format
2. Upload to repository
3. Update README.md to mention new files
4. Commit and push changes

## 🎨 Customization

You can customize:
- Edit `index.html` to change colors, layout, features
- Update `README.md` with project-specific information
- Add screenshots to README
- Include more sample data files
- Create custom PFD templates

## 📞 Need Help?

- GitHub Pages Documentation: https://pages.github.com/
- GitHub Issues: Create an issue in your repository
- Community: Share your deployment questions

---

**Ready to deploy? Follow steps 1-4 above!**

Good luck with your Chemical Plant Monitor deployment! 🚀
