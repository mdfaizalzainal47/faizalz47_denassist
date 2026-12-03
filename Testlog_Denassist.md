# Test Log — Denassist

**App:** Denassist — dementia helper app for a person living with dementia and their caregiver
**From:** Mohammad Faizal Bin Zainal (Faizal)
**Date:** 2 December 2026
**App file:** `Denassist_app.html` (single HTML file)
**Live app:** https://mdfaizalzainal47.github.io/faizalz47_denassist/
**Repo:** https://github.com/mdfaizalzainal47/faizalz47_denassist
**Drive folder:** BW-Pair-01 / builds

This document logs, in order, every prompt and enhancement from the start of Denassist to the end of its development, with the test done for each and the fix made. All data in the app is made up, for class demonstration only. No real patient data is used.

## Prompts and enhancements — in order

### 1. Build the app (first prompt)
**Prompt:** Build an app to assist dementia patients.
**What was built:** Denassist, a single HTML file. Demo person "Ahmad, age 78", made up data only, clearly labelled demo. Person view: date/time, "Next" (one thing only), 8 tasks (8:00 am Breakfast; 9:00 am Morning medicine — 1 tablet with water; 10:00 am Walk with Mei — 20 minutes; 12:30 pm Lunch; 2:00 pm Drink a glass of water; 3:00 pm Rest and listen to music; 6:00 pm Dinner; 8:00 pm Evening medicine — 1 tablet with water), "Who is this?" faces, big red "HELP — Call Lina" button (demo only, makes no real call, shows a "stay where you are" message). Caregiver view: checklist for Lina, done/missed summary. Limits stated on the page and in the readme: it does not diagnose, treat, or give medical advice; it is not a replacement for a person being there.
**Test:** TL-01. **Fix:** None — base build passed.

### 2. Caregiver checklist sync
**Prompt:** Make the caregiver view tick the same tasks as the person view.
**What was built:** The caregiver view got the same tick/untick buttons as the person view. Both views share one `done` set, so ticking in either updates both, plus the count and the "What was missed?" list.
**Test:** TL-02. **Fix:** None — sync worked both ways.

### 3. Person-view safety prompt
**Prompt:** The patient should not mark a task done by himself — the caregiver must check it first.
**What was built:** Tapping "Mark as done" in the person view opens a prompt naming the task: "Is '[task]' completed? Please ask your caregiver or a family member to check it before it is marked as done." with "Yes, ask my caregiver to check" / "Not yet". On yes the task goes to a `pending` set, shows "Waiting for caregiver to check" in the person view and "waiting for caregiver check" plus a "Check and mark as done" button in the caregiver view. Only the caregiver can move it to done. Person-view done buttons are disabled once done. The caregiver can still tick/untick directly.
**Test:** TL-03. **Fix:** None — the flow worked as designed.

### 4. Setup page before use
**Prompt:** Add a setup page first, so people, roles, and photos can be set up, and save the setup as a CSV.
**What was built:** A setup view shown first. Fields: name, role dropdown, optional photo, "Add this person", list of people set up (with Remove), "Continue to Denassist". Users are stored in the browser (`localStorage` key `denassist_users`) and shown again on later visits; a Setup button in the app returns to it. Final role list, after two corrections from the user: Patient, Doctor, Caregiver, Spouse, Son, Daughter, Parent, Siblings, Grandkids, Others. Choosing Others shows a text box; the typed role is saved as the role (tested: "Neighbour" saved as Neighbour). A static HTML file cannot write directly into Google Drive — this was told to the user plainly. The app has a "Save setup as CSV — Denassist_users.csv" button that downloads a CSV; the user saves that file in the builds folder. `Denassist_users.csv` in Drive is a blank template, columns `name,role,date_setup,photo_file`.
**Corrections during this step:** "Family Members (Spouse)" was renamed to "Spouse" at the user's request; "Caregiver" was then added after Doctor, at the user's request.
**Test:** TL-04. **Fix:** Role list corrected twice, as above.

### 5. Photo upload and Lego-style avatars
**Prompt:** Add a photo upload in Setup, and use Lego-style profile photos, not initials.
**What was built:** Setup has "Photo (optional) — so the patient can recognise you", with preview. The photo shows in the person view "Who is this?" section. A photo cannot be stored in `Denassist_users.csv` — a CSV is text only; the CSV holds the photo's file name in a `photo_file` column, and the photo file itself should live in the Denassist_photos Drive folder as `Denassist_photo_<name>.jpg`. In the demo the uploaded photo is also kept as a data URL in `photo_data` on the device so it displays immediately. 10 role avatars were made with Python PIL and placed in Denassist_photos (local, Drive, and later GitHub).
**Correction during this step:** The first avatars used initials — the user said "Dont use initials please. Use Lego alike kind of profile photos", so all 10 were redrawn as Lego-style block figures (yellow head, smiling face, distinct hair/hat/outfit per role — Doctor white coat, Caregiver bun, Daughter bow, Parent glasses — role name underneath, no initials). The initials fallback was also removed from the app itself: people without a photo now get an inline Lego-style SVG figure, including the four demo faces (Mei Daughter, Ahmad Son, Lina Caregiver, Dr Tan Doctor).
**Test:** TL-05. **Fix:** All 10 avatars redrawn; initials removed from the app.

### 6. Person-view backdrop
**Prompt:** Add a backdrop to the person view that resonates with dementia, and show a sample before applying. Then add graphics for positivity.
**What was built:** Preview shown first as an in-chat widget: warm sunrise, soft clouds, cream-to-soft-green gradient, gentle garden at the bottom, white cards. The user said "Nice touch! would you be able to add some graphics for positivity?" A second preview added: smiling sun, soft rainbow, two butterflies, encouraging banner "You are loved. Today is a good day. One step at a time — you are doing well.", flowers in the garden, and a "Well done — one thing finished!" message when a task is done. The user said yes; it was applied to the person view only.
**Test:** TL-06. **Fix:** None — applied only after the user approved the preview.

### 7. Caregiver-view backdrop
**Prompt:** Add a backdrop to the caregiver view on the theme of perseverance, "you are not alone", and show a sample before applying.
**What was built:** Preview: steady mountains, sunrise, "You are not alone" banner ("Caring is hard, and it matters. One day at a time — your care is what keeps Ahmad safe and loved.", with family/friends/community walking with you), progress bar with "Keep going — every small step counts.", "Take a breath, too" box ("You cannot pour from an empty cup…"), trees at the bottom with "Like a tree, you grow stronger by standing through every season".
**Correction during this step:** The user said "The heade caregiver view mus be at the top and centre of the app" — the revised preview put a centred "Caregiver View" header with "Steady, step by step — you are not alone" at the very top, mountains/sunrise underneath. The user said "Bingo! apply please" — applied.
**Test:** TL-06. **Fix:** Caregiver header moved to the top and centred, as requested.

### 8. Publish on GitHub
**Prompt:** Publish Denassist on GitHub, repo name `faizalz47_denassist`.
**What was built:** The repo was created by the user (the Muse GitHub app could read but not write it at first — 403 "Resource not accessible by integration" — so the user created the public repo and included it in the app's repository selection, then said "Try AGAIN"). Snapshot push of `index.html`, `README.md`, `Denassist_users.csv`; GitHub Pages enabled via the user's Chrome browser (Settings > Pages, Deploy from a branch, main, /(root)). Live URL: https://mdfaizalzainal47.github.io/faizalz47_denassist/. The 10 avatar JPGs could not go in the snapshot push (binary), so they were uploaded through the GitHub web UI into `Denassist_photos`, commit `525d3f3` ("Add Denassist test avatars", 2 Dec 2026 16:02 SGT), and verified via the GitHub API: all 10 files listed on main.
**Test:** TL-07. **Fix:** Repo access fixed by the user including the repo in the GitHub app selection; avatars uploaded separately because the snapshot push takes text files only.

### 9. Login gates and chatbot
**Prompt:** Caregiver view for the caregiver only; on opening Denassist, ask if the caregiver is logging in — if not, person view only; if yes, a password must be entered and verified, then both views load; Setup and Save setup are for Admin only; Admin logs in by entering a password via the chatbot; design a chatbot using Tidio.
**What was built:** Entry modal on load: "Who is using Denassist now?" — "I am the patient or family - person view only" (hides the caregiver button, person view only); "I am the caregiver - log in" opens the caregiver password modal. Caregiver password modal: correct password sets `caregiverIn`, shows the caregiver button, opens the caregiver view; wrong password shows "Wrong password. The person view will load only." Setup is Admin-gated: the button was "Setup (Admin only)" and called `askAdmin()`, which opens the admin password modal; if no admin password had been set yet, it went straight to Setup so the Admin could create one. Passwords are created by the Admin in Setup (yellow "Admin passwords" box, min 4 characters), stored only in that browser's localStorage, never sent anywhere and never written into the app file. No password was ever asked for, typed, or saved by the assistant. The user was told plainly: this is a class demo, a password in a single HTML file is not real security, anyone who can open the file can bypass it, do not use Denassist for real patient data, and do not reuse a real password. Chatbot: a fixed "Chat" button opens the in-app "Denassist Helper" panel (simple keyword answers about marking done, caregiver login, admin/setup, help, password; plus "Admin log in" and "Caregiver log in" buttons that open the respective password prompts — this is how the Admin logs in via the chatbot). The Tidio live-chat script (code.tidio.co/itnmrhef9rhmndixd0c40o6bf3dxpuxi.js) was also embedded at this step.
**Test:** TL-08. **Fix:** None at this step — gates and chatbot worked; the Tidio problem came later (see item 12).

### 10. Overlap bug fix
**Prompt (with screenshot, 2 Dec 2026 16:27 SGT):** The person view was overlapping, and the user could not go to Setup for the password.
**Root cause:** The login modal (`.modal`) had no z-index while `#person.box` and `.encourage` have z-index 1, so the cards painted over the modal — its buttons were hidden and unclickable, and the modal overlay blocked clicks on Setup; the sun/rainbow (absolute, at the top of `#person`) also overlapped the banner.
**Fix:** `.modal` given `z-index:100` (card 101), chat button/panel lowered to z-index 60; sun/rainbow wrapped in a new `.person-sky` header strip (96px high) so they cannot overlap cards; a "Go to Setup to create passwords" button added to the caregiver password modal, calling `goToSetupFromGate()` (closes all modals, opens Setup); `openSetup()` also closes the entry modal. Pushed to GitHub: commit `cfbad944` ("Fix login pop-up overlapping person view and add Setup link from caregiver login").
**Test:** TL-09. **Fix:** Applied as above; the "Go to Setup" button was later removed (see item 11).

### 11. Hide setup buttons, then default passwords
**Prompt 1:** "please do not show the setup boxes in both person and caregiver view".
**Fix:** The "Setup (Admin only)" and "Save setup as CSV" buttons were removed from the person/caregiver header. The header now shows only "Person view" (and "Caregiver view" when a caregiver is logged in). Setup stayed reachable via the chatbot's "Admin log in" button and via the caregiver log-in pop-up's "Go to Setup" button; "Save setup as CSV" stayed inside the Setup page itself. Pushed to GitHub, commit `2b3c1fde`.
**Prompt 2:** "only admin can setup passwords. Do not give the option to caregiver to set password. Default caregiver password is CARE. Default admin password is Admin1".
**Fix:** The "Go to Setup to create passwords" button was removed from the caregiver log-in modal, and `goToSetupFromGate()` was removed. Defaults were set in the app: caregiver CARE, admin Admin1, used when no password is stored. Setup now always asks for the admin password first — the no-password shortcut to Setup was removed. The Setup password box now says only the Admin can change passwords, and the defaults should be changed after the first log in, because they are written in the app file. Pushed to GitHub, commit `66e364fb`.
**Test:** TL-08 (re-run). **Fix:** As above.

### 12. Two chatbots
**Prompt (with screenshot, 2 Dec 2026 16:49 SGT):** "why there are 2 chatbots?"
**Root cause:** Two chats had been added: the green "Chat" button (the Denassist Helper built into the app, which answers questions and has the Admin and caregiver log-in buttons) and the blue Tidio "Chat with us" bubble (the live-chat script added in item 9). They sat on top of each other, and Tidio cannot check passwords anyway.
**Fix:** The Tidio script was removed. Only the Denassist Helper remains. The readme was updated to say so, and that Tidio can be added back if live human chat is wanted. Pushed to GitHub, commit `bce6d885`.
**Test:** TL-10. **Fix:** As above.

### 13. Logo splash screen at launch
**Prompt:** "why the person view is shown in the background when the app is launch? can you replace it with a logo of Denassist? Therefore design a logo to show this app is to assist person with dementia. show me a sample first".
**Root cause:** The welcome pop-up was a see-through dark layer on top of the app. The person view was already loaded underneath it, so it showed through, dimmed.
**Fix:** A logo was designed and shown as a sample first: a warm, smiling sun-head in the middle (a friendly face, a new day, a clear mind), caring hands underneath it holding it gently, a small heart, the name "Denassist", the tagline "Caring for minds, one day at a time", and "Helping people living with dementia — and the people who care for them." The user said "yes pls". The entry screen was made solid (opaque, cream-to-soft-green gradient) with the logo on it, so nothing from the person view shows through. The logo was saved as `Denassist_logo.svg` in the builds folder and in the GitHub repo. Pushed to GitHub, commit `7808acd0`.
**Test:** TL-10. **Fix:** As above.

### 14. Six-Box Canvas
**Prompt:** "Now that the app is done, help me to complete the 6-box-canvas" — then: make it into a diagram, show a sample; connect the boxes in order with a professional connector; make it fun; then: too kiddish, make it light hearted and yet impactful; have the text wrapped in a box; do not remove the stepper; add some graphics related to each box; save it as a JPEG.
**What was built:** `Denassist_six_box_canvas.md` — the six boxes from the Ba Wang canvas, mapped to Denassist: Box 1 User persona, Box 2 Risk scenario, Box 3 Input spec, Box 4 Output expectation, Box 5 Validation check, Box 6 Data governance. Then a diagram, in stages: plain 2-by-3 grid; connected in order with green arrows (snake flow: 1 → 2 → 3 across the top, down, 4 → 5 → 6 back across the bottom); a fun version (rejected — too kiddish); a light-hearted yet impactful version ("A day with Ahmad", one impact line per box: dignity first, safety designed in, less data more trust, calm not noise, it works when it matters, his story stays his own); text wrapped in a box per step; the stepper (numbered circles joined by a vertical line) kept; a graphic added to each box (people, warning triangle, form with photo, phone, checklist, shield). Saved as `Denassist_six_box_canvas.jpg` (760 × 1424), rendered with Python PIL, checked by reading the image back — first render had text running under the graphics, so the text width was narrowed and it was re-rendered clean. The JPEG is in the builds folder in Google Drive; the matching HTML (`Denassist_six_box_canvas_diagram.html`) is in the GitHub repo, commit `cfa0a8c1` (the JPEG itself cannot go through the text-only GitHub snapshot push).
**Test:** TL-10. **Fix:** Text width narrowed after the first render overlapped the graphics.

## Test logs

### TL-01 — Base app loads, 8 tasks, faces, HELP button
**Date:** 2 Dec 2026. **Tested:** Open the app; check the person view shows today's date, the time, "Next" (one thing only), the 8 tasks with times, "Who is this?" faces, and the big red HELP button; check the caregiver view shows the checklist and the done/missed summary.
**Expected:** All 8 tasks present, HELP button visible, limits stated on the page.
**Result:** Pass. No fix needed.

### TL-02 — Caregiver checklist sync
**Date:** 2 Dec 2026. **Tested:** Tick a task in the caregiver view; check the person view. Untick it in the person view; check the caregiver view. Check the count and the "What was missed?" list.
**Expected:** Both views show the same done state, count, and missed list.
**Result:** Pass — ticking task 1 changed both views to "Done", unticking changed both back. No fix needed.

### TL-03 — Person-view safety prompt and caregiver check
**Date:** 2 Dec 2026. **Tested:** In the person view, tap "Mark as done" on a task; answer "Yes, ask my caregiver to check"; check both views; in the caregiver view tap "Check and mark as done"; check both views again.
**Expected:** After the prompt, the task shows "Waiting for caregiver to check" in both views and is still 0 done; after the caregiver check, both views show "Done".
**Result:** Pass. No fix needed.

### TL-04 — Setup page, roles, and CSV export
**Date:** 2 Dec 2026. **Tested:** Open Setup; add a person with each role; choose Others and type "Neighbour"; save; check the person appears in the setup list and on later visits; tap "Save setup as CSV" and check the downloaded file.
**Expected:** All 10 roles available, "Neighbour" saved as the role, setup saved on the device, CSV columns `name,role,date_setup,photo_file`.
**Result:** Pass, after two fixes — "Family Members (Spouse)" renamed to "Spouse", and "Caregiver" added after Doctor, both at the user's request. Note: an early Node test of the photo code failed with "USERS is not defined" because `let` in `eval` is scoped; re-testing with the `vm` module passed — faces, photo, setup list, and CSV row all correct.

### TL-05 — Photo upload and Lego-style avatars
**Date:** 2 Dec 2026. **Tested:** Upload a photo in Setup; check it shows in "Who is this?" in the person view; check the CSV holds only the photo file name; check all 10 role avatars in Drive and in the GitHub repo; check no initials appear anywhere.
**Expected:** Photo shows in the person view; CSV is text only; 10 avatars, one per role, Lego-style block figures with role names underneath.
**Result:** Pass, after the fix — the first avatars used initials; all 10 were redrawn as Lego-style figures, and the initials fallback was removed from the app (people without a photo get an inline Lego-style SVG figure).

### TL-06 — Person-view and caregiver-view backdrops
**Date:** 2 Dec 2026. **Tested:** View the preview widgets before applying; check the person view after applying (sun, rainbow, butterflies, encouraging banner, flowers, "Well done" message); check the caregiver view after applying (mountains, sunrise, "You are not alone" banner, progress bar, "Take a breath, too" box, trees); check the caregiver header position.
**Expected:** Backdrops apply to the right view only; caregiver header at the top and centre.
**Result:** Pass, after the fix — the first caregiver preview had the header below the mountains; it was moved to the very top and centred, and the user said "Bingo! apply please". Progress bar check: 3 tasks done → text "3 of 8 done today…", bar width 38%.

### TL-07 — GitHub publish and live site
**Date:** 2 Dec 2026. **Tested:** Open https://mdfaizalzainal47.github.io/faizalz47_denassist/; check the setup page, person view, and caregiver view load; check the repo has `index.html`, `README.md`, `Denassist_users.csv`; check all 10 avatars are listed in `Denassist_photos` on main via the GitHub API.
**Expected:** Live site loads; repo contents match the local files.
**Result:** Pass, after two fixes — the first push failed with 403 "Resource not accessible by integration" (the GitHub app could read but not write the repo); the user created the repo and included it in the app's repository selection, and the push then succeeded (commit `110cffc5`). The avatars could not go in the snapshot push (binary), so they were uploaded through the GitHub web UI (commit `525d3f3`) and verified via the API.

### TL-08 — Login gates and default passwords (re-run after item 11)
**Date:** 2 Dec 2026. **Tested:** Open the app; tap "I am the patient or family" and check only the person view loads and the caregiver button stays hidden; tap "I am the caregiver - log in" and enter CARE (default) — check the caregiver view opens; enter a wrong password — check it is refused with "Wrong password. The person view will load only."; open Setup via the chatbot's "Admin log in" and enter Admin1 (default) — check Setup opens; check the Setup buttons do not appear in the person or caregiver view.
**Expected:** CARE opens the caregiver view, Admin1 opens Setup, wrong passwords are refused, no Setup buttons in the person or caregiver view.
**Result:** Pass. Fixes applied in this round: the "Go to Setup to create passwords" button was removed from the caregiver log-in (only the Admin can set passwords), the "Setup (Admin only)" and "Save setup as CSV" buttons were removed from the person/caregiver header, and the defaults CARE / Admin1 were set. Open item: change both defaults in Setup after the first log in — they are written in the app file, which is public on GitHub.

### TL-09 — Overlap bug (screenshot, 2 Dec 2026 16:27 SGT)
**Date:** 2 Dec 2026. **Tested:** Open the app on the live link; check the welcome pop-up sits on top of the person view and its buttons can be tapped; check Setup can be reached; check the sun/rainbow do not overlap the banner or the cards.
**Expected:** Pop-up fully visible and clickable; Setup reachable.
**Result:** Fail on first check, then Pass after the fix — root cause: the login modal had no z-index while the person-view cards have z-index 1, so the cards painted over the modal. Fix: `.modal` given `z-index:100`, chat button/panel lowered to z-index 60, sun/rainbow wrapped in a `.person-sky` header strip (96px high), "Go to Setup to create passwords" button added to the caregiver password modal (later removed in item 11), `openSetup()` also closes the entry modal. Node tests: modal CSS present, sky strip present, `askCaregiver()` → `goToSetupFromGate()` and `enterAsPerson()` → `askAdmin()` both ran without error. Pushed to GitHub, commit `cfbad944`.

### TL-10 — One chatbot, logo splash screen, and canvas diagram
**Date:** 2 Dec 2026. **Tested:** Open the live app and count the chat buttons; check the launch screen is solid and shows the Denassist logo with no person view behind it; check the chatbot answers questions and its "Admin log in" / "Caregiver log in" buttons open the password prompts; read back `Denassist_six_box_canvas.jpg` and check no text is hidden behind the graphics.
**Expected:** One chatbot only; solid logo splash at launch; canvas JPEG clean.
**Result:** Pass, after three fixes — (1) the Tidio script was removed, leaving only the Denassist Helper chatbot (commit `bce6d885`); (2) the entry screen was made solid with the Denassist logo (commit `7808acd0`); (3) the first canvas JPEG render had text running under the graphics, so the text width was narrowed and it was re-rendered clean (760 × 1424).

### 15. FAQ answers loaded into the Helper chatbot
**Prompt:** "Create about 10 questions and answers" — shown as a sample first, then: "load this the answers in the helper chatbot".
**What was built:** The 10 FAQ answers were added to the Helper chatbot's `sendChat()` keyword matching: what Denassist is, who Ahmad is, how to set it up, roles, why the caregiver checks tasks, passwords, HELP button, medical advice, where data is kept, and what to do if the app stops working. The old fallback answer that pointed to the Tidio chat bubble was also fixed — Tidio was already removed, so the fallback now lists what the Helper can answer.
**Test:** All 10 questions were typed into the chatbot in a Node test — first run 9 of 10 matched ("How do I set it up?" fell through to the fallback, because "set it up" is not "setup"); the setup keyword was widened to "set up" / "set it up" and the re-test passed 10 of 10. No Tidio references remain in the app file.
**Fix:** Setup keyword widened, as above.

## GitHub commits (in order)
- `110cffc5` — Publish Denassist dementia helper app (plus GitHub "Initial commit" `c7f8325b` underneath)
- `525d3f3` — Add Denassist test avatars (via GitHub web UI)
- `d82664d5` — Login gates + chatbot
- `cfbad944` — Fix login pop-up overlapping person view and add Setup link from caregiver login
- `2b3c1fde` — Hide Setup and Save setup buttons from person and caregiver views
- `66e364fb` — Set default caregiver and Admin passwords, Admin-only password changes
- `bce6d885` — Remove Tidio script so only the Denassist Helper chatbot remains
- `7808acd0` — Add Denassist logo splash screen at launch
- `8c275a90` — Add Denassist six-box canvas
- `cfa0a8c1` — Add six-box canvas diagram HTML

## Files
- App: `Denassist_app.html` — also `index.html` in the GitHub repo
- Logo: `Denassist_logo.svg`
- Readme: `Denassist_readme.md`
- Users CSV: `Denassist_users.csv` — columns name, role, date_setup, photo_file
- Avatars: `Denassist_photos/Denassist_avatar_<role>.jpg` — 10 files, one per role
- Six-Box Canvas: `Denassist_six_box_canvas.md`
- Canvas diagram: `Denassist_six_box_canvas.jpg` (JPEG, in Drive) and `Denassist_six_box_canvas_diagram.html` (in the GitHub repo)
- This test log: `Testlog_Denassist.md`
