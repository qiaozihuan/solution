$$
\sum_{i=0}^{T-1}[(i\bmod P) \in A \land (i\bmod Q) \in B]
$$

假定 $i\bmod P=A_x$，于是 $i=A_x+k\times 
P$，那么限制变为 $(A_x+k\times P)\bmod Q\in B$。

将 $i$ 与$(i+P)\bmod Q$ 连边，会发现形成了 $\gcd(P,Q)$ 个简单环。

考虑枚举 $A_x$ 求合法 $i$ 的个数，因为 $i<T$，所以 $k<\frac{T-A_x}{P}$。所以答案为 $A_x$ 一直跳遇到的 $B$ 的元素个数，这玩意前缀和一下就没了，为了方便求值，你可以把序列拼接两次。
