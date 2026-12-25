---
title: Extending a Fund's History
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


Some funds are too new to show how they would do over a lifetime of investing. [BGBL](../bgbl/), for example, only began in May 2023. To look further back, posts on this blog build a model of the fund from similar investments that have traded for longer. This post explains the method, so those posts only need to cover what is specific to their fund.

## The method

The model starts as the fund's real history and grows backwards, one extension at a time. An extension is a similar investment with a longer history.

1.  **Model = real.** The real history is never changed.
2.  **Fit extension A to the model,** using every day they share.
3.  **Model = real + fitted extension A.** The fitted extension goes on the front of the model, and only for the days before the model starts.
4.  **Fit extension B to the model,** again using every day they share. The model is longer now, so there are more days to compare.
5.  **Model = real + fitted extension A + fitted extension B.**

This repeats for as many extensions as there are, from the newest to the oldest. Each one is fitted to the entire model built so far.

<figure>
<img src="index_files/figure-markdown_strict/cell-3-output-1.svg" alt="The parts of the final model, in a made-up example. Solid bars are in the model. Pale bars are days that an extension shares with the model, which are only used for fitting." />
<figcaption aria-hidden="true">The parts of the final model, in a made-up example. Solid bars are in the model. Pale bars are days that an extension shares with the model, which are only used for fitting.</figcaption>
</figure>

## How an extension is fitted

Two similar investments rarely grow at exactly the same rate. One may charge a higher fee, pay more tax or hold slightly different companies. A gap of only 0.2% a year adds up to about 10% over 50 years.

An ordinary linear regression corrects for that. It fits a straight line to the logarithm of the model divided by the extension, over the days they share. The line gives two numbers, which are applied to the whole extension:

- **A scale,** which lines the extension up with the model.
- **A yearly amount,** which is added to the extension's growth, or taken off it.

``` python
def fit(extension, model):
    """Change an extension's scale and yearly growth to best match the model"""
    def years(dates):
        return (dates - model.index[0]).days / 365.25

    shared = model.index.intersection(extension.index)
    ratio = np.log(model[shared] / extension[shared])
    yearly, scale = np.polyfit(years(shared), ratio, 1)
    return extension * np.exp(scale + yearly * years(extension.index))


def add_to_front(fitted, model):
    return pd.concat([fitted[fitted.index < model.index[0]], model])


model = real
model = add_to_front(fit(extension_a, model), model)
model = add_to_front(fit(extension_b, model), model)
```

<figure>
<img src="index_files/figure-markdown_strict/cell-5-output-1.svg" alt="The two regressions in the made-up example. The black line is the model divided by the extension on the days they share, and the coloured line is fitted to it. The dashed part is where that line is applied to days before the model starts." />
<figcaption aria-hidden="true">The two regressions in the made-up example. The black line is the model divided by the extension on the days they share, and the coloured line is fitted to it. The dashed part is where that line is applied to days before the model starts.</figcaption>
</figure>

Here the model grew about 3% a year faster than extension A, so that much is added to the extension's growth every year, all the way back. It grew about 2% a year slower than extension B, so that much is taken off.

<figure>
<img src="index_files/figure-markdown_strict/cell-6-output-1.svg" alt="Each extension before and after fitting, with the model it was fitted to. Each gridline is four times the one below, so equal heights are equal percentage changes." />
<figcaption aria-hidden="true">Each extension before and after fitting, with the model it was fitted to. Each gridline is four times the one below, so equal heights are equal percentage changes.</figcaption>
</figure>

On the days they share, a fitted extension sits right behind the model. Before that, it carries on alone, and that part is added to the front. Fitting extension B completes the model.

The extension keeps its own ups and downs, because only its scale and its yearly growth change. A more flexible fit would follow the shared days more closely, but mostly by copying noise.

The model and the extension have to be measured the same way before any of this:

- **Distributions are reinvested.** Otherwise, a fund that pays out more would look like it grew less. An index that leaves out dividends has them added first.
- **Everything is in Australian dollars,** converted at each day's exchange rate.
- **Days are matched.** Most overseas markets close after the ASX does, so their day counts towards the next weekday in Australia.

## Why fit to the entire model?

It gives the most days to compare. The longer the overlap, the better the regression can tell a lasting difference from luck. For [BGBL](../bgbl/), extension A is a fund called VGS and extension B is the MSCI World index. As of December 2026, this is how much history the index could be fitted to:

| Fitted to                               | Years shared with the index |
|:----------------------------------------|----------------------------:|
| Real BGBL prices only                   |                         3.6 |
| Only the part of VGS added to the model |                         8.5 |
| The entire model                        |                        12.1 |

VGS still trades, so its full fitted history, including the days since BGBL began, would also give 12.1 years. That leads to the same answer, because fitting VGS already removed any lasting difference between it and BGBL. The model is still the better choice. It uses real prices wherever they exist, and it keeps its full length even if an extension has stopped trading.

## When nothing similar is old enough

An extension can also be calculated. [GGBL](../ggbl/) borrows money to hold more BGBL, so its extension takes the whole [BGBL](../bgbl/) model and replays the borrowing one day at a time. The amount of borrowing is then fitted along with the scale and the yearly amount.

## When the method can't be followed exactly

Some funds need a compromise. When one does, its post says where it departs from the method and why. These are the ones used so far:

- **A fitted extension clearly misses the model where they join.** The regression matches the whole overlap, so it can leave a gap at that one point, which would look like a sudden gain or loss. The extension keeps its fitted yearly amount, but is scaled to meet the model at the join instead.
- **An extension has no daily figures.** Yearly or monthly figures are spread over the days in between.
- **A calculated extension can't be tuned to the entire model.** Choosing its settings can take more detail than some parts of the model have, so they are matched to the real history alone. The scale and yearly amount are still fitted to the entire model.

[VAF](../vaf/) needs all three, and [VGE](../vge/) needs the first two. [BGBL](../bgbl/) needs the second one for its index's dividends, and [GGBL](../ggbl/) for its interest rates.

## How accuracy is measured

Each fitted extension is divided by the model it was fitted to, on every day they share. Extension A is compared with the real history, and extension B with the real history and fitted extension A together. Each post shows all of its extensions on one graph like this.

<figure>
<img src="index_files/figure-markdown_strict/cell-7-output-1.svg" alt="Both fitted extensions divided by the model in the made-up example. Pale lines are each day, and dark lines are 30-day averages. The dots mark extension B’s largest miss and largest drift." />
<figcaption aria-hidden="true">Both fitted extensions divided by the model in the made-up example. Pale lines are each day, and dark lines are 30-day averages. The dots mark extension B’s largest miss and largest drift.</figcaption>
</figure>

- **100% is a perfect match.** At 101%, the extension is 1% too high.
- **A pale line is each day.** Its spikes mostly come from two prices being set at different times, and they're gone soon after.
- **A dark line is the 30-day average.** It smooths the spikes out and leaves the gaps that last, called drift. Drift matters most, because the days before the model starts would have it too.
- **Look for a lasting bend.** The regression removes any overall slope, so a good extension wanders back and forth across 100%. If a dark line spends years rising and then years falling, the gap between the two didn't grow steadily, and the yearly amount is less reliable.

Three numbers sum up each extension. They make extensions easy to compare, and they catch single days that are hard to see:

- **Average miss:** the average distance of the pale line from 100%.
- **Largest miss:** the furthest the pale line gets from 100%.
- **Largest drift:** the furthest the dark line gets from 100%.

In [BGBL](../bgbl/), the MSCI World index was 5.9% away from the model on 16 March 2020, but its largest drift is only 0.8%.

All of this makes an extension look better than it is, because it was fitted to match the same days. It also says nothing about the days before the model starts. A fairer test is to fit to one period and check another. [VAF](../vaf/) does that, and [GGBL](../ggbl/) does it with a similar fund that has traded for longer.

## How far to trust it

- **Mistakes carry back.** Each extension is fitted to the ones before it, so if the first yearly amount is wrong, everything earlier is wrong too.
- **A short overlap is the weakest link.** A few years aren't enough to tell a lasting difference, such as a fee, from luck.
- **The yearly amount never changes.** Real fees, taxes and holdings have changed over the decades.
- **Modelled prices leave out distributions.** They assume that nothing was ever paid out, so they grow faster than the real price would have.
