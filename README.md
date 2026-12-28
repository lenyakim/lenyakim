# Soobin Kim

I build and test language and search systems. Most of my work comes back to one question: when an AI gives you an answer, how do you know it is right?

- MSc Artificial Intelligence (Distinction), City St George's, University of London
- BSc Computer Science, Seoul National University
- Previously worked on image segmentation for manufacturing data
- Based in London. English and Korean

## Selected work

**[Multilingual policy search agent](https://github.com/lenyakim/multilingual-policy-search)** (MSc dissertation)<br>
Search APIs miss or misrank government policy documents, especially outside English. I diagnosed how three commercial APIs fail across six countries, then designed a query expansion and reranking protocol that raised precision in the top 10 results about 3.7 times. The evaluation uses 716 graded documents, with an LLM judge checked against my own blind labels (Cohen's κ = 0.62).

**[How robust is a sentiment classifier?](https://github.com/lenyakim/sentiment-robustness)** (individual project)<br>
DistilBERT beats a linear SVM on clean IMDB reviews (F1 0.93 against 0.89). Add enough typos and the simpler model wins. SHAP and LIME show what each model relies on.

**[Underwater image segmentation](https://github.com/lenyakim/underwater-segmentation)** (team project)<br>
A U-Net in PyTorch on the SUIM dataset. A class-weighted loss raised mean validation Dice from 0.52 to 0.58. On the test set, sea-grass, the class it missed most, went from 0.26 to 0.45.

**Heart disease prediction from survey data** (team project)<br>
CDC 2022 survey, about 5% positive cases. Cutting 330 variables to 30 and rebalancing the training data took recall from 0.17 to about 0.78 with a linear SVM.

**[Neural networks for image classification](https://github.com/lenyakim/image-classification)** (team project)<br>
A neural network in NumPy, with backpropagation checked against numerical gradients. Then PyTorch models that name 15 kinds of sports ball: 45% right on new photos with a CNN trained from scratch, 76% with transfer learning.

**Model serving with ONNX and FastAPI** (personal project)<br>
INT8 quantisation and a FastAPI inference service.

**[NarrativeSound](https://github.com/lenyakim/narrative-sound)**<br>
Turning classic novels into briefs for AI-generated music, using entity extraction, sentiment arcs and image captioning.

## Web projects

**[Xction!](https://github.com/xction-dev/xction.co.kr)**: a web platform in TypeScript. I built the work and article pages, pagination and comment components.

**[Be A Family](https://github.com/swsnu/swppfall2022-team10)**: a stray-animal adoption app in React and Django. I worked on the Q&A pages, post layouts and frontend tests.

## Tools

Python, PyTorch, scikit-learn, Hugging Face, pandas, SQL, Docker, FastAPI, ONNX, TypeScript, React

[LinkedIn](https://www.linkedin.com/in/soobin-kim-7940b9163/)
