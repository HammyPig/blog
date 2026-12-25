---
title: The History of BGBL
icon: '{fas}`money-bill`'
date: '2026-12-24'
claudeGenerated: true
format:
  hugo-md:
    fig-format: svg
jupyter: python3
execute:
  echo: false
---


BGBL is the [Betashares Global Shares ETF](https://www.betashares.com.au/fund/global-shares-etf/), which holds more than 1,000 companies across developed markets outside Australia. It only began in May 2023, so this post extends its price back to January 1972, using the method in [Extending a Fund's History](../extending-a-funds-history/).

<figure>
<img src="index_files/figure-markdown_strict/cell-4-output-1.svg" alt="Price of BGBL in Australian dollars: modelled from the MSCI World index until November 2014 and VGS until May 2023, then actual closing prices. Each gridline is four times the one below, so equal heights are equal percentage changes." />
<figcaption aria-hidden="true">Price of BGBL in Australian dollars: modelled from the MSCI World index until November 2014 and VGS until May 2023, then actual closing prices. Each gridline is four times the one below, so equal heights are equal percentage changes.</figcaption>
</figure>

The modelled price starts at \$0.28 on 7 January 1972. The latest price is \$89.30, on 24 December 2026.

## How it was extended

- **Real:** BGBL's own closing prices, from May 2023.
- **Extension A:** VGS, a similar Vanguard fund, from November 2014. Fitting it to BGBL's real history adds 0.2% a year to its growth.
- **Extension B:** the MSCI World index, from January 1972. It's in US dollars and leaves out dividends, so it is converted to Australian dollars and each year's dividends are added. Fitting it to the model, which is now BGBL and VGS together, takes 0.2% a year off its growth. The funds grow more slowly than the index because of tax and fees.

This makes one compromise with the [method](../extending-a-funds-history/). The index's dividends come from [yearly figures](https://en.wikipedia.org/wiki/MSCI_World) instead of daily ones, so each year's are spread evenly over its days. They are also smoothed over three years, so that one wrong figure doesn't count.

Yahoo Finance has some of the index's daily values wrong, so two things are corrected:

- **Late values are moved back.** From August 1994 to August 2001, most are listed one trading day late. The US market and another index, MSCI ACWI, both show it.
- **Bad values are left out.** Some in those years only repeat the day before, and eight others, all from before 2002, look wrong.

The modelled prices assume that BGBL paid no distributions, so they grow faster than its real price would have.

## How close are the extensions?

This graph divides each fitted extension by the model it was fitted to, over the days they share. A perfect one would stay at 100%. The method post explains [how to read it](../extending-a-funds-history/#how-accuracy-is-measured).

<figure>
<img src="index_files/figure-markdown_strict/cell-5-output-1.svg" alt="Each fitted extension divided by the model, with distributions reinvested. Pale lines are each day, and dark lines are 30-day averages. The most extreme days are beyond the edges." />
<figcaption aria-hidden="true">Each fitted extension divided by the model, with distributions reinvested. Pale lines are each day, and dark lines are 30-day averages. The most extreme days are beyond the edges.</figcaption>
</figure>

| Extension        | Average miss | Largest miss | Largest drift |
|:-----------------|-------------:|-------------:|--------------:|
| VGS              |         0.1% |         0.4% |          0.3% |
| MSCI World index |         0.4% |         5.9% |          0.8% |

The graph leaves out 20 of the index's 2,968 days, which were more than 2% away. The largest miss was on 16 March 2020, when prices were moving so fast that the gap between closing times in Australia and overseas made a big difference.

Both were fitted to match over these years, so this doesn't show how well they work earlier. The amount added to VGS is the shakier one, because it comes from only 3.6 years. BGBL's lower fee, 0.08% a year against 0.18%, accounts for 0.1 percentage points of it, and the rest may not have held in other years. Without any of it, the 1972 price would be about 13% higher.

Nothing here checks the years before November 2014, so they are the least certain.
