Welcome to the Player-Valuation-Metric---Game-Score wiki!

In this repository, I attempt to create a single metric to estimate a player's value. This repository is based on the concept of a Game Score which you can learn more about [here](https://hockey-graphs.com/2016/07/13/measuring-single-game-productivity-an-introduction-to-game-score/)

I only used the weights for goals, primary assists, secondary assists, shots on goal and blocks. I omitted penalties because it is a decent standalone metric, faceoffs in case it overweighed centres, 5v5 corsi and 5v5 goal differential as those might already be overall metrics of player value.

Based on data from all seasons (2011/12-2020/21), the scores associated with each quantile are:

* 10%-0.65
* 20%-2.55
* 30%-6.25
* 40%-10.43
* 50%-15.36
* 60%-20.87
* 70%-27.80
* 80%-36.53
* 90%-48.94
* 92.5%-53.55
* 95%-59.38
* 97.5%-67.15

The top 10 game scores were from:
1. Kucherov (2018/19)
2. Malkin (2011/12)
3. Kane (2018/19)
4. McDavid (2018/19)
5. MacKinnon (2018/19)
6. Kane (2015/16)
7. Ovechkin (2014/15)
8. Stamkos (2011/12)
9. McDavid (2017/18)
10. Ovechkin (2018/19)