给一个关于 $f(x)=kx+\sum\limits_{w\in E}\max(0,w-x)$，前 $k$ 大元素之和为 $\min\limits_{x}f(x)$ 的严谨且简单的证明。\
首先 $kx$ 和 $\max(0,w-x)$ 都是下凸函数，所以 $f(x)$ 是下凸函数。\
设斜率为 $p=k+\sum_{w\in E}[w<x]$。\
对于 $|E|\le k$，对于 $x>0$，均有 $p\le0$，所以最大值在 $x=0$ 处取得，即为 $\sum\limits_{w\in E}w$。\
对于 $|E|>k$，设 $y$ 为 $E$ 中第 $k$ 大对于 $x<y$，均有 $p<0$，$x>y$ 均有 $p>0$，所以在 $y$ 处取得最小。
