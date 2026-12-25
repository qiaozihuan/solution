判定集合是否相等，考虑哈希，把每个数映射为一个随机数，把每个数对应的随机数之和作为哈希值。每次询问要求的就是所有 $F(u,d)$ 的哈希值出现次数 $-1$。

考虑 $F(u,d)$ 怎么算，这个东西有 $n^2$ 个，不能全部求出来。但是这个东西其实可以线段树合并求出所有的，只是不能存下来。

把线段树合并可持久化，向儿子连边，得到一个 DAG，每个没有出度的节点代表若干个 $F(u,d)$ 的哈希值，没有入度的节点是根节点。

如果一个没有入度的点（根节点）能到某个没有出度的点（叶子），那么说明对于这个根节点所代表的 $u$，这个叶子代表的深度 $d$ 满足 $F(u,d)$ 为这个叶子维护的哈希值。

$F(u,d)=x$ 的出现次数，就是对于所有哈希值为 $x$ 的叶子，能到达它的根节点的个数之和。在 DAG 上 dp 一下即可。

```cpp
#include <bits/stdc++.h>
using namespace std;

namespace z {

#define int unsigned long long
const int N = 1e5 + 5, T = N * 40;
int n, q; 
int a[N];
vector<int> p[N];
int rt[N], lc[T], rc[T], val[T], tot;
vector<int> d[20];
int mp[N], dep[N], f[T];
mt19937 rng;
map<int, int> ans;
int merge(int x, int y, int l, int r) {
    if(!x || !y) return x + y;
    int i = ++tot;
    if(l == r) {
        val[i] = val[x] + val[y];
        return i;
    }
    int mid = (l + r) >> 1;
    lc[i] = merge(lc[x], lc[y], l, mid);
    rc[i] = merge(rc[x], rc[y], mid + 1, r);
    val[i] = val[lc[i]] + val[rc[i]];
    return i;
}
int qry(int p, int l, int r, int x) {
    if(!p) return 0;
    if(l == r) return val[p];
    int mid = (l + r) >> 1;
    if(x <= mid) return qry(lc[p], l, mid, x);
    else return qry(rc[p], mid + 1, r, x);
}
void add(int &p, int l, int r, int x, int v) {
    if(!p) p = ++tot;
    if(l == r) {
        val[p] += v;
        return;
    }
    int mid = (l + r) >> 1;
    if(x <= mid) add(lc[p], l, mid, x, v);
    else add(rc[p], mid + 1, r, x, v);
    val[p] = val[lc[p]] + val[rc[p]];
}
void dfs(int u, int fa) {
    dep[u] = dep[fa] + 1;
    add(rt[u], 1, n, dep[u], a[u]);
    for(auto v : p[u]) if(v != fa) {
        dfs(v, u);
        rt[u] = merge(rt[u], rt[v], 1, n);
    }
}
bool vis[T];
void dfs1(int u, int dep) {
    if(vis[u]) return;
    d[dep].push_back(u);
    vis[u] = 1;
    if(lc[u]) dfs1(lc[u], dep + 1);
    if(rc[u]) dfs1(rc[u], dep + 1);
}
void main() {

    ios::sync_with_stdio(false);
    cin.tie(nullptr);cout.tie(nullptr);
    cin >> n >> q;
    for(int i = 1; i <= n; i++) {
        cin >> a[i];
        if(!mp[a[i]]) mp[a[i]] = rng();
        a[i] = mp[a[i]];
    }
    for(int i = 1; i < n; i++) {
        int u, v; cin >> u >> v;
        p[u].push_back(v);
        p[v].push_back(u);
    }
    dfs(1, 0);
    ans[0] = *max_element(dep + 1, dep + n + 1) * n;
    for(int i = 1; i <= n; i++) if(!vis[rt[i]]) dfs1(rt[i], 0);
    for(int i : d[0]) f[i] = 1;
    for(int i = 0; i + 1 < 20; i++) {
        for(int j : d[i]) {
            if(lc[j]) f[lc[j]] += f[j];
            if(rc[j]) f[rc[j]] += f[j];
        }
    }
    for(int i = 1; i <= tot; i++) if(!lc[i] && !rc[i]) ans[val[i]] += f[i];
    for(auto [x, y] : ans) if(x != 0) ans[0] -= y;
    while(q--) {
        int x, y; cin >> x >> y;
        int h = qry(rt[x], 1, n, y);
        cout << ans[h] - 1 << '\n';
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
