# Orbit Mind

A browser-based neural word AI built with HTML, CSS and JavaScript. The model trains locally from the editable starter vocabulary in [Pre-set memory.txt](Pre-set%20memory.txt) and your own examples.

## Website

The site is published with GitHub Pages at https://acidcat44.github.io/orbit-courier/ . Pages deploys the root of the main branch.

## Run locally

Keep index.html and Pre-set memory.txt together. Serve the folder with a local HTTP server to load the text file automatically. For example, with Python installed, run `python -m http.server 8000` in the folder and open http://localhost:8000/ .

You can also open index.html directly and use **Choose memory file** to select Pre-set memory.txt when prompted. Browsers normally block fetching local files directly.

## Teach the AI

Ask about a starter word such as **nebula**, or enter a new word, meaning and optional example queries in **Teach a meaning**. Select an entry in the memory library to edit it. Changes are saved in browser local storage. Export and import changes as JSON to move them between browsers. Reset to starter removes your saved changes.

## Edit the starter file

Each non-comment line has this format

`word | meaning | example query ; another query`

Lines beginning with # are comments. The page fetches the file on startup and trains the neural classifier on the words, meanings and example queries. User entries override matching starter words in that browser.

## Model limitations

The neural network classifies queries into taught words. It returns stored definitions and has no pretrained language model or external AI service. Match scores are not calibrated probabilities and can be unreliable.
