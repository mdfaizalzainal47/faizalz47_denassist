# Denassist — Readiness checklist and hand-over note

**Project:** Denassist — dementia helper app
**Date:** 2 December 2026
**Live app:** https://mdfaizalzainal47.github.io/faizalz47_denassist/
**Repo:** https://github.com/mdfaizalzainal47/faizalz47_denassist
**App file:** `Denassist_app.html` (single HTML file, in BW-Pair-01 / builds in Google Drive)

## Readiness checklist — ten checks before someone else uses it

### 1. What it is for
A one-page app to help a person living with dementia follow their day — one task at a time, in big clear text, with familiar faces — and to help their caregiver see what is done, what was missed, and what is waiting for a check.

### 2. Who will use it
- The person living with dementia (demo person: Ahmad, age 78, made up).
- Their caregiver (demo: Lina).
- The Admin, who sets up people, roles, photos, and passwords.

### 3. What data it uses (made-up or cleared only)
Made-up data only — no real patient data. Demo people, names, and reminders. The 8 fixed tasks for the day. Names, roles, and photo file names saved in the browser on the device, and exportable as `Denassist_users.csv` (columns: name, role, date_setup, photo_file). Photos live in the Denassist_photos folder; a CSV is text only, so it holds the photo's file name, not the photo itself.

### 4. Which tools and access it needs (as little as possible)
Just a browser and the link to the app. No account, no sign-in to any service, no app to install.

### 5. Where a person approves before it acts
- A task is only marked as done after the caregiver checks it: the person taps "Mark as done", the task waits for the caregiver to check, and only the caregiver can mark it as done.
- Setup and passwords are Admin-only: the caregiver cannot set a password, and Setup asks for the admin password first.
- The HELP button in the demo does not make a real call — it shows a "stay where you are" message.

### 6. What it cannot do well
- It does not diagnose, treat, or give medical advice, and it is not a replacement for a person being there.
- It only shows the 8 fixed tasks — there is no import function, and it does not show live or newer data.
- The chatbot is keyword matching built into the app, not AI — it answers set questions only.
- The passwords are not real security: they are stored in the browser, and the defaults (CARE / Admin1) are written in the app file. Change both in Setup after the first log in.

### 7. How to update it
- To change the app: edit `Denassist_app.html`, save it in the builds folder in Google Drive, and push the changed file to GitHub — Pages redeploys by itself in about a minute. No need to recreate the repo or re-enable Pages.
- To change the people set up: use Setup in the app, then tap "Save setup as CSV" and save `Denassist_users.csv` in the builds folder. The app cannot write directly into Google Drive by itself — the CSV download is how the setup reaches Drive.
- To change a chatbot answer: edit the `sendChat` part of `Denassist_app.html` — add or edit a keyword and its answer, then push the file as above.

### 8. Who owns it and checks its answers
Admin. The Admin owns the app, checks its answers, approves updates, and is the contact if it stops working.

### 9. What to do if it stops working
Contact Admin. Admin checks: refresh the live link; check the live link loads; check the GitHub repo and that Pages is still enabled; if a file was changed, check the latest push went through. If the live page looks old, wait about a minute — Pages can take a minute to show the new version.

### 10. Where it lives (the link)
https://mdfaizalzainal47.github.io/faizalz47_denassist/ — checked, it loads.

## Hand-over note — one page

**How to run it:** Open the link in a browser. The Denassist logo screen appears first. Tap "I am the patient or family" for the person view only, or "I am the caregiver — log in" and enter the caregiver password (default CARE) for the caregiver view. The Admin logs in through the Chat button, then "Admin log in" (default Admin1), to reach Setup. Change both default passwords in Setup after the first log in.

**How to update it:** Edit `Denassist_app.html` in the builds folder, push the changed file to GitHub, and wait about a minute for Pages to redeploy. For people set up, use Setup in the app and save the CSV in the builds folder.

**What to do if it fails:** Contact Admin. Refresh the link first, then check the GitHub repo and Pages. Do not use Denassist for real patient data — it is a class demo, with made-up data only.

## Open items — to do on project day
- Change the default passwords (CARE / Admin1) in Setup after the first log in.
- Next update date: to confirm.
- Confirm with the teacher whether the 8 fixed tasks are the right tasks for the demo, or whether different tasks are wanted.
- Data retention / deletion note for setup data: to confirm.
- Run through the whole flow on a real phone before presenting: launch → logo screen → patient view → mark a task as done → caregiver check → caregiver view → chatbot.
- Tidio live chat: to do on project day, only if the teacher asks for it — it was removed because it added a second chat bubble on top of the Helper chatbot.

## Files
- App: `Denassist_app.html` — also `index.html` in the GitHub repo
- Logo: `Denassist_logo.svg`
- Readme: `Denassist_readme.md`
- Users CSV: `Denassist_users.csv`
- Avatars: `Denassist_photos/Denassist_avatar_<role>.jpg` — 10 files, one per role
- Six-Box Canvas: `Denassist_six_box_canvas.md`
- Canvas diagram: `Denassist_six_box_canvas.jpg` (JPEG, in Drive) and `Denassist_six_box_canvas_diagram.html` (in the GitHub repo)
- Test log: `Testlog_Denassist.md`
- This checklist and hand-over note: `Denassist_checklist_and_handover.md`
