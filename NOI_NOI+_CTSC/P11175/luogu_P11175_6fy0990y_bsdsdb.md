相关的一些证明在[这里](https://www.luogu.com.cn/article/pmqs1gnr)。

这是一个基于 Farey 序列的 $\Omicron(\frac{P^{3/4}}{\log^{1/2}(P)})-\Omicron(1)$ 的算法。不过常数比较大，要 $3\times10^8$ 次询问才能跑得比最优解快（

$n$ 阶 Farey 序列即为分母不超过 $n$ 的既约真分数（包括 $\frac01$ 和 $\frac11$）排序后组成的序列，记为 $F_n$。那么对于任意的 $[0,1]$ 上的实数 $v$，都存在 $\frac pq\in F_n$，使得 $|v-\frac pq|\le\frac1{qn}$。为了实现这个给定 $v$ 找到相应 $\frac pq$ 的算法，可以先开 $n^2+1$ 个桶（0-index），将每个 $\frac pq$ 放入编号为 $\lfloor\frac{n^2p}q\rfloor$ 的桶中，然后对给定的 $v$ 分别在 $\lfloor n^2v\rfloor$ 编号的前驱后继上做检验即可 $\Omicron(n^2)-\Omicron(1)$。

当我们查询 $\log(x)$ 时，令 $v\coloneqq\frac xP$，然后查询到一个相应的 $\frac pq$，那么 $|qx-pP|\le\frac Pn$。令 $t\coloneqq qx-pP$ 则

$$
x\equiv\frac tq\pmod P\\
\log(x)\equiv\log(t)-\log(q)\pmod{P-1}
$$

如果可以将 $[-\max(n,\frac Pn),\max(n,\frac Pn)]$ 内的对数都预处理出来，那么查询就是 $\Omicron(1)$ 的。上面的文章里有一个 $\Omicron(\frac{P^{3/4}}{\log^{1/2}(P)}+n+\frac Pn)$ 的方法。

所以取 $n\sim P^{\frac13}$ 即可达到 $\Omicron(\frac{P^{3/4}}{\log^{1/2}(P)})-\Omicron(1)$ 的复杂度。
