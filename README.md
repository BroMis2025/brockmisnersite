# brockmisner.com — static site

8 conversion pages + the free-build application, one shared brand system.

## Deploy to Vercel (2 commands, from this folder)
```
npm i -g vercel        # once, if you don't have the CLI
vercel --prod          # deploy. Follow the prompts, link to your project, done.
```
First run asks a couple of setup questions (scope, project name, link). After that,
every `vercel --prod` redeploys.

## Connect your domain
In the Vercel dashboard → your project → Settings → Domains → add brockmisner.com.
(You'll repoint DNS at Vercel — they show the exact records.)

## Before launch — swap the placeholders
- AI Infrastructure checkout button → https://brockmisner.podia.com/ai-infrastructure-intelligence-2026
- Schema Secrets 2026 tripwire → https://brockmisner.podia.com/foundational-schema-markup-gse-3-0-local-seo
- Schema Templates for Local SEO → https://brockmisner.podia.com/schema-templates-for-local-seo
- Schema Secrets + Templates bundle → https://brockmisner.podia.com/schema-secrets-plus-templates
- Consultation CTA → https://brockmisner.podia.com/1-hour-consultation
- Social links → YouTube, Facebook, Instagram
- AI Infrastructure LIVE checkout button → your Podia checkout URL
- webinar.html → set EVENT_TIME (ISO with timezone)
- audit / webinar forms → set the form ENDPOINT if you want those captured too
- "Featured In" wordmarks → real logo images
- About → your photo + origin story; AI Infrastructure → your real testimonials

## Lead capture setup
The free-build and white-label forms post to `/api/leads`. That Vercel function writes to Supabase and sends a notification email through Resend.

1. In Supabase, run `supabase/lead_submissions.sql` in the SQL Editor.
2. In Vercel, add these environment variables for Production, Preview, and Development:
   - `SUPABASE_URL`
   - `SUPABASE_SERVICE_ROLE_KEY`
   - `RESEND_API_KEY`
   - `LEAD_NOTIFY_TO`
   - `LEAD_NOTIFY_FROM`
3. For local API testing, pull env vars and run Vercel:
```
vercel env pull .env.local --yes
vercel dev
```

Do not put the Supabase service role key in browser JavaScript. It belongs only in Vercel environment variables.

## Pages
index · about · apex · apex-live · audit · webinar · tripwire · white-label · free-build-application
