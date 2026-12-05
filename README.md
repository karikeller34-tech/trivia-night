# Trivia Night

A reusable, family-friendly, pub-style trivia game. Host controls the questions from a TV or laptop; guests join from their phones using a six-digit PIN. Includes a 500-question bank, category selection, team or individual scoring, a countdown, live answer counts and a leaderboard.

## Getting it running

1. Create a free project at https://console.firebase.google.com.
2. In **Build → Authentication → Sign-in method**, enable **Anonymous**.
3. In **Build → Realtime Database**, create a database.
4. In **Realtime Database → Rules**, paste the contents of `database.rules.json` and publish.
5. In **Project Settings → Your Apps**, register a Web app and copy its Firebase config values into `firebase-config.js`.
6. In this GitHub repository, open **Settings → Pages → Build and deployment**, choose **Deploy from a branch**, **main** and **/(root)**, then Save.
7. Open the published site on the host's laptop/TV and click **Host a game**. Guests open the same site on phones, click **Join a game**, and enter the PIN.

If Firebase is not configured, the site offers a playable **10-question single-device preview** using the 500-question bank. **Live multiplayer** requires steps 1–6 above.

## Notes

- Intended for friendly gatherings, not cash prizes or adversarial contests. The public question bank can be inspected, and mobile network delays affect speed scoring.
- Anonymous Firebase identities and rules protect player-submitted answers from being overwritten, and only the room creator controls the host display.
- The six-digit join PIN is not a password; only share it with your group.
- An initial published game should be rehearsed with multiple devices before a gathering.
- Question sets and answer choices are randomized, but the questions have not been exhaustively third-party fact-checked; please flag anything you believe is incorrect.
