**在本文中的定义:**
+ $p=998244353$。
### 解法一：
暴力枚举每一个 $p$ 的排列，同时计算每一个排列是否满足关于 $a,b$ 的条件，$n^3$ 计算权值即可：
+ 时间复杂度： $O(Tn!n^3)$；
+ 期望得分：$20$。
### 解法二:
首先，$\operatorname{mex}(l,r)$ 其实就是区间 $[l,r]$ 的补集取 $\min$，同时 $p$ 一定是一个排列，所以对于排列 $p$ 的 $\operatorname{mex}(l,r)$ 一定等同于 $\min\{\min\limits_1^{l-1}p_i,\min\limits_{r+1}^{n}p_i\}$。

我们可以观察 $a,b$ 的性质：
+ 对于 $a$ 序列：有 $a_i = \min\limits^i_{j=1}q_i$，显然 $a$ 是 $q$ 的前缀 $\min$；
+ 对于 $b$ 序列：有 $b_i = \min\limits^n_{j=i}q_i$，显然 $b$ 是 $q$ 的后缀 $\min$；

那么 $\min\{\min\limits_1^{l-1}p_i,\min\limits_{r+1}^{n}p_i\}$ 就可以转换成 $\min\{a_{l-1}, b_{r+1}\}$

现在考虑化简单个序列的权值：
$$\begin{aligned}
  \sum\limits_{1\le l\le r\le n}\operatorname{mex}_{l\le i\le r}q_i \bmod p&= \sum\limits_{1\le l\le r\le n}\operatorname{mex}(l,r)\bmod p
\\&= \sum_{i=1}^{n}\sum_{len=1}^{n-i-1}\min\{a_{i-1}, b_{i + len + 1}\}\bmod p
\\ &= \sum\limits_{1\le l\le r\le n}\min\{a_{l-1}, b_{r+1}\} \bmod p
\end{aligned}
$$

由于 $a,b$ 确定，所以我们可以 $O(n^2)$ 计算权值；

直接枚举所有的排列是不现实的，所以考虑计算每个数对于总权值的贡献：

考虑枚举所有 $\operatorname{mex}(l,r)$ 的值，原问题变为 $∀1\le i\le n$ 计算有多少个 $\operatorname{mex}(l,r)\ge i$，考虑拆式子：

$$\begin{aligned}
  \sum_{i=1}^{n}\sum\limits_{1\le l\le r\le n}\operatorname{mex}_{l\le i\le r}q_i \bmod p&= \sum_{i=1}^{n}\sum\limits_{1\le l\le r\le n}\operatorname{mex}(l,r)\bmod p
\\ &= \sum_{i=1}^{n}\sum\limits_{1\le l\le r\le n}\min\{a_{l-1}, b_{r+1}\} \bmod p
\end{aligned}
$$

既然 $\operatorname{mex}(l,r)$ 的定义是补集 $\min$，那么就转化为： 区间 $[l,r]$ 至少包含 $0\sim i-1$ 的所有数；

我们要计算满足的这个条件的子序列个数，令 $[L,R]$ 为至少包含 $0\sim i-1$ 的最小子序列的左右下标，不难推出，子序列个数为：$L\times(n-R+1)$。

考虑确定 $x$ 再排列 $p$ 中所有可能的位置，分以下几种情况:
+ 当 $a_i<a_{i-1}$ 且 $a_i=x$ 时，一定有 $q_i=x$；
+ 当 $b_i<b_{i+1}$ 且 $b_i=x$ 时，一定有 $q_i=x$；
+ 若 $x$ 不存在于 $a,b$ 中，说明 $x$ 的左右两边都有至少一个数小于 $x$，考虑 $x$ 左右两边小于 $x$ 的最大值，这种情况有一个特殊性质，如果我令 $x$ 左侧小于 $x$ 的最大值的下标为 $L$，右侧小于 $x$ 的最大值的下标为 $R$，区间 $[L,R]$ 一定是包含 $0\sim x$ 的所有数的最小区间，证明如下：
> 证明：满足上述要求的区间 $[L,R]$ 一定包含有  $0\sim x$ 的所有数，且长度最小：
>
> 考虑反证法，若存在一个数 $t∉[L,R]$ 那么这个数一定是某个位置的前缀 $\min$ 或后缀 $\min$，并出现于 $a,b$ 中，不满足原定义，产生矛盾，所以命题得证。

由以上性质，对于每个 $i$ 我们可以 $n^2$ 枚举所有区间，得出包含 $0\sim i-1$ 的**最小**区间，那么总权值为（记 $L_i,R_i$ 为至少包含 $0\sim i-1$ 的最小子序列的左右下标）：
$$\sum_{i=1}^{n}L_i\times(n-R_i+1)\sum\limits_{1\le l\le r\le n}\min\{a_{l-1}, b_{r+1}\} \bmod p $$

+ 时间复杂度 $O(Tn^2)$；
+ 期望得分 $60$。

### 解法三（正解） 
观察题目不难发现： 
+ $a$ 序列一定单调不递增；
+ $b$ 序列一定单调不递减。

在这样两个单调的序列上，可以不用枚举所有的区间，双指针即可。
+ 时间复杂度 $O(Tn)$；
+ 期望得分 $100$！

老规矩，由于~~人道主义~~就不放代码了，要是代码崩了可私信我，感谢@DeaphetS巨佬的提示！最后求过。
