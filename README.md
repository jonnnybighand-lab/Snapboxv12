# PackSnap v15.6 (4-Tab Edition) — User Manual & Quick-Reference Cheat Sheet

PackSnap v15.6 is a clean, thumb-friendly **4-tab redesign** of your private, single-file storage inventory, declutter organizer, and notebook app (`index.html`). All of your boxes, items, photos, Snap Notes, and voice memos save directly on your device using the **exact same database and JSON backup format as v14.6**, so you can try v15.6 alongside your working v14.6 fallback anytime.

---

## 1. The New 4-Tab Bottom Navigation Bar

| Tab | What Lives Here |
| --- | --- |
| **Boxes** | Search bar, permanent pinned **Unsorted Inbox** strip (always visible even at `0 items`), location filters, and all your box cards. |
| **Capture** | Calm, focused screen with 3 big cards: **Quick Snap**, **Scan Box**, and **Tripod Mode**. |
| **Notes** | Full-screen **Snap Notes** (*Ideas, Receipts & Voice Memos*) journal/ledger with pages, tags, typed notes, **✍️ Handwrite** sketch pad (finger, Apple Pencil, or S Pen with blank/lined paper, Black/Blue/Red ink, sizes, eraser & undo), **Dictate**, **Record Memo**, and clear **Snap Photo** / **Add Photo** buttons. |
| **Tools** | Declutter lists (**Keep / Sell / Donate / Dump / Untouched 6+ mo**), **QR & Barcode Labels** (`Scan Label`, `Labels`), **CSV Exports**, **Backup (JSON)**, **Import / Merge Backup (JSON)**, **AI / Cloud Settings**, **Light / Dark**, live on-device storage readout, and **Open PackSnap Quick Guide**. |

**Minimal Top Bar & Universal `🏠 Home` Button:** Tap the **PackSnap** title or the **`🏠 Home`** button—available in the top bar **and inside every screen/modal** (Rename/Edit Box, Edit Item, Unsorted Inbox, Quick Snap, Tripod Mode, Snap Notes, Labels, Settings, and Quick Guide)—to safely auto-save your changes, stop any open camera/mic, and jump straight back to the main **Boxes** screen anytime.

---

## 2. Android vs. iPhone Build Summary

| Feature | **`v15.6 Android`** (`packsnap-android-v15.6-4tab.zip`) | **`v15.6 iPhone`** (`packsnap-iphone-v15.6-4tab.zip`) |
| --- | --- | --- |
| **Header badge** | `v15.6 Android` | `v15.6 iPhone` |
| **Best browser** | Android Chrome (great for a dedicated tripod phone) | iPhone Safari |
| **Tripod Mode mic** | Continuous auto-restart after pauses & transient errors | `webkitSpeechRecognition` with one gentle auto-restart + big **Tap to Speak / Resume** bar |
| **Screen awake** | Screen Wake Lock enabled automatically while Tripod Mode is open | Wake Lock where supported + `playsinline muted` inline camera previews |
| **Voice memos** | Defaults to `audio/webm` (`audio/webm;codecs=opus` with safe fallback) | Defaults to `audio/mp4` / `audio/aac` (with safe fallback) for reliable Safari playback |
| **Safe areas** | Standard mobile + bottom-tab inset padding | `viewport-fit=cover` + `env(safe-area-inset-top)` / `bottom` padding |

---

## 3. Built-In Offline `?` Help Buttons

Tap **`?`** in the top header to open the **PackSnap Quick Guide** anytime offline—or tap the small **`?`** buttons inside **Unsorted Inbox**, **Capture / Tripod Mode**, **Snap Notes**, and **Tools / Backup** to jump straight to that topic.

---

## 4. Voice Command Cheat Sheet (Capture → Tripod Mode)

Tap **`🔊 Test Voice`** inside Tripod Mode first to confirm your phone speaker volume and voice readback! Every saved item triggers a **bright full-screen white shutter flash** (plus a real rear LED torch pulse on supported **Android Chrome** devices; iPhone Safari restricts web apps from firing the real back LED flash, so iPhone uses the screen flash + chime), a **green confirmation banner**, a crisp chime, and **spoken readback** (*"Saved phone to Box 1"*).

**Keep Your Notes + AI Identification Side by Side:** Whenever AI identifies an item (in Tripod Mode **AI Auto-Label**, **Scan & Assign**, or **Inbox → Scan**), your spoken condition note (`not working`, `as is`, `used`, etc.), **status**, and **Est. Value** are **never overwritten**. Both appear side by side on item cards and in Search results, and Unsorted Inbox also includes a direct **`Save to Box`** button if you want to skip AI scanning entirely.

**Early-Frame Capture (no need to freeze!):** As soon as you start speaking, Tripod Mode grabs and locks your camera frame in memory (look for the **`Frame locked`** pill). When your voice command finishes 1–1.5 seconds later, PackSnap saves that locked early frame so the item is always in the photo even if you already started setting it down! Toggle **`⚡ Flash: ON`** anytime inside Tripod Mode.

| Action | Phrases to Say | Examples |
| --- | --- | --- |
| **Snap & name an item** | *"Capture / Record / Pack / Store / Log / Take / Add / Save / Snap / Put / Drop [item] to [box]"*, *"This is a [item]"*, or shorthand *"[item] to Box [#]"* | *"Capture phone to box one"*<br>*"Save toothpaste to box one"*<br>*"Phone to box two"* |
| **Bare snap** | *"Snap"*, *"Save"*, *"Photo"*, *"Take picture"* | *"Snap"* → saves to active box / **Unsorted Inbox** |
| **Switch active box** | *"Box [#]"*, *"Switch to [box]"*, *"Go to [box]"*, *"Active box [box]"* | *"Box 1"*, *"Switch to Kitchen"* |
| **Condition, status & price** | Add comma-separated or spoken tags after the item/box: `keep / sell / donate / dump`, `$15 / twenty dollars / 15 bucks`, or phrases like `used`, `new`, `not working`, `as is`, `broken`, `needs batteries`, `missing lid` | *"Capture drill to box 1, not working, as is"*<br>*"Save kettle to box 2, sell, twenty dollars"*<br>*"Save toaster to box 2 used 15 dollars sell"*<br>*"Add radio, needs batteries, donate"* |
| **Tag the last saved item** | *"Mark last …"*, *"Tag last …"*, *"Add note …"* | *"Mark last as is, not working"*<br>*"Tag last used"*<br>*"Add note missing charger"* |
| **Undo last action** | *"Undo last"*, *"Undo"*, *"Delete last"*, *"Remove last"*, *"Cancel last"*, *"Oops"* | *"Undo last"* → removes the last snapped item or note & speaks confirmation |
| **What's in a box?** | *"What's in Box [#]"*, *"Read Box [#]"*, *"List Box [#]"*, *"Check Box [#]"* | *"What's in box 1?"* → speaks count + up to 6 item names |
| **Add to Snap Notes** | *"Add to my notes …"*, *"Note to self …"*, *"Take a note …"*, *"Remember to …"* | *"Note to self buy label tape"* |

---

## 5. Auto-Save, Backups & Switching Between v14.6 ↔ v15.6 / Android ↔ iPhone

- **Same format as v14.6:** IndexedDB (`packsnap_db`), `localStorage` fallback, `notebookPages`, and JSON Backup / Safe Merge are **100% identical**.
- **Moving or merging data:** Open **Tools → Backup (JSON)** on one phone/site, open that `.json` file on the other, and tap **Tools → Import / Merge Backup (JSON)** → **Merge with Current Data (Recommended)**.
- **1-Tap Quick Snap shortcut:** Add `?quicksnap=1` (or `#quicksnap`) to the end of your PackSnap URL when saving a Home Screen shortcut to jump straight to **Snap Photo Now**.

---

## 6. Uploading to GitHub / Cloudflare Pages

1. Unzip **`packsnap-android-v15.6-4tab.zip`** or **`packsnap-iphone-v15.6-4tab.zip`**.
2. Upload lowercase **`index.html`** and **`README.md`** right at the root of your repo (no subfolders).
3. Wait **~30 seconds** for Cloudflare Pages to deploy, then refresh your phone and confirm **`v15.6 Android`** or **`v15.6 iPhone`** in the top bar.
4. Keep **one consistent URL per phone** so saved data stays in one place.
