CLAIM MAKER — install on your phone (one-time, about 10 minutes)

Why hosting: iPhone and Android only allow encryption, offline install and
"Add to Home Screen" for pages served over https. GitHub Pages is free.
Only the app's code goes online. Your profile and claims stay encrypted
on the phone and are never uploaded.

1. Create a free account at github.com (on a laptop is easiest).
2. New repository -> name it e.g. "claims" -> Public -> Create.
3. "uploading an existing file" -> drag in ALL files from this folder:
   index.html, sw.js, manifest.json, icon-192.png, icon-512.png
   -> Commit changes.
4. Settings -> Pages -> Source: "Deploy from a branch" -> Branch: main, / (root) -> Save.
   After about 1 minute the site is at https://<your-username>.github.io/claims/
5. On the phone, open that link:
   - iPhone (Safari): Share -> Add to Home Screen
   - Android (Chrome): menu -> Install app / Add to Home screen
6. Open it from the home screen and set a 6-digit PIN. From now on it works offline.

Backup: Settings -> Export backup gives an encrypted .json file. Keep it in your mail or Drive.
It is unreadable without your PIN. A forgotten PIN cannot be recovered.

Updates: upload the new index.html over the old one. Your saved data on the phone is unaffected.

SHARING WITH FRIENDS
Send them your link (https://<your-username>.github.io/claims/). Each person installs it
the same way and sets their own PIN. Everyone's data stays on their own phone. Nobody,
including you, can see anyone else's claims.

CLERK / STANDALONE PC (no internet)
1. Copy claim-maker.html to the PC (pen drive) and open it in Chrome or Edge.
   Do not use Internet Explorer. Bookmark it, and always open it from the same folder:
   the browser keeps the data tied to that file location.
2. Set a PIN, then Settings -> Clerk mode: tick "Several officers" and fill in the unit details.
3. Officers -> "Download Excel template". Paste the officers' data into it in the same
   columns (or use your own sheet with those headings), then "Import Excel / CSV".
   Officers are matched on Personal No, so re-importing updates them.
4. Pick an officer -> make the TD/LTC claim -> PDF -> print.
5. Export a backup weekly (Settings) to a pen drive kept under unit security rules.

Data credits: railway stations from datameet/railways (CC0); airports from OpenFlights (ODbL).
