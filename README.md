# Dasvi Ke Baad — Final Site Package (Ready to Upload)

This folder is the complete, ready-to-launch website for **dasvikebaad.in** — the career-explorer
app plus its professional pages (About, Contact, Blog, Career Paths Overview, Privacy Policy,
Terms of Use). Every file has already been personalised for your domain — nothing left to
find-and-replace.

## What's inside (12 files)

| File | Purpose |
|---|---|
| `index.html` | The main app — 67 career roadmaps across Science, Commerce, Arts & Diploma/Vocational, goal search, stream explorer |
| `about.html` | Who runs the site and why |
| `contact.html` | Contact form (works via mailto — no backend needed to launch) |
| `blog.html` | Guides & articles listing page |
| `blog-pcm-vs-pcb.html` | Article: PCM vs PCB |
| `blog-common-mistakes.html` | Article: 5 common mistakes choosing a career |
| `blog-myths-streams.html` | Article: Busting stream myths |
| `blog-talking-to-parents.html` | Article: Talking to parents about unconventional careers |
| `career-paths-overview.html` | Reference page: all 10 major paths after Class 10 at a glance |
| `privacy-policy.html` | AdSense-compliant privacy policy (dated 18 August 2026) |
| `terms-of-use.html` | Terms of use + disclaimer (dated 18 August 2026) |
| `site.css` | Shared stylesheet for all pages except `index.html` (which has its own embedded styles) |

## Already done for you

- ✅ Brand updated to **Dasvi Ke Baad** everywhere — titles, logo, footer, copyright line
- ✅ Email set to **hello@dasvikebaad.in** on every page that references it
- ✅ "Last updated" dates filled in on both legal pages
- ✅ All internal links use relative paths (`about.html`, not a full URL), so they work
  automatically on `dasvikebaad.in` — no code changes needed

## One thing you still need to set up separately

**Email:** `hello@dasvikebaad.in` is referenced throughout the site, but you still need to
actually activate that inbox. Since Zoho's free plan isn't available from Canada, the
recommended route is free Namecheap email forwarding + Gmail "send as" (see the earlier
email setup guide) — or a paid mailbox (Namecheap Private Email or Zoho Mail Lite,
~$12–15/year) if you'd rather have a dedicated inbox.

## Launching (recap)

1. ✅ Domain bought: `dasvikebaad.in` (Namecheap, ~$14/year)
2. Upload all 12 files to a free static host (GitHub Pages, Netlify, or Cloudflare Pages) —
   keep `index.html` as the filename for your homepage.
3. Point `dasvikebaad.in` to the host and confirm HTTPS is active.
4. Set up `hello@dasvikebaad.in` (see above).
5. Let the site run for a few weeks with real content and traffic before applying for
   Google AdSense — see the launch playbook for why this timing matters.

## Still to do before AdSense approval

- Wire the contact form to a proper backend if you want replies without opening an email app
  (e.g. a free Formspree account — instructions are in a comment inside `contact.html`).
- Consider adding a few more blog articles over time — more original content strengthens
  both AdSense approval odds and Google search visibility.
