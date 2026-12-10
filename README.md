# Little Plates

A mobile-first food log for parents that tracks what children eat (breakfast, lunch, dinner and snacks) and, after a week of meals, shows likely nutrition gaps against Australian guidelines with food and meal suggestions.

It is a single static page (`index.html`) with no build step, so GitHub Pages can serve it straight from the `main` branch root.

## Features

- Add more than one child, with an optional photo, date of birth, sex, and optional height and weight. If height or weight is left blank, the median for the child's age is used.
- Log food in grams or in usual amounts such as "1 slice", "½ cup" or "1 feed", with a multiplier.
- Type-ahead search over about 260 common Australian foods, with amounts that suit each food (pieces, cups, ml or grams). It matches other names too and puts foods you've used before first.
- Build a meal from several foods with + buttons, re-add meals you've had before, copy yesterday's meal, and add your own foods based on a similar listed food.
- Settings: colour styles, light/dark, and custom meals (e.g. morning and afternoon tea).
- CSV import (template and food list downloadable) and CSV export.
- Editable custom foods (name and amount options) and developer options (test data, clear data).
- A divided plate shows the day's serves for each food group.
- A dated week check opens after 7 logged days, and you can step back through earlier weeks. It shows shortfalls in food groups and nutrients, suggests foods and meal ideas that suit the child's age, and flags high sodium or a lot of "sometimes" foods.

## Data sources

- Food group serves: Australian Dietary Guidelines (NHMRC, 2013).
- Nutrient targets: Nutrient Reference Values for Australia and New Zealand (NHMRC). These cover energy, protein, fibre, calcium, iron, zinc, vitamin C and sodium.
- Energy: NRV estimated energy requirement equations.
- Food composition: typical values per 100 g, rounded and entered by hand in the style of the FSANZ Australian Food Composition Database. They are estimates.
- Growth medians: WHO under 2 years, CDC from 2 years.

## Storage

On GitHub Pages, data is kept in the browser's `localStorage` on that device only. When the page is opened as a Claude artifact, it saves privately to the user's Claude account instead.

## Disclaimer

General guidance only, not medical advice.

## Versions

See [CHANGELOG.md](CHANGELOG.md). Versions are tracked informally in this repository, with no GitHub releases or tags.
