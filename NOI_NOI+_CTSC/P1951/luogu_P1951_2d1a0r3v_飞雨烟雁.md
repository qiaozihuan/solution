这题还是比较简单的，本文证明一个更广的结论。

定义 $M_n(R)$ 为含幺交换环 $R$ 上的 $n$ 阶矩阵群，定义

$$\text{GL}_n(R)=\{A\in M_n(R):\det A\text{ is invertible in }R\},$$
$$\text{SL}_n(R)=\{A\in M_n(R):\det A=1\}.$$

我们的结论是：固定 $n$，则 $|\text{SL}_ n(\mathbb Z/m\mathbb Z)|$ 是关于 $m$ 的积性函数，且任给素数的幂 $p^k$，有

$$|\text{SL}_ n(\mathbb Z/p^k\mathbb Z)|=\frac{\prod_{i=0}^{n-1}(p^n-p^i)}{p-1}p^{(n^2-1)(k-1)}.$$

特别地，当 $n=2$ 就得到本题答案：

$$\text{SL}_2(\mathbb Z/n\mathbb Z)=\prod_{p^k\Vert n}p^{3k-2}(p^2-1).$$

------------

首先声明一下，结论的证明参考了资料 [How to calculate |SL2(Z/NZ)|](https://math.stackexchange.com/a/341435)。

关于积性函数的论断是易证的，采用中国剩余定理即可。

当 $k=1$ 时，要求 $|\text{SL}_ n(\mathbb Z/p\mathbb Z)|$，即求 $|\text{SL}_ n(\mathbb F_p)|$。注意到在 $\text{GL}_ n(\mathbb F_p)$ 中，行列式值是均匀分布的（因为可以给第一行所有数乘上 $s$，使之行列式值变为 $s$ 倍；从而任何行列式值为 $t$ 的矩阵都可与行列式值为 $1$ 的矩阵一一对应）。故有 $|\text{SL}_ n(\mathbb F_p)|=|\text{GL}_ n(\mathbb F_p)|/(p-1)$。

而 $|\text{GL}_ n(\mathbb F_p)|$ 的值是个经典结论，我们这里推导一下。

我们逐行填写矩阵，使其成为一个可逆矩阵。第一行可以随便填，只要不是零向量就行，故有 $p^n-1$ 种填法。第二行除了不能填成零向量，还不能与第一行的向量线性相关，所以有 $p^n-p$ 种填法。以此类推，第 $i$ 行不能填与前 $i-1$ 行向量线性相关的向量，即不能取由前 $i-1$ 行向量所张成的空间内的向量，故有 $p^n-p^{i-1}$ 种选法。全部乘起来就有

$$|\text{GL}_ n(\mathbb F_p)|=\prod_{i=0}^{n-1}(p^n-p^i).$$

这样就知道 $k=1$ 时 $|\text{SL}_ n(\mathbb Z/p\mathbb Z)|$ 是多少了。下面我们来求 $k\ge 2$ 时的公式。

一个自然的想法是，对于每个矩阵 $A\in\text{SL}_ n(\mathbb Z/p\mathbb Z)$，我们可以给每个元素都加上 $p$ 的倍数，共有 $p^{(k-1)n^2}$ 种方案。而且，这些矩阵的行列式值应该是均匀分布在 $1+jp$ 上的，$0\le j<p^{k-1}$，所以除掉 $p^{k-1}$ 就是行列式值为 $1$ 的方案个数了。

但这样不够严谨，我们来说明一下它们确实是均匀分布的。

对于矩阵 $A\in\text{SL}_ n(\mathbb Z/p\mathbb Z)$，我们按最后一列展开可知，其代数余子式 $A_{n,i},1\le i\le n$ 中必有一个不为 $0$，不妨设 $A_{n,n}\neq 0$。我们给 $A$ 除了第 $n$ 行第 $n$ 列之外的元素任意加上 $p$ 的倍数，然后给第 $n$ 行第 $n$ 列加上 $pj$，记这样得到的矩阵为 $B_j$。断言 $B_1,\cdots,B_{p^{k-1}}$ 中恰有一个的行列式为 $1$。要证明这个断言，只需证 $\det B_i$ 是个单射。这个是好证的，因为它们的代数余子式 $ B_{n,n}=A_{n,n}+pj$，必然可逆，然后用行列式的线性性去证就行了。

综上，$|\text{SL}_ n(\mathbb Z/p^k\mathbb Z)|=p^{(n^2-1)(k-1)}|\text{SL}_ n(\mathbb Z/p\mathbb Z)|$。
