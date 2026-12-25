题意简述：给定一个 $n \times m$ 的矩阵，要求通过对某行 / 某列进行轮换，把所有 $(i - 1)\times n+j - 1$ 填入 $(i,j)$ 里。

## Part 1

我们可以把前 $n-1$ 行填满。

我们按顺序枚举 $i:1\rightarrow n,j:1\rightarrow m$，假设当前枚举到 $(i,j)$。

我们找到数 $p = (i - 1)\times n+j - 1$ 在矩阵中所处的位置，记作 $(x,y)$，我们尝试把 $p$ 移动到 $(i,j)$ 位置。

根据 $p$ 所在行讨论：

### 1. $x = i$

- 第 $j$ 列和第 $y$ 列均下移一位。
- 把第 $i+1$ 行向左移 $y - j$ 位。
- 第 $j$ 列和第 $y$ 列均上移一位。

### 2. $x \not = i$

首先要保证 $y \not = j$，以进行之后的操作。若 $y = j$，则需要进行一些额外的讨论：

1. $y = n$

把第 $x$ 行左移一位，$y$ 减一。

2. $y\not = n$

把第 $x$ 行右移一位，$y$ 加一。

讨论后，我们进行如下处理：

- 把第 $j$ 列向下移 $x - i$ 位。（把目标位置移下来）
- 把第 $x$ 行左 / 右移 $|y-j|$ 位（把 $p$ 填进目标位置）
- 把第 $j$ 列向上移 $x - i$ 位。（填回去）

经过这么一番操作，我们总能填满前 $n-1$ 行。

这一通操作数量是 $4n^2\sim 5n^2$ 的，而时间复杂度可以做到 $O(n^3)$ 甚至 $O(n^4)$ 也能跑。

## Part 2

只剩下最后一行了。

如果能做到交换两个位置，且不影响任何别的位置，那就秒了。可惜不会。

于是有一种神秘交换：用 $7$ 次操作，可以同时交换 $(n,x),(n,x+1)$ 和 $(1,x),(1,x+1)$ 这两对点。

具体步骤如下（要求交换 $A$ 和 $B$，记 $A$ 在第 $x$ 列）：

$$
\begin{bmatrix}
0&1&{\color{red}2}&{\color{blue}3}\\
4&5&{\color{red}6}&{\color{blue}7}\\
8&9&{\color{red}10}&{\color{blue}11}\\
12&13&{\color{red}A}&{\color{blue}B}\\
\end{bmatrix}
$$

- 把 $x$ 和 $x + 1$ 列均下移一位：

$$
\begin{bmatrix}
0&1&{\color{red}A}&{\color{blue}B}\\
4&5&{\color{red}2}&{\color{blue}3}\\
8&9&{\color{red}6}&{\color{blue}7}\\
12&13&{\color{red}10}&{\color{blue}11}\\
\end{bmatrix}
$$

- 把第 $1$ 行左移一位：

$$
\begin{bmatrix}
1&{\color{red}A}&{\color{blue}B}&0\\
4&5&{\color{red}2}&{\color{blue}3}\\
8&9&{\color{red}6}&{\color{blue}7}\\
12&13&{\color{red}10}&{\color{blue}11}\\
\end{bmatrix}
$$

- 把第 $x$ 列上移一位：

$$
\begin{bmatrix}
1&{\color{red}A}&{\color{red}2}&0\\
4&5&{\color{red}6}&{\color{blue}3}\\
8&9&{\color{red}10}&{\color{blue}7}\\
12&13&{\color{blue}B}&{\color{blue}11}\\
\end{bmatrix}
$$

- 把第 $1$ 行右移两位

$$
\begin{bmatrix}
{\color{red}2}&0&1&{\color{red}A}\\
4&5&{\color{red}6}&{\color{blue}3}\\
8&9&{\color{red}10}&{\color{blue}7}\\
12&13&{\color{blue}B}&{\color{blue}11}\\
\end{bmatrix}
$$

- 把第 $x+1$ 列上移一位：

$$
\begin{bmatrix}
{\color{red}2}&0&1&{\color{blue}3}\\
4&5&{\color{red}6}&{\color{blue}7}\\
8&9&{\color{red}10}&{\color{blue}11}\\
12&13&{\color{blue}B}&{\color{red}A}\\
\end{bmatrix}
$$

- 把第 $1$ 行左移一位

$$
\begin{bmatrix}
0&1&{\color{blue}3}&{\color{red}2}\\
4&5&{\color{red}6}&{\color{blue}7}\\
8&9&{\color{red}10}&{\color{blue}11}\\
12&13&{\color{blue}B}&{\color{red}A}\\
\end{bmatrix}
$$

我们发现真的做到了！$A$ 和 $B$ 互换了，$2$ 和 $3$ 也互换了！

怎么利用这个把最后一行排好呢？

把最后一行视作一个排列，考虑对其进行排序。

依次考虑 $1$ 到 $m$ 的每一个数，假设现在考虑到 $i$，记 $i$ 位于 $p$ 位置，我们不断交换 $p$ 和 $p-1$ 两个位置的数，直到 $i$ 回到第 $i$ 个位置。

这样的交换数是 $O(n^2)$ 的。如果总交换数是个**偶数**，我们记当前第一行中 $0$ 和 $1$ 靠左的数在第 $k$ 列。

如果现在要交换 $(n,x)$ 和 $(n,x + 1)$，我们只需要把第 $k$ 列和第 $x$ 列**对齐**，就能把对第一行的邻项交换锁定到 $(0,1)$ 这两个数对上。（对齐会额外增加一次操作）

既然交换次数是偶数，那么结束后第一行肯定是排好的！！！

------

如果总交换数不是偶数怎么办？要知道最后一行是可以轮换的！$m$ 种轮换方案种总会有一种，它的交换次数是偶数。证明如下：

>容易发现总交换次数就是逆序对数。
>
>而当我们把 $m$ 从第 $m$ 位置移到第 $1$ 个位置时，会增加 $m-1$ 个逆序对。
>
>由于保证 $m$ 是偶数，$m-1$ 一定是奇数，此时逆序对数一定会改变奇偶性。
>
>那么就一定存在逆序对数为偶数的方案。

那就做完了。我们对最后一行找到一种交换次数为偶数的方案，并按照上述过程模拟一遍，就 OK 了！

这一部分最多会增加 $8n^2$ 的操作次数，总共大概是 $13n^2$ 的操作数，有点爆，但现在的数据能过。

注：最开始我构造的“交换”操作需要 $3n+1$ 的交换次数，因为操作次数爆掉而恶心了好久……

[参考代码](https://www.luogu.com.cn/paste/rbj24usa)
