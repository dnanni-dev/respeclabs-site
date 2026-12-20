# Site content

Approved copy and facts for respeclabs.com. The design reference is **Option D** in the Figma file "RespecLabs – Landing Page".

## Credits strip ("Inventory loadout")
Starfield · Fallout 76 · Battlefield 4 · Killzone 3 · Star Wars Battlefront II · Many more

## Skill sheet ("Your team, respecced")
5-segment RPG meters, half segments allowed; readout shows the fill as N/5.

Class card icons are 16×16 pixel sprites in `assets/classes/`: Class 01 wizard (gold orb staff), Class 02 fighter, Class 03 rogue, Class 04 cleric (Student Mentor: students and new grads; white headpiece with gold square, gold ring staff, plain robe with no cross). The player profile CLASS row shows `director.svg`, a sprite of Daniele (swept hair, tortoiseshell glasses, grey beard, dark tee, game controller).

| Stat | Readout | Segments |
|---|---|---|
| Design leadership | 5/5 | 5 |
| Scope & milestones | 3/5 | 3 |
| Team structure & hiring | 3.5/5 | 3.5 |
| Career momentum | 4/5 | 4 |
| Academic advisory | 4.5/5 | 4.5 |

## Player profile
| Field | Value |
|---|---|
| Name | Daniele Nanni |
| Class | Creative & Game Director |
| XP | 25+ years |
| Guilds | Bethesda · EA · Sony · Tencent · Gearbox · Microsoft |
| Languages | EN / IT |

Photo: `assets/img/dan-nanni.jpg` (1200px), with `dan-nanni-600` and `.webp` versions for smaller screens.

## Contact
Contact form (name, email, an "I'm interested in" dropdown with one option per class plus "Something else", and message; the choice goes in the email subject) sends directly from the site to hello@respeclabs.com through the `respeclabs-contact` Cloudflare Worker (`worker/contact.js`), sent from website@forms.respeclabs.com via free Cloudflare Email Routing (hello@ forwards to the business Gmail; the same Worker sends Holy Grawlix enquiries to hello@holygrawlix.com), with Cloudflare Turnstile spam protection and the sender set as reply-to. The email address is also shown as a plain mailto link. No booking/scheduling links.
LinkedIn: https://www.linkedin.com/in/dnanni/

## Player profile LinkedIn row
PARTY INVITE: "Connect on LinkedIn ↗" in gold with the LinkedIn logo, both linking to https://www.linkedin.com/in/dnanni/

## Footer
Bottom right: "Made with ♥ and a lot of coffee" (pixel heart, #E8392E, same as the Holy Grawlix footer). Easter-egg link to https://holygrawlix.com/: looks like plain text, turns gold on hover.

## Icons
Root `/favicon.ico` (16/32/48) and `/apple-touch-icon.png` (180) exist because Safari (iPad/iPhone) requests them directly. `404.html` keeps missing files returning a real 404 instead of the homepage.

## Party reviews (testimonials)
Section `#reviews` ("Party reviews" / "Leveled up, in their words."), between About/Process and Contact; nav and footer link "Reviews". Seven quotes, Dec 2026: six LinkedIn recommendations (Austin House, Gabe Eubanks, Sam Combs, Sean Hollinshead, Chengheng Liang, Rebecca McManamy) and one by email (Bonnie Harris-Lowe, Founder, Basking Bee Games, linked to https://www.baskingbeegames.com/ per Dan). Text kept as written apart from small typo fixes. Each card has a short pull line taken from the quote, initials instead of photos. Desktop: 3 columns (2 under 1260px); phone: swipe row.
