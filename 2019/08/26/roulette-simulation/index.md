# Roulette Simulation

Probability and Statistical Inference - 01

> Simulate American-roulette betting with a martingale staking rule in R, and explore how budget, win targets, and table limits shape outcomes.

- Canonical: https://www.zekun.blog/2019/08/26/roulette-simulation/
- Published: 2019-08-26
- Author: Zekun Wang
- Tags: Statistics, Simulation, R
- Series: Probability and Statistical Inference, part 1 of 9

## Background

>Roulette is a casino game named after the French word meaning little wheel. In the game, players may choose to place bets on either a single number, various groupings of numbers, the colors red or black, whether the number is odd or even, or if the numbers are high (19–36) or low (1–18).
*From [Wikipedia-Roulette](https://en.wikipedia.org/wiki/Roulette)*

---
In this post, we will look at a simplified version of roulette. Instead of modeling each number on the wheel, we divide each play into only two outcomes: win or lose.

On an American roulette wheel there are 18 red pockets out of 38, so a red bet wins with

$$
P(\text{red}) = \frac{18}{38}.
$$

The player uses a martingale-style staking rule: after a win the next wager resets to $1$; after a loss it doubles, subject to the casino cap $M$ and the remaining budget $B$:

$$
w_t = \min\bigl(w_t^{\mathrm{prop}},\, M,\, B\bigr),
\qquad
w_t^{\mathrm{prop}} =
\begin{cases}
1 & \text{if the previous play won},\\
2\,w_{t-1} & \text{otherwise}.
\end{cases}
$$

To play the game safely and avoid unrealistic debt, we first need to set several parameters. These parameters will be stored in a state list.

Parameter | Type | Explanation
---|---|---
B | number | the budget
W | number | the budget threshold for stopping successfully
L | number | the maximum number of plays
M | number | the casino wager limit
plays | integer | the number of plays executed
previous_wager | number | the wager in the previous play (0 at first play)
previous_win | TRUE/FALSE | indicator of whether the previous play was a win (TRUE at first play)

## Function Setup

### One Play

To use the `%>%` pipe in the code, we need to import the package first.
```r
library(dplyr)
```

Then, let's define the process of one play.
```r
 one_play <- function(state){

    # Wager
    proposed_wager <- ifelse(state$previous_win, 1, 2*state$previous_wager)
    wager <- min(proposed_wager, state$M, state$B)

    # Spin of the wheel
    red <- rbinom(1,1,18/38)

    # Update state
    state$plays <- state$plays + 1
    state$previous_wager <- wager
    if(red){
      # WIN
      state$B <- state$B + wager
      state$previous_win <- TRUE
    }else{
      # LOSE
      state$B <- state$B - wager
      state$previous_win <- FALSE
    }
  state
}
```

When the player runs out of money, wins enough money, or reaches the play limit, we need to stop the game with a stop function.
```r
stop_play <- function(state){
  if(state$B <= 0) return(TRUE)
  if(state$plays >= state$L) return(TRUE)
  if(state$B >= state$W) return(TRUE)
  FALSE
}
```

### Multiple Plays

Next, we simulate the game under these rules as a series of plays. The function returns a budget vector that records the balance after each play.
```r
one_series <- function(
    B = 200
  , W = 300
  , L = 1000
  , M = 100
){

  # initial state
  state <- list(
    B = B
  , W = W
  , L = L
  , M = M
  , plays = 0
  , previous_wager = 0
  , previous_win = TRUE
  )

  # vector to store budget over series of plays
  budget <- rep(NA, L)

  # For loop of plays
  for(i in 1:L){
    new_state <- state %>% one_play
    budget[i] <- new_state$B
    if(new_state %>% stop_play){
      return(budget[1:i])
    }
    state <- new_state
  }
  budget
}
```

Then we can get the final result of a series of plays.
```r
# helper function
get_last <- function(x) x[length(x)]
get_series <- function(x) x
```

## Simulation

To understand the overall behavior, we need to repeat the process many times and examine the distribution and other characteristics of the results.
```r
# Simulation
walk_out_money <- rep(NA, 1000)
for(j in seq_along(walk_out_money)){
  walk_out_money[j] <- one_series(B = 200, W = 300, L = 1000, M = 100) %>% get_last
}

# Walk out money distribution
hist(walk_out_money, breaks = 100)

# Estimated probability of walking out with extra cash
mean(walk_out_money > 200)

# Estimated earnings
mean(walk_out_money - 200)
```

## Compare

This graph shows how the budget changes during one series.
```r
budget_list <- one_series(B = 200, W = 300, L = 1000, M = 100) %>% get_series
plot(budget_list, type="l", xlim=c(0,500), ylim=c(0,300), xlab="play number", ylab="earning money", main="budget series",col="red")
budget_list <- one_series(B = 200, W = 300, L = 1000, M = 100) %>% get_series
lines(budget_list, col="orange")
budget_list <- one_series(B = 200, W = 300, L = 1000, M = 100) %>% get_series
lines(budget_list, col="yellow")
budget_list <- one_series(B = 200, W = 300, L = 1000, M = 100) %>% get_series
lines(budget_list, col="green")
budget_list <- one_series(B = 200, W = 300, L = 1000, M = 100) %>% get_series
lines(budget_list, col="gray")
budget_list <- one_series(B = 200, W = 300, L = 1000, M = 100) %>% get_series
lines(budget_list, col="blue")
budget_list <- one_series(B = 200, W = 300, L = 1000, M = 100) %>% get_series
lines(budget_list, col="purple")
```
<img src="/img/posts/2019-08-26-roulette-simulation/budget-series.png" alt="Budget trajectories across seven roulette series" width="1258" height="748" loading="lazy" decoding="async">

Parameter | Type | Explanation
---|---|---
B | number | the budget
W | number | the budget threshold for stopping successfully
L | number | the maximum number of plays
M | number | the casino wager limit

### Change the budget

When B changes, what is the mean earnings?
```r
earning_series <- rep(NA,20)
for(B in seq(100,1000,by=50)){
walk_out_money <- rep(NA, 1000)
for(j in seq_along(walk_out_money)){
  walk_out_money[j] <- one_series(B, W=B+100, L = 1000, M = 100) %>% get_last
}
earning_series[B] <- mean(walk_out_money - B)/B
}
plot(earning_series,xlab="Budget",ylab="mean earnings rate", main="How does budget influence earnings?")
```
<img src="/img/posts/2019-08-26-roulette-simulation/budget-influence.png" alt="Mean earnings rate as budget changes" width="1258" height="748" loading="lazy" decoding="async">

### Change the budget threshold for stopping successfully

When W changes, what is the mean earnings?
```r
earning_series <- rep(NA,20)
for(W in seq(100,1000,by=50)){
walk_out_money <- rep(NA, 10000)
for(j in seq_along(walk_out_money)){
  walk_out_money[j] <- one_series(B=200, W, L = 1000, M = 100) %>% get_last
}
earning_series[W] <- mean(walk_out_money - 200)
}
plot(earning_series,xlab="successfully stopping threshold",ylab="mean earnings", main="How does the stopping threshold influence earnings?")
```
<img src="/img/posts/2019-08-26-roulette-simulation/threshold-influence.png" alt="Mean earnings as the successful stopping threshold changes" width="1258" height="748" loading="lazy" decoding="async">

### Change the maximum number of plays

When L changes, what is the mean earnings?
```r
earning_series <- rep(NA,100)
for(L in seq(10,1000,by=10)){
walk_out_money <- rep(NA, 1000)
for(j in seq_along(walk_out_money)){
  walk_out_money[j] <- one_series(B=200, W=300, L, M = 100) %>% get_last
}
earning_series[L] <- mean(walk_out_money - 200)
}
plot(earning_series,xlab="maximum number of plays",ylab="mean earnings", main="How does the maximum number of plays influence earnings?")
```
<img src="/img/posts/2019-08-26-roulette-simulation/plays-influence.png" alt="Mean earnings as the maximum number of plays changes" width="1258" height="748" loading="lazy" decoding="async">

### Change the casino wager limit

When M changes, what is the mean earnings?
```r
earning_series <- rep(NA,100)
for(M in seq(10,1000,by=10)){
walk_out_money <- rep(NA, 1000)
for(j in seq_along(walk_out_money)){
  walk_out_money[j] <- one_series(B=200, W=300, L=500, M) %>% get_last
}
earning_series[M] <- mean(walk_out_money - 200)
}
plot(earning_series,xlab="casino wager limit",ylab="mean earnings", main="How does the casino wager limit influence earnings?")
```
<img src="/img/posts/2019-08-26-roulette-simulation/wager-limit-influence.png" alt="Mean earnings as the casino wager limit changes" width="1258" height="748" loading="lazy" decoding="async">

### Play times

Next, we can save the number of plays before the player walks out, then examine its characteristics.
```r
get_times <- function(x) length(x)
walk_out_times <- rep(NA, 10000)
for(j in seq_along(walk_out_times)){
  walk_out_times[j] <- one_series(B = 200, W = 300, L = 1000, M = 100) %>% get_times
}

hist(walk_out_times, breaks = 100)
```
<img src="/img/posts/2019-08-26-roulette-simulation/play-times-hist.png" alt="Histogram of the number of plays before walking out" width="1258" height="748" loading="lazy" decoding="async">

```r
mean(walk_out_times)
```
The mean number of plays before walking out is 203.0846.

The limitation of simulation is obvious: it is essentially a black box. We cannot use it as a mathematical proof. We do not know exactly why or how the result happened, so we can only change the parameters and try to understand the process. The result is also not perfectly precise; every run will produce a slightly different answer.


## Probability and Statistical Inference

- Roulette (this page)
- [Absolute vs Relative Error](https://www.zekun.blog/2019/09/06/absolute-relative-error/index.md)
- [World Series](https://www.zekun.blog/2019/09/09/world-series/index.md)
- [Home Advantage](https://www.zekun.blog/2019/09/12/home-advantage/index.md)
- [Quantile Precision](https://www.zekun.blog/2019/09/18/quantile-precision/index.md)
- [Coverage Probability](https://www.zekun.blog/2019/10/15/coverage-probability/index.md)
- [Simulation Compare](https://www.zekun.blog/2019/10/27/simulation-compare/index.md)
- [CLT](https://www.zekun.blog/2019/11/12/clt/index.md)
- [Power & Correlation](https://www.zekun.blog/2019/11/22/power-correlation/index.md)

## Related

- [COVID-19 Data Exploration (Early 2020)](https://www.zekun.blog/2020/03/19/COVID-19-EDA/index.md): Early exploratory analysis and visualization of COVID-19 data while the pandemic was still unfolding.
- [LAPOP Data Dashboard](https://www.zekun.blog/2020/02/19/LAPOP-dashboard/index.md): A Shiny dashboard prototype for exploring LAPOP survey data with interactive filters and charts.
- [Cashbox Magazine Song Chart Analysis](https://www.zekun.blog/2020/02/15/song-analysis/index.md): An end-to-end data analysis pipeline using Cashbox Magazine song chart history, from cleaning to visualization.

Newer: [What’s the difference between Absolute Error and Relative Error?](https://www.zekun.blog/2019/09/06/absolute-relative-error/index.md)
