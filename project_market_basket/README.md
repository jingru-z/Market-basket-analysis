# Project 2 - Market Basket Analysis on IMDb Movies

This project uses the Kaggle dataset:

`harshitshankhdhar/imdb-dataset-of-top-1000-movies-and-tv-shows`

Each movie is treated as one basket. The items in the basket are the actors
listed in the columns `Star1`, `Star2`, `Star3`, and `Star4`.

## Setup in VS Code

1. Open this folder in VS Code.
2. Create and activate a virtual environment:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

On Windows PowerShell:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

3. Install dependencies:

```bash
pip install -r requirements.txt
```

4. Configure Kaggle credentials.

Recommended option:

```bash
export KAGGLE_USERNAME="your_username"
export KAGGLE_KEY="your_key"
```

On Windows PowerShell:

```powershell
$env:KAGGLE_USERNAME="your_username"
$env:KAGGLE_KEY="your_key"
```

Alternatively, edit the placeholders in `market_basket_imdb.py` while running
locally. Before publishing the project, put the values back to `"xxxxxx"`.

5. Run the project:

```bash
python market_basket_imdb.py
```

## Useful options

Run on a subset:

```bash
python market_basket_imdb.py --use-subsample --subsample-size 200
```

Change support and confidence:

```bash
python market_basket_imdb.py --min-support 0.02 --min-confidence 0.4
```

If the dataset was already downloaded or manually placed under `data/raw`,
skip the Kaggle download step:

```bash
python market_basket_imdb.py --skip-download
```

## Outputs

The script writes:

- `outputs/frequent_itemsets.csv`
- `outputs/association_rules.csv`

## Method

The implemented technique is Apriori. It works level by level:

1. Count frequent single actors.
2. Generate candidate actor pairs only from frequent actors.
3. Keep only candidates whose support is above the threshold.
4. Repeat for itemsets of size 3 and 4.
5. Derive association rules from the frequent itemsets.

The implementation stores transactions as Python sets and counts only
combinations that appear inside each basket. Since this specific dataset has
four actor columns, each transaction has at most four items, which keeps
candidate counting compact while still using the standard Apriori principle.
