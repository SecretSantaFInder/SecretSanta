# Secret Santa Spin (GitHub Pages only)

Upload `index.html` to a public GitHub repository and turn on Pages (Settings → Pages → Branch: main, / (root) → Save).
Your link: `https://<your-username>.github.io/<repository>/`

What it does
- Only emails on the list can log in (the list and the matches are stored scrambled inside the page).
- Spin once: nobody gets themselves, every name goes to exactly one person.
- The name is shown and can be downloaded as a PDF card (or saved as a picture).
- After spinning and logging out, that email can't log in again **in the same browser on the same device**.

What it cannot do (GitHub Pages can't store anything shared)
- It can't stop the same email logging in from **another browser or another device**.
  If they do, the wheel lands on the **same name** again, so nobody ever gets a different person.
- No admin reset button. To change the emails or start a new round, ask Claude to rebuild `index.html`.
