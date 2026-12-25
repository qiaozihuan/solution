简单题。只要做过 P6623 [省选联考 2020 A 卷] 树 就可以把这个题秒掉。

考虑枚举 $u=\operatorname{LCA}(i,x)$，那么 $(i,x)$ 一定分别在 $u$ 的两个子树内。那么对 $u$ 的任意儿子 $v$，对 $v$ 的子树所有点有 $\sum_{j\in subtree(u)\setminus subtree(v)}f(j+d_u)$ 的贡献。并对 $u$ 自己有 $\sum_{j\in subtree(u)}f(j+d_u)$ 的贡献。

$\sum_{j\in subtree(u)\setminus subtree(v)}f(j+d_u)$ 可以写成 $\sum_{j\in subtree(u)}f(j+d_u)-\sum_{j\in subtree(v)}f(j+d_v-1)$。因此要对于每个 $u$ 分别求出 $\sum_{j\in subtree(u)}f(j+d_u)$ 和 $\sum_{j\in subtree(u)}f(j+d_u-1)$，显然两者求法是类似的，只需要考虑第一种怎么求。

对于 $u$ 子树内所有节点 $j$，我们要将 $j+d_u$ 插入 01trie。假如已经得到了儿子的 01trie，可以通过 01trie 合并，全局减 1 的方式从得到当前节点的 01trie。01trie 上存的值的 $f$ 之和也容易维护，具体可以看代码。

::::info[code]
```cpp
#include <bits/stdc++.h>
using namespace std;

namespace z {
const int N = 2e5 + 5, T = 4 * 21 * N;
int s[N], a[2][22], mod;
vector<int> p[N];
int rt[N], rt1[N], ch[T][2], tot, n, val[T], dep[T];
int newnode() {
    return ++tot;
}
void pushup(int p) {
    val[p] = (1ll * val[ch[p][0]] * a[0][dep[ch[p][0]]] + 1ll * val[ch[p][1]] * a[1][dep[ch[p][1]]]) % mod;
}
void up(const vector<int>& ver) {
    for(int i = (int)ver.size() - 1; i >= 0; i--) 
        pushup(ver[i]);
}
void ins(int &x, int v) {
    if(!x) x = newnode();
    int p = x;
    vector<int> ver; ver.reserve(20);
    for(int i = 0; i <= 20; i++) {
        ver.push_back(p);
        int c = (v >> i & 1);
        if(!ch[p][c]) ch[p][c] = newnode();
        p = ch[p][c];
        dep[p] = i;
    }
    val[p] = 1;
    up(ver);
}
void sub(int p) {
    vector<int> ver; ver.reserve(20);
    for(int i = 0; i <= 20; i++) {
        ver.push_back(p);
        swap(ch[p][0], ch[p][1]);
        if(ch[p][1]) p = ch[p][1];
        else break;
    }
    up(ver);
}
int merge(int x, int y) {
    if(!x || !y) return x | y;
    val[x] = (val[x] + val[y]) % mod;
    ch[x][0] = merge(ch[x][0], ch[y][0]);
    ch[x][1] = merge(ch[x][1], ch[y][1]);
    return x;
}
int V[N], V1[N];
void dfs(int u, int fa, int d) {
    rt[u] = newnode();
    for(int v : p[u]) if(v != fa) {
        dfs(v, u, d + 1);
        rt[u] = merge(rt[u], rt[v]);
        rt1[u] = merge(rt1[u], rt1[v]);
    }
    sub(rt[u]); sub(rt1[u]);
    ins(rt[u], u + d);
    ins(rt1[u], u + d - 1);
    V1[u] = val[rt1[u]];
    V[u] = val[rt[u]];
    for(int v : p[u]) if(v != fa)
        s[v] = (s[v] + val[rt[u]] - V1[v] + mod) % mod;
}
void dfs1(int u, int fa) {
    s[u] = (s[u] + s[fa]) % mod;
    for(int v : p[u]) if(v != fa) dfs1(v, u);
}
void main() {

    ios::sync_with_stdio(false);
    cin.tie(nullptr);cout.tie(nullptr);
    cin >> n;
    for(int i = 1; i < n; i++) {
        int u, v; cin >> u >> v;
        p[u].push_back(v);
        p[v].push_back(u);
    }
    int q; cin >> q;
    while(q--) {
        for(int i = 0; i <= tot; i++) dep[i] = ch[i][0] = ch[i][1] = val[i] = 0;
        tot = 0;
        memset(s, 0, sizeof(s));
        memset(rt, 0, sizeof(rt));
        memset(rt1, 0, sizeof(rt1));
        int r; cin >> r >> mod;
        for(int i = 0; i <= 20; i++) cin >> a[0][i];
        for(int i = 0; i <= 20; i++) cin >> a[1][i];
        dfs(r, 0, 1); 
        dfs1(r, 0);
        long long ans = 0;
        for(int i = 1; i <= n; i++) s[i] = ((s[i] + V[i]) % mod + mod) % mod;
        for(int i = 1; i <= n; i++) ans ^= 1ll * i * s[i];
        cout << ans << '\n';
    }
}

#undef int

}


int main()
{
    z::main();
    return 0;
}
```

::::
