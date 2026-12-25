---
title: The History of VAF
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


VAF is the [Vanguard Australian Fixed Interest Index ETF](https://www.morningstar.com.au/investments/security/ASX/VAF), which has traded on the ASX since October 2012. It holds Australian government and corporate bonds and tracks the Bloomberg AusBond Composite index. This post extends its history back to 1972, using the method in [Extending a Fund's History](../extending-a-funds-history/).

## Price since listing

<figure>
<img src="index_files/figure-markdown_strict/cell-5-output-1.svg" alt="VAF since it listed, in Australian dollars: its closing price, and what one unit would be worth with every distribution reinvested." />
<figcaption aria-hidden="true">VAF since it listed, in Australian dollars: its closing price, and what one unit would be worth with every distribution reinvested.</figcaption>
</figure>

The price went from \$50.00 on 31 October 2012 to \$46.13 on 23 December 2026. A bond fund pays out nearly everything it earns, so the price alone says little. With distributions reinvested, VAF returned 2.6% a year. After inflation that is −0.1% a year, or about nothing.

The deepest fall, counting distributions, was 15.6%, from 5 November 2020 to 15 June 2022. VAF didn't get back to where it had been until November 2026.

That fall came from rising interest rates. When new bonds start paying more, the older ones a fund holds are worth less. The fund then earns the higher rate, so it recovers in time, but that can take years.

Prices and distributions are from Yahoo Finance.

## Extending the history

VAF has only traded for fourteen years, so two extensions take the model back to 1972:

- **Real:** VAF's own prices with distributions reinvested, from October 2012.
- **Extension A:** the index VAF tracks, from 1981, using its return for each year. Fitting it to VAF's real history over the 13 years they share takes 0.2% a year off its growth. The fund grows more slowly than the index because of its costs.
- **Extension B:** an estimate from the yield on 10-year Australian government bonds, from 1972. Fitting it to the model, which is now VAF and the index together, takes off 0.3% a year more than fitting it to VAF alone would.

The index's returns are from [Firstlinks](https://www.firstlinks.com.au/article/lessons-from-32-years-of-investment-returns) up to 2012, [Morningstar](https://cdn.morningstar.com.au/mca/s/documents/Index-Return-December-2023.pdf) up to 2023 and [BlackRock](https://www.blackrock.com/au/products/251977/ishares-core-composite-bond-etf) after that. No Morningstar report turned up for 2014 to 2017, so those years are worked out from the 3 and 5-year returns in later ones.

This departs from the [method](../extending-a-funds-history/) in three places:

- **The estimate is scaled to meet the model in 1981.** The regression would leave it 5% below the model where they join, which would look like a sudden gain that never happened. The index is only 0.9% above VAF's first price where those two join, so it's left as fitted.
- **The estimate's bond is chosen to match VAF alone.** That takes monthly returns, and the index only has yearly ones here. Its scale and yearly amount are still fitted to the entire model.
- **Days before October 2012 are filled in.** The index's returns are yearly here and the bond yields are monthly averages. The index follows the estimate within each year, and the estimate moves evenly within each month.

The estimate buys one bond at the start of each month and sells it at the end, at whatever the market yield has moved to. A bond with 5 years to run matches VAF's monthly returns best, with a correlation of 0.97.

To test it, it was first fitted to VAF's prices alone. The index's years before 2012 then show how well it does on years it wasn't fitted to.

<figure>
<img src="index_files/figure-markdown_strict/cell-6-output-1.svg" alt="Return of Australian bonds in each year from 1981 to 2012: the published index, and the estimate from bond yields." />
<figcaption aria-hidden="true">Return of Australian bonds in each year from 1981 to 2012: the published index, and the estimate from bond yields.</figcaption>
</figure>

The estimate misses by 1.9 percentage points in an average year, and by 11 in 1982, the worst one. Over all 32 years it grows 0.3% a year too fast. That is good enough to fill in the 1970s, but those years are still the least certain. Until 1982 the authorities [set the yields on government bonds](https://www.rba.gov.au/publications/bulletin/1993/nov/1.html) instead of auctioning them, so yields then may not show what bonds were really worth.

This graph divides each fitted extension by the model over the days they share. A perfect one would stay at 100%. The method post explains [how to read it](../extending-a-funds-history/#how-accuracy-is-measured).

<figure>
<img src="index_files/figure-markdown_strict/cell-7-output-1.svg" alt="Each fitted extension divided by the model, with distributions reinvested. Pale lines are each day, and dark lines are 30-day averages." />
<figcaption aria-hidden="true">Each fitted extension divided by the model, with distributions reinvested. Pale lines are each day, and dark lines are 30-day averages.</figcaption>
</figure>

| Extension            | Average miss | Largest miss | Largest drift |
|:---------------------|-------------:|-------------:|--------------:|
| Index                |         0.5% |         4.4% |          2.0% |
| Estimate from yields |         1.9% |         9.2% |          9.0% |

The estimate has the lasting bend that the method post warns about. It grew faster than the model until 2008 and has grown more slowly since. The amount taken off its growth is an average of the two, so the years before 1981 are less certain than the fit suggests.

The index follows the estimate within each year, so only its year ends are real. At those, its average miss is 0.2% and its largest is 0.7%.

<figure>
<img src="index_files/figure-markdown_strict/cell-8-output-1.svg" alt="Value of $1 invested in VAF in January 1972 with distributions reinvested: estimated from bond yields until 1981, from the index until October 2012, then from VAF’s own prices. The grey line takes off inflation. Each gridline is twice the one below, so equal heights are equal percentage changes." />
<figcaption aria-hidden="true">Value of $1 invested in VAF in January 1972 with distributions reinvested: estimated from bond yields until 1981, from the index until October 2012, then from VAF’s own prices. The grey line takes off inflation. Each gridline is twice the one below, so equal heights are equal percentage changes.</figcaption>
</figure>

Since 1972, these bonds returned 7.4% a year, or 2.4% after inflation. Both are before tax.
