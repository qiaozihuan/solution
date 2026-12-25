upd，复杂度写错了。。

记 $tot_x$ 为 $X_i=x$ 的点数；$ans_y$ 为 $Y_i=y$ 的所有点中，$tot_x\leq B$ 的点权和；$pw_x$ 为 $2$ 的（$x$ 被修改的次数）次方。

对 $x$ 的出现次数 $tot_x$ 根号分治。记阈值为 $B$。

对于一次修改，如果 $tot_x\leq B$，那么直接暴力修改每个 $X_i=x$ 的点的权值，并更新 $ans_{Y_i}$。

否则对于一次查询，$Y_i=y$ 的所有点中，$cnt_{X_i}>B$ 的点数不超过 $\frac{n}{B}$ 个，对于他们暴力计算权值并加到答案中：$v_{i}$ 的 ${pw_{X_i}}$ 次方。

直接快速幂有人过了，我过不去。生气了。

复杂度瓶颈在于这个求幂次，考虑光速幂，但是光速幂只能做底数不变的幂次。

发现模数是个质数，于是我们可以利用原根。记原根 $g=5$。

对于一个 $v_i$，将 $v_i$ 写成 $v_{i}=g^{p_i}$ 的形式，那么暴力计算一个 $v_{i}$ 的 ${pw_{X_i}}$ 次方就是计算 $g$ 的 $p_i\times pw_{X_i}$ 次方。

现在变成了如何求 $p_i$。直接上 BSGS。

BSGS 算法：给定 $g$ 和 $v$，求满足 $g^p\equiv v\pmod{P}$ 的 $p$，满足 $P$ 为质数。

设置一个阈值 $K$，假设 $p=aK+b(0\leq a\leq{\frac{P}{K}},0\leq b<K)$，那么 $v=g^{aK}\times g^{b}$。

将 $g^b$ 插入到哈希表中，枚举 $a$，在哈希表中查询是否存在 $\frac{x}{g^{aK}}$。如果存在，那么就找到了 $p=aK+b$。

一次预处理 $O(K)$，一次查询 $O(\frac{P}{K})$。（也可以交换一下，预处理 $O(\frac{P}{K})$，查询 $O(K)$，不过不重要）。

现在是一次预处理，$n$ 次查询，复杂度为 $O(K+\frac{nP}{K})$。取 $K=P^{\frac{3}{4}}$ 就行了。

于是就可以做到 $O((K+\frac{nP}{K})+m(B+\frac{n}{B}))$ 了。$B$ 取大一点就能过。[code](https://www.luogu.com.cn/paste/hcin09sy)

哈哈，我一开始以为 $(K+\frac{nP}{K})$ 过不去，写了个[这个算法](https://www.cnblogs.com/black-swallow/p/16101633.html)。[code](https://www.luogu.com.cn/paste/b560ohhu)
