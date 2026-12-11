# Sumrize – Google review signature

Hosts the images for the Google review card used in the email signature of Sumrize.
The card links to Sumrize's Google review page. Below it, a quiet grey line
("Etwas hat nicht gepasst? Schreiben Sie uns hier.") opens an email to info@sumrize.de;
only the word "hier" is a link.

| File | Purpose |
| --- | --- |
| `sumrize-review-widget.html` | The signature card. Open it in Chrome, press Ctrl+A, Ctrl+C and paste it into Gmail's signature editor. |
| `sumrize-logo.png` | Sumrize logo on a black rounded tile (shown at 200×94 px, stored at 2×). |
| `google-g.png` | Google "G" badge (shown at 30×30 px, stored at 3×). |

The images are served with GitHub Pages:

- https://sumrizeventure.github.io/sumrize-signature/sumrize-logo.png
- https://sumrizeventure.github.io/sumrize-signature/google-g.png

**Keep this repository public and keep the file names.** Emails that have already
been sent load the images from these addresses. To change an image, upload it under
a new name and update the card, since mail apps cache images.

## GoHighLevel (automatic emails)

GHL's workflow email editor rewrites normal card code (links turn blue and underlined, the
button disappears). `ghl-code.txt` is the card as images with links, which GHL keeps:
open the workflow's Send Email action, switch the editor to source code, and paste the
content of `ghl-code.txt` where the card should appear.

| File | Purpose |
| --- | --- |
| `ghl-code.txt` | Paste-ready code for GHL: card image (links to the review page) + feedback line image (opens the email). |
| `ghl-code-premium.txt` | The same for the premium card. |
| `sumrize-card-image.png` | The card as one image (340 px wide, stored at 3×). |
| `sumrize-feedback-image.png` | The grey feedback line as an image. |
| `sumrize-premium-card-image.png` | The card as one image (340 px wide, stored at 3×). |
| `sumrize-premium-feedback-image.png` | The grey feedback line as an image. |

## Premium variant

Premium style: the logo sits on a black "card face" image (`sumrize-card-face-plain-sig-gold.png`,
with Mika's signature in gold; `sumrize-card-face-plain.png` is the earlier version without it,
graphite with a soft shadow, no chip, so it does not look like a payment card).

| File | Purpose |
| --- | --- |
| `sumrize-premium-review-widget.html` | Premium card, light grey frame. GHL: `ghl-code-premium.txt`. |
| `sumrize-premium-outline-review-widget.html` | Premium card with a 2px black frame. GHL: `ghl-code-premium-outline.txt`. |
| `sumrize-premium-silver-review-widget.html` | Premium card with a brushed silver card face with a clean black outline (`sumrize-card-face-silver-outline-sig.png`; SUMRIZE and VALUE > VANITY in black, Mika's signature in black, MJB in gold). GHL: `ghl-code-premium-silver.txt`. |

`sumrize-card-face.png` and `google-g-black-ring.png` belong to the first premium draft (with chip)
and stay online only because emails may already use them.
