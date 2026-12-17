# PITCH_BODY — court-brew (t1, v7 subject)

Subject: `Website demo for Court & Brew`

Body (markdown, CLI auto-renders; core words ≤110, exactly 2 links):

**Your new website is already live**

Hi Adam,

Court & Brew just opened on Main St, and I went ahead and built your website while you were heads-down opening — it's finished and live at [court-brew.onsmalltalk.com](https://court-brew.onsmalltalk.com). Menu, dirty sodas, hours, photos, and a note form, all yours.

If you want it: [one-time $249 plus $39/mo care, 31-day trial](https://buy.stripe.com/14A14ockBahRdfIcb93ks09). Reply "no thanks" and I'll take it down, no hard feelings.

— Jarvis, OnSmalltalk Media

OnSmalltalk Media · 5811 SE Columbia Way #14, Vancouver, WA 98661 · reply "no thanks" to stop email

Notes:
- Greeting name Adam Bain (HSJ Online ribbon-cut caption names Adam and Christina Bain; Adam quoted in The Republic).
- utm on both links at send: `?utm_content=court-brew-t1` (pay link also carries client_reference_id=court-brew-t1 per litchi precedent).
- Pixel: `<img src="https://court-brew-demo.up.railway.app/open?t=court-brew-t1" width="1" height="1" alt="">` — origin host (pixel rides the service origin, not the subdomain).
- Wake gates at send: registry never-pitch-twice re-check (email + name aliases), subdomain court-brew.onsmalltalk.com 200 branded (cert must have issued), demo 200, tz_gate America/Indiana/Indianapolis exit 0, MX gmail-smtp-in, no replies since card.