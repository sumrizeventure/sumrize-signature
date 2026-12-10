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
