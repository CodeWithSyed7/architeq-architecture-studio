# Deployment and Environment Guide

## Hosting intent
Vercel is the intended deployment platform, but the project-to-repository connection, framework preset, build settings, domain, and production deployment must be verified in the Vercel dashboard before being treated as configured.

## Initial deployment checklist
1. Confirm the GitHub repository and intended production branch.
2. Import or verify the project in Vercel.
3. Confirm framework preset, install command, build command, and output directory against the actual project.
4. Add only required environment variable names and values through Vercel's protected environment settings.
5. Deploy a preview and test it before promoting to production.
6. Verify HTTPS, canonical domain, redirects, metadata, sitemap, robots.txt, and contact flow.
7. Record deployment URL, date, commit, and any manual configuration (do not commit secrets).

## Environment variables
Document variable names and purpose in `.env.example`. Use placeholders only. Keep local `.env* ` files ignored. Never paste credentials into issues, docs, screenshots, or commits.

## Rollback
Use Vercel's deployment history to restore a known-good deployment if a release causes a production issue. Identify the failing commit, preserve logs, fix forward or revert through Git, and document the incident.

## Post-deployment checks
Test primary routes, mobile layout, forms (if implemented), redirects, 404 handling, performance, accessibility, and browser console/server logs.
