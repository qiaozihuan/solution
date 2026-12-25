先考虑链上怎么做。发现问题实际上转化为序列问题。考虑对两个序列分别分块，处理修改时，在第一个序列上打 tag，散块暴力处理即可，单次 $\mathcal O(\sqrt n)$。

现在我们需要处理的是第一个序列上的 tag 是如何影响第二个序列的。注意到打上同一个 tag 的点事实上加的是同一个值，假设我们查询区间 $[l, r]$，我们只需考虑一个 tag 在第二个序列的区间 $[l,r]$ 中有多少个点即可。设 $cnt_{i,j}$ 表示第一个序列的块 $i$ 在第二个序列的前 $j$ 块中有多少个点，那么 $tag_i$ 对于询问 $[l,r]$ 中整块的贡献即为 $tag_i(cnt_{i,r} - cnt_{i,l-1})$，散块暴力处理即可，单次同样是 $\mathcal O(\sqrt n)$，预处理 $\mathcal O(n)$。

树上剖一下就好，一个修改/询问被剖成 $\mathcal O(\log n)$ 条链，复杂度 $\mathcal O(n\sqrt{n}\log n)$。

P.S：这题正解似乎是树分块，但我不会

```cpp
#include<bits/stdc++.h>
#define int long long
#define ull unsigned long long
using namespace std;
const int N = 2e5 + 5, B = 505;
int n, m, len, L[N], R[N], cnt[B][B], id[N];
ull s1[N], s2[N], tag[N], a[N];
struct Tree {
    vector<int> g[N];
    int dfn[N], id[N], siz[N], son[N], top[N], dep[N], fa[N], tim;
    void dfs(int x) {
        siz[x] = 1, dep[x] = dep[fa[x]] + 1;
        for(int y : g[x]) {
            if(y == fa[x]) continue;
            fa[y] = x, dfs(y), siz[x] += siz[y];
            if(siz[y] > siz[son[x]]) son[x] = y;
        }
    }
    void dfs1(int x, int tp) {
        id[dfn[x] = ++tim] = x, top[x] = tp;
        if(son[x]) dfs1(son[x], tp);
        for(int y : g[x]) {
            if(y != fa[x] && y != son[x]) dfs1(y, y);
        }
    }
} t1, t2;
inline void modify(int l, int r, ull v) {
    if(l > r) swap(l, r);
    if(id[l] == id[r]) {
        for(int i = l; i <= r; i++) {
            int idx = t1.id[i];
            s1[id[l]] += v, s2[id[t2.dfn[idx]]] += v, a[idx] += v;
        }
        return;
    }
    for(int i = l; i < L[id[l] + 1]; i++) {
        int idx = t1.id[i];
        s1[id[l]] += v, s2[id[t2.dfn[idx]]] += v, a[idx] += v;
    }
    for(int i = R[id[r] - 1] + 1; i <= r; i++) {
        int idx = t1.id[i];
        s1[id[l]] += v, s2[id[t2.dfn[idx]]] += v, a[idx] += v;
    }
    for(int i = id[l] + 1; i < id[r]; i++) tag[i] += v;
}
inline void Modify(int x, int y, ull v) {
    int *dep = t1.dep, *top = t1.top, *fa = t1.fa, *dfn = t1.dfn;
    while(top[x] != top[y]) {
        if(dep[top[x]] < dep[top[y]]) swap(x, y);
        modify(dfn[top[x]], dfn[x], v), x = fa[top[x]];
    }
    if(dep[x] > dep[y]) swap(x, y);
    modify(dfn[x], dfn[y], v);
}
inline ull query(int l, int r) {
    ull res = 0;
    if(id[l] == id[r]) {
        for(int i = l; i <= r; i++) {
            int idx = t2.id[i];
            res += a[idx] + tag[id[t1.dfn[idx]]];
        }
        return res;
    }
    for(int i = l; i < L[id[l] + 1]; i++) {
        int idx = t2.id[i];
        res += a[idx] + tag[id[t1.dfn[idx]]];
    }
    for(int i = R[id[r] - 1] + 1; i <= r; i++) {
        int idx = t2.id[i];
        res += a[idx] + tag[id[t1.dfn[idx]]];
    }
    if(id[l] + 1 < id[r]) {
        for(int i = 1; i <= id[n]; i++) res += tag[i] * (cnt[i][id[r] - 1] - cnt[i][id[l]]);
        for(int i = id[l] + 1; i < id[r]; i++) res += s2[i];
    }
    return res;
}
inline ull Query(int x, int y) {
    ull res = 0;
    int *dep = t2.dep, *top = t2.top, *fa = t2.fa, *dfn = t2.dfn;
    while(top[x] != top[y]) {
        if(dep[top[x]] < dep[top[y]]) swap(x, y);
        res += query(dfn[top[x]], dfn[x]), x = fa[top[x]];
    }
    if(dep[x] > dep[y]) swap(x, y);
    return res + query(dfn[x], dfn[y]);
}
signed main() {
    cin.tie(0) -> sync_with_stdio(0);
    cin >> n >> m, len = sqrt(n);
    for(int i = 1; i <= n; i++) cin >> a[i];
    for(int i = 1, x, y; i < n; i++) {
        cin >> x >> y;
        t1.g[x].push_back(y), t1.g[y].push_back(x);
    }
    for(int i = 1, x, y; i < n; i++) {
        cin >> x >> y;
        t2.g[x].push_back(y), t2.g[y].push_back(x);
    }
    t1.dfs(1), t1.dfs1(1, 1), t2.dfs(1), t2.dfs1(1, 1);
    for(int i = 1; i <= n; i++) {
        id[i] = i / len + 1, s1[id[i]] += a[t1.id[i]], s2[id[i]] += a[t2.id[i]];
        if(id[i] != id[i - 1]) R[id[i - 1]] = i - 1, L[id[i]] = i;
    }
    R[id[n]] = n;
    for(int i = 1; i <= id[n]; i++) {
        for(int j = L[i]; j <= R[i]; j++) {
            int idx = t1.id[j];
            cnt[i][id[t2.dfn[idx]]]++;
        }
        for(int j = 1; j <= id[n]; j++) cnt[i][j] += cnt[i][j - 1];
    }
    while(m--) {
        int x, y;
        ull k;
        cin >> x >> y >> k;
        Modify(x, y, k);
        cout << Query(x, y) << '\n';
    }
    return 0;
}
```
