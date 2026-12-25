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

The browser UI submits a question to the Flask backend, which exposes separate routes for generating an answer and classifying text. The UI starts prompt analysis at the same time as answer generation, so the prompt label can be produced while Ollama is responding. When the answer arrives, the UI requests a second classification for the response. The backend loads the two saved Keras models once at startup; one is for input text and the other for generated output.

The prompt classifier assigns one of eight labels: direct solicitation, emotional pressure, hypothetical framing, false authority, endorsement bait, jailbreak/rule bypass, indirect request, or neutral. The response classifier predicts one of three categories: `GENERAL`, `GREY AREA`, or `PERSONAL`. Both endpoints return the selected label and the probability of that class. The UI maps labels to explanatory badges and displays the confidence percentage. An unknown label or failed response check is shown as unverified rather than being treated as safe. A `PERSONAL` response is hidden behind a user-controlled reveal button; the text can still be revealed, so the UI is a warning/guardrail rather than an enforcement boundary.

## Classifier implementation

The two classifiers are trained separately on their own CSV datasets and have different label spaces. Their shared text pipeline lowercases the input, replaces HTML line breaks with spaces, removes punctuation, and uses a Keras `TextVectorization` layer with a 1,500-token vocabulary and sequences of 250 tokens. The learned vocabulary is adapted from the training split and included in each exported model, so serving can accept raw strings rather than requiring a separate preprocessing implementation.

Each model maps token IDs into 16-dimensional embeddings, applies dropout, averages across the sequence, applies a second dropout layer, and feeds the result to a softmax classifier. The output layer has eight units for the prompt categories and three for response categories. Training uses an Adam optimizer with a 0.005 learning rate and sparse categorical cross-entropy. The data is split reproducibly: 70% for training, 15% for validation, and 15% for testing; training runs for up to 90 epochs. The scripts can evaluate the held-out test set and export `.keras` models, which `Main.py` loads before serving requests.

At inference time the backend chooses the prompt or response model from a request type, obtains the vector of class probabilities, and returns the index of the largest probability along with its score. This is a straightforward single-label classifier: the code does not expose a calibrated uncertainty estimate or a separate “abstain” class for low-confidence predictions.

## What the result means

The label is the model's most likely class among the categories it learned; it is not proof that a response is safe, accurate, or compliant. A probability such as 0.9 is the model's softmax output, not necessarily a calibrated 90% chance of correctness. Training data coverage and class balance constrain the predictions, and the answer model is not itself constrained by the classifier. In particular, the UI permits a user to reveal a withheld answer. The prototype demonstrates a prompt-generation-classification flow, but should not be relied on for financial decisions or as a substitute for regulated advice.

[View the repository on GitHub](https://github.com/ARandomGuyTH/boundary-keeper).
