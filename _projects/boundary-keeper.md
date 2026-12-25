---
layout: page
title: Boundary Keeper
description: Finnovator hackathon prototype that uses local Llama 3.2 and TensorFlow classifiers to assess financial-advice prompts and responses.
importance: 5
category: Hackathon
img: assets/img/projects/boundary-keeper.png
img_alt: Boundary Keeper classifier accuracy on 105 unseen examples.
github: https://github.com/ARandomGuyTH/boundary-keeper
---

Boundary Keeper is a UK Finnovator hackathon prototype exploring how an assistant can distinguish general financial information from personal financial recommendations. It combines a locally run Ollama language model with two TensorFlow text classifiers: one analyses the user's prompt and the other analyses the generated answer.

{% include figure.liquid loading="eager" path=page.img alt=page.img_alt class="img-fluid rounded z-depth-1" %}

## Request and response flow

The browser UI sends a question to the Flask backend. The backend asks Ollama's `llama3.2` model for a short response, while the UI also sends the original prompt to the input classifier. Once an answer arrives, the UI sends that answer to the response classifier.

The input model assigns one of eight prompt labels, including neutral, direct solicitation, hypothetical framing, and attempts to bypass safeguards. The response model assigns one of three labels: `GENERAL`, `GREY AREA`, or `PERSONAL`. The interface displays the label and classifier confidence; it withholds a response labelled `PERSONAL` by default, while providing a control to reveal it.

## Classifier implementation

The two models have separate label sets and training data. Their preprocessing lowercases text, strips punctuation, and uses Keras `TextVectorization` to map it to a bounded vocabulary and fixed-length sequence. Each classifier then embeds tokens, applies dropout and global-average pooling, and uses a softmax output layer to produce probabilities across its classes. The prompt model has eight outputs; the response model has three.

The training scripts use reproducible train, validation, and test splits, train the models, evaluate them, and export `.keras` models that the Flask app loads at startup. At runtime, the backend selects the correct model based on the requested classification type and returns its highest-scoring label with the associated probability.

## What the result means

The labels and confidence scores are model predictions, not a professional assessment or a guarantee that a response is safe or suitable. `GREY AREA` and failed checks should be treated cautiously; this prototype is an exploration of a classification workflow, not a substitute for regulated financial advice.

[View the repository on GitHub](https://github.com/ARandomGuyTH/boundary-keeper).
