#### [CCPC2025 哈尔滨] C. Many Many Sequence Covering Problems

对五个长为 $n$ 的非负整数序列 $a,b,c,d,e$，定义 Sequence Covering Problems 如下：

- 第一步：对某个 $1\le i\le n$，可以花费 $d_i$ 使 $b_i$ 增加 $1$，或者花费 $e_i$ 使 $c_i$ 增加 $1$，可以进行任意多次操作，设这一步产生的所有花费之和为 $Q$
- 第二步：对某个 $1\le l\le r\le n$，可以花费 $b_l+c_r$ 使 $a_{l\cdots r}$ 全部减 $1$，可以进行任意多次操作，在将 $a_i$ 变为全 $0$ 的前提下最小化花费，设这个最小值为 $P$
- 第三步：你需要合理规划第一步的操作，使得 $P-Q$ 最大，如果这个值可以是无限大，则输出 $\infty$

现在这五个序列都是**残缺**的，给出序列 $A,B,C,D,E$，若 $A_i\ge0$，则 $a_i=A_i$，否则 $a_i\in [1,-A_i]$，其他四个序列同理。你需要对所有的可能性，求出：当答案不为 $\infty$ 时，所有 Sequence Covering Problems 的答案的和；以及有多少种可能性，答案为 $\infty$；输出对 $998244353$ 取模。

$1\le n,|A_i|,|B_i|,|C_i|,|D_i|,|E_i|\le 5000$，$\texttt{4s,512M}$。

---

先看第二步，由积木大赛的结论，以 $i$ 开头的区间减有 $\max(a_i-a_{i-1},0)$ 个，以 $i$ 结尾的区间减有 $\max(a_i-a_{i+1},0)$ 个，因此 $P$ 可以直接得到：
$$
\sum_{i=1}^n(b_i\cdot \max(a_i-a_{i-1},0)+c_i\cdot \max(a_i-a_{i+1},0))
$$
这样就可以得到判断 $\infty$ 的条件了：

- 对某个 $i$，如果 $\max(a_i-a_{i-1},0)>d_i$ 或 $\max(a_i-a_{i+1},0)>e_i$ 那么就是无穷大，否则一定不会进行操作

第二问可以做一个补集转化变为答案不是 $\infty$ 的方案数，因此设 $f[i][j]$ 表示考虑前 $i$ 位，且 $a_i=j$ 的合法方案数，接着先来 $f$ 如何转移：

从 $i-1\rightarrow i$ 时，决策 $b_i,d_i$ 以及 $c_{i-1},e_{i-1}$，初始时强制令 $a_0=0$，结束时强制令 $a_{n+1}=0$。

枚举当前 $a_i$ 的值 $j$ 和 $a_{i-1}$ 的值 $k$，对 $d_i,e_{i-1}$ 的限制为 $\max(j-k,0)\le d_i$ 以及 $\max(k-j,0)\le e_{i-1}$，而 $b_i,c_{i-1}$ 无限制，令其取值的方案数为 $S_{B,i},S_{C,i}$，同理可得 $S_{D,i},S_{E,i}$，则转移为：
$$
\begin{cases}
f[i-1][k]\cdot S_{B,i}\cdot S_{C,i-1}\cdot (\boxed{D_i-(j-k)+1})\cdot S_{E,i-1}\rightarrow f[i][j] & (j-D_i\le k\le j)\\
f[i-1][k]\cdot S_{B,i}\cdot S_{C,i-1}\cdot (\boxed{E_{i-1}-(k-j)+1})\cdot S_{D,i}\rightarrow f[i][j] & (j<k\le j+E_{i-1})
\end{cases}
$$
其中框住的部分如果 $D,E$ 取值已经确定则为 $1$，则这部分可以通过记录 $f[i][j],f[i][j]\cdot j$ 的前缀和得到。

接着讨论答案，设 $g[i][j]$ 表示考虑前 $i$ 位，且 $a_i=j$ 的答案，其转移：

对 $d_i,e_{i-1}$ 的限制同样为 $\max(j-k,0)\le d_i$ 以及 $\max(k-j,0)\le e_{i-1}$，而 $b_i,c_{i-1}$ 部分的贡献实际上为其所有可能取值之和，这个可以简单地预处理出来，设为 $T_{B,i},T_{C,i}$。

在 $i-1\rightarrow i$ 时，新增的一项为 $(b_i\cdot \max(a_i-a_{i-1},0)+c_{i-1}\cdot \max(a_{i-1}-a_i,0))$，它需要乘上之前合法方案数（即 $f$ 值），而之前的答案需要乘上这一项的方案数：
$$
\begin{aligned}
&{\rm for\ all:}\ j-D_i\le k\le j\\
&\ \ \ \ g[i-1][k]\cdot S_{B,i}\cdot S_{C,i-1}\cdot(\boxed{D_i-(j-k)+1})\cdot S_{E,i-1}\\
&\ \ \ +T_{B,i}\cdot (j-k)\cdot f[i-1][k]\cdot S_{C,i-1}\cdot (\boxed{D_i-(j-k)+1})\cdot S_{E,i-1}\rightarrow g[i][j]
\end{aligned}
$$

$$
\begin{aligned}
&{\rm for\ all:}\ j<k\le j+E_{i-1}\\
&\ \ \ \ g[i-1][k]\cdot S_{B,i}\cdot S_{C,i-1}\cdot(\boxed{E_{i-1}-(k-j)+1})\cdot S_{D,i}\\
&\ \ \ +T_{C,i-1}\cdot (k-j)\cdot f[i-1][k]\cdot S_{B,i}\cdot (\boxed{E_{i-1}-(k-j)+1})\cdot S_{D,i}\rightarrow g[i][j]
\end{aligned}
$$

只需要再维护 $g[i][j],g[i][j]\cdot j,f[i][j]\cdot j^2$ 即可转移，时间复杂度 $O(nV)$。

检查的时候只需要注意：对 $f$ 来说增加一个位置需要决策四个数组的取值，因此转移式子中应该有四项相乘；对 $g$ 来说还有一项权值，因此应该有两个部分，每个部分包含一项权值和四项方案数相乘。

代码在这里 [https://qoj.ac/submission/1696111](https://qoj.ac/submission/1696111)，比赛结束之后我把考场上的代码拍照下来自己改了改。
