真真 Adhoc 题。

考虑移项为 $2\sum_{x=1}^n f(x ,u, v) - n\operatorname{dis}(u , v) \ge 2nk$。

注意到 $f(x , u , v) + f(x ,  v ,u) = \operatorname{dis}(u ,v)$，$f(x , u , v) - f(x , v , u) = \operatorname{dis}(x ,v) - \operatorname{dis}(x , u)$。

因此变为 $\sum_{x=1}^n \operatorname{dis}(v , x) - \operatorname{dis}(u , x)\ge 2nk$。

换根 dp 求出 $a_x = \sum_{x=1}^n \operatorname{dis}(u , x) $ 后相当于求 $a_i - a_j \ge x$ 的个数，排序后双指针或二分即可。

[link](https://www.luogu.com.cn/record/216865010)
