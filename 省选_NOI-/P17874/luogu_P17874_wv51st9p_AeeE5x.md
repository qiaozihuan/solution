## 前言

好玩。

## Solution

先考虑最后合法的值是什么形态。

先把序列升序排序，考虑一个中间的数 $a_p=x$，显然有 $p-1$ 与 $n-p$ 的奇偶性相同。

- 若 $p-1$ 和 $n-p$ 都是奇数，则我们可以分别将两侧的数消成只剩一个，最后可以剩下 $a_p$。
- 若 $p-1$ 和 $n-p$ 都是非零的偶数，则将较多的一侧消成剩两个，最后同样能剩下 $a_p$。

综上，$a_p$ 不能成为答案的条件是 $a_p$ 不是整个序列的最小值和最大值。

因此，转化成求长度为 $n$，满足值域 $[1, m]$，扔掉一个最小值和一个最大值之后剩下的颜色数恰为 $k$ 的序列数量。

我们分三种情况计算这个东西：

### 第一部分

$[1, n]$ 有 $k$ 种颜色，且最小值和最大值至少出现两次。

利用第二类斯特林数，得到下面的式子：

$$
\begin{Bmatrix}n\\ k\end{Bmatrix} k! \binom{m}{k}
$$

这个是所有情况。

$$
2\cdot n\begin{Bmatrix}n-1\\ k-1\end{Bmatrix} (k-1)! \binom{m}{k}
$$

这个是最小值和最大值只出现一次的，容斥掉，注意要两倍。

$$
n(n-1)\begin{Bmatrix}n-2\\ k-2\end{Bmatrix} (k-2)! \binom{m}{k}
$$

最小值和最大值都是单独出现的会被算重，再加回去。

总式：

$$
\binom{m}{k}\left(
\begin{Bmatrix}n\\ k\end{Bmatrix} k!  -
2n\begin{Bmatrix}n-1\\ k-1\end{Bmatrix} (k-1)!  +
n(n-1)\begin{Bmatrix}n-2\\ k-2\end{Bmatrix} (k-2)! 
\right)
$$

### 第二部分

$[1, n]$ 有 $k + 1$ 种颜色，其中最小值或最大值只出现一次。

同理，得到：

$$
2n\begin{Bmatrix}n-1\\ k\end{Bmatrix} k! \binom{m}{k+1}
$$

同理容斥，减去最小值和最大值都只出现一次的：

$$
2n(n-1)\begin{Bmatrix}n-2\\ k-1\end{Bmatrix} (k-1)!\binom{m}{k+1}
$$

总式：

$$
2n \binom{m}{k+1} \left(
\begin{Bmatrix}n-1\\ k\end{Bmatrix} k!-
(n-1)\begin{Bmatrix}n-2\\ k-1\end{Bmatrix} (k-1)!
\right)
$$

### 第三部分

$[1, n]$ 有 $k + 2$ 种颜色，最小值和最大值都只出现一次。

$$
n(n-1) \begin{Bmatrix}n-2\\ k\end{Bmatrix} k! \binom{m}{k+2}
$$

把这三个东西加起来就是答案。

第二类斯特林数单点计算只有 $O(1)$ 次，总复杂度 $O(k\log n)$。

代码不放了。
