---
title: The History of VGE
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


VGE is the [Vanguard FTSE Emerging Markets Shares ETF](https://www.morningstar.com.au/investments/security/ASX/VGE), which holds about 5,000 companies in countries such as Taiwan, China and India. [BGBL](../bgbl/) only covers developed markets, and VGE covers most of the rest. VGE began in November 2013, and this post extends its price back to January 1988, using the method in [Extending a Fund's History](../extending-a-funds-history/).

<figure>
<img src="index_files/figure-markdown_strict/cell-4-output-1.svg" alt="Price of VGE in Australian dollars: modelled from the MSCI Emerging Markets index until July 1989, Kenneth French’s figures until May 1994 and VEIEX until November 2013, then actual closing prices. Each gridline is twice the one below, so equal heights are equal percentage changes." />
<figcaption aria-hidden="true">Price of VGE in Australian dollars: modelled from the MSCI Emerging Markets index until July 1989, Kenneth French’s figures until May 1994 and VEIEX until November 2013, then actual closing prices. Each gridline is twice the one below, so equal heights are equal percentage changes.</figcaption>
</figure>

The modelled price starts at \$3.96 on 1 January 1988. The latest price is \$89.64, on 23 December 2026.

## How it was extended

- **Real:** VGE's own closing prices, from November 2013.
- **Extension A:** VEIEX, a Vanguard fund in the US, from May 1994. VGE invests through VWO, which is the exchange-traded version of the same fund. Fitting it to VGE's real history takes 0.6% a year off its growth. VGE's higher fee, 0.48% a year against 0.29%, accounts for 0.2 percentage points of that. US tax on the dividends is probably most of the rest.
- **Extension B:** the return of emerging markets in each month since July 1989, from [Kenneth French's data library](https://mba.tuck.dartmouth.edu/pages/faculty/ken.french/data_library.html). Fitting it to the model takes off 1.6% a year.
- **Extension C:** the [MSCI Emerging Markets index](https://novelinvestor.com/historical-returns/), using its return in each year from 1988. Fitting it to the model takes off 0.7% a year.

This makes two compromises with the [method](../extending-a-funds-history/):

- **French's figures are scaled to meet the model in May 1994.** The regression would leave them 25% above the model where they join, which would look like a sudden loss that never happened.
- **Days before May 1994 are filled in.** French's figures are monthly and the index's are yearly, so the growth between them is spread evenly over the days. Both are fitted using only the days they have figures for.

Yahoo Finance has the wrong dividends for VEIEX from 2003 to 2009, so those come from [the fund's own reports](https://www.sec.gov/Archives/edgar/data/857489/000093247111003011/internationalequity_final.htm) instead.

An older index from the [World Bank's factbooks](https://documents1.worldbank.org/curated/en/372541468766178740/pdf/multi-page.pdf) goes back to the end of 1984, but it isn't used. It counted shares that foreigners couldn't buy, and it grew so much more slowly than the model in the 1990s that fitting it would add about 6% a year to the 1980s.

The modelled prices assume that VGE paid no distributions, so they grow faster than its real price would have.

## How close are the extensions?

This graph divides each fitted extension by the model it was fitted to, over the days they share. A perfect one would stay at 100%. The method post explains [how to read it](../extending-a-funds-history/#how-accuracy-is-measured).

<figure>
<img src="index_files/figure-markdown_strict/cell-5-output-1.svg" alt="Each fitted extension divided by the model, with distributions reinvested. VEIEX is a 30-day average. The dots are the ends of months for French’s figures and the ends of years for the MSCI index." />
<figcaption aria-hidden="true">Each fitted extension divided by the model, with distributions reinvested. VEIEX is a 30-day average. The dots are the ends of months for French’s figures and the ends of years for the MSCI index.</figcaption>
</figure>

| Extension        | Average miss | Largest miss | Largest drift |
|:-----------------|-------------:|-------------:|--------------:|
| VEIEX            |         0.5% |         6.6% |          1.0% |
| French's figures |         4.2% |        18.5% |            -- |
| MSCI index       |         5.0% |        21.0% |            -- |

The last two have no figure for drift, because theirs are too far apart to average over 30 days. Their misses are all lasting ones.

VEIEX is by far the closest, because it is nearly the same fund. The other two are much rougher. They have the lasting bend that the method post warns about: VEIEX grew faster than either of them in the late 1990s, when it followed an index of its own, and a little slower since. That makes the years before 1994 a guide to how emerging markets did, and not to what VGE would have cost.

They also look calmer than they were. A fall and recovery within a month doesn't show before 1994, or within a year before July 1989.

## What about South Korea?

Index providers don't agree on which countries are emerging. FTSE, which makes VGE's index, [counts South Korea as developed](https://www.lseg.com/content/dam/ftse-russell/en_us/documents/country-classification/asia-pacific-latest.pdf). Solactive, which makes BGBL's, [counts it as emerging](https://www.betashares.com.au/wp-content/uploads/2023/05/Guideline-Solactive-GBS-Benchmark-Series-BGBL-16Sept26.pdf). Each fund leaves it to the other, so **holding BGBL and VGE means owning no South Korean companies**, such as Samsung.

MSCI counts it as emerging too, so a fund that follows MSCI's index fills the gap. South Korea is [18% of that index](https://www.betashares.com.au/fund/emerging-markets-complex-etf/). Two such funds on the ASX are:

- **IEM,** from iShares, is old enough to compare over VGE's whole history. It returned 7.2% a year against 6.7% for VGE. VGE was ahead until the end of 2024, with 6.4% a year against 5.7%.
- **BEMG,** from Betashares, only began in August 2025. Since its first recorded trade on 22 September 2025 it has returned 12%, against 1% for VGE.

The model does have South Korea in it before 2013. French's figures and MSCI's index both include it, and it was [20% of VEIEX](https://www.sec.gov/Archives/edgar/data/857489/000093247104001508/internationalequityindex.htm) in 2004. VEIEX only moved to FTSE's index [in 2013](https://workplace.vanguard.com/assets/corp/fund_communications/pdf_publish/us-products/fact-sheet/F1865.pdf).
