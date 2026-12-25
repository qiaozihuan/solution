一道数论优化的数位 dp 

# Pts 25

> 考虑到 $ \forall x \in [1,10^{18}),f(x) \ge x $，当 $ x = 1111\cdots1111 $ 时取等。
>
> 故自积在 $ [1,L] $ 的正整数 $ x $ 必有 $ 1 \le x \le L $。
>
> 设计 $ dp[dep][num][prod] $ 表示低 $ dep $ 位保留，前缀为 $ num $，$ num $ 各位乘积为 $ prod $ 时的方案数。
>
> 转移 $ dp[dep][num][prod] = \sum\limits_{i = 1}^9 dp[dep - 1][num \times 10 + i] $ 
>
> 当转移最高位时特判一下デス～

## Optimizations :

> - 可行性剪枝：当 $ num \times prod \gt L $ 时即可跳过。
>
> - 直接开记忆化数组是开不下的，
>
>   故考虑用 map 存储后两维，
>
>   再优化一下，当 $ num \lt 10^5 $ 时采用记忆化デス～

## Analyses :

> 总时间复杂度 $ \Theta (B) $ 
>
> 总空间复杂度 $ \Theta (B) $，优化后 $ \Theta (10^5 \times B \lg{B}) $ 

# Pts 100

> 发现原数和数位乘积一起考虑很难写，所以选择枚举范围较小的数位乘积而去 dfs 范围更大的原数。
>
> 由于每一位数字都在 $ [1,9] $ 之间（避免选择 $ 0 $），
>
> 所以数位乘积的质因子只有 $ 2 $，$ 3 $，$ 5 $，$ 7 $。
>
> 那么只要枚举这四个质因子的数量即可达到枚举数位乘积的目的。
>
> 这里为了避免一些数字以及有关前导零的重复计算，
>
> 选择枚举数字长度分别 dfs，
>
> 这样记忆化数组就能大幅度压缩了。

## Analyses :

> 总时间复杂度 $ \Theta (\Omega B) \ \Omega =  $ 玄学，但随机数据下跑得飞快
>
> 总空间复杂度 $ \Theta (\lg{B} \times \log_2{B} \times \log_3{B} \times \log_5{B} \times \log_7{B}) $ 

# Code :

> 太长了过不了审，放在[云剪贴板](https://www.luogu.com.cn/paste/pr1ywsad)里
