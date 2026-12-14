# 🎅 Talk to Santa!

An animated, talking Santa Claus that runs in any web browser. Santa blinks, moves his mouth when he talks, laughs, tells jokes, checks the Nice List, counts down to Christmas, and listens when kids talk to him through the microphone.

## Put it online with GitHub Pages (free)

1. Sign in at [github.com](https://github.com) and click **New repository**. Name it something like `talking-santa` and set it to **Public**.
2. Click **Add file → Upload files**, drag in `index.html` (and this README), then click **Commit changes**.
3. Go to **Settings → Pages**. Under **Branch**, choose `main` and `/ (root)`, then click **Save**.
4. Wait a minute or two. Your Santa will be at
   `https://YOUR-USERNAME.github.io/talking-santa/`

## Tips

- **Turn the sound up.** Santa's voice is your device's built-in text-to-speech, so it sounds a bit different on each computer or phone. Chrome and Edge usually sound best.
- **Microphone:** tap **🎤 Tap and talk to Santa!** and allow microphone access when asked. It works in Chrome, Edge, and Safari. In other browsers, kids can type to Santa instead.
- Things Santa understands: "I want a bike for Christmas", "Tell me a joke", "Am I on the nice list?", "How many days until Christmas?", and questions about reindeer, elves, cookies, Mrs. Claus, and the North Pole.

## Use a real photo of Santa

1. Get a photo of Santa: one you took, or a free one from pixabay.com or unsplash.com. A straight-on, close-up face works best.
2. Rename it to **`santa.jpg`** (`santa.png` also works).
3. Upload it to the repository next to `index.html` (**Add file → Upload files**).
4. Open the page. Santa will ask you to tap **the middle of his mouth**, then **the bottom of his chin or beard**. After that, his beard moves when he talks.
5. If it doesn't look right, tap **📷 Line up Santa's mouth** at the bottom of the page and do it again. (Each device remembers its own setting, so do this once on each device the kids use.)

If there is no `santa.jpg`, the cartoon Santa is used.

## Santa's voice

Santa's real voice comes from two files: **santa-voice.mp3** (all his lines recorded) and **santa-voice.json** (where each line starts). Upload both next to `index.html`. If they're missing, Santa uses the computer's voice instead.

### Make an even more realistic voice with Gemini

1. Open **make-santa-voice.html** on your computer. Double-click it; it doesn't need to go on GitHub.
2. Paste your Gemini API key, pick a voice, and click **Preview the voice**.
3. When you like it, click **Record all of Santa's lines**. Then click **Make the files** and download `santa-voice.mp3` and `santa-voice.json`.
4. Upload both to GitHub (**Add file → Upload files**). They replace the old ones.

Never put your API key into `index.html` or anything else on GitHub.

## Customize

Santa's words are in the `LINES` list near the top of the `<script>` section of `index.html`. If you change a line, record it again with make-santa-voice.html so the voice matches the words.
