# Security in Decentralized Systems

This is a 60-minute tutorial deck for the **IIT Madras Blockchain Winter School on Decentralised Trust**. It was given on Thursday 3 December 2026, 11:00–12:00.

Subhra Mazumdar, Assistant Professor, Dept of CSE, IIT Indore

The talk covers Byzantine, altruistic and rational players, the scalability trilemma, and the ways a decentralized system breaks. It then compares two kinds of defence: cryptographic security, which makes cheating impossible or provable, and economic security, which makes cheating unprofitable. It finishes by asking which of the two makes sense, and when.

The whole deck is a single file, `index.html`, with 46 slides. It has animations, click-by-click reveals, speaker notes and a speaker view. You don't need a build step, a framework or a server.

---

## Put it on GitHub Pages (about 3 minutes)

### Option A: in the browser, no git needed

1. Create a new **public** repository on GitHub, e.g. `security-decentralized-systems`.
2. Click **Add file → Upload files**. Drag in `index.html`, `README.md` and `.nojekyll`, then click **Commit changes**.
   - `.nojekyll` is hidden on most computers. If you can't see it, skip it; the deck still works.
3. Go to **Settings → Pages**. Under **Build and deployment**, set **Source** to *Deploy from a branch*, **Branch** to `main` and the folder to `/ (root)`. Click **Save**.
4. Wait about a minute and refresh the page. Your link appears at the top, in the form:
   `https://<your-username>.github.io/security-decentralized-systems/`

### Option B: with git

```bash
mkdir security-decentralized-systems && cd security-decentralized-systems
# copy index.html, README.md and .nojekyll into this folder
git init -b main
git add index.html README.md .nojekyll
git commit -m "Add tutorial deck"
git remote add origin https://github.com/<your-username>/security-decentralized-systems.git
git push -u origin main
```

Then do step 3 from Option A.

You can also skip GitHub: double-click `index.html` and it plays straight from your computer.

---

## Presenting

| Key | What it does |
| --- | --- |
| `→` `Space` `PgDn` | Next click or next slide. Clickers send PgDn/PgUp, so they work as they are. |
| `←` `PgUp` | Back |
| `Home` / `End` | First / last slide |
| type `12` then `Enter` | Jump to slide 12 |
| `F` | Full screen |
| `S` | **Speaker view** in a second window: current slide, next click, notes, timer and clock |
| `N` | Notes overlay on the same screen, for rehearsal only |
| `B` | Black screen, to pause |
| `?` | Keyboard help |

You can also click the right side of the screen to advance and the left quarter to go back. On a tablet, swipe.

**Using two screens:**

1. Open the deck and press `S`. Allow pop-ups if the browser asks.
2. Drag the speaker window onto your laptop screen.
3. Put the main window on the projector and press `F`.

Both windows stay in sync, whichever one you press keys in. In speaker view, **Start / reset timer** starts the clock. The elapsed time turns orange when you run past the planned end of the current slide.

**Deep links:** `…/index.html#22` opens slide 22. `#22.1` opens it with the first click already revealed.

**Offline:** the fonts (Inter, Space Grotesk, JetBrains Mono) load from Google Fonts. Without internet, the deck falls back to Arial and Courier and everything else still works.

**PDF / handout:** press `Ctrl+P` (or `Cmd+P` on a Mac) and choose **Save as PDF**. In *More settings*, set **Margins: None** and tick **Background graphics**. You get one slide per page with every click revealed.

---

## Editing

- Each slide is one `<section>` inside `<div id="stage">` in `index.html`, in talk order.
- Speaker notes are in the `<aside>` at the end of each section. Each note starts with its planned time window.
- An element with the class `fragment` appears on a click.
- Elements with the classes `rise` or `fadein` animate in when the slide opens. Set `--i` to stagger them.
- Slide-specific animations, such as the Ronin keys, the trilemma, the 51% fork and the censorship packet, are in the `CHOREO` object near the top of the script.

---

## Sources

Every slide names its sources in the footer. The reading list is on the final slide.

© 2026 Subhra Mazumdar. The slides and notes are shared for teaching. Ask before reusing them elsewhere.
