# Foundations Tree Experts — Flyer QR & Tracking Tool

A simple tool for creating trackable QR codes for your direct-mail flyers, so you
can see **which mailings, which flyer designs, and which neighborhoods actually
bring in calls.**

---

## Opening the tool

Double-click **`FoundationsTreeExperts-QR-Tool.html`**. It opens in your web
browser (Chrome or Edge). That's it — nothing to install.

- Works **completely offline**. Nothing you type ever leaves your computer.
- Keep the file anywhere handy (Desktop is fine). You can make a shortcut.

---

## The 6-step wizard

Open the tool **while you're picking routes in the USPS "Every Door Direct Mail"
(EDDM) website**, then just follow the steps:

1. **Timing** — Pick the season and year of this mailing. Add a nickname if it has
   a special offer (like "10-off-promo").
2. **Flyer** — Which flyer design you're printing (A, B, C, D, or name your own).
   Use different designs when you want to test which one works better.
3. **Landing page** — Where the QR code sends people on your website. Pick the page
   that matches the flyer. *Mailing one town? Send them to that town's page.*
4. **Audience** — The age/income you're targeting. **This is kept private** — it's
   turned into a scrambled code, so nobody scanning the flyer can tell who it was
   aimed at. (It defaults to 55+ / $100k+, which has been your best-responding group.)
5. **Routes** — Type your selected mail routes **one per line** (e.g. `48104 C001`),
   or just **paste the whole route table** straight from the USPS EDDM screen and
   click **🧹 Clean up pasted USPS data** — it pulls out the ZIP + route IDs and
   throws away the extra columns. You get one QR code per route.
6. **Generate** — Review and click generate.

> **Why no "pick from a list" for routes?** USPS keeps the list of routes for each
> ZIP inside their own tool and it changes every month — there's no offline list to
> choose from. Pasting + Clean up is the fastest, error-free way to get them in.

---

## What you get

- **One QR code per route** — download them all as a `.zip` to send to your printer.
- **A tracking legend (`.csv`)** — this is your **decoder**. Keep it! It turns the
  short codes you'll later see in Google Analytics back into plain
  routes/audiences.
- Every mailing is also **saved on this computer** (bottom of the results screen),
  so you can re-download the legend anytime.

**When you print:** each route has its **own** QR code — keep each route's flyers in
their own stack so the correct QR ends up on the right neighborhood.

---

## Working on two computers?

Your saved mailings live only on the computer that made them. To pick up a mailing
on a different PC:

1. On the first PC, download that mailing's **tracking legend (.csv)**.
2. Move the file over (email it to yourself, or keep your legends in a
   OneDrive/Dropbox folder both PCs can see).
3. On the other PC, open the tool and click **⬆ Import legend** (top-right), pick
   the `.csv`, and the whole mailing — QR codes and all — comes right back.

*Tip: keeping all your legend files in one cloud-synced folder means you always have
your decoder no matter which computer you're on.*

---

## Seeing your results (later)

In **Google Analytics**, go to traffic reports and look at the **Campaign**,
**Content**, and **Term** values:

| What you'll see | What it means | Where to look it up |
|---|---|---|
| `utm_campaign` = `spring-2026-10off` | The whole mailing | Plain to read |
| `utm_content` = `b-48104c001` | Flyer **B**, route **C001** | Plain to read |
| `utm_term` = `svpiv` | The private audience code | Your legend `.csv` |

So you can answer: *Which flyer got more scans? Which routes/neighborhoods
responded? Which audience converted best?* — without any of that being visible to
the people who receive the mail.

---

*Built for Foundations Tree Experts by TKBS — Turnkey Business Solutions.*
