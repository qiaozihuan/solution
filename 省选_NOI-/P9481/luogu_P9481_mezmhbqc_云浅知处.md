发一个很人类的做法！

考虑枚举 $x,y$ 的 LCA，计算所有 $\text{LCA}(x,y)=z$ 的 $\text{dist}(x,y)$ 之和。

不妨设 $x$ 在 $z$ 的左子树内，$y$ 在 $z$ 的右子树内（$y\neq z$），则 $x\to y$ 的路径一定形如 $x\rightsquigarrow a\to b\rightsquigarrow y$，其中 $a$ 是 $z$ 的祖先，$b$ 在 $y$ 的子树内，三段路径的形态分别形如：

- $x\rightsquigarrow a$ 是一条由  $x$ 只经过第一类边到达 $a$ 的路径。显然此时一定不会去走第二类边。
- $a\to b$ 是一条二类边。
- $b\rightsquigarrow y$ 是若干条一类边和二类边。

进一步发现，对于一个确定的 $y$，左侧的每个 $x$ 到他要选择的这一条二类边 $a\to b$ 都是一样的。因此只需要在右侧跑 dijkstra，算出 $a\to b\rightsquigarrow y$ 这部分的贡献，再直接累加上 $x\rightsquigarrow a$ 部分的贡献即可。

时间复杂度 $O(n^22^n)$。
