状态数是 $O(nm^2)$ 的DP很好想，就是 $dp_{i,l,r}$ 表示第 $i$ 次的区间为 $[l,r]$ 的方案数。

但是这个状态数就已经死了，而题目又提示 $n\times m \leq 10^{7}$ ，说明状态只能形如 $dp_{i,j}$。

这时就会想到一个简陋的打补丁方式：设 $f_{i,l},g_{i,r}$ 分别表示第 $i$ 次以 $l$ 为左端点的所有区间的方案数，以 $r$ 为右端点的所有区间的方案数。

因为 $f,g$ 本质相同，所以下面都只关注 $f$。

设第 $i$ 个区间为 $[l,r]$，第 $i-1$ 个为 $[l',r']$。那么两者相交的话，有以下四种情况。

![](https://cdn.luogu.com.cn/upload/image_hosting/xnqyqd78.png)

方便表述，起个简称：包含，左交，右交，被包含（主语是第 $i$ 个区间）。

我们希望求出 $f_{i,l}$，那么先暴力地转移。那么枚举右端点 $r$，对于1，2种，直接 $f_{i-1,l\textcolor{red}<l'\leq r} \to f_{i,l}$。

那么3，4种呢？如果仿照刚刚直接把右端点 $\geq r$ 的 $g_{i-1}$ 全部加入，那么会有些区间算重复。

观察3，4有没有1，2没有的性质用来转移？是的，他们都与 $[l,r]$ 区间的左端点有交。

故我们再开一个数组 $h_{i,j}$，表示第 $i$ 个区间**经过** $j$ 的方案数。$h_{i-1,l}\to f_{i,l}$ 就行啦（这也是为什么刚刚使用小于号的原因）。

注意我们现在只列出了暴力转移的方程，推推式子前缀和优化就行了。
$$
\begin{aligned}
f_{i,l} & = \sum_{r=l}^{n} h_{i-1,l}+f_{i-1,l<l'\leq r}
\\
& = (n-l+1)h_{i-1,l}+\sum_{r=l}^{n}Sf_{i-1,r}-Sf{i-1,l}
\\
& = (n-l+1)h_{i-1,l}+\sum_{r=l}^{n}Sf_{i-1,r}-(n-l+1)Sf_{i-1,l}
\end{aligned}
$$

$$
\begin{aligned}
g_{i,r}&=\sum_{l=1}^{r}h_{i-1,r}+g_{i-1,l\leq r' < r}
\\
& = r\times h_{i-1,r} + \sum_{l=1}^{r} Sg_{i-1,r-1}-Sg_{i-1,l-1}
\\
& = r\times h_{i-1,r} + r \times Sg_{i-1,r-1} - \sum_{l=1}^{r} Sg_{i-1,l-1}
\end{aligned}
$$

$$
tot=\sum_{l=1}^n f_{i,l}
\\
\begin{aligned}
h_{i,j}=tot-\sum_{r<j}g_{i,r}-\sum_{l>j}f_{i,l}
\end{aligned}
$$

$S_f,S_g$ 表示一次前缀和，还要用二次前缀和优化。

[代码在这里](https://www.cnblogs.com/TongKa/p/18394697)
