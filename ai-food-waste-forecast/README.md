# AI Demand Forecasting to Reduce Food Waste

Proof of concept for IOT6000U Assessment 002 (QMUL).

An AI forecasting service for independent cafés and bakeries. It predicts tomorrow's demand for each item from till sales, the day of the week and the weather, then sends the owner a prep list on WhatsApp. The owner replies with leftovers, and the model uses them to improve.

## Project structure

```
data/          Local data only (not committed, see "Data" below)
notebooks/     Model development notebooks
src/           Python code: data pipeline, model, WhatsApp messaging
tests/         Automated tests, including privacy and security checks
docs/          Diagrams and evidence screenshots
```

## Setup

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env             # then add your own keys to .env
```

## Data

Sales data: [Bakery Sales Dataset](https://www.kaggle.com/datasets/akashdeepkuila/bakery) (The Bread Basket, Edinburgh) on Kaggle. Download `Bakery.csv` into `data/`. Data files are not committed to this repository.

## Use of AI

Claude (Anthropic) was used for coding support and planning, as permitted by the assessment brief. All code has been reviewed, run and tested by the author.
