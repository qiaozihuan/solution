显然每条边是独立的。

$\forall 2\le i\le n$，计算出 $\displaystyle f(i)=\sum_{1\le j\lt i} [i\cdot j\text{ is a perfect square}]$。这是容易的。

边权和 $=i$ 的答案即为 $\displaystyle [z^i] \prod_{2\le i\le n} (i-1-f(i)+f(i)\cdot z)$。考虑分治地乘，时间复杂度即为 $T(n)=2T(n/2)+\Theta(n\log n)=\Theta(n\log^2 n)$。
