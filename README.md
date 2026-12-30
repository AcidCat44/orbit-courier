# Orbit Mind

A small, trainable neural word AI built with plain HTML, CSS and JavaScript. No API key, server or external library is required.

## Run

Download `index.html` and open it in a modern browser.

## Teach and ask

1. Enter a word, its meaning and optional example queries in **Teach a meaning**.
2. Select **Teach & train**.
3. Ask about the word in the chat. For example, teach `nebula` as `a cloud of gas and dust in space` and add `space cloud` as an example query.
4. Ask `What does nebula mean?` or `space cloud`.

Teaching an existing word replaces its definition and examples. Memory is saved in browser local storage. Export and import JSON to move it between browsers.

## How the AI works

The app trains a small neural network with a hidden layer using backpropagation. It hashes word and character features into a fixed-size input vector and learns to classify queries into taught words. Answers come from the definitions you provide. The network has no pretrained knowledge and does not generate new definitions. Scores are model outputs and may be unreliable, especially with little training data.

Everything runs locally in the browser. Clearing browser data can remove the saved memory. The Clear button removes the app's saved words.

The repository retains the original name `orbit-courier`. The app itself is called Orbit Mind.
