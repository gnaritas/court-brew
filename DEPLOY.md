# DEPLOY — court-brew

Court & Brew — coffee + dirty soda shop, 622 Main St, Hope, IN 47246. Opened Fri 2026-09-04; owners Adam and Christina Bain (HSJ Online; The Republic 2026-09-09). Dirty sodas are the signature: Jet Fuel, Hope Sunrise, build-your-own list.

## Live
- Origin (funnel canonical): https://court-brew-demo.up.railway.app
- Pitch/demo URL (white-label): https://court-brew.onsmalltalk.com — map entry LIVE in wildcard-router (207 slugs, gen_map regen from lane.db); serves once wildcard cert 32d23553 issues (LE rate-limit window ~2026-12-18 23:00 PST, card t_0294f820 + waker cron; retry is the waker's, not this card's).
- GitHub: https://github.com/gnaritas/court-brew (public)
- Railway: fleet-5 project d26b7ebe-7e42-4325-90b8-0d5a9c8479ff · service b6c26bb6-6e80-44c2-9175-30606b8dbe77 · domain d5da1293-28de-4a4e-83a3-bff6b32ae34e
- Redeploy: `railway up -d -y -p d26b7ebe-7e42-4325-90b8-0d5a9c8479ff -e production -s court-brew` (dir link drops after re-auth; explicit form above is safe)

## Stack facts
- template v2 clone of casa-prime-premium-meats-cypress-tx (2026-12-17): cream-paper/ink identity with sign-orange + deep purple (from the roof blade sign), 8 pages (index/menu/dirty-sodas/coffee/contact/privacy/404/thanks), railpack.json node pin, Brevo HTTP relay (BREVO_API_KEY set, fingerprint cffe2fd40342), /open /contact funnel lines canonical, demo noindex everywhere (meta + x-robots-tag).
- Gallery: 4 GBP photos live (photos/photos_receipt.json, fid 0x886b0975f2671baf:0xf935354d57b62d2a, 5 harvested, 4 injected — photo-3 dropped: clamshell label reads "Granz" per signage rule). Photos-first gate: PASS (≥3).
- No tel: — no phone published anywhere (GBP/CVB/Town of Hope/FB all phone-less); footer carries address + email + FB only.
- Hours: Tue–Fri 6:30a–6:00p, Sat 7:30a–3:00p (Roadtrippers). NO Sunday hours invented. Republic 12-17 notes hours extended — contact-page note says so without quoting numbers.
- shop_tz seeded America/Indiana/Indianapolis (Hope = Columbus metro, Eastern).

## Proofs (2026-12-17, deploys 6030acee → 5dc8d9b4 → 9a1ee88a)
- _verify.py PASS (fail 0 warn 0, 8 pages) · render sweep 8/8 content pages PASS + utility pages PASS after header add; DOM metrics 0 overflow, 0 console errors · vision: CLEAN except index map blank, adjudicated capture artifact (CDP clip capture = RENDERING with tiles + pin + 622 Main St place card, songbird A/B rule) · contact POST 303 → /thanks (Brevo accepted, labeled [test]) · healthz 200 · /open 200 gif 43B · x-robots noindex,nofollow · titles unique per page · 400 path on empty name.
- Funnel re-probe on final container: open/utm/contact all green.

## Registry
- pitch_registry.jsonl: 0 hits at card time (email thecourtandbrew@gmail.com + name aliases) — fresh.
- Owner email: thecourtandbrew@gmail.com, provenance https://visitcolumbusindiana.com/directory/court-brew/ (CVB directory; Town of Hope directory corroborates).
- Status: BUILT + DEPLOYED, banked, NOT pitched. t1 send seat: followup-seat-court-brew-t1 (parked to 2026-12-19 07:30 EST — after the wildcard cert window; wake verifies subdomain 200 before send).
- Pay link: founder bundle plink_1Ub6jJLvO6Vx44saHD4Vb037 → https://buy.stripe.com/14A14ockBahRdfIcb93ks09 ($249 once + $39/mo, 31-day trial).