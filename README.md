# Deep Learning Lab

[Open the interactive lab](https://sugamsingh-rn.github.io/deep-learning-lab/)

Explore eight neural network architectures in your browser. Step through a calculation, change an input and watch how the result changes. No account, installation or GPU is required.

[![Animated tour of all eight model previews in light and dark themes](docs/previews/homepage.gif)](https://sugamsingh-rn.github.io/deep-learning-lab/)

## Start with one experiment

Open the [bidirectional RNN](https://sugamsingh-rn.github.io/deep-learning-lab/birnn-visualizer.html) and choose **Teddy bear**. Press **Play** to follow the two passes. Then choose **Roosevelt** under **Change the last word**.

At “Teddy,” the forward state stays the same because it has seen the same words so far. The backward state changes because it has already processed the new ending. The example uses illustrative numeric inputs.

## Explore the lessons

Select a screenshot or lesson title to open its live demo.

| | |
| --- | --- |
| **[ANN · Live demo](https://sugamsingh-rn.github.io/deep-learning-lab/ann-visualizer.html)**<br><br>[![Signals moving from input to hidden neurons](docs/previews/ann.png)](https://sugamsingh-rn.github.io/deep-learning-lab/ann-visualizer.html)<br><br>Follow a prediction forward, then watch gradients travel back and weights change. | **[CNN · Live demo](https://sugamsingh-rn.github.io/deep-learning-lab/CNN/Convolution_playground.html)**<br><br>[![An outline filter scanning a digit and building a feature map](docs/previews/cnn.png)](https://sugamsingh-rn.github.io/deep-learning-lab/CNN/Convolution_playground.html)<br><br>Compare Outline and Blur on the same digit. Select a feature map cell to see its nine products and the result after ReLU. |
| **[RNN · Live demo](https://sugamsingh-rn.github.io/deep-learning-lab/rnn-bptt-visualizer.html)**<br><br>[![Gradients flowing backward through three time steps](docs/previews/rnn.png)](https://sugamsingh-rn.github.io/deep-learning-lab/rnn-bptt-visualizer.html)<br><br>Compare the vanishing and exploding gradient examples on the same log scale. | **[LSTM · Live demo](https://sugamsingh-rn.github.io/deep-learning-lab/lstm-visualizer.html)**<br><br>[![Forget, input and output gates controlling cell memory](docs/previews/lstm.png)](https://sugamsingh-rn.github.io/deep-learning-lab/lstm-visualizer.html)<br><br>Switch from Changing gates to Memory retention and follow the cell state across six steps. |
| **[GRU · Live demo](https://sugamsingh-rn.github.io/deep-learning-lab/gru-visualizer.html)**<br><br>[![GRU and LSTM processing the same sequence side by side](docs/previews/gru.png)](https://sugamsingh-rn.github.io/deep-learning-lab/gru-visualizer.html)<br><br>Choose Compare with LSTM. Edit one input to see how both models respond. | **[Deep RNN · Live demo](https://sugamsingh-rn.github.io/deep-learning-lab/deep-rnn-visualizer.html)**<br><br>[![A three-layer stack with vertical inputs and horizontal memory](docs/previews/deep-rnn.png)](https://sugamsingh-rn.github.io/deep-learning-lab/deep-rnn-visualizer.html)<br><br>Choose Single pulse and trace the signal up through layers and forward through time. |
| **[Bidirectional RNN · Live demo](https://sugamsingh-rn.github.io/deep-learning-lab/birnn-visualizer.html)**<br><br>[![Forward and backward states merged at the word Teddy](docs/previews/birnn.png)](https://sugamsingh-rn.github.io/deep-learning-lab/birnn-visualizer.html)<br><br>Compare concatenation, sum and average at the same position. | **[Transformer · Live demo](https://sugamsingh-rn.github.io/deep-learning-lab/transformer-visualizer.html)**<br><br>[![Two attention heads with token connections and weight heatmaps](docs/previews/transformer.png)](https://sugamsingh-rn.github.io/deep-learning-lab/transformer-visualizer.html)<br><br>Select a query in Masked attention. Check which keys are blocked, then follow the decoder as it generates tokens. |

## Controls

- Use **Play**, **Pause**, **Step**, **Back** and **Reset** to explore each calculation. Drag the timeline to jump to a particular step.
- Switch between **Intuition** and **Rigorous** to inspect the math. The CNN playground shows its calculations directly beside the visualizations.
- Use **Light** or **Dark** to change the theme. Select **Deep Learning Lab** in the header to return home.
- Choose **Pause previews** on the homepage to stop the animations. Previews start paused when your device requests reduced motion.

The examples use small models so you can inspect individual values. The CNN uses generated images. The Transformer uses reproducible, untrained weights and a ten-token vocabulary, so its output can repeat or lack meaning.

## Run locally

Download or clone this repository and open `index.html` in a modern browser. To serve the files over HTTP with Python 3, run these commands from a terminal.

```sh
git clone https://github.com/sugamsingh-rn/deep-learning-lab.git
cd deep-learning-lab
python -m http.server 8000 --bind 127.0.0.1
```

Open [localhost:8000](http://localhost:8000/). The site uses HTML, CSS, JavaScript, SVG and Canvas with no build step. The calculations run locally in the browser. Some lessons load KaTeX from jsDelivr for equation formatting and continue to run if it is unavailable.

## Project structure and deployment

- `index.html` contains the gallery and learning path.
- `CNN/Convolution_playground.html` contains the CNN lesson. The other seven lessons are standalone `*-visualizer.html` files in the repository root.
- GitHub Pages serves the root of the `main` branch. The `.nojekyll` file keeps the site static. Preserve the capitalization of filenames and use relative links so navigation works under the project URL.
