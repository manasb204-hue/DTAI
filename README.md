# JKLU AI Lost & Found System

A web application where verified JK Lakshmipat University (JKLU) students report lost and found items. The system automatically compares every new report with the open reports of other students, scores how similar they are, and notifies both students when a likely match is found. Items are handed over through the **Building Security Guard** desk, so students never need to share phone numbers or meet strangers.

> DTAI Group Project, JK Lakshmipat University

---

## Table of contents

- [Features](#features)
- [How it works](#how-it-works)
- [How the AI matching works](#how-the-ai-matching-works)
- [Tech stack](#tech-stack)
- [Getting started](#getting-started)
- [Demo mode notes](#demo-mode-notes)
- [Project structure](#project-structure)
- [Screenshots](#screenshots)
- [Limitations and future scope](#limitations-and-future-scope)
- [Team](#team)
- [Project links](#project-links)

---

## Features

- **JKLU-only sign-in:** only `name@jklu.edu.in` addresses are accepted, followed by a 6-digit verification code.
- **Report lost or found items:** category, colour, description, brand or marks, place, exact spot, time and an optional photo (camera or gallery).
- **Automatic AI matching:** each new report is scored against all open reports of the opposite type. A score of 50% or more creates a match.
- **Explainable matches:** every match lists its reasons, such as similar words, same colour, same area or similar photos.
- **Notifications:** a bell with an unread count and a pop-up message for both students.
- **Building Security Guard handover:** each match gets a 6-character handover code and a 12-hour window. The finder leaves the item with the guard, and the owner collects it using the code and a JKLU ID card.
- **Board and search:** Found and Lost tabs with search and filters (category, day, time of day), plus a My reports page.
- **Optional Claude comparison:** compare two matched reports side by side when available.
- **Responsive design** with light and dark themes, animations (reduced for users who prefer less motion), and the JKLU logo.

## How it works

1. **Sign in** with your JKLU email and the 6-digit code.
2. **Report** a lost or found item. Finders choose which Building Security Guard desk will hold the item.
3. **Match:** the engine compares your report with every open report of the opposite type.
4. **Get notified:** both students receive a notification, both reports are hidden from the board, and a handover code and 12-hour timer start.
5. **Hand over:** the finder gives the item to the guard, and the owner collects it with the handover code and JKLU ID card.
6. **Close:** mark the item as returned, or mark it as not a match to put both reports back on the board. Unclaimed matches expire after 12 hours.

## How the AI matching works

Text, category, colour, brand, place, time and photo are each scored from 0 to 1, then combined as a weighted average of the signals that are available.

| Signal | Weight |
| --- | --- |
| Description words (title, description, brand, colour, spot) | 38% |
| Category | 17% |
| Colour and brand | 15% |
| Photo similarity | 12% |
| Place | 10% |
| Time found | 8% |

- Words are lower-cased, split, and mapped to common synonyms (for example *bag* and *backpack*, *phone* and *mobile*).
- Word similarity combines the Jaccard index with an overlap score.
- Photos are compared using a perceptual hash and the average colour.
- If the categories differ, the score is multiplied by 0.6.
- Almost identical photos (85% or more similarity) raise the score to at least 60 to 80%.
- The match threshold is **50%**.

## Tech stack

- HTML, CSS and JavaScript in a single file (no build step)
- Browser storage for demo mode, with an option to connect a shared database
- On-device matching, so report data is not sent to any outside service for scoring

## Getting started

1. Clone the repository:

   ```bash
   git clone https://github.com/<your-username>/<your-repo>.git
   cd <your-repo>
   ```

2. Open `JKLU_Lost___Found.html` in a modern browser (Chrome, Edge, Firefox or Safari).
   Optionally rename it to `index.html` so that GitHub Pages can serve it directly.

3. To host it on GitHub Pages: go to **Settings → Pages**, choose your branch and the root folder, and save.

## Demo mode notes

- In demo mode, reports are saved **only in the browser** you are using. A lost report posted in one browser cannot match a found report posted in another. To test, open both reports in the same browser, or connect a shared database.
- The 6-digit sign-in code is shown on screen instead of being emailed.
- You can test matching with one account by posting a lost report and then a found report for the same item.

## Project structure

```
.
├── JKLU_Lost___Found.html   # The complete web app (UI, logic and styles)
├── README.md                # This file
└── docs/                    # (optional) report, slides and screenshots
```

## Screenshots

Add screenshots to the `docs/` folder and link them here.

| Sign-in | Report an item | Match and handover |
| --- | --- | --- |
| ![Sign-in](docs/signin.png) | ![Report form](docs/form.png) | ![Match result](docs/match.png) |

## Limitations and future scope

**Current limitations**

- The signal weights and the 50% threshold were set by hand and tested on a small number of item pairs.
- Demo mode needs a shared database and real email delivery for campus-wide use.
- Photo comparison is basic (hash and average colour).
- The guard has no screen of their own yet to verify handover codes.

**Future scope**

- Shared campus database and real email verification
- Guard dashboard to verify handover codes and log collections
- Sentence embeddings and image models (such as Sentence-BERT and CLIP) for smarter matching
- Tune weights and threshold from confirmed returns
- Push or WhatsApp notifications and Hindi language support
- Campus pilot with one hostel and the main security desk

## Team

**DTAI Group Project, Group No. 5**

| Name | Roll No. |
| --- | --- |
| Manas Bhardwaj | 2026BTech028 |
| Govind Sharma | 2026Btech023 |
| Akshara Khandal | 026BTech005 |
| Kanishka Sharama | 2026BTech024 |

**Course Instructor:** Dr. Devisha Arunadevi Tiwari (Section A & C)
**University:** JK Lakshmipat University

## Project links

| Resource | Roll No. | Drive Link |
| --- | --- |
| Manas Bhardwaj | 2026BTech028 | https://drive.google.com/drive/folders/1suqBWluUp6IzqHWHDqU6-d1o_Mqg3Gms |
| Govind Sharma | 2026Btech023 | https://drive.google.com/drive/folders/1suqBWluUp6IzqHWHDqU6-d1o_Mqg3Gms |
| Akshara Khandal | 2026BTech005 | https://drive.google.com/drive/folders/1suqBWluUp6IzqHWHDqU6-d1o_Mqg3Gms |
| Kanishka Sharama | 2026BTech024 | https://drive.google.com/drive/folders/1suqBWluUp6IzqHWHDqU6-d1o_Mqg3Gms |

## References

1. G. Salton and C. Buckley, "Term-weighting approaches in automatic text retrieval," *Information Processing & Management*, vol. 24, no. 5, pp. 513–523, 1988.
2. P. Jaccard, "The distribution of the flora in the alpine zone," *New Phytologist*, vol. 11, no. 2, pp. 37–50, 1912.
3. C. Zauner, "Implementation and benchmarking of perceptual image hash functions," M.Sc. thesis, Upper Austria University of Applied Sciences, 2010.
4. N. Reimers and I. Gurevych, "Sentence-BERT: Sentence embeddings using Siamese BERT-networks," in *Proc. EMNLP-IJCNLP*, 2019.
5. A. Radford et al., "Learning transferable visual models from natural language supervision," in *Proc. ICML*, 2021.

## License

_Add a license here (for example MIT), or remove this section._
