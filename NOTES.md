# Cozé Coffee Club demo: internal notes (not in the repo)

Brief (24 Nov 2026): demo for Cozé Coffee Club, no existing website. Features: a mix of Coffee & Bagels (loyalty card,
personal push notifications) and White Coffee House (site + member portal + staff admin). Keep it personal and private.
Reference style: https://bakedsite.framer.website/

## Proposal (26 Nov 2026)

- Files: `../CozeCoffeeClub_Proposal.pdf` (send this) and `../CozeCoffeeClub_Proposal.docx` (editable), in the client folder, outside `Web`.
- Scope: public website, club card, staff counter, launch setup (database, mobile number verification, push notifications, testing, go live).
- Price: MVR 30,000. 50% (MVR 15,000) on approval, 50% (MVR 15,000) on completion, before going live.
- Hosting and running costs are paid by the client, on top of the fee: domain, website and database hosting, SMS messages, other third-party fees.
- Not included: online ordering, online payments, POS integration, native apps, photography, ongoing maintenance.
- Timeline: "agreed in writing at approval". No dates set yet.
- Signer: Mohamed Imjaadh Ahmed (Dheemi default). Client signature block left blank.
- Still to confirm before sending: GST, a delivery time, and whether MVR 30,000 covers the full backend
  (the price guide puts custom web apps at MVR 60,000+).
- How it was made: `dheemi-proposal` skill. The .docx came from python-docx. The PDF was drawn with reportlab from the
  same content, because scripted Word "save as PDF" failed on this Mac. The scripts were temporary and are gone. To change it,
  edit the .docx in Word and export the PDF from Word.

## Where things are

- Build folder and git repo: `~/coze-cafe` (remote `muaaadh/Coze-Cafe`, public, GitHub Pages from `main` root).
  Not on this Mac as of 1 Dec 2026, so only this OneDrive copy is here.
- Live: https://muaaadh.github.io/Coze-Cafe/
- Copy for the team: OneDrive `Clients/Coze Cafe/Web`, written by `~/.mdm-tools/coze-onedrive-sync.sh` (dry run by default, `--apply` to write).
- Original photos: `~/coze-cafe/src-images/` (not in git). Web sizes are cut by `tools/make_images.py`.
- Logo: traced from the shop-front sign in the Tasty photo (`tools/make_brand.py` builds the sprite). Ask the client for the real file.

## What is real and what is a placeholder

Real, from the Tasty Magazine article (21 Nov 2026) and the café's Instagram:
- Name, tagline ("Your quiet corner when the city gets too loud"), location (opposite the STO main office, Kanbaa Aisa Rani Hingun, Maafannu).
- Drinks: Matcha Monkey, Dirty Frostbite, Marshmallow Bloom, Sunset Tonic, Yuzu Mirage Tonic.
- Counter: chicken rolls, sandwiches, doughnuts, cheesecake. Breakfast from home kitchens: mashuni, kulhimas, roshi; continental.
- The room: built by the owners in two months, long tables, colouring books for kids, a smoking room with its own entrance.
- Letter board and wall prints quoted in "From the letter board".

Placeholders to confirm with the client:
- All prices.
- Opening hours (set to 7:30 am to 11:30 pm every day).
- The three "This week" offers.
- The coffee list beyond the five signature drinks.
- Loyalty rules: 10 stamps for a free drink, a welcome stamp, birthday cheesecake, status names (New face, Regular, Inner circle).
- Phone / WhatsApp / email (none shown; the site points to Instagram).
- The Google Maps link searches for the STO head office. Swap for the café's own pin.
- The 18 sample members and their notes are invented.

## Photos

All photos are stand-ins taken from the Tasty Magazine article and the café's Instagram, credited in the footer.
Before a real launch get the client's own originals, or Tasty's permission. Crops keep faces out of frame on purpose.

## For the real build

The demo is browser-only. The live version needs:
- A database and sign-in by mobile number with a text code (Supabase was the plan for Coffee & Bagels).
- A push service (web push with VAPID keys from a server; Firebase for native apps) so notes arrive when the app is closed.
  On iPhone, web push only works after the member adds the card to the Home Screen.
- Staff accounts instead of the shared demo passcode (2026).
- A QR scanner at the till: the card's QR holds `COZE:<card number>`; a USB scanner can type it into the counter's search field.

## Things the demo does on purpose (review round, 24 Nov 2026)

- Joining from the site makes the card straight away from the first name and mobile. Birthday and usual are added later on the card.
- There is no text code in the demo: anyone who types a member's mobile number opens that card. The live version needs the code step.
- A birthday can be added once from the card and removed at any time. Changing it is done at the bar (the store accepts
  `updateMember(id, { bday, staff: true })`; the counter has no screen for it yet). This stops the birthday treat being moved to
  whichever month suits.
- Undo at the counter only works on the member's latest stamp, and not once a reward code is waiting or a reward was given.
- Every write re-reads the browser's storage first, so a tab that was left open cannot overwrite newer data.
- On iPhone a Home Screen copy has its own storage, so in the demo the card has to be made again inside that copy. The live
  version signs in by mobile number, so the card follows the person.
- All mockups on muaaadh.github.io share one storage allowance (about 5 MB). If it fills up the demo says so and keeps working
  in that tab only.
- Cross-page links name the file (`club/index.html`), because the copy in OneDrive is opened straight from disk.

## Tests (on the build machine only)

`node tests/serve.mjs 4790` then: `node tests/site.test.mjs`, `PORT=4790 node tests/club.test.mjs`,
`BASE=http://127.0.0.1:4790 node tests/staff.test.mjs`, `node tests/journey.test.mjs`.
Check the server's first log line: other mockups on this Mac sometimes hold nearby ports.
