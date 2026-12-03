# Denassist — Dementia Helper App (Demo)

**App name:** Denassist
**Prepared by:** Mohammad Faizal Bin Zainal (Faizal)
**Date:** 2 December 2026
**File:** Denassist_app.html

## What it is

Denassist is a simple helper app for a person living with dementia, and for their caregiver.

Person view — one screen, big text, big buttons:
- Today: the date, the time, and what is next — one thing only.
- Today list: breakfast, medicine, a walk, lunch, water, rest, dinner, evening medicine. Each item has a "Mark as done" button.
- Who is this?: photos are shown as initials — Mei (daughter), Ahmad (son), Lina (caregiver), Dr Tan (doctor).
- Help button: one big button that contacts the caregiver, Lina.

Caregiver view — for Lina:
- Today's checklist, what is done, what was missed, and a count of how many tasks are done.

## Demo data only

All people, names and reminders in this demo are made up, for class presentation only. No real patient details are used.

## Safety check — person view

When the person taps "Mark as done", Denassist asks: Is "[task name]" completed? Please ask your caregiver or a family member to check it before it is marked as done.

The task is then marked "Waiting for caregiver to check" — it is not marked as done yet. Only the caregiver can check it and mark it as done, in the caregiver view. This stops the patient checking items off without the caregiver or family members knowing.

## Person view backdrop

The person view has a calm, positive backdrop: a warm sunrise with a smiling sun, a soft rainbow, and a gentle garden with flowers at the bottom. At the top is an encouraging message: "You are loved. Today is a good day. One step at a time — you are doing well." When a task is marked as done, the person view shows "Well done — [number] thing(s) finished!". The cards stay plain white so the text stays easy to read.

## Caregiver view backdrop

The caregiver view has a calm, steady backdrop: soft greens, mountains, and a sunrise. At the very top, centred, is the header "Caregiver View" with "Steady, step by step — you are not alone" underneath. Below it is a banner: "You are not alone. Caring is hard, and it matters. One day at a time — your care is what keeps Ahmad safe and loved." The checklist has a progress bar showing how many tasks are done, with "Keep going — every small step counts." There is also a "Take a breath, too" box, and trees at the bottom with "Like a tree, you grow stronger by standing through every season."

## What it cannot do

- It does not diagnose, treat, or give medical advice.
- It does not track a person without their family's agreement.
- It is a helper, not a replacement for a person being there.
- The Help button in this demo does not make a real call.

## Setup page

Before you can use Denassist, a setup page appears first. Enter your name and choose your role: Patient, Doctor, Caregiver, Spouse, Son, Daughter, Parent, Siblings, Grandkids, or Others. If you choose Others, a text box appears — type your role there and it is saved.

You can add more than one person. Setup is saved on the device you use.

## Photos

On the setup page you can upload a photo of each person (optional). The photo appears in the person view under "Who is this?", so the patient can recognise the person by face, not just by name. If no photo is added, their initials are shown instead.

Can a photo be stored in Denassist_users.csv? No. A CSV file is text only — it cannot hold a photo. What the CSV holds is the photo's file name, in a photo_file column.

Recommended place to store the photo: a folder in Google Drive called Denassist_photos, inside the builds folder. Save each photo there as Denassist_photo_<name>.jpg — for example, Denassist_photo_Mei.jpg. The CSV then says which photo belongs to which person, and the app shows the photo in the person view.

In this demo, the photo you upload is also kept in the app on your device, so it shows straight away in "Who is this?".

Test avatars: 10 test avatars are in the Denassist_photos folder in Google Drive, one for each role — Denassist_avatar_Patient.jpg, Denassist_avatar_Doctor.jpg, Denassist_avatar_Caregiver.jpg, Denassist_avatar_Spouse.jpg, Denassist_avatar_Son.jpg, Denassist_avatar_Daughter.jpg, Denassist_avatar_Parent.jpg, Denassist_avatar_Siblings.jpg, Denassist_avatar_Grandkids.jpg, Denassist_avatar_Others.jpg. Each is a Lego-style block figure (yellow head, smiling face, different hair and outfit for each role), with the role name underneath. No initials are used anywhere. These are for testing only, not real people. In the app, people without a photo also get a Lego-style figure instead of initials.

## Saving setup to Google Drive

Denassist is a single HTML file, so it cannot write directly into Google Drive by itself. On the setup page (and in the app, under Setup), tap "Save setup as CSV — Denassist_users.csv". That downloads Denassist_users.csv with columns name, role, date_setup, photo_file. Save that file in the Google Drive builds folder. A blank Denassist_users.csv with the same columns is already in the builds folder.

## Log in — caregiver view and Admin setup

When Denassist opens, it asks who is using it.

- If you are the patient or family, tap "I am the patient or family" — only the person view loads. The caregiver view stays hidden.
- If you are the caregiver, tap "I am the caregiver" and enter the caregiver password. After the password is checked, both the person view and the caregiver view load.
- Setup is for the Admin only. Tap "Setup (Admin only)" and enter the admin password.

Passwords: only the Admin can set or change passwords, in Setup, after logging in as Admin. The caregiver has no way to set a password. The default caregiver password is CARE and the default admin password is Admin1 — please change both in Setup after your first log in, because these defaults are written in the app file and anyone who reads it can see them. Changed passwords are saved only in that browser, never sent anywhere.

Important: this is a class demo. A password in a single HTML file is not real security — anyone who can open the file can bypass it. Do not use Denassist for real patient data.

## Chatbot

There is a "Chat" button at the bottom right of the app. It opens the Denassist Helper chatbot, which answers simple questions about the app and has "Admin log in" and "Caregiver log in" buttons — tapping one opens the password prompt. The Admin logs in by typing the admin password into that chatbot, or into the Setup prompt.

There is only one chatbot in the app — the Denassist Helper. It now answers 10 FAQ questions: what Denassist is, who Ahmad is, how to set it up, what roles can be chosen, why the caregiver checks tasks, the passwords, the HELP button, medical advice, where data is kept, and what to do if the app stops working. An earlier Tidio live-chat script was removed, because it added a second chat bubble ("Chat with us") on top of the Helper, and Tidio cannot check passwords. If you want Tidio live chat back as well, tell me and I will add it again.

## How to run it

Open Denassist_app.html in a browser. No sign-in needed.

## How to update it

Edit the reminders and faces in Denassist_app.html.

## If it stops working

Contact Admin.

## Owner

Admin.
