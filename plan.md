# Holmes Sales Group Website: Plan

Status as of 2026-12-05. Items 1–3 from the SEO round are done and live.

## Done
- Homepage copy replaced with Doug Holmes's text; programs replace pricing.
- Headshot on the homepage and FAQ page.
- FAQ page (`faq.html`) with Q&A in Doug's voice.
- Calculator page removed; spec process timeline hidden.
- One domain: `www.holmessalesinc.com` (canonical, sitemap, robots.txt, schema).
- Hero headline is in the HTML for crawlers; the typing animation is kept.
- Contact form works again: Brevo key added in Vercel, sender verified.

## Next: site content
1. Service pages: project intelligence, specification development, specification-to-sales conversion.
2. Chicago page for local searches ("Chicago specification consultant").
3. Doug Holmes bio page for name searches.
4. One project page per project (eight), using the project photos and details.
5. Structured data: add Doug's credentials and alternate names, including "Homes Sales Group" in the hidden markup only. Needs approval before editing.

## Next: outside the site
6. Google Business Profile. Waiting on the business address decision.
7. LinkedIn: company page and Doug's profile.
8. CSI member directory listing and the Chicago chapter page.
9. Third-party mentions: link the SpecWindow article once it's public; collect manufacturer testimonials with permission.

## Competitive
- Spargo Group, Inc. (Elmhurst, IL) is the main local competitor. Their site is thin and has no page per service. Target generic searches: "specification writer Chicago," "architectural hardware specification Chicago," "AIA presentation Chicago."

## Housekeeping
10. Brevo sender: switch from personal Gmail to `doug@holmessalesinc.com` once verified in Brevo.
11. Turn on Vercel two-factor authentication.
12. Set up Google Search Console and Bing Webmaster Tools. Each month, ask ChatGPT, Claude, and Perplexity about HSG and Spargo, and record the answers.
13. `DEPLOY.md` still mentions the calculator form in its test steps. Update it when the Resend stash is resolved.

## Rules for working on this
- Any code change: ask before editing.
- Any merge to `main` deploys the live site, so confirm first.
- Don't put "Homes" anywhere visible on the site. It can appear in listings and hidden structured data only.
