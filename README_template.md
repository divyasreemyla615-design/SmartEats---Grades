# Desi Pack Score 🛒

A small Python tool that gives Indian packaged foods an **A–E score** from the numbers printed on the back of the pack. Built as a beginner project in my data science training.

> **Not medical advice and not the official Nutri-Score.** This is a learning project inspired by the European Nutri-Score. It does not use the official logo or name.

## What it does
You type the nutrition values per 100 g from a pack (energy, saturated fat, sugars, sodium, protein, fibre) plus the % of fruit/vegetables/legumes estimated from the ingredient list. The program prints a score, a grade (A best → E worst), and which nutrient hurt the product most.

## How to run
1. Keep `packaged_foods_india.csv` and `reference_foods.csv` next to the notebook.
2. Open `desi_pack_score.ipynb` in Jupyter and run the cells from top to bottom.
3. To check a new pack, run `check_pack()` in the last part.

## Which Nutri-Score rules I followed
*(Replace with your own words — be specific.)*
- Points ladders for energy, saturated fat, sugars, salt, protein, fibre and fruit/veg/legumes, from the updated 2023 general-food tables.
- Score = negative points − positive points.
- If negative points are 11 or more, protein points are not counted.
- Grade boundaries: A ≤ 0, B 1–2, C 3–10, D 11–18, E ≥ 19.

## How I cleaned the data
*(Replace with your own numbers and words.)*
- Kept 12 of 25 columns and dropped the rest (for example the messy `Vitamin` column).
- Turned text such as `<1` or `7,65` into missing values, then dropped rows with missing numbers.
- Converted per-serving values to per 100 g for the rows whose serving size was not 100 g.
- Removed duplicates and impossible values (for example more than 900 kcal per 100 g).
- Removed products our rules do not cover (drinks, cheese, cream, nut spreads, oils).

## What I changed or could not do
*(Replace with your own words.)*
- Left out drinks, oils/nuts, cheese and red meat (they have special rules in the official system).
- Set fruit/veg/legume % to 0 for the dataset, because the dataset has no ingredient quantities.
- Indian labels print kcal and sodium (mg), so I converted to kJ and salt (g).
- Many labels do not print fibre — I used 0, which can make some products look slightly worse.
- Fruit/veg/legume % is my estimate from the ingredient list.

## My results
*(Add `my_scores.png` and a short table of your products.)*

## Limitations
- Nutri-Score was designed for European diets and for comparing similar products on the same shelf.
- 5–10 products is a tiny sample; this is a learning tool, not a scientific study.

## What I learned
*(2–3 sentences: functions, loops, list comprehensions, reading labels, thinking about unfair comparisons.)*

## Credits
- Rules adapted from the public Nutri-Score documentation by Santé publique France (updated algorithm, 2023).
- Dataset: *Indian Packaged Foods Nutritional Composition Dataset (2026)*, Mendeley Data, DOI 10.17632/rhswn9z9xr.1, licensed CC BY 4.0.
- `reference_foods.csv`: approximate typical values for everyday staples, written for testing the rules (not lab data).
- Home-pack tests: numbers typed by me from my own packs.
