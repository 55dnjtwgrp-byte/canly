# Canly to-do

## Before launch
- [ ] Fill in `CONTACT_EMAIL` and `GOVERNING_STATE` in `src/lib/legal.ts`
- [ ] Re-run `supabase/schema.sql` in the Supabase SQL Editor (follows + rare pins)
- [ ] Turn off "Confirm email" in Supabase Auth settings (or set up email)
- [ ] Have a lawyer skim the Terms and Privacy pages
- [ ] Sign up for Amazon Associates, then set `AMAZON_TAG` in `src/lib/affiliate.ts`

## Soon
- [ ] Custom lists: make your own named lists of drinks ("Favorite Monsters", "Summer drinks", "Pre-workout"), add/remove/reorder drinks, show them on your profile, shareable on public profiles, optional ranking (#1, #2...)
- [ ] Drink photos: user-uploaded photos first (Rare Finds + drink logs), Amazon product images once Associates is approved; keep illustrated cans as fallback
- [ ] Account deletion button (currently by email request, per the Privacy Policy)
- [ ] Report button on pins and reviews
- [ ] Per-profile link previews (needs a small serverless function)
- [ ] Fill in missing caffeine/sugar facts (Monster juice flavors, NOS, Rip It, Bloom, Ryse); verify Bucked Up
- [ ] Brand partnerships and data insights (see monetization plan)
