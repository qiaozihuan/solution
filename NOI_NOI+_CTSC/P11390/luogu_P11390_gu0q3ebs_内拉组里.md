这道题部分分还是比较好打的，但是满分有点难想。

# Subtask 1

> 首先打一遍最暴力的暴力，
>
> $ \Theta (N^2) $ 枚举区间，再 $ \Theta (N) $ 地 check，
>
> 总共 $ \Theta (N^3) $，肯定会炸。
>
> 考虑到左端点一定枚举右端点时会重复统计某些区间，
>
> 于是将枚举右端点和 check 两层循环合并，边枚举边 check，
>
> 这样就差不多了。

## Analyses :

> 总时间复杂度 $ \Theta (N^2) $ 
>
> 总空间复杂度 $ \Theta (N) $ 

***

# Subtask 2

> 这里题目给出的条件是 $ 1 \le a_i \le k \le 4 $。
>
> 范围都非常小，并且不难发现目标区间都存在一条规律：长度都为 $ \sum\limits^k_{i = 1} i = \frac{k * (k + 1)}2 $。
>
> 原因是 $ a_i $ 的数量与 $ [1,k] $ 是单射关系。
>
> 所以在 $ [1,n] $ 里地截取长度 $ len = \frac{k * (k + 1)}2 $ 的线段，
>
> 再 $ \Theta (len) = \Theta (k^2) $ 地 check，
>
> 就过了。

## Analyses :

> 相应时间复杂度 $ \Theta (Nk^2) $ 
>
> 相应空间复杂度 $ \Theta (k) $ 

***

# Subtask 3

> $ k = 1 $，那么这题就变成了一道类矩阵面积并。
>
> 记 $ pre_i $ 为大小与 $ a_i $ 相同的，在 $ a_i $ 之前的最后一个位置，若不存在则为 $ 0 $。
>
> 考虑枚举右端，那么对于在此之前所有最后一次出现的数，在 $ (pre_i,i] $ 内放置左端点一定能构成目标区间。
>
> 于是考虑用线段树维护两个数组 $ mn $ 和 $ cnt $，分别记录区间最小值和最小值的个数。
>
> 那么区间内非零值的个数就是 `len[rt] - cnt[rt] * !mn[rt]`。
>
> 这样一来就简单了，每次将 $ (pre_i,i] $ 整体 $ + 1 $，
>
> 若存在更早的相同大小的数，那么再把 $ (pre_{pre_i},pre_i] $ 整体 $ - 1 $，即可实现去重。
>
> 每次以 $ i $ 为右端点的目标区间数就是所有非零值的个数。

## Analyses :

> 相应时间复杂度 $ \Theta (N \log{N}) $ 
>
> 相应空间复杂度 $ \Theta (N) $ 

***

# Subtask 4

> 正解的话似乎特性 $ B $ 有关，还要用到一点容斥原理的芝士。
>
> 首先从目标二元组的第二条性质出发，
>
> > $ \forall 1 \le i \le k, \exist x $ 使得 $ x $ 在 $ a_{[l,r]} $ 中出现**恰好** $ i $ 次。
>
> 这里特性 $ B $ 给出了 $ i = 1 $ 的解法，这是在提示应该把所有的 $ i $ 分开处理。
>
> 记 $ sec_i $ 表示 $ \exist x $ 使得 $ x $ 在区间中恰好出现 $ i $ 次的**区间**，
>
> 那么所求即 $ sec_1 \cap sec_2 \cap \cdots \cap sec_k $。
>
> 由于区间交并不好求，但我们有现成的求解区间并的线段树可用（在写 Subtask #3 时写的）。
>
> 所以就像求 $ lcm $ 一样简单地转换一下デス～
>
> 显然地，$ \lvert A \cap B \rvert = \lvert A \rvert + \lvert B \rvert - \lvert A \cup B \rvert $。
>
> 那么利用容斥原理得出，
> $$
> \lvert S_1 \cap S_2 \cap \cdots \cap S_k \rvert = \sum\limits^k_{i = 1} \lvert S_i \rvert - \sum\limits^k_{i = 1} \sum\limits^k_{j = 1} \lvert S_i \cap S_j \rvert (i \neq j) + \cdots \lvert S_1 \cup S_2 \cup \cdots \cup S_k \rvert
> $$
> 所以先二进制枚举对于 $ seg_{[1,k]} $ 的组合方案，
>
> - 若方案内有奇数个元素，则需减去答案。
> - 若方案内有偶数个元素，则应加上答案。
>
> 然后根据枚举的方案按照特性 $ B $ 的思路去写デス～

## Analyses :

> 总时间复杂度 $ \Theta (2^kk \times N \log{N}) $ 
>
> 总空间复杂度 $ \Theta (N) $ 

# Code :

> 放在[云剪贴板](https://www.luogu.com.cn/paste/ret9dnpc)里
