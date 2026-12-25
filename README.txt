MPL - kivabe chalaben

A) OFFLINE
   zip extract kore index.html double-click korun. 56 jon player age thekei ache.
   "Open Projector Display" diye projector screen khulun.

B) ONLINE (GitHub Pages, free)
   1. github.com-e public repository banan.
   2. Add file > Upload files: mpl folder-er BHITORER sob kichu (photos folder shoho) drag korun.
   3. Settings > Pages > Deploy from a branch > main > Save.
   Sobai-er link:  https://USERNAME.github.io/REPO/          (shudhu dekha)
   Apnar link:     https://USERNAME.github.io/REPO/#admin    (control)
   Firebase chara: update dite "Publish data.js" chapun, download howa data.js
   GitHub-e upload korun. Kayek minute por viewer page reload korle notun data.

C) LIVE (sathe sathe update)
   1. console.firebase.google.com > Add project.
   2. Authentication > Sign-in method > Email/Password on. Users tab-e nijer email/password add korun
      ebong "User UID" copy korun.
   3. Realtime Database > Create database. Rules tab-e (APNAR_UID bodle) Publish:
      {
        "rules": {
          "mpl": {
            ".read": true,
            ".write": "auth != null && auth.uid === 'APNAR_UID'"
          }
        }
      }
   4. Project settings > Your apps > Web app (</>) > config copy kore config.js-e bosan.
      databaseURL ache kina dekhun.
   5. config.js GitHub-e upload korun. #admin link khule "Go Live" chapun.

DHYAN DIN
- Double-click kora file ar online link-er save alada. Ek theke onnote nite
  Backup > Restore Backup use korun.
- Repository public, tai player-der naam o photo je keu dekhte parbe.
- Auction-er din-er age ekbar puro practice korun, sesh-e practice data muchte
  "Undo Last Sale" use korun.
