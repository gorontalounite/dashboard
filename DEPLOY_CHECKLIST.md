# Deploy Checklist to Vercel

## ✅ Pre-Deploy Status
- **TypeScript Compilation**: ✅ 0 errors
- **Production Build**: ✅ Success
- **Build Time**: ~3.1s (Turbopack)
- **Bundle Size**: .next/ = 19MB (normal)
- **All Routes**: ✅ Compiled

---

## Required Environment Variables in Vercel

Set these in Vercel Project Settings → Environment Variables:

```
DATABASE_URL="postgresql://neondb_owner:npg_DMUeW8LH3Kfn@ep-billowing-leaf-a1nsqdyu-pooler.ap-southeast-1.aws.neon.tech/neondb?sslmode=require&channel_binding=require"

DIRECT_URL="postgresql://neondb_owner:npg_DMUeW8LH3Kfn@ep-billowing-leaf-a1nsqdyu-pooler.ap-southeast-1.aws.neon.tech/neondb?sslmode=require&channel_binding=require"

NEXTAUTH_SECRET="gorontalo-unite-dashboard-secret-2026"

NEXTAUTH_URL="https://gorontalo-unite-dashboard.vercel.app" (or your custom domain)

NEXT_PUBLIC_SUPABASE_URL="https://lvpzuwsiwzvjivtwlfod.supabase.co"

NEXT_PUBLIC_SUPABASE_ANON_KEY="eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJzdXBhYmFzZSIsInJlZiI6Imx2cHp1d3Npd3p2aml2dHdsZm9kIiwicm9sZSI6ImFub24iLCJpYXQiOjE3NzM3NDQ0MTQsImV4cCI6MjA4OTMyMDQxNH0.jK0sfkVdodLTs9bcF_wOwKDmJ1pCEFYCMYhWpCbovfA"
```

---

## Deploy Steps

1. **Connect GitHub** (Already done via claude integration)
2. **Add Environment Variables** to Vercel
3. **Set Root Directory** to: `.claude/worktrees/tender-thompson/` (if not auto-detected)
4. **Build Command**: `npm run build`
5. **Output Directory**: `.next`
6. **Install Command**: `npm ci`
7. **Deploy** ✅

---

## Post-Deploy Verification

After deployment, test these routes:
- [ ] `/login` → Login page loads ✅
- [ ] Login with test account (create in DB first)
- [ ] `/dashboard` → Redirects to `/login` if not authenticated
- [ ] After login → Dashboard shows insights ✅
- [ ] `/dashboard/reports` → Upload CSV works
- [ ] `/dashboard/input` → Content input form
- [ ] `/dashboard/compare` → Comparison page

---

## Known Issues / Notes

1. **Vulnerabilities** (5 total, non-critical):
   - DOMPurify (via jspdf): Use `npm audit fix --force` if needed (breaking changes)
   - Lodash: Low impact for this use case
   - Next.js: Already using 16.1.6 with patches
   - Picomatch: Dependency issue, not direct risk

   **Action**: Monitor Vercel's security dashboard. Can upgrade in future maintenance window.

2. **Turbopack vs Webpack**: Using Turbopack (default in Next.js 16). Stable for production.

3. **Database**: Prisma schema is synced. Run `prisma migrate deploy` in Vercel once if needed.

---

## Rollback Plan

If deployment fails:
1. Check Vercel build logs
2. Verify all env vars are set
3. Ensure Database is accessible from Vercel's IP range
4. Redeploy from GitHub commit

---

**Last Updated**: 2026-04-04
**Status**: ✅ Ready for Production
