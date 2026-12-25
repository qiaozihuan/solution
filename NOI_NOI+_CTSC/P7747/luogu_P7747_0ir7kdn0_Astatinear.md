### [P7747 [COCI 2011/2012 #3] TRAKA](https://www.luogu.com.cn/problem/P7747)

$\text{Tag : }$ 动态规划，李超线段树。

其实并不是不会做的，但是一定要把式子写出来，不要懒。

方便计算答案的话，我们定义 $dp_i$ 表示开始装配第 $i$ 辆车的最早时间。为了方便我们后面的转移式，定义 $s_i=\sum_{j=1}^i t_j$。

故对于 $dp_i$ 有一个比较显然的转移：$dp_i=dp_{i-1}+\max_{j=1}^n \{s_j\times f_{i-1}-s_{j-1}\times f_i\}$。

于是我们有了一个比较 $\text{naive}$ 的 $\mathcal{O}(n\times m)$ 的做法。

很遗憾，没有办法直接通过。

注意到其实我们只关心如何快速求出后面 $\max$ 的这一坨。

可以稍微化简一下得到 $s_j\times f_{i-1}-s_{j-1}\times f_i=s_{j-1}\times(f_{i-1}-f_i)+t_j\times f_{i-1}$。

转移时 $i$ 已知，故可以把 $f_i,f_{i-1}$ 看作定值，令 $A=f_{i-1}-f_i,B=f_{i-1}$。

要想找到决策的 $j$，即找到 $s_{j-1}\times A+t_j\times B$ 的最大值。

稍微化一下，即快速求 $B\times (s_{j-1}\times \frac{A}{B}+t_j)$ 的最大值，注意到可以看作是 $n$ 条斜率为 $s_{j-1}$，截距为 $t_j$ 的线段，快速求出 $n$ 条线段在 $x=\frac{A}{B}$ 时的最大值是多少。

直接使用李超线段树即可，时间复杂度 $\mathcal{O}(m\log n)$。
