我们定义 $c_{i,j}$ 表示区间 $[l,r]$ 有多少个数 $x$ 满足 $x \operatorname{mod} p=i$，$x \operatorname{mod} q=j$，容易发现一个 $x$ 与一对 $(i,j)$ 形成双射（因为 $p,q$ 互质）。

问题等价于是否存在非负整数序列 $a,b$，满足对于所有 $0\le i<p,0\le j<q$ 都有 $c_{i,j}=a_i+b_j$。


考虑哈希，随机两个序列 $f,g$，并取一个大质数 $m$，满足：

$ \sum_{i=0}^{p-1}  f_i\equiv 0\pmod{m}$

$\sum_{i=0}^{q-1}   g_i\equiv 0\pmod{m}$

下面等式均在模 $m$ 意义下。

那么如果存在合法划分方案，$\sum_{i=l}^r f_{a_i\operatorname{mod} p}\times g_{a_i\operatorname{mod} q}=0$ 必然成立，原因是对于一个编号为 $d$ 的第一类标准卡包一定有 $\sum_{i=0}^{q-1} f_d \times g_i=f_d\sum_{i=0}^{q-1} g_i=0$，第二类同理。

用树状数组维护即可，误判概率大约在 $\frac{1}{m}$ 左右，时间复杂度 $O(n\log n)$。
