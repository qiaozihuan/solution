## 题意

有一个括号串 $S$，初始时 $S=\texttt{()}$。有 $n$ 个操作：

1. 在 $S$ 的末尾添加一对括号。
2. 在 $S$ 的最外面添加一对括号。
3. 撤销第 $x$ 个操作。

每次操作后求 $S$ 中能括号匹配非空子串个数。$1\leq n\leq 2\times 10^5$。

## 题解

简单题。模拟赛考了，可惜没调出来。

先考察执行操作 $1$ 后答案的变化，设括号串中的极长合法括号串的段数为 $cnt$，则此时会令 $ans\leftarrow ans+cnt+1$，$cnt\leftarrow cnt+1$。再来考察操作 $2$，不难发现此时 $ans\leftarrow ans+1$，$cnt\leftarrow 1$。于是这样我们就能 $\mathcal{O}(n)$ 地完成没有操作 $3$ 的 $\text{Subtask}$ 了。

考虑操作 $3$ 的影响。设编号为 $x$ 的操作 $3$ 所撤销的操作编号为 $p_x$，我们不断令 $x\leftarrow p_x$ 直到 $x$ 号操作不是撤销操作，把这个 $x$ 记作 $pre_x$。那么原操作的实际影响就是改变 $pre_x$ 号操作的状态，也即从不执行变成执行，从执行变成不执行。这样我们就有了 $\mathcal{O}(n^2)$ 的做法：从左到右扫，对每个非撤销操作记录其状态，每次扫到一个撤销操作 $x$ 后更改 $pre_x$ 的状态，然后暴力从头开始重新计算即可。$pre_x$ 可以简单递推得出。

考虑优化。我们发现我们需要维护好二元组 $(ans,cnt)$，不难发现操作 $1,2$ 都是对这个二元组进行的线性变换。由于有 $+1$，我们将状态扩充为三元组 $(ans,cnt,1)$，容易得到操作 $1,2$ 对应的转移矩阵：

$$
\begin{align*}
\begin{bmatrix}
ans & cnt & 1
\end{bmatrix}\times
\begin{bmatrix}
1 & 0 & 0\\
1 & 1 & 0\\
1 & 1 & 1
\end{bmatrix}&=
\begin{bmatrix}
ans+cnt+1 & cnt+1 & 1
\end{bmatrix}\\
\begin{bmatrix}
ans & cnt & 1
\end{bmatrix}\times
\begin{bmatrix}
1 & 0 & 0\\
0 & 0 & 0\\
1 & 1 & 1
\end{bmatrix}&=
\begin{bmatrix}
ans+1 & 1 & 1
\end{bmatrix}
\end{align*}
$$

于是不难想到用线段树维护矩阵乘积，每次变换状态时从转移矩阵变为单位矩阵，或从单位矩阵变为转移矩阵即可。时间复杂度 $\mathcal{O}(C^3n\log{n})$，其中 $C=3$。
