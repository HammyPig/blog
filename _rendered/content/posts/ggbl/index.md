---
title: The History of GGBL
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


GGBL is the [Betashares Wealth Builder Global Shares Geared ETF](https://www.betashares.com.au/fund/global-shares-geared-etf/), which listed on the ASX on 30 September 2025. It holds BGBL, a fund of about 1,300 companies across developed markets, and borrows 30--40% of the value of its assets to hold more of it. Gains and losses are both larger as a result. This post extends its price back to January 1972.

[What Should You Retire On?](../what-to-retire-on/) uses the result, next to BGBL and bonds.

## Price since listing

<figure>
<img src="index_files/figure-markdown_strict/cell-4-output-1.svg" alt="Daily closing price of GGBL on the ASX, in Australian dollars." />
<figcaption aria-hidden="true">Daily closing price of GGBL on the ASX, in Australian dollars.</figcaption>
</figure>

The price went from \$25.40 on 13 October 2025 to \$29.22 on 24 December 2026, a change of +15.0%. The deepest fall was 17.5%, from \$26.66 on 12 November 2025 to \$21.99 on 23 March 2026.

Prices are from Yahoo Finance and don't include distributions. Yahoo's record starts on 13 October 2025, so the first two weeks of trading are missing. It also has the wrong amount for the July 2026 distribution, so the model uses the one Betashares lists.

## Extending the history

This uses the method in [Extending a Fund's History](../extending-a-funds-history/). The model has two parts:

- **Real:** GGBL's own closing prices, from October 2025.
- **Extension A:** the model in [The History of BGBL](../bgbl/), from January 1972, with GGBL's borrowing added. BGBL is what GGBL holds, and its model goes back further by using two similar investments.

The borrowing is replayed one day at a time. BGBL's return is multiplied by GGBL's exposure, then interest on the borrowed money and a fixed yearly cost are taken off. Interest follows the Reserve Bank of Australia's cash rate, or the rate on bank bills before that began in 1990. It has changed a lot: it averaged 18% in 1989 and 0.1% in 2021.

The exposure and the yearly cost are fitted to GGBL's real prices over the 305 days it has traded alongside BGBL. The best match is an exposure of 1.53, so a 1% move in BGBL moves GGBL by about 1.53%, and a cost of 0.4% a year. Borrowing 30--40% of assets should give an exposure of 1.43 to 1.67, so this is in the expected range.

<figure>
<img src="index_files/figure-markdown_strict/cell-5-output-1.svg" alt="Price of GGBL in Australian dollars: calculated from the BGBL model until October 2025, then actual closing prices. Each gridline is four times the one below, so equal heights are equal percentage changes." />
<figcaption aria-hidden="true">Price of GGBL in Australian dollars: calculated from the BGBL model until October 2025, then actual closing prices. Each gridline is four times the one below, so equal heights are equal percentage changes.</figcaption>
</figure>

This makes one compromise with the [method](../extending-a-funds-history/). The interest rates are monthly averages instead of daily ones, so every day uses the rate for its month.

The modelled price starts at \$0.07 on 7 January 1972.

The modelled prices assume that GGBL's exposure and yearly cost were always what they have been since it listed, and that it paid no distributions. In a crash like March 2020, the real fund's exposure would have moved around more than that.

## How close is the extension?

This graph divides the fitted extension by GGBL's real history, over the days they share. A perfect one would stay at 100%. The method post explains [how to read it](../extending-a-funds-history/#how-accuracy-is-measured).

<figure>
<img src="index_files/figure-markdown_strict/cell-6-output-1.svg" alt="The fitted extension divided by GGBL’s real history, with distributions reinvested. The pale line is each day, and the dark line is the 30-day average." />
<figcaption aria-hidden="true">The fitted extension divided by GGBL’s real history, with distributions reinvested. The pale line is each day, and the dark line is the 30-day average.</figcaption>
</figure>

Its average miss is 0.1%, its largest miss is 1.3% and its largest drift is 0.1%.

A close match over 14 months doesn't show that the model works over 55 years. To check a longer stretch, the same method was used on GEAR, a Betashares fund that borrows to hold Australian shares and has traded since 2014. It was fitted to the same 14 months, then compared with GEAR's real prices back to November 2014. It was off by 5% on average and 11% at the start, because it had GEAR growing about 1% a year too fast. GEAR borrows more than GGBL, so the error for GGBL is likely to be smaller. The years before 2014 have no such check, so they are the least certain.

Any mistake in the BGBL model carries into this one too, and the borrowing makes it about 1.5 times larger.
