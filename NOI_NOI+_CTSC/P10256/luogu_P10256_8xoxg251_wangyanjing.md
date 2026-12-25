# 题意：

对于一个点 $i$，若当前在 $i$ 则有 $P_i$ 的概率走到 $i+1$，有 $(1-P_i)$ 的概率走到 $x_i+1$。

有 $k$ 次操作，每次操作要么单点修改 $P_x$，要么询问从 $1$ 走到 $n+1$ 的期望步数，其中 $n+1$ 是因为 $n$ 号作品也要学习。

# Solution

首先解决求 $x_i$，维护一个支持区间取 $\max$ 的数据结构，然后每次 $[l_i+1,r_i]$ 对 $l_i$ 取 $\max$，时间为 $O(m \log n)$。 

## $O(nk)$

首先，我们发现如果对一个事情的期望等于这个事情的所有子事情的期望和。

然后我们发现：$i \ge x_{i}+1$，所以我们考虑设计 DP 状态 $f_i$ 表示我当前在 $i$，走到 $i+1$ 的期望。

首先：$Ans = \sum_{i = 1} ^ {n} f_i$。

转移：首先把从 $i$ 走到 $i+1$ 分为两部分：

-  一步就走到了 $i+1$：那么期望为：$1 \times P_i = P_i$。

- 走到了 $x_i+1$：那么期望为：

	注：以下的贡献系数显然为 $(1-P_i)$，因为在这个概率下才可能走到 $x_i+1$。

	首先，先花费这一步跳到 $x_i+1$，所以贡献为 $1$。

	然后从 $x_i+1$ 一直跳到 $i+1$，贡献：$\sum_{j = x_i + 1} ^ i f_j$

所以，转移为：
$$
f_i = P_i + (1-P_i)(1 + \sum_{j = x_i + 1} ^ i f_j)
$$
然后现在转移不了，考虑化简。
$$
f_i = P_i + (1-P_i)[1 + (\sum_{j = x_i + 1} ^{i-1} f_j) + f_i] \\
f_i = P_i + (1-P_i)(\sum_{j = x_i + 1}^{i-1} f_j) + (1-P_i)(1 + f_i) \\
f_i = P_i + (1-P_i)(\sum_{j = x_i+1}^{i-1} f_j) +1 + f_i - P_i - P_if_i \\
P_if_i = 1 + (1-P_i)(\sum_{j = x_i+1}^{i-1}f_j) \\
f_i = \frac{1}{P_i} + \frac{1-P_i}{P_i}\sum_{j = x_i + 1}^{i-1} f_j
$$
然后现在可以转移了，你可以用前缀和优化至单次 $O(n)$。

然后对于每次修改和询问你可以暴力跑一遍上文的 DP，即可做到 $O(nk)$。

## $O((n+k) \log ^2 n)$

我们发现一个事情：所有的 $[x_i+1,i]$ 无交。

::::info[证明]
~~OI不需要证明。~~

只需证所有 $[x_i,i]$ 无交，因为 $[x_i+1,i]$ 相当于把 $[x_i,i]$ 删掉开头。

考虑相交的情况：
- $x_i < x_j < i < j$：这种情况肯等不会发生，因为
$x_i$ 是会取 $\max$ 的。
- $x_j < x_i < j < i$：$x_j$ 会取 $\max$，所以也不会发生。

::::

为了方便，令 $x_i \leftarrow x_i + 1$。

然后，我们就可以建树，具体而言对 $[x_i,i]$就是找到最小的 $j$ 使得 $[x_i,i] \subset [x_j,j]$，然后把 $j$ 作为 $i$ 的父亲。

由于所有区间要么包含，要么无交，所以你的 $x_j$ 一定是所有可能 $j$ 中最大的，所以你可以倒着做，set 维护 $j \in [i+1,n]$ 的 $[x_j,j]$，然后你 lower_bound 即可。

然后，由于区间会有无交的关系，所以你见出来的树可能会不连通，怎么办呢？你虚拟一个点 $n+1$，然后令 $x_{n+1} = 1$，然后令 $P_{n+1} = 1$，这样 $f_{n+1} = 1$，那么 $Ans = (\sum_{i = 1}^{n+1} f_i) - 1$。

然后观察转移式：
$$
f_i = \frac{1}{P_i} + \frac{1-P_i}{P_i}\sum_{j = x_i + 1}^{i-1} f_j
$$

记：$\text{subtree}(u)$ 为 $u$ 子树中，所有点形成的集合（包含 $u$）。

记：$\text{son}(u)$ 为 $u$ 的儿子构成的集合。 


显然可以变成：

$$

f_i = \frac{1}{P_i} + \frac{1 - P_i}{P_i} \sum_{v \in \text{subtree}(i),v \ne i} f_v\\

f_i =  \frac{1}{P_i} + \frac{1 - P_i}{P_i} \sum_{v \in \text{son}(u) } \sum_{j \in \text{subtree}(v)} f_j
$$

记：

$$
g_u = \sum_{v \in \text{subtree} (u)} f_v
$$

那么：

$$
f_i = \frac{1}{P_i} + \frac{1 - P_i}{P_i} \sum_{v \in \text{son}(i)} g_v\\

g_i = f_i + \sum_{v \in \text{son}(u)} g_v 
$$

因为 $Ans =  g_{n+1} - 1$，所以考虑把 $f$ 消掉。

$$
\begin{aligned} 
g_i &=  f_i + \sum_{v \in \text{son}(u)} g_v  \\ &= \frac{1}{P_i} + \frac{1 - P_i}{P_i} \sum_{v \in \text{son}(i)} g_v + \sum_{v \in \text{son}(u)} g_v \\ &= \frac{1}{P_i} + \frac{1}{P_i}\sum_{v \in \text{son}(u)} g_v
\end{aligned}
$$

然后可以用 [动态DP](https://www.luogu.com.cn/problem/P4719) 维护 $g$，以支持 $P_x$ 的修改。


## $O((n+k) \log n)$

观察我们推出的式子：

$$
g_i = \frac{1}{P_i} + \frac{1}{P_i} \sum_{v \in \text{son}(u)} g_v
$$

然后我们考虑对 $\frac{1}{P_i}$ 算贡献，首先考虑 $i$ 的父亲 $fa$，我们观察 $fa$ 的式子：
$$
g_{fa} = \frac{1}{P_{fa}} + \sum_{v \in \text{son(fa)}}\frac{1}{P_{fa}}  g_v
$$

然后把 $v = i$ 的时候提出来：
$$
\frac{1}{P_{fa}} g_i = \frac{1}{P_{fa}} (\frac{1}{P_i} + \frac{1}{P_i}  \sum_{v \in \text{son}(u)} g_v) = \frac{1}{P_{fa} P_{i}} + \frac{1}{P_{fa} P_{i}} \sum_{v \in \text{son}(u)} g_v
$$

由此，我们可以观察到 $\frac{1}{P_i}$ 对答案的贡献为：$\frac{1}{P_i} \prod_{x \in \text{path}(fa_i) } \frac{1}{P_x}$，其中 $\text{path}(i)$ 表示从 $i $ 到根路径上的所有点构成的集合。

我们来写一下答案：

$$
\begin{aligned} 
Ans &= g_{n+1} - 1 \\
&=\frac{1}{P_{n+1}} + \frac{1}{P_{n+1}} (\sum_{v \in \text{son}(u)} g_{v}) -1 \\

&= 1 + (\sum_{i = 1}^n \frac{1}{P_i} \prod_{x \in \text{path}(fa_i)} \frac{1}{P_x}) - 1 \\

&= 
\sum_{i = 1}^n  \prod_{x \in \text{path}(i)} \frac{1}{P_x} \\

&= (\sum_{i = 1}^{n+1}  \prod_{x \in \text{path}(i)} \frac{1}{P_x} ) - 1
\end{aligned} 
$$

设：$h_i =  \prod_{x \in \text{path}(i)} \frac{1}{P_x} $。

那么：$Ans = (\sum_{i = 1}^{n+1} h_i) - 1$。

那么，怎么维护呢？

首先你改 $P_x$ 只会影响 $x$ 子树 $h$。

不妨用数据结构维护 dfn，然后记 $x$ 的子树对应的区间为 $[l,r]$，$P_x$ 修改之前的 $P_x$ 为 $lst$。

那么只需：

$$\forall i \in [l,r],h_i  \leftarrow h_i \times lst \times \frac{1}{P_x}$$

解释：你先要把 $\frac{1}{lst}$ 的贡献除掉，再加入 $\frac{1}{P_x}$ 的贡献。

然后用线段树维护区间乘，全局和即可。
