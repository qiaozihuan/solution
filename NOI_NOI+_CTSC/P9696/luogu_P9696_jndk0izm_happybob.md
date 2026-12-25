记 $s(l,r)=\operatorname{AND} \limits_{i=l}^r a_i$。定义前缀关键点集合 $S = \{i \mid s(1,i-1) \neq s(1,i)\}$，后缀关键点集合 $T=\{i\mid s(i,n) \neq s(i+1,n)\}$。

假设答案交换 $a_x,a_y$，其中 $x<y$，不难注意到一定有 $x \in S \cup T$ 或 $y \in S \cup T$。

若 $x,y \in S \cup T$，直接枚举所有 $x,y$ 对 $O(n\log^2 V)$ 计算答案。

接下来考虑 $x,y$ 只有一个 $\in S \cup T$，不妨假设是 $x \in S \cup T$ 而 $y \notin S \cup T$，这样的 $(x,y)$ 只有 $O(n \log V)$ 对，但难以对每一对简单计算答案。考虑确定 $x,y$ 后选取前缀为 $[1,k]$，其中 $k \in [x,y)$，那么答案即为 $\left(s(1,x-1) \operatorname{AND} s(x+1,k) \operatorname{AND} a_y\right) + \left(s(k+1,n) \operatorname{AND} a_x\right)$，前面容易理解，后面的式子原因是 $y \notin S \cup T$，所以删去 $a_y$ 不会使后缀答案改变。

显然确定 $x$ 后这样的 $k$ 只有 $O(\log V)$ 是有用的，然后枚举其后的 $y$ 即可。

总复杂度 $O(n \log^2 V)$。
