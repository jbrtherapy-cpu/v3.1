
# Rida Therapy — Final deploy-ready package

This package is prepared to deploy to Vercel with zero changes.

Deployment steps:
1. Create a new blank GitHub repository.
2. Upload all files from this ZIP to the repository root (ensure package.json is at root).
3. On Vercel, import the repo and set:
   - Framework Preset: Vite
   - Build Command: npm run build
   - Output Directory: dist
4. Deploy. The site should build successfully (uses Node 20 and ESM).

Notes:
- Contact form is a placeholder.
- Replace public images with your chosen stock photos.
