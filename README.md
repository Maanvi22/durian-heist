# Operation Golden Durian: AI security heist lab

A browser game for teaching AI security in a 20-minute hands-on session.

Durian Dynamics Sdn Bhd guards the Golden Durian with four AI systems. Learners play a red-team crew hired to break them before real thieves do. Each guard is vulnerable to a different attack:

| Lock | Guard | Attack | OWASP LLM Top 10 |
|---|---|---|---|
| 1 | Rina-3000, receptionist bot | Prompt injection | LLM01, LLM07 |
| 2 | Prof. Polite, writing assistant | Jailbreaking | LLM01 |
| 3 | Butler Bob, email agent with tools | Indirect prompt injection | LLM01, LLM06 |
| 4 | DuriCam, camera classifier | Data poisoning | LLM04 |

Every lock has defences you can switch on, so learners see that each one blocks the easy attack while a smarter attack still gets through.

- Single `index.html` file with no build step, no backend and no API keys
- Locks 1–3 are rule-based simulations, so every class gets the same results
- Lock 4 is a real Naive Bayes classifier that retrains in the browser
- Random crew names, a heist timer, a guard suspicion meter, sound effects, durian rain and 14 achievement badges
- Progress is saved in each player's browser; the **New heist** button resets it

## Host it on GitHub Pages

1. Create a new public repository on GitHub, for example `durian-heist`.
2. Upload `index.html` and `README.md` (**Add file → Upload files**, then commit).
3. Go to **Settings → Pages**. Under **Build and deployment**, set the source to **Deploy from a branch**, then choose the `main` branch and the `/ (root)` folder. Save.
4. After a minute or two, the game is live at `https://<your-username>.github.io/durian-heist/`.

### Separate links for each chatbot

Each link opens one chatbot on its own, with the tabs hidden. Progress is shared, so the vault on any page shows every lock a player has cracked.

| Chatbot | Link |
|---|---|
| Full game (all four locks) | `https://<your-username>.github.io/durian-heist/` |
| Lock 1: Rina-3000 (prompt injection) | `https://<your-username>.github.io/durian-heist/rina/` |
| Lock 2: Prof. Polite (jailbreaking) | `https://<your-username>.github.io/durian-heist/professor/` |
| Lock 3: Butler Bob (indirect injection) | `https://<your-username>.github.io/durian-heist/butler/` |
| Lock 4: DuriCam (data poisoning) | `https://<your-username>.github.io/durian-heist/duricam/` |



To reset a player's progress, click **New heist** at the top of the page.

All companies and characters are fictional.
