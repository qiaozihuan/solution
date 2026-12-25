死磕了五天才搞定，我还是太笨了。

题意是对于一个序列 $a$，你要用以下两种操作降序排序：
1. 任选 $i,j$ 让 $(a_i,a_j)\gets(a_j,a_i)$；
2. 任选 $i,j$ 让 $(a_i,a_j)\gets(\max(a_i,a_j),\min(a_i,a_j))$。

由于我们无法得知 $a$ 的具体信息以及题目要求并行，那么根据操作 $2$，我们希望设计一种能够分离值域的排序方式。

首先我们定义循环双调序列为若序列进行循环位移后能分割成两个（弱）单调的序列。

那么对于一个长度 $2n$ 的循环双调序列 $a$，我们定义操作 $split_{\max}(a)=\{\max(a_i,a_{n+i})\}_{i=1}^n$，定义及以下讨论对 $split_{\min}$ 同理。

接下来我们先证明 $split_{\max}$ 操作就是从 $2n$ 个数中筛选出最大的 $n$ 个数，且很容易发现这个操作是可以并行（同一轮）处理的。

为了方便讨论，我们将 $a$ 0-1 化，也就是选定一个 $v$ 让 $a_i\gets[a_i\ge v]$，对于本题可以通过 0-1 原理推广到任意情况。

那么操作就变成 $split_{\max}(a)=\{a_i\lor a_{n+i}\}_{i=1}^n$，我们令 $b=split_{\max}(a)$。

因此当 $\sum a\le n$ 时，$a$ 中的 $1$ 一定在环上连续，那么每一对 $(i,n+i)$ 至多有一个 $1$，因此 $b$ 中恰好有 $\sum a$ 个 $1$；否则当 $\sum a>n$ 时一共有 $2n-\sum a<n$ 个 $0$，那么每一对 $(i,n+i)$ 至多有一个 $0$，因此 $b$ 中不能存在 $0$。

那么 $split$ 操作就可以分离值域，接下来证明 $b$ 也是循环双调序列。

一样分讨。当 $\sum a\le n$ 时，上述的过程可以看作一个长为 $2n$ 的环折叠成 $n$ 的环，$1$ 之间既不会断开也不会重叠，因此 $b$ 上的 $1$ 也是连续的即是循环双调序列；否则当 $\sum a>n$ 时 $b$ 全为 $1$ 也是循环双调序列。

那么我们操作已经搞出来了排序算法也就很简单了。

$$
\begin{array}{l}
\textbf{Function}~\text{Sort}(a):\\
\quad \textbf{if}~|a|=1~\textbf{then return}\\
\quad \text{Sort}(a_{\rm pre}),~ \text{Sort}(a_{\rm suf})\\
\quad \text{reverse}(a_{\rm suf}),~ \text{Merge}(a)\\
\textbf{Function}~\text{Merge}(a):\\
\quad \textbf{if}~|a|=1~\textbf{then return}\\
\quad a \gets \text{concat}\Big(\text{Merge}\big(\text{split}_{\max}(a)\big),~\text{Merge}\big(\text{split}_{\min}(a)\big)\Big)\\
\end{array}
$$

交互部分是简单（恶心）的，建议去 qoj 上读正确题面。
