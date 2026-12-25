## [P9401 [POI 2020/2021 R3] Kolekcjoner Bajtemonów 2](https://www.luogu.com.cn/problem/P9401)
### 题目描述
给定 $n$ 个数对，在每个数对中选一个数，最大化所选的 $n$ 个数的最大公约数。
### 思路
先看数据范围 $1\le a\le 5\times 10^5$ 而 $1\le b<2^{63}$。  
发现 $b_i$ 比 $a_i$ 大很多，且如果要选择一个 $a_i$ 那么最终的答案一定 $1\le ans \le 5\times 10^5$。  
所以考虑先预处理出所有 $b_i$ 的最大公约数，再枚举所有可能的 $ans$，通过最终答案来选择将一些 $b_i$ 替换为 $a_i$。  
具体地：  
对于 $ans\mid a_i$ 直接选 $a_i$；对于 $ans\nmid a_i$ 就只能选 $b_i$。

如何进行维护和优化：  
1. 考虑基于值域进行处理。令 $X_{a_i} = b_i$，此时更新答案需要求 $X$ 中 $\frac{n}{ans}$ 个区间的 $b_i$ 的 GCD。用 ST 表维护区间 GCD，每次暴力查询判断答案是否合法。
2. 如果使用循环递归求 GCD 其常数十分大会被卡飞，请使用[二进制求 GCD](https://rainppr.github.io/blog/math/number-theory/gcd/#stein-binary-gcd:~:text=Stein%20%E7%AE%97%E6%B3%95%20/-,Binary%20GCD,-%C2%B6)。

复杂度分析：  
1. ST 表预处理 GCD 单次查询 $O(\log{b})$；
2. 总查询次数为调和级数 $O(\sum_{i=1}^n \frac{n}{i}) = O(n\ln{n})$。

[代码](https://www.luogu.com.cn/paste/wlhh6hnu)总复杂度 $O(n\ln{n}\log{b})$。
