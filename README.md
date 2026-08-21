# Lyrics Trainer

A single-page app for memorizing text one line at a time, currently loaded
with Shakespeare's Sonnet 18 ("Shall I compare thee to a summer's day?").

![Screenshot of the Lyrics Trainer app showing the first line of Sonnet 18](screenshot.png)

**Live:** https://mahafizur-dev.github.io/lyrics-trainer/

## Usage

Open `index.html` directly in a browser — no build step, no dependencies.

```
xdg-open index.html
```

- **Next** / `→` or `Space` — advance to the next line (loops back to the
  first line after the last)
- **Prev** / `←` — go back to the previous line

## Changing the text

Edit the `lines` array near the top of the `<script>` block in
`index.html` — one array entry per line.
