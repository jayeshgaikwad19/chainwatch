# Chainwatch: Crypto Fraud Detection (Prototype)

A browser dashboard that scores simulated crypto transactions for fraud risk and explains each score.

**Live demo:** https://jayeshgaikwad19.github.io/chainwatch/

## Features
- Live simulated transaction feed
- Explainable 0-100 risk score
- Wallet path view (mixer and split-hop links)
- Adjustable alert threshold with precision and recall
- Manual transaction tester

## How it works
Features (amount, wallet age, transfer speed, mixer exposure, peel-chain pattern) feed a weighted logistic function.

## Tech
HTML, CSS, JavaScript, SVG. No dependencies.

## Run locally
Open `index.html` in a browser.

## Limitations
Data is synthetic and weights are hand-set, so the metrics do not reflect real-world performance.

## Roadmap
- Train XGBoost on the Elliptic Bitcoin dataset
- Add a graph neural network
- Serve scores through an API
