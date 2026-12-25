设 $F(l,r)$ 表示子串 $S(l,r)$ 的 $0$ 级偏值。

先拆贡献，不妨记 $G(l,r)$ 表示 $F(l,r)$ 对答案贡献了 $G(l,r)$ 次。

那么有：

$$G(L,R)=\sum_{1\le l_{k-1} \le l_{k-2} \le \dots l_1\le L\le R\le r_1\le r_2\le \dots \le r_{k-1} \le n} 1=\dbinom{L+k-2}{k-1} \dbinom{n-R+k-1}{k-1}$$


故答案为：

$$\sum_{l=1}^n \sum_{r=l}^n \dbinom{l+k-2}{k-1} \dbinom{n-r+k-1}{k-1}F(l,r)$$

考虑 $F(l,r)$ 怎么求。

根据经典结论，$F(l,r)$ 为将子串 $S(l,r)$ 进行括号匹配，无法匹配的括号数。

继续拆贡献，考虑一个括号对答案的贡献。

我们开个栈做括号匹配，记 $T_i$ 表示第 $i$ 个括号匹配第 $T_i$ 个括号，若没有括号与 $i$ 匹配，则钦定 $T_i=-1$。可以证明 $T_i$ 是唯一的。

对于区间 $[l,r]$ 若 $l\le i \le r \land (T_i<l \lor T_i>r)$ 成立，则 $i$ 在子串 $S(l,r)$ 上无法匹配，对 $F(l,r)$ 有 $1$ 的贡献，即对答案有 $\dbinom{l+k-2}{k-1} \dbinom{n-r+k-1}{k-1}$ 的贡献。

于是，问题转换为对于 $1\le i\le n$ 分别求出

$$\sum_{l=1}^n \sum_{r=l}^n [l\le i \le r \land (T_i<l \lor T_i>r)] \dbinom{l+k-2}{k-1} \dbinom{n-r+k-1}{k-1}$$

求出这个式子是好做的，容易做到总复杂度 $O(n)$。
