# Happy New Year card

A New Year's e-card: an envelope opens, you swipe through the cards, and the last card unlocks a personal message with a code.

Test code: `test`

## Run it on your computer

Open `index.html` in Chrome or Safari (double-click it). Keep the `img` folder next to it.

## Put it online with GitHub Pages

1. Create a new repository on GitHub.
2. Upload `index.html`, `README.md` and the whole `img` folder, keeping the same layout.
3. In the repository, go to **Settings → Pages**, set **Source** to "Deploy from a branch", pick `main` and `/ (root)`, and save.
4. After a minute GitHub shows the link, something like `https://your-username.github.io/repository-name/`.

## Files

```
index.html          the whole card: layout, animation and code
messages.js         friends' scrambled messages (made with the private messages editor in Claude)
img/
  background.jpg    blue paper background
  card-1-v4.jpg     card front
  env-*.png         envelope pieces (back, front, open flap, closed flap)
```

Keep file names exactly as they are, including upper and lower case.

## Friends' messages

Add or change friends in the private "NYE card messages" editor in Claude, tap **Copy messages.js**, then on GitHub open `messages.js`, tap the pencil, select everything, paste, and commit.

Each friend's message is stored in `messages.js` scrambled with that friend's code, so nobody can read it without the code, even by viewing the page source or browsing the repository. Don't upload any file that has the messages in readable form.
