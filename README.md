# PAR Analyzer V1.1 - Vercel Deployment

This folder is ready to deploy as a static Vercel site.

## Files

- `index.html` - the dashboard homepage
- `vercel.json` - minimal Vercel config

## Deploy

### Option 1: Vercel Dashboard

1. Go to Vercel and create a new project.
2. Import this folder or connect a Git repository that contains it.
3. Use the project root that contains `index.html`.
4. Deploy.

### Option 2: Vercel CLI

From this folder:

```bash
vercel
```

For a production deployment:

```bash
vercel --prod
```

## Notes

- The dashboard is static, so no build step is required.
- Keep `index.html` at the project root so Vercel serves it as `/`.
