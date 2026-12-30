# Canly to-do

## Before launch
- [ ] **Set up Supabase (needs a computer, ~10 min), then send Claude the Project URL + anon key**
  1. supabase.com, sign in with GitHub, New project (name `canly`, generate + save the DB password, region East US, Free plan)
  2. Authentication, Sign In / Providers, Email: turn OFF "Confirm email"
  3. SQL Editor, New query: paste all of `supabase/schema.sql`, Run (should say Success)
  4. Project Settings, API: copy the Project URL and the anon/public key and send them over. Never send the service_role/secret key.
- [ ] Custom lists: make your own named lists of drinks ("Favorite Monsters", "Summer drinks", "Pre-workout"), add/remove/reorder drinks, show them on your profile, shareable on public profiles, optional ranking (#1, #2...)
- [ ] Fill in `CONTACT_EMAIL` and `GOVERNING_STATE` in `src/lib/legal.ts`
- [ ] Have a lawyer skim the Terms and Privacy pages
- [ ] Sign up for Amazon Associates, then set `AMAZON_TAG` in `src/lib/affiliate.ts`

## Soon
- [ ] Drink photos: user-uploaded photos first (Rare Finds + drink logs), Amazon product images once Associates is approved; keep illustrated cans as fallback
- [ ] Account deletion button (currently by email request, per the Privacy Policy)
- [ ] Report button on pins and reviews
- [ ] Per-profile link previews (needs a small serverless function)
- [ ] Fill in missing caffeine/sugar facts (Monster juice flavors, NOS, Rip It, Bloom, Ryse); verify Bucked Up
- [ ] Brand partnerships and data insights (see monetization plan)
