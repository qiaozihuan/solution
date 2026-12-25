先考虑一个询问怎么做。

一个简单的想法是，从初始节点 $x$ 开始 bfs，能 bfs 到的最大字典序就是答案，复杂度是 $\mathcal O(2^mmnq)$。

这也太劣了，换个角度，不妨转为判定问题。具体的，固定当前阈值 $V$，$V_i=1$ 表示 $i$ 最后为 $1$，$V_i=0$ 表示无所谓。

考虑最终操作，设其为 $T_e$，依次考虑集合的每一位 $V_i$：

- 若 $V_i=0$，那么 $T_{e,i}$ 无论是什么都可以。
- 若 $V_i=1$，那么 $T_{e,i}\in\{1,\texttt{-}\}$。

把这个向前搞，发现若 $T_{e,i}=1$，那么 $V_i$ 是什么我们是不在意的，所以就把这个 $V_i$ 视作 $0$。最终一定有时刻无法改变 $V$，此时的所有 $i$ 使得 $V_i=1$，不能靠 $T$ 生成。

搬到一次询问上，那么就是从高位向低位贪心。只要高位串能生成，那么就尽量生成。具体的，就是设当前能够生成的串为 $S$，初始为全 $0$。从高到低枚举到 $i$，若 $S+2^i$ 能生成，令 $S\gets 2^i+S$，否则不变。复杂度是 $\mathcal O(m^2nq)$。

把操作剥开来，当前看考虑操作 $S\overset{T}{\longrightarrow}S'$，有如下讨论：

$$T_i=0\implies S'_i=0\implies S_i=0\\T_i=1\implies S'_i=1,S_i\in\{0,1\}\\T_i=\texttt{-}\implies S'_i=S_i\in\{0,1\}$$

注意到上一步状态 $S_i$ 必然是转移 $T_i$ 的子集（把 $T_i$ 非零位视作 $1$）。设 $f(S)$ 表示 $S$ 经过**一次**操作后，可以构造出的新的 $1$ 的并，可以直接 SOS DP 出来。

但我们想要求最优，于是考虑设 $g(S)=f^\infty(S)$，那么最终直接查询 $g(S)$ 即可。实际上只需迭代 $m$ 就已经收敛。总复杂度就是 $\mathcal O((2^m+n+q)m)$。

::::info[Code]
```cpp
cin >> m >> n >> q;
for (int i = 0; i < n; i ++) {
    string t; cin >> t;
    int msk = 0, oper = 0;
    for (int j = 0; j < m; ++j) {
        if (t[j] != '0') msk |= 1 << m - 1 - j;
        if (t[j] == '1') oper |= 1 << m - 1 - j;
    }
    f[msk] |= oper;
}

for (int i = 0; i < m; i ++) for (int msk = (1 << m) - 1; msk >= 0; msk --) if (!(msk >> i & 1)) f[msk] |= f[msk | (1 << i)];
for (int S = 0; S < 1 << m; S ++) {
    int cur = S;
    for (int i = 0; i < m; i ++) {
        int nxt = cur & ~f[cur];
        if (nxt == cur) break ;  
        cur = nxt;
    }
    g[S] = cur;
}

while (q --) {
    string s; cin >> s;
    int msk = 0;
    for (int i = 0; i < m; i ++) msk |= (s[i] - '0' << (m - 1 - i));
    int ans = 0;
    for (int i = m - 1; ~i; i --) if ((msk & g[ans | (1 << i)]) == g[ans | (1 << i)]) ans |= 1 << i, putchar ('1'); else putchar ('0'); 
    puts ("");
}

```
::::
