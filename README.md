# ShopLite: the AI QA Lab test-automation challenge

A tiny web shop with **14 requirements and 6 hidden bugs**. Give it to your AI and see
how many it finds.

📺 Watch the experiments:
- #1 AI agent with a browser: https://www.youtube.com/watch?v=WjPOU_I5UyA
- #2 Chat-only and blind AI: https://www.youtube.com/watch?v=iR72SMHuRy8

## Run the app
```
npx serve app -l 8080          # or: python3 -m http.server 8080 --directory app
```
Open http://localhost:8080 and log in with `demo@shoplite.test` / `Passw0rd!`

## The challenge
1. Give your AI **only** `REQUIREMENTS.md` and access to the running app.
   Don't let it read `app/index.html` (the bugs are in the JavaScript).
2. Ask it to build a Playwright test suite from scratch and tell you which failures are real bugs.
3. Max 3 fix rounds. You don't write any code.
4. Score it against the bug key, then post your score (and which AI) in the YouTube comments.

## Blind mode (harder)
No browser, no screenshots, no HTML. Your AI gets **only** `REQUIREMENTS.md` in a plain chat.
1. Paste the requirements and ask for a Playwright suite. You create its files and run them.
2. Paste back the full test output, unedited. That is all it ever sees of the app.
3. Same rules: max 3 fix rounds, you don't write or fix any code.
4. Watch what you paste. A page dump in the test output can include the app's inline
   JavaScript, which is the source code. Trim it before pasting.

In the video, the blind AI went from 5 passed / 32 failed on round 1 to 6/6 bugs after
2 fix rounds (8.8/10). With 5 screenshots + the page HTML it needed 0 fix rounds (9.0/10).
Post your AI's first-run numbers in the comments.

## Spoilers
`SPOILERS-bug-key/` has the 6 bugs and a script that proves each one reproduces.
Don't open it until you've scored your AI.

MIT licensed. Made for the AI QA Lab YouTube channel.
