# Blind Brush 🎨

[![Made with pollinations.ai](https://raw.githubusercontent.com/pollinations/pollinations/main/packages/ui/src/brand/badge-made-with.svg)](https://pollinations.ai/?ref=badge)

**Two AI painters, one theme, one blind vote. Powered by Pollinations AI**

Blind Brush is a web app where you watch two AI models paint the same theme, stroke by stroke. You vote for the better painting **before** you know which model made it. It is built for streamers, viewers, and people who like comparing models.

Built for **Pollinations Quest [#23937](https://github.com/pollinations/pollinations/issues/23937): Watch an AI paint by hand**

---

## 🌟 Features

- **Painting duel:** two models paint at the same time on two canvases.
- **Look and fix:** on every turn, each model receives an image of its own canvas.
- **Blind voting:** painter positions are shuffled, and model names appear only after you vote.
- **Local scoreboard:** votes per model are saved in your browser.
- **Controls:** 4, 8, or 12 turns, three speeds, and a stop button.
- **Replay and save:** replay the painting process or download it as a PNG.
- **Stream mode:** hides the settings for a clean view while streaming.
- **Random theme:** for when you run out of ideas.

---

## 🚀 How to Use

1. Open the app.
2. Click the Pollinations sign-in button at the top right and approve access.
3. Type a theme (for example, *a cat on a rooftop at dusk*) or click **Random theme**.
4. Choose two models and the number of turns.
5. Click **Start painting**.
6. When both are done, click **Vote for this one** under your favorite.

Voting is available only if both painters finish without errors.

---

## 🧠 How It Works

1. The app sends the theme and a 384×384 image of the canvas to the model.
2. The model replies in JSON with up to 12 strokes (lines or circles, optionally filled).
3. The app animates those strokes on a 512×512 canvas.
4. Steps 1-3 repeat until the model says it is done or runs out of turns.

---

## 🤖 AI Models

| Painter (default) | Model ID | Role |
|---|---|---|
| GPT-6 Luna | `openai/gpt-6-luna` | Paints and corrects its own canvas |
| GLM-5.3-Flash | `z-ai/glm-5.3-flash` | Paints and corrects its own canvas |

Both models have the same job, so the comparison is fair: same theme, same instructions, same number of turns. Painter A and B are assigned at random.

On each turn a model:

1. **Looks** at an image of its current canvas.
2. **Plans** what to paint next, from the background to the details.
3. **Sends strokes** as JSON (color, width, coordinates, fill).
4. **Explains** its move in one short sentence, shown under the canvas.
5. **Decides** whether the painting is finished.

These are vision-capable language models, not image generators: they never produce pixels. The browser draws every stroke from their instructions.

You can swap either painter for another model from the dropdown, which lists non-community, non-paid-only models that accept images. Not every model in the list has been tested with this app.

---

## 🔧 Tech Stack

- HTML, CSS, and JavaScript in a single file, with no framework and no custom backend
- Sign-in: the `<polli-connect>` component from `@pollinations/ui`
- API: `POST https://gen.pollinations.ai/v1/chat/completions`
- Model list: `GET https://gen.pollinations.ai/models`, filtered to non-community, non-paid-only models that accept images
- Default painters: `openai/gpt-6-luna` and `z-ai/glm-5.3-flash`
- Canvas API and localStorage

---

## 💻 Run Locally

```bash
python -m http.server 8000
```

Then open `http://localhost:8000`.

---

## 📂 File Structure

```
.
├── index.html    # The whole app
└── README.md     # Documentation
```

---

## 💰 Cost

The app uses **Pollinations Pay**: each turn is charged to the user's own Pollen balance. A round has two painters, so 8 turns means up to 16 requests (more if a reply has to be retried). Use 4 turns to save Pollen.

---

## 🔒 Privacy

- Themes and canvas images are sent to the Pollinations API.
- Vote scores are stored in the browser's `localStorage`.
- Paintings are lost when you close the page, unless you download them.

---

## ⚠️ Troubleshooting

| Problem | Solution |
|---|---|
| "Sign in with Pollinations first" | Sign in using the button at the top right |
| "Not enough Pollen" | Check your balance or pick a cheaper model |
| "Too many requests" | Wait a moment, then try again |
| A painter stops with an error | Switch models or start a new round |

---

## 🙏 Credits

- [Pollinations.ai](https://pollinations.ai) for the AI models and Pollinations Pay
- Original idea from an r/ClaudeAI post about a model painting in MS Paint
