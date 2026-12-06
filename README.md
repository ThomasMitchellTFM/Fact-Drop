# Fact Drop

Fact Drop is a browser-based classroom revision game designed primarily for middle school students. It combines an animated car stunt course with randomized educational fact reveals, spoken narration, word-by-word captions, and a persistent ranking of key concepts.

The goal is to review a manageable set of essential facts while encouraging students to recall the corresponding terms before they are revealed.

## Features

- Procedurally animated 3D-style car stunt course with randomized obstacles and smooth jumps.
- Randomized fact presentation with fixed, teacher-defined rankings.
- Definition-first presentation and an adjustable delay before revealing the term.
- Optional text-to-speech narration of both definitions and terms.
- Individual words displayed on the back of the car during narration, with a silent visual fallback.
- Animated terms that float into their assigned positions in the ranking.
- Clickable revealed terms for reviewing their definitions.
- Automatic playback and manual teacher-controlled progression.
- Customizable reading time, answer delay, animation speed, and narration speed.
- TSV import, editing, and export, supporting up to 40 facts per lesson.
- Local saving of lesson content and settings, where supported by the browser.
- Fullscreen mode and keyboard shortcuts for classroom projection.
- No installation, external libraries, or internet connection required for the game itself.

## Getting started

1. Download or clone this repository.
2. Open `index.html` in a modern web browser (such as Chrome or Edge).
3. Click **Load / edit TSV** and paste your lesson or select **Open TSV file**.
4. Click **Load lesson**, adjust the playback settings, and select **Start**.
5. Use **Fullscreen** for classroom projection.

A sample lesson is built into the game. You can also run the HTML directly from a USB drive.

## Creating a lesson

Lessons use tab-separated values (TSV). The format is:

- **First line:** the lesson title, with no tabs.
- **Subsequent lines:** one term and one definition, separated by a single tab.
- Do not include column headers or rank numbers.
- Include between 1 and 40 facts. Blank lines are ignored.

### Example

```tsv
Forces and Motion
Force	A push or pull that can change an object's motion or shape.
Gravity	An attractive force between objects with mass.
Friction	A force that opposes relative motion between surfaces in contact.
Mass	The amount of matter in an object, measured in kilograms.
Weight	The gravitational force acting on an object, measured in newtons.
```

The row order determines the permanent ranking: Force is #1, Gravity is #2, and so on. However, the order in which the facts appear is randomized each time the game is restarted.

For example, Friction might be the first fact presented, but it will still float into position #3 after its definition is revealed.

Teachers can create lessons in a plain-text editor or spreadsheet application. Use actual tab characters rather than spaces between terms and definitions. A separate `sample.tsv` is included with the original project package.

## How the game works

1. A randomly selected definition appears without its corresponding term.
2. The announcer reads the definition while individual words appear on the back of the car.
3. Once narration and the minimum reading time have finished, an adjustable answer delay gives students time to guess the term.
4. The term appears near the definition and is announced.
5. The term floats into its predetermined ranking position, where it remains visible.
6. The next fact is presented. Previously revealed terms can be clicked for review.

## Playback settings

| Setting | Default | Available options |
| --- | --- | --- |
| Read time | 5 seconds | 3, 5, 8, 12, 16, 20, 30 seconds; Manual |
| Answer delay | 3 seconds | 0, 2, 3, 5, 8, 12, 20 seconds |
| Float time | 2.5 seconds | 1.5, 2.5, 4, 6 seconds |
| Announcer | On | On / Off |
| Reading speed | Normal | Slow / Normal / Fast |
| Car speed | Normal | Off / Slow / Normal / Fast |

Read time is a **minimum**, not a strict limit on narration. Manual mode lets the teacher control the reveal using **Next fact**. Turning off the announcer does not disable the word-by-word visual captions.

## Controls and keyboard shortcuts

| Control | Function |
| --- | --- |
| Start / Pause | Play or pause the presentation, narration, and animation |
| Next fact | Advance the current reveal stage |
| Restart | Clear the ranking and reshuffle the lesson |
| Click a revealed term | Review its definition |
| Space | Play / pause |
| Right arrow | Advance the current stage |
| F | Toggle fullscreen |
| H | Hide / show the control bar |

## Hosting on GitHub Pages

Fact Drop is a static website and does not require a server-side application.

1. Create a GitHub repository and upload `index.html` and `README.md` to its root. Optionally include `sample.tsv`.
2. Open the repository's **Settings → Pages**.
3. Under **Build and deployment**, select **Deploy from a branch**.
4. Select the `main` branch and the `/ (root)` folder, then save.
5. Once deployed, open the website URL shown in GitHub Pages settings.

The game can also be hosted by any static web hosting service.

## Classroom use

Fact Drop is designed for teacher-led retrieval practice, vocabulary revision, and end-of-unit review. No student devices are required. Teachers can use the answer delay to solicit verbal answers, allow brief partner discussions, or have students write their guesses before revealing the term. The completed ranking provides a concise review of the lesson's key concepts.

## Technical notes and limitations

- Built using HTML, CSS, vanilla JavaScript, and the Canvas API.
- The stunt course uses procedural rendering and scripted collisions rather than a full physics engine.
- Narration uses the browser's Web Speech API. Voice availability and exact word-boundary synchronization vary by browser and operating system. Estimated word timing is used when exact synchronization is unavailable.
- Offline narration requires an installed local voice; the visual game works without one.
- Lessons and settings are stored using browser local storage when permitted. Export important lessons as TSV files rather than relying exclusively on browser storage.
- No account or backend service is required. Depending on the selected speech voice, narration may use a network-based speech service.

