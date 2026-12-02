# Denassist — Six-Box Canvas

**App:** Denassist — dementia helper app for a person living with dementia and their caregiver
**From:** Mohammad Faizal Bin Zainal (Faizal)
**Date:** 2 December 2026
**Live app:** https://mdfaizalzainal47.github.io/faizalz47_denassist/
**Repo:** https://github.com/mdfaizalzainal47/faizalz47_denassist
**App file:** `Denassist_app.html` (single HTML file)
**Status:** Built and live. This canvas records what each box means for Denassist, what is done, and what is still open. Do not guess — open items are marked "to do on project day" or "to confirm".

## Box 1 — User persona

**The person living with dementia (demo person: Ahmad, age 78, made up)**
- Needs one thing at a time, in big text, with no menus to get lost in.
- Gets confused by multi-step forms and by too much on one screen.
- Needs familiar faces, not just names, to recognise who is who.
- Needs calm, not alarms piling up.

How Denassist answers this (done):
- Person view shows today's date, the time, and "Next" — one thing only.
- Today list has 8 items: Breakfast, Morning medicine, Walk, Lunch, Drink water, Rest, Dinner, Evening medicine.
- "Who is this?" shows photos (or a Lego-style figure if no photo), with name and role underneath.
- One big red HELP button, always on screen, to contact the caregiver.
- Warm, calm backdrop: smiling sun, soft rainbow, encouraging message "You are loved. Today is a good day.", flowers at the bottom. Cards stay plain white so text is easy to read.

**The caregiver (demo: Lina)**
- Needs to know what is done, what was missed, and what is waiting for a check — without phoning every hour.
- Needs reassurance too: caring is hard, and they are not alone.

How Denassist answers this (done):
- Caregiver view has the same checklist as the person view, with a progress bar ("3 of 8 done today. Keep going — every small step counts."), a "What was missed?" list, and a "Take a breath, too" box.
- Header at the top, centred: "Caregiver View — Steady, step by step — you are not alone", with mountains and a sunrise, and the banner "You are not alone. Caring is hard, and it matters."

**The Admin**
- Needs to set up people, roles, photos, and passwords, and to export the setup.

How Denassist answers this (done):
- Setup page: name, role, photo upload, and password changes. Setup is Admin-only.

## Box 2 — Risk scenario

**Biggest risk: the patient marking tasks as done without the caregiver or family knowing.**
- Fixed in the app: when the person taps "Mark as done", a prompt asks "Is '[task name]' completed? Please ask your caregiver or a family member to check it before it is marked as done."
- The task then shows "Waiting for caregiver to check" — it is not marked as done yet.
- Only the caregiver can check it and mark it as done, in the caregiver view.

**Risk: the wrong person opening the caregiver view or Setup.**
- Fixed in the app: when Denassist opens, it asks who is using it. Patient or family → person view only, caregiver view button stays hidden. Caregiver → must enter the caregiver password. Setup → must enter the admin password.
- Default passwords: caregiver CARE, admin Admin1. Only the Admin can change passwords, in Setup.
- Open item: change both defaults after the first log in — they are written in the app file, which is public on GitHub, so anyone who reads it can see them.

**Risk: the app being mistaken for medical advice.**
- Fixed in the app: the top of the app says "This app does not diagnose, treat, or give medical advice." The caregiver view repeats: "Denassist is a helper, not a replacement for a person being there."

**Risk: a pop-up hiding behind the page, so the user cannot tap anything.**
- Found 2 Dec 2026 from a screenshot: the welcome pop-up sat behind the person view, so its buttons were hidden and Setup could not be reached.
- Fixed: the pop-up now sits on top of everything, and the sun and rainbow have their own header strip so they cannot overlap the banner or the cards.

**Risk: two chatbots confusing the user.**
- Found 2 Dec 2026 from a screenshot: a green "Chat" button and a blue Tidio "Chat with us" bubble sat on top of each other.
- Fixed: the Tidio script was removed. Only the Denassist Helper chatbot remains.

## Box 3 — Input spec

Inputs Denassist takes, and what it does with them:

- **Setup — name and role:** name (text), role from a list: Patient, Doctor, Caregiver, Spouse, Son, Daughter, Parent, Siblings, Grandkids, Others. If Others is chosen, a text box appears — type the role there and it is saved.
- **Setup — photo (optional):** upload a photo so the patient can recognise the person. The photo appears in "Who is this?" in the person view. If no photo is added, a Lego-style figure is shown instead — no initials are used anywhere.
- **Passwords:** caregiver password and admin password, set or changed only by the Admin in Setup. Saved only in the browser on that device, never sent anywhere.
- **Tasks:** the 8 fixed tasks for the day, with times. There is no import function — tasks are not loaded from a file.
- **Chatbot questions:** typed into the Denassist Helper chat. It matches keywords (done, caregiver, admin, setup, help, password) and replies with a set answer.

What is NOT an input:
- No real patient data. All people, names, photos of real people, and reminders in the demo are made up.
- No location tracking, no medical records, no sign-in with an email account.

## Box 4 — Output expectation

What each user should see, and what Denassist actually shows:

**Person view (done):**
- Today's date, time, and "Next" — one thing only.
- Today list with "Mark as done" buttons, and "Well done — [number] thing(s) finished!" when tasks are done.
- "Who is this?" — photos or Lego-style figures, name and role.
- HELP button, and the encouraging message and flowers.
- Logo splash screen at launch: the Denassist logo (smiling sun-head held by caring hands), "Denassist", "Caring for minds, one day at a time", and the two choices — patient/family or caregiver log in. The launch screen is solid, so the person view does not show behind it.

**Caregiver view (done, caregiver login only):**
- Same checklist as the person view — ticking in one view updates the other.
- Progress bar, "What was missed?", and "Take a breath, too".
- "You are not alone" banner and the centred "Caregiver View" header.

**Admin / Setup (done, Admin login only):**
- People set up, with names, roles, and photo file names.
- Password changes (Admin only).
- "Save setup as CSV — Denassist_users.csv" — downloads a CSV with columns name, role, date_setup, photo_file.

**Chatbot (done):**
- One chatbot only: the Denassist Helper, from the green "Chat" button at the bottom right. It answers simple questions and has "Admin log in" and "Caregiver log in" buttons.
- It is built into the app (JavaScript keyword matching). It uses no platform, no server, and no AI service. Nothing is sent anywhere.

## Box 5 — Validation check

Checks done, and what they showed:

- **Checklist sync:** ticking a task in the caregiver view updates the person view, and ticking in the person view updates the caregiver view. Tested — ticking task 1 changed both views to "Done", unticking changed both back.
- **Caregiver check flow:** person taps "Mark as done" → prompt names the task → "Yes, ask my caregiver to check" → task shows "Waiting for caregiver to check" in both views, still 0 done → caregiver taps "Check and mark as done" → both views show "Done". Tested.
- **Passwords:** default caregiver password CARE opens the caregiver view; default admin password Admin1 opens Setup; wrong passwords are refused with "Wrong password." Tested.
- **Pop-up overlap fix:** after the fix, the welcome pop-up sits on top, and the "Go to Setup" path from the caregiver log-in was tested.
- **Setup buttons hidden:** the "Setup (Admin only)" and "Save setup as CSV" buttons no longer appear in the person or caregiver view. Tested — the header shows only "Person view" (and "Caregiver view" when a caregiver is logged in). Setup is still reachable from the chatbot's "Admin log in" button.
- **Live site:** https://mdfaizalzainal47.github.io/faizalz47_denassist/ loads and shows the setup page, the person view, and the caregiver view. Checked 2 Dec 2026.
- **Avatars:** 10 Lego-style test avatars, one per role, in `Denassist_photos` in Google Drive and in the GitHub repo. Each is a block figure with a different hair and outfit, with the role name underneath. No initials are used anywhere. Checked — 10 files, all present.

**To do on project day:**
- Run through the whole flow on a real phone, in front of the class: launch → logo screen → patient view → mark a task as done → caregiver check → caregiver view → chatbot.
- Check the app on a phone screen as well as on a desktop.

## Box 6 — Data governance (foundation)

What data is safe, and what Denassist does with it:

- **Demo data only.** All people, names, and reminders in Denassist are made up, for class demonstration only. No real patient details are used. Do not add any real patient data to the demo.
- **Photos:** a photo cannot be stored in a CSV file — a CSV is text only. The CSV holds the photo's file name (photo_file column). The photo file itself lives in the Denassist_photos folder in Google Drive, and in `Denassist_photos` in the GitHub repo, named `Denassist_photo_<name>.jpg`. Test avatars are named `Denassist_avatar_<role>.jpg`.
- **Setup data:** names, roles, and photo file names are saved in the browser on the device (localStorage) and can be exported as `Denassist_users.csv` (columns: name, role, date_setup, photo_file). The app cannot write directly into Google Drive by itself — the CSV download is how setup reaches Drive.
- **Passwords:** saved only in the browser on the device, never sent anywhere, and never written into the app file as a changed password. The defaults (CARE / Admin1) ARE written in the app file, so change them in Setup after the first log in.
- **Public repo warning:** the GitHub repo `faizalz47_denassist` is public. Anything put in it can be seen by anyone. Put demo data only in it — no real names, photos, or passwords you use anywhere else.
- **What the app cannot do:** it does not diagnose, treat, or give medical advice. It does not track a person. The HELP button in the demo does not make a real call.

## Open items — do not guess

- Change the default passwords (CARE / Admin1) in Setup after the first log in.
- Next update date for Denassist: to confirm. Leave it as "to confirm" rather than inventing a date.
- Confirm with the class / teacher whether the 8 fixed tasks are the right tasks for the demo, or whether they want different tasks.
- Data retention / deletion note for setup data: to confirm.
- Tidio live chat was removed because it duplicated the Helper chatbot. If live human chat is wanted as well, add the Tidio script back — to do on project day, only if the teacher asks for it.

## Files

- App: `Denassist_app.html` — also `index.html` in the GitHub repo
- Logo: `Denassist_logo.svg`
- Readme: `Denassist_readme.md`
- Users CSV: `Denassist_users.csv` — columns name, role, date_setup, photo_file
- Avatars: `Denassist_photos/Denassist_avatar_<role>.jpg` — 10 files, one per role
- Live app: https://mdfaizalzainal47.github.io/faizalz47_denassist/
- Repo: https://github.com/mdfaizalzainal47/faizalz47_denassist
