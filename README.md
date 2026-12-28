# Anatomy Arcade

A gross anatomy quiz you play on 3D models, in the browser.

**[Play it now](https://stevenmorrisroe.github.io/anatomy-arcade/)**. There's nothing to install, and it works on a phone.

<a href="https://stevenmorrisroe.github.io/anatomy-arcade/"><img src="docs/quiz.gif" width="360" alt="A quiz question asks which pin marks the AV node. The heart model rotates, pin B is chosen, and the answer is explained."></a>

- **195 questions** across eight sets: thorax, neck and abdomen.
- **Drag to rotate** the model, then pick an answer before the 25 seconds run out.
- **Every answer is explained**, nearly always with the lecture slide it came from.
- **24 short videos** cover the same material, three for each set.
- **Your progress stays in your browser.** There's no account.

It's a study aid, not a clinical reference.

## How it works

Plain HTML, CSS and JavaScript, with no framework and no server. The models are written in code with the [Anatomy](https://github.com/wheresryan22/anatomy) drawing kit and rendered ahead of time as image frames, one every five degrees, because building a 3D model live takes seconds on a phone. The renderer isn't in this repo. Dragging moves through those frames, and letting go turns the model back to the question's view.

| Path | What it holds |
|---|---|
| `game.js` | the whole game: quiz rounds, scoring, rotation and videos |
| `questions/` | the question sets, as JSON |
| `frames/` | the rendered models and where each pin sits |
| `videos/` | the lecture videos |

To run it locally, start `python3 -m http.server` in this folder and open `http://localhost:8000`.

## Licence

The code (`game.js`, `index.html` and `style.css`) is under the [MIT licence](LICENSE). The licence doesn't cover the questions, the videos and their narration, or the pictures of the models: `questions/`, `videos/`, `frames/` and `docs/`.
