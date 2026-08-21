# Bereshit Vercel

This is a separate Vercel-first app created from `C:\Users\chris\OneDrive\Documentos\Bereshit 2026` without modifying the original package.

## Current scope

- Clean Next.js app-router project
- Small first migration slice
- SBL Greek New Testament browser only
- Local bundled dataset from `sblg-data`

## Commands

```bash
npm install
npm run dev
```

## GitHub and Vercel

- Push this folder as its own GitHub repository
- Import that repository into Vercel
- Vercel should detect `Next.js` automatically
- Build command: `npm run build`
- Install command: `npm install`
- No custom output directory is required

## Why this version is deployable

- No desktop launcher files
- No packaged Windows runtime
- No `node_modules` or `.next` checked in
- Dataset reduced from multi-GB to roughly 23 MB

## Next migration candidates

- Add search
- Add Hebrew/MT module as a separate feature flag
- Move large datasets to external storage before adding them here
