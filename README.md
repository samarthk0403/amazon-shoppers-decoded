# Amazon Shoppers, Decoded

**What five years of real Amazon purchases say about who spends, what brings them back, and what to offer next.**

A team analytics project from the MS in Business Analytics program at Boston University (BA777 Business Analytics Toolbox, Fall 2026).

| Explore | Link |
|---|---|
| Interactive website (no sign-in) | [ba777-a02-amazon-shoppers.vercel.app](https://ba777-a02-amazon-shoppers.vercel.app/) |
| Tableau dashboard, Page 1 (no sign-in) | [Who spends, what they buy, and when](https://public.tableau.com/views/A02AmazonShoppersDecoded-Lens/Page1WhoSpendsWhatTheyBuyandWhen) |
| Tableau dashboard, Page 2 (no sign-in) | [How to win, keep, and grow them](https://public.tableau.com/views/A02AmazonShoppersDecoded-Lens/Page2HowtoWinKeepandGrowThem) |
| Full analysis (notebook) | [notebook/A02-Amazon-Shoppers-Decoded.ipynb](notebook/A02-Amazon-Shoppers-Decoded.ipynb) |

---

## The question

Retailers often group customers by labels such as age, income or state. Those labels say little about what people actually buy, how soon they come back, or when to reach out again. We asked a simple question: **does real buying behaviour tell a better story than demographics?**

## The short answer

Yes. **How often a household orders is the clearest sign of how much it spends.** The biggest spenders do not buy bigger baskets; they simply order much more often. Income mostly changes how much a household spends, not what it buys. That points marketers toward one job: **bring the next order sooner**, by choosing the right welcome offer, reminding at the right time, and suggesting the right products together.

## Key findings

1. **A small group carries a large share of spend.** The top 10% of households account for 36.6% of all spend, and 33% to 37% within every income group.
2. **Frequency, not basket size, is why.** The top spenders order on about 5 times as many days as everyone else (7.62 vs. 1.53 days a month) but spend only about 1.3 times more on each of those days.
3. **Income matters for adults 25 to 64.** Within each of those age groups, households earning $150k+ spend 2.4 to 3.2 times more per month than households under $25k. For 18 to 24 year olds there is no clear pattern.
4. **The first purchase predicts a quick return.** Overall, 64.7% of households order again within 30 days. When the first order is pet food, that rises to 78.6%; for downloadable video games it is only 42.9%.
5. **Each category has its own repeat clock.** Books and supplements are bought again after about 66 days; phone cases and headphones after 158 to 161 days.
6. **Life events change the basket.** New parents put 5.89 times the share of their spend into Baby products, and Baby + Toys & Games is the pair most often bought on the same day (1.41 times more often than chance).
7. **November and December are the peak**, at 10.4% and 12.1% of yearly spend.

![Bar chart: median yearly spend rises from $35 for households ordering on under 1 day a year to $3,625 for 50+ days](images/spend_by_order_frequency.png)

![Bar chart: median days between repeat purchases, from 66 days for books and supplements to 161 days for headphones](images/repeat_purchase_cycle.png)

## What we recommend testing

These are patterns in the data, not proven cause and effect, so each one is framed as something to test.

| # | Recommendation | Based on |
|---|---|---|
| 1 | Target households by how often they order, not by where they live | Spend climbs with every step up in order frequency |
| 2 | Set price tiers by income for adults 25 to 64 | In those age groups, $150k+ households spend 2.4x to 3.2x more than those under $25k |
| 3 | Lead welcome offers with fast-returning items, starting with pet food | 78.6% of pet-food first-timers return within 30 days |
| 4 | Time reminder emails to each category's repeat cycle | About day 65 for books and supplements, days 150 to 160 for phone cases and headphones |
| 5 | Put the biggest promotion budgets into November and December | The two peak months every year |
| 6 | Test bundles for new parents and common pairs, such as Baby with Toys & Games | New parents over-index on Baby (5.89x); Baby + Toys & Games is the top same-day pair |

If only one could be tested first, we would pick **#4, category-timed reminders**: it is cheap, easy to run with a control group, and gives a result within a couple of months.

## The dashboard

A two-page Tableau dashboard tells the story in ten charts. An income filter (the "Lens") lets you check whether each pattern holds for every income group.

**Page 1: Who spends, what they buy, and when**

![Tableau dashboard page 1](images/dashboard_page1.jpg)

**Page 2: How to win, keep, and grow them**

![Tableau dashboard page 2](images/dashboard_page2.jpg)

The same dashboards are also on the course's Tableau Cloud site ([Page 1](https://us-east-1.online.tableau.com/t/msbafall2026/views/A02AmazonShoppersDecoded-Lens/Page1WhoSpendsWhatTheyBuyandWhen), [Page 2](https://us-east-1.online.tableau.com/t/msbafall2026/views/A02AmazonShoppersDecoded-Lens/Page2HowtoWinKeepandGrowThem)); those links need a BU sign-in.

## About the data

We used **Open e-commerce 1.0**, a public dataset of Amazon purchase histories that 5,015 U.S. households chose to share, linked to a survey of the same households (age, income, life events and more). We analysed 1.74 million purchase lines from January 2018 to October 2022.

> Berke, A., Calacci, D., & Pentland, A. (2024). *Open e-commerce 1.0: Five years of crowdsourced U.S. Amazon purchase histories with user demographics.* Scientific Data. [doi.org/10.7910/DVN/YGLYDY](https://doi.org/10.7910/DVN/YGLYDY). License: CC0 1.0.

The raw data is not stored in this repository; download it from the link above.

## Limits to keep in mind

- **Volunteers, not all Amazon customers.** The households chose to share their data, so they may not represent every shopper.
- **Patterns, not proof.** Every finding is an association. A controlled test is needed to show that an action causes a change.
- **No order numbers.** The data has no order ID, so we counted days with at least one order and treated same-day purchases as one basket.
- **Some groups are small.** A few results rest on fewer than 100 households; the notebook flags these.
- **About a quarter of spend has no clear category**, so category shares are lower bounds.

## What's in this repository

```
amazon-shoppers-decoded/
├── README.md                              This overview
├── notebook/
│   └── A02-Amazon-Shoppers-Decoded.ipynb  Full analysis: SQL queries, results and write-up
└── images/
    ├── spend_by_order_frequency.png       Chart: spend by order frequency
    ├── repeat_purchase_cycle.png          Chart: repeat-purchase cycle by category
    ├── dashboard_page1.jpg                Tableau dashboard, Page 1
    └── dashboard_page2.jpg                Tableau dashboard, Page 2
```

## For technical readers

- **Tools:** Google BigQuery (SQL), run from a Google Colab notebook with `%%bigquery` cells; Tableau for the dashboard; the website is a static site on Vercel.
- **Reproducing:** the notebook queries the team's BigQuery project (`ba777-team-a02`), which is not public. To rerun it, load the Open e-commerce 1.0 files into your own BigQuery project and change the project and dataset names in the setup cell. The saved outputs can be read without rerunning anything.
- **Method notes:** order frequency is measured as distinct order days; medians use BigQuery's approximate quantiles; Section 7 of the notebook lists every data challenge and how it was handled.

## Team

**Team A02:** Aqsa Siddique, Carly Barry, Emanuele Borroni, Samarth Karan

Generative AI was used for code review, writing feedback and building the website, as described in Section 9 of the notebook.
