## 分析

先把 $x$ 减 $1$ 变成小于等于。

建一棵 Trie。枚举 $x$ 二进制下高位的前缀，设当前走到 Trie 树的节点 $u$。分情况讨论：

1. $x$ 这一位是 $0$。此时要么往左走要么往右走。
2. $x$ 这一位是 $1$。此时还可能在左右都选一些。

那么定义状态函数 $f(u,v)$ 为在 $u,v$ 两个子树中选一些数满足条件时，选择的数的数量最大值。

1. 对于 $f(u,u)$。
   1. $x$ 这一位是 $0$。$f(u,u)=\max(f(ls_u,ls_u),f(rs_u,rs_u))$。
   2. $x$ 这一位是 $1$。$f(u,u)=\max(siz_{ls_u},siz_{rs_u},f(ls_u,rs_u))$。
2. 对于 $f(u,v)$（$u\ne v$）。
   1. $x$ 这一位是 $0$。$f(u,v)=\max(siz_u, siz_v, f(ls_u,ls_v),f(rs_u,rs_v))$。
   2. $x$ 这一位是 $1$。$f(u,v) = \max(siz_u,siz_v,f(ls(u),rs(v))+f(rs(u),ls(v)))$。这里能直接加是因为 $ls(u)$ 和 $rs(v)$ 子树中任意两个多异或和都不可能大于 $x$（在之前一定是某一位 $1$ 取到了 $0$）。

特别的，如果当前位已经是最低位了，则 $f(u,u)=siz_u, f(u,v) = siz_u+siz_v$。

记 $T(i)$ 为考虑到二进制第 $i$ 位时的有效状态数，那么：

1. $T(61)=1$。
2. $T(i) = \min(n,2T(i-1))$。

那么直接跑一遍就是 $O(n\log V)$ 的。

因为 Trie 上每个点最多被一个状态包含，而一次修改只会影响 $O(\log V)$ 个点。那么加个记忆化再暴力求答案的复杂度就是 $O((n+q)\log V)$ 的。

## 代码

```cpp
#define ls(x) (tr[x].ch[0])
#define rs(x) (tr[x].ch[1])

const int N = 2e5 + 10;
int n, q, x;
int a[N];
struct Trie{
    int ch[2];
    int siz;
} tr[N * 65];
bool st[N * 65];
int f[N * 65];
int idx;

il int dp(int u, int v, int d){
    if(x == -1) return 1;
    if(!u && !v) return 0;
    if(u < v) swap(u, v);
    if(d == -1){
        if(u == v) return tr[u].siz;
        return tr[u].siz + tr[v].siz;
    }
    if(!st[u] && !st[v]) return f[u];
    int ans = 0;
    if(u == v){
        if((x >> d) & 1) ans = max({tr[ls(u)].siz, tr[rs(u)].siz, dp(ls(u), rs(u), d - 1)});
        else ans = max(dp(ls(u), ls(u), d - 1), dp(rs(u), rs(u), d - 1));
    }
    else{
        if((x >> d) & 1) ans = max({tr[u].siz, tr[v].siz, dp(ls(u), rs(v), d - 1) + dp(rs(u), ls(v), d - 1)});
        else ans = max({tr[u].siz, tr[v].siz, dp(ls(u), ls(v), d - 1), dp(rs(u), rs(v), d - 1)});
    }
    st[u] = st[v] = 0;
    return f[u] = ans;
}
il void insert(int v, int val){
    int u = 1;
    st[u] = 1, tr[u].siz += val;
    D(i, 60, 0){
        if(!tr[u].ch[(v >> i) & 1]) tr[u].ch[(v >> i) & 1] = ++idx;
        u = tr[u].ch[(v >> i) & 1];
        st[u] = 1, tr[u].siz += val;
    }
    return ;
}

il void solve(){ 
    n = rd, q = rd, x = rd - 1, idx = 1;
    U(i, 1, n) a[i] = rd, insert(a[i], 1);
    cout << max(1ll, dp(1, 1, 60)) << "\n";
    while(q --){
        int i = rd, v = rd;
        insert(a[i], -1);
        a[i] = v;
        insert(a[i], 1);
        cout << max(1ll, dp(1, 1, 60)) << "\n";
    }
	return ;
}
```
