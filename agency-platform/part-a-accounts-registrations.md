# Agency Platform — Part A: Accounts & registrations

> Browser work, ~1 hour, do TODAY. Captured 2026-07-16 from planning chat.

## A1. Anthropic
Go to claude.ai → Settings → upgrade to a paid plan if not already (Claude Code requires one; Max tier fits daily heavy use). Nothing to install yet.

## A2. GitHub
github.com → create account if needed. That's it for now.

## A3. Supabase
1. supabase.com → Sign in with GitHub → New project
2. Name: `agency-platform` · Region: US West · Generate a strong DB password and save it in your password manager now — you can't view it later
3. Once provisioned: Project Settings → Data API → copy Project URL and anon key; Settings → Database → copy the connection string (URI). Park all three in your password manager under "agency-platform env".

## A4. Vercel
vercel.com → Sign up with GitHub (this matters — it's how repo import works later). Stop there.

## A5. Twilio — start the longest clock
1. twilio.com → sign up → upgrade out of trial (trial numbers can't do real traffic)
2. Phone Numbers → Buy a Number → one local voice+SMS number (this becomes your first test workspace's number)
3. Messaging → Regulatory Compliance → 10DLC: register your Brand today (your LLC/EIN, or sole-prop path), then a Campaign (use case: "mixed" or "low-volume mixed" for agency conversational traffic; sample messages: appointment reminders + lead replies). Expect questions/rejections — respond fast, the review queue restarts on each edit.

## A6. Postmark
1. postmarkapp.com → sign up
2. Add your first sending domain (a domain you control at Hostinger — for testing, a subdomain like `mail.yourdomain.com` is fine)
3. Postmark shows DKIM + Return-Path DNS records → Hostinger hPanel → your domain → DNS Zone → add them → back in Postmark, click Verify
4. In your Postmark server, note there are separate Transactional and Broadcast message streams — you'll use both stream IDs later. Park the Server API token in the password manager.

## A7. Defer (but calendar them)
- Cal.com — create account when you reach Phase 4
- Meta developer app / LinkedIn / TikTok — if social posting matters within 2 months, create the Meta developer account + app today and start app review; otherwise calendar it for Phase 5 time
- Hostinger KVM VPS — buy when you reach Part E (mid–Phase 0). KVM 2 (8 GB) tier.
