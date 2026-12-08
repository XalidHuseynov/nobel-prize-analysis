<p align="center">
  <img src="images/Nobel_Prize.png" alt="Nobel Prize medal" width="180">
</p>

# Nobel Prize Laureates: Who Wins and When?

Exploratory analysis of every Nobel Prize awarded between 1901 and 2023, using pandas. The notebook answers five questions about who the laureates are, where they were born and how this changed over the decades.

The project was completed as part of my DataCamp coursework.

## Questions and answers

| Question | Answer |
|---|---|
| Which gender and birth country are the most common? | Male, United States of America |
| Which decade had the highest share of US-born laureates? | 2000s |
| Which decade and category had the highest share of female laureates? | 2020s, Literature |
| Who was the first woman to win a Nobel Prize? | Marie Curie, Physics (1903) |
| Who won more than one Nobel Prize? | Marie Curie, Linus Pauling, John Bardeen, Frederick Sanger, the International Committee of the Red Cross (3 prizes) and UNHCR |

Some context for the numbers:

- The dataset has 1,000 rows. 905 laureates are men and 65 are women. The other 30 have no recorded sex, because all of them are organizations.
- The United States leads by birth country with 291 laureates, ahead of the United Kingdom (91) and Germany (67).
- In the 2000s, 42% of laureates were born in the US, ahead of the 1990s (40%) and the 2020s (36%).
- The 2020s are incomplete (2020-2023 only), so the 2020s Literature result (2 of 4 laureates are women) rests on very few people.

## Data

`data/nobel.csv` comes from the Nobel Prize API provided by the [Nobel Foundation](https://www.nobelprize.org/). Each row is one prize share awarded to one laureate (a person or an organization).

| Column | Description |
|---|---|
| `year`, `category`, `prize`, `motivation`, `prize_share` | The prize and the reason it was awarded |
| `laureate_id`, `laureate_type`, `full_name` | Who received it (`Individual` or `Organization`) |
| `birth_date`, `birth_city`, `birth_country`, `sex` | Birth details and sex |
| `organization_name`, `organization_city`, `organization_country` | Affiliation at the time of the award |
| `death_date`, `death_city`, `death_country` | Death details, if applicable |

## Methods

`groupby`, `value_counts`, `idxmax`, boolean masks and integer division to build decades (`year // 10 * 10`).

## Repository structure

```
nobel-prize-analysis/
├── README.md
├── requirements.txt
├── .gitignore
├── data/
│   └── nobel.csv
├── images/
│   └── Nobel_Prize.png
└── notebooks/
    └── nobel_prize_analysis.ipynb
```

## Getting started

```bash
git clone https://github.com/<XalidHuseynov>/nobel-prize-analysis.git
cd nobel-prize-analysis

python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt

jupyter lab
```

Open `notebooks/nobel_prize_analysis.ipynb` and run it top to bottom. Paths are relative to the `notebooks/` folder.

## Credits

- Data: Nobel Foundation, via the Nobel Prize API.
- Medal image: Nobel Prize medal, shown for illustration.
