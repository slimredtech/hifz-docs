---
title: Wird – Privacy policy
permalink: /privacy/
lang: en
---

# Privacy policy

**English** · [Français](fr/) · [العربية](ar/)

_Last updated: 22 December 2026_

Wird ("وِرد", formerly Hifz Planner, "the app") is a daily companion for Muslims: Quran
memorization and revision, prayer times, adhkar, the mushaf, Ramadan, group khatm, and points
with optional leaderboards among people you choose. It is
developed by beyapps ("we"). This policy explains what data the app uses, why, where it is
stored, who can see it, and how to delete it.

**In short:** you do not need to give your name or email. The app creates an anonymous account so
your progress is backed up. We do not show ads and we do not sell data. Anonymous usage statistics
and crash reports (Firebase) help us improve the app; you can turn them off in Settings.

## 1. Data the app uses

### Stored on our server (Supabase)

| Data                                 | What it is                                                                                                                                                                                                                                    | Why                                                                                     |
| ------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| Account identifier                   | A random ID created on first launch (anonymous account). It contains no personal information.                                                                                                                                                 | To back up and sync your progress                                                       |
| Google account (only if you link it) | Your email address and the basic profile Google provides (name, profile picture link), and the Google account ID                                                                                                                              | To sign you in on another phone; the app shows only the email                           |
| Memorization progress                | For each page: whether it is memorized, when, its review schedule and your last rating                                                                                                                                                        | To plan your daily reviews                                                              |
| Review history                       | The page, date, type and rating (Good / Hard / Forgot) of each review                                                                                                                                                                         | Scheduling, streak and statistics                                                       |
| Settings                             | Daily targets, memorization direction, streak, the prayer or time chosen for your reminder, and which adhkar reminders are on                                                                                                                 | So your settings follow you to a new phone                                              |
| Activity days                        | The days you used the app, the number of reviews, whether the day's plan was completed, and which parts of the app you used that day (hifz, Quran, prayer times, adhkar, Ramadan, group khatm), never what you read or prayed                 | Streak across phones; to measure, in aggregate, whether the app helps people keep going |
| Display name (optional)              | A name you may choose for teachers, partners, group khatms and leaderboard circles (40 characters at most)                                                                                                                                    | Shown only to people you link with or share a group or circle with                      |
| Teacher and partner links (optional) | Who you are linked with, invite codes, weekly assignments (pages and a note of up to 140 characters)                                                                                                                                          | Teacher mode and accountability partner                                                 |
| Group khatm (optional)               | The groups you create or join (a group name of up to 40 characters, its code, the day it wants to finish by, its organiser), and which juz you took and read, and when                                                                        | To read the Quran together                                                              |
| Points                               | For each day: how many times you did each kind of counted action (for example pages reviewed, adhkar sets finished, tasbih rounds), and a random ID for each of your phones so that two phones never count twice. Never what you read or said | To keep your points, level and badges on all your phones                                |
| Leaderboards and circles (optional)  | Whether you share your points, the circles you create or join (a name of up to 40 characters and its code), and whether the weekly summary is on                                                                                              | To rank your week among people you chose                                                |
| Notification token (optional)        | If you are in a group khatm or share your points, and allow notifications: this phone's Firebase notification token, the app's language and the phone's difference from UTC (for example +1 hour), never its location                         | Group khatm news, and the weekly summary on Saturday morning at your local time         |

**Stays on your phone only:** the city or coordinates you choose for prayer times and reminders,
your language, theme and display options, your adhkar counts, the scores of your last 20 tajweed
checks (what was read and the remarks per rule, never audio), the page you reached in a group's juz and its reminder, the group invitation the app was installed from (read once from Google Play), your Ramadan khatm, fasting log and Ramadan reminders, backup files you export, and your scheduled
notifications. Prayer times are calculated on the phone.

**Your location (optional):** if you tap "Use my location", the app asks Android for your
approximate location once, on the phone, so that prayer times are computed for where you are.
Only coordinates rounded to about a kilometre, and the name of the nearest listed city, are kept,
on the phone; your location is never sent to us or to anyone else. The app cannot read your precise location or your location in
the background.

**Technical data:** like any online service, our hosting provider processes your IP address and
request logs to deliver and protect the service. We do not use them to identify you or to work
out your location, and they are kept only for a limited period set by the provider.

### Purchases (Google Play and RevenueCat)

Payments are handled entirely by **Google Play**; we never see your card details. We use
**RevenueCat** to check your purchases. It receives your random account identifier and your
purchase history (product, dates, price, country/currency). Whether you supported the app is kept on
your phone and with them, not on our server. See RevenueCat's privacy policy:
<https://www.revenuecat.com/privacy>.

### Mushaf pages (Tarteel and GitHub)

The pages of the mushaf (their fonts) are downloaded from **Tarteel**'s Quranic Universal Library
(`static-cdn.tarteel.ai`), when you choose to download them or the first time you open a page. Like
any website, Tarteel receives your IP address and the name of the file requested. The app sends
nothing else: no account identifier and no personal data. Tarteel's privacy policy:
<https://tarteel.ai/privacy>.

The Warsh mushaf's pages come, in the same way, from **GitHub** (`github.com`, the app's own release).
GitHub's privacy statement:
<https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement>.

### Quran recitations (Tarteel, QuranicAudio, mp3quran.net and EveryAyah)

When you listen to a recitation in the reader, or download one to listen offline, the audio comes
from the servers that publish it: **Tarteel** (`audio-cdn.tarteel.ai`, for Mahmoud Khalil Al-Husary
and Mishary Rashid Alafasy), **QuranicAudio** (`download.quranicaudio.com`, for Maher
Al-Muaiqly), **mp3quran.net** (`cdn.mp3quran.net`, for the other reciters) and **EveryAyah**
(`everyayah.com`, for the Warsh recitation of Ibrahim Al-Dosary). Like any website, they receive your IP address and the name of the file requested.
The app sends nothing else: no account identifier and no personal data. Downloaded recitations stay
on your phone and are not included in your backups; you can remove them in Settings > Offline
recitations. Privacy policies: Tarteel <https://tarteel.ai/privacy>, QuranicAudio
<https://quranicaudio.com/privacy.html>, mp3quran.net <https://www.mp3quran.net/eng/privacy>;
EveryAyah does not publish one.

### Adhkar audio (OpenDua and Tarteel)

When you listen to a dhikr, its recording is downloaded from **OpenDua** (`audio.opendua.org`), or
from **Tarteel** (`audio-cdn.tarteel.ai`) for a Quran passage. Like any website, they receive your IP
address and the name of the file requested. The app sends nothing else: no account identifier and no
personal data. The files stay in your phone's cache. OpenDua's privacy policy:
<https://opendua.org/privacy>.

### Tafsir (jsDelivr)

When you open a tafsir in the reader, its text is downloaded from **jsDelivr**
(`cdn.jsdelivr.net`), a public file network, one passage at a time (the passage you open, and the next
one ahead of time). Like any website, jsDelivr receives your IP address and the name of the file
requested, which says which tafsir and which ayah. The app sends nothing else: no account identifier
and no personal data. The files stay in your phone's cache. jsDelivr's privacy policy:
<https://www.jsdelivr.com/terms/privacy-policy-jsdelivr-net>.

### Recitation check (microphone, on your phone)

In the reader (Hafs or Warsh) you can recite selected ayahs and have the app point out tajweed mistakes. Only
then, after you allow it, the app uses the **microphone**: the recording is kept in the phone's
memory while the check runs, is analysed **on your phone** by an AI model, and is then discarded.
It is never saved, never sent to us or to anyone, and never leaves your phone. The model (about
26 MB) is downloaded once from **GitHub** (`github.com`, the app's own release); like any website,
GitHub receives your IP address and the name of the file. GitHub's privacy statement:
<https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement>. You can
refuse or withdraw the microphone permission at any time in the phone's settings; only the check
and Tasmee'a need it.

**Tasmee'a** (on the Hifz screen, Android) works the same way: while you recite from memory, the
microphone's audio is analysed **on your phone** by the same model, a few seconds at a time, to
follow where you are and point out words missed or said differently. The audio is discarded as it
goes: it is never saved, never sent, and never leaves your phone. The screen stays on while it
listens. If you share a test report, it holds timings and the model's phonetic letters, never
audio, and goes only where you send it.

**Tajweed practice** (also on the Hifz screen, Android) works exactly like Tasmee'a, while you read
a passage you chose: the audio is analysed on your phone as it comes and never kept.

### Usage statistics and crash reports (Firebase, Android)

To fix crashes and see which features are used, the app sends anonymous statistics to **Google
Firebase Analytics** and crash reports to **Firebase Crashlytics**. You can turn both off at any
time in Settings > "Share anonymous usage and crash reports"; nothing more is sent after that.

- **Usage statistics:** the screens opened (by name, such as "reader" or "adhkar", never a page,
  group or code), and actions such as finishing onboarding, a page read or memorized, a review
  rating, how long the app takes to open, a recitation played or checked, an ayah or dhikr shared, a set of adhkar or a tasbih
  round finished, a group khatm created, joined or started again, an invitation shared, a juz taken or read, a level reached or a badge earned,
  points sharing turned on or off, a circle created or joined, a download started, the support screen viewed
  or a purchase. Each comes with short labels only (riwaya, reciter, colour, number of ayahs), and
  with your setup (language, riwaya, theme, text size, app colour, whether tajweed or
  memorization is on, and whether you supported the app). Firebase adds a random app-instance ID, the app version, the phone model, Android version
  and an approximate country derived from the IP address.
- **Crash reports:** when the app crashes or a screen fails, the error, its stack trace, the last
  screens opened, your setup (as above), the phone model, Android version and free memory.
- **Never sent:** the Quran or adhkar you read or say, your notes, names, email, account
  identifier, group codes, location, or any advertising identifier (the Android advertising ID,
  Android ID and ad personalisation are turned off).

Google processes this data for us as a service provider. Firebase keeps analytics data for 14
months and crash reports for 90 days. Google's privacy policy: <https://policies.google.com/privacy>;
Firebase: <https://firebase.google.com/support/privacy>.

## 2. Who can see your data

- **You.** Your data is protected by your account: no other user can read it.
- **Your teacher**, only if you join one with an invite code and accept the consent screen: the
  pages you memorized, the date and rating of each review, your streak and active days, and your
  display name. Never your settings, email or Google account. You can stop sharing at any time
  (Settings > Account and sharing > Teacher and partner); access ends immediately.
- **Your accountability partner**, only if you link with one: your display name, your streak,
  whether today is done, and your last active day. Never your pages, reviews or email.
- **The members of a group khatm**, only for the groups you create or join: the group, who took
  and read each juz, and the members' display names. Never anything else. Leaving the group
  removes you from it.
- **Your leaderboards**, only if you turn on sharing your points: the members of your circles
  (joined with a private code), of your group khatms and your partner see your display name, your
  points for the week and your total points (which give your level). Never which actions earned
  them. Turning sharing off hides you from every board at once; leaving a circle removes you
  from it.
- **Service providers** that process data for us: Supabase (database and sign-in, servers in Ireland,
  European Union), RevenueCat (purchase status) and Google (sign-in, payments, Firebase Cloud
  Messaging, which delivers group khatm notifications and the weekly summary, and Firebase Analytics and Crashlytics,
  see above). They may use it only to provide their
  service to us.
- Authorities, only if the law requires it.

We do **not** sell your data, share it for advertising, or use it to build advertising profiles.

## 3. What we do not do

- No ads and no advertising identifiers.
- No tracking across other apps or websites, and no advertising profiles. Usage statistics and
  crash reports are anonymous and can be turned off (see above).
- No access to your contacts, photos or precise location, and no recording: the microphone is used
  only during a recitation check, a Tasmee'a session or a tajweed practice you start, on your phone (see above).
- No public profiles, no public leaderboards (only circles you join with a code, your group
  khatms and your partner) and no messaging between users (only the teacher's short weekly note).

## 4. Security

All data travels over encrypted connections (HTTPS). Each table on the server is protected by
row-level security, so a user can reach only their own data and what others explicitly shared
with them. Secret keys never ship in the app.

## 5. How long we keep data

We keep your data as long as your account exists. Invite-code attempts are deleted after one
day. When you delete your account, everything listed in section 1 is deleted from our server
immediately and permanently.

## 6. Your choices and rights

- **Delete everything:** Settings > Account and backup > **Delete my account and data**. Without
  the app, see <https://slimredtech.github.io/hifz-docs/delete-account/>.
- **Export your data:** Settings > Account and backup > Export a backup file (a JSON file you keep).
- **Stop sharing** with a teacher or partner, or stop sharing your points on leaderboards
  (Your points > Leaderboards), at any time.
- **Notifications:** you can turn each kind off in the app (revision, prayer times, adhkar,
  Ramadan, group khatm, weekly summary) or in Android settings, where each has its own channel.
- Depending on where you live (for example the GDPR in the EU), you may have the right to access,
  correct, delete or move your data, and to complain to your data protection authority. Write to
  us to exercise these rights.

Purchases: if you still have a Premium subscription from an older version, deleting your account does
not cancel it. Cancel it in Google Play > Payments & subscriptions.

## 7. Children

The app is not designed for children under 13 and we do not knowingly collect data from them.
If you believe a child under 13 has created an account, contact us and we will delete it.

## 8. Changes

If this policy changes, we will update the date at the top and, for important changes, tell you in
the app.

## 9. Contact

beyapps – [nacer.bey7@gmail.com](mailto:nacer.bey7@gmail.com) (questions, data requests, feedback)
