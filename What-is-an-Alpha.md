# Definition in Finance
"Alpha" is a measure of the active return on an investment, the performance of that investment compared with a suitable market index.

An alpha of 1% means the investment's return on investment over a selected period of time was 1% better than the market during that same period; a negative alpha means the investment underperformed the market.

Conversely, beta is a measure of how an individual asset moves (on average) when the overall market increases or decreases. Beta is referred to as an asset's non-diversifiable risk, its systematic risk, market risk, or hedge ratio.

# Definition in Trading Strategy
While definition of alpha and beta in finance is more like a measure, when we are talking about trading strategy, their definition is similar but a little different.

Here beta means average market performance, usually measured by market indexes, such as S&P 500, Nasdaq index, etc; **alpha is defined to an investment strategy that outperforms beta, instead of a measure of the strategy.**

For example, if S&P 500 grows 50% during some period, and a strategy trading on US stocks earns more than 50% during the same period, then we can say the strategy is an alpha during the period.

Notice that **whether a strategy is an alpha depends on our trading target, definition of beta and the trading period.**
The strategy mentioned above is an alpha in US stock during the period compared to S&P 500, but maybe it does not outperform Nasdaq, maybe it won't work in EU stocks, and maybe it will become useless after a while.

While an alpha can work only on specific trading target is reasonable, alphas only work in a specific period or in the history are valueless for real trading. Thus, **in practical terms, an alpha is required to outperform beta in the near future for a long enough period.** Such alphas are what we want to find in this project, so we call them "real alphas".

# Definition in this Project
Alpha is just an alias of "trading strategy" in this project because it is impossible to know if a strategy is a real alpha before time proves it.
Besides, a strategy that does not outperform beta may still contain some trading signals, and thus can be valuable if we combine several strategies to become a more comprehensive strategy.

An alpha is described by two pieces of code in this project, one of which is "alpha formula", and the other is "alpha settings."
For more details, please visit How to make an alpha (under construction).