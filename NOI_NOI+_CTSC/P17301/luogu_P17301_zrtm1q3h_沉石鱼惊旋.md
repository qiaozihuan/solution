不妨操作逆序思考。

一个显然的暴力是 $f_{i,j}$ 表示此刻 $\mathrm{mod}=i$ 然后 $b$ 操作后变成 $j$ 的方案数。但是这个有点太菜了，那些取模后没变的操作其实就是翻倍。

设 $f_x$ 表示操作之后 $b=x$ 的方案数。

则有转移 $f_x\gets \sum \limits_{i=b+1}^{\min\{x,m\}} f_{x\bmod i}\times 2^{i-1-(x\bmod i)}$。

而 $x\bmod i$ 可以写成 $x-ki$ 的形式。不妨对这个 $i$ 根号分治。

$i\leq B$ 的时候，暴力转移，预处理 $2^k$ 后转移复杂度 $\mathcal O(aB)$。

$i\gt B$ 的时候，$k\leq x/B$，不妨枚举 $k$。之后的转移形式其实本质可以看成，求 $\bmod k$ 同余的若干个下标 $x$ 的 $f_x\times 2^{-x}\times 2^{-x/k}$ 之和。这个也是好办的，开 $k$ 个前缀和数组记录即可。

取 $B=\sqrt a$ 时复杂度复杂度 $\mathcal O(a\sqrt a)$。
