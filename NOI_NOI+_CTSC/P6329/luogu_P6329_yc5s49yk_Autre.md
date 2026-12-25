单点修改，树上查询邻域点权和。

如果不带修的话是经典题目[树上邻域数点](https://www.luogu.com.cn/problem/P8498)的弱化版，因为查询时合并簇的次数限制从一次放宽到了 $O(\log n)$ 次。

具体做法是建出全局平衡二叉树，对于每个簇的某个界点 $u$，设 $d$ 为簇内到 $u$ 距离最远的点的距离，对于每个 $k\in[1,d]$ 维护簇内于 $u$ 相距为 $k$ 的点的点权和。全局平衡二叉树处理簇内点相关信息时一般不包含界点，否则不方便统计答案，这里同理。

于是树上单点修改 $u$ 的点权时，从包含 $u$ 的最小簇（$u$ 不能是该簇界点）开始向父亲跳。对途径的每个簇维护的距离两个界点相应距离的点的权值和进行单点修改。

查询以 $u$ 为中心的邻域时，将邻域分解为几个整簇和几个簇内邻域进行合并。具体做法是从以 $u$ 为界点的任一簇开始往父亲跳，对途径的每个点，考察邻域是否覆盖到了它的兄弟，它兄弟的界点是否在父亲的簇内。一通合并后记得考察根簇的界点是否在邻域内。

簇内查询邻域需要对所维护的到两个节点距离为定值的点的权值和求前缀和，还需要单点修改，所以使用树状数组查询。

代码也不难写，加个快读，上个内存池能优化到 1.6s。这里给出 vector 版实现


```cpp
#include<algorithm>
#include<iostream>
#include<vector>
#include<queue>

const int N = 1e5, T = N*2, LT = 18;
int a[N], s[N], d[N], sn[N], ed[N];
int df[N], st[LT][T], ct;
int pa[T], pb[T], ls[T], rs[T], f[T], tt;
int w[T], lt[T], da[T], db[T];
bool tp[T];
std::vector<int>fa[T], fb[T];
std::vector<std::pair<int, bool>>g[N];
void dfs(int u, int f=0) {
    s[u] = 1, sn[u] = -1, df[u] = ct, st[0][ct++] = u;
    for (auto&[v, fl] : g[u]) if (v != f) {
        d[v] = d[u] + 1, dfs(v, u);
        st[0][ct++] = u, s[u] += s[v], fl = 1;
        if (!~sn[u] || s[v] > s[sn[u]]) sn[u] = v;
    }
}
int inline ds(int u, int v) {
    int x = df[u], y = df[v];
    if (x > y) std::swap(x, y);
    int lg = std::__lg(y - x + 1);
    return d[u] + d[v] - 2*std::min(d[st[lg][x]], d[st[lg][y-(1<<lg)+1]]);
}
namespace FenT {
    void acc(std::vector<int>&f) {
        for (unsigned n=f.size(), i=0, j; i<n; i++)
            if (j = i+(i&-i), j < n) f[j] += f[i];
    }
    void ad(std::vector<int>&f, unsigned i, int k) {
        for (; i<f.size(); i+=i&-i) f[i] += k;
    }
    int qr(std::vector<int>&f, unsigned i) {
        int sm = 0;
        i = std::min(i, (unsigned)f.size()-1);
        for (; i; i-=i&-i) sm += f[i];
        return sm;
    }
}
int inline nw(int u, int v) {
    w[tt] = lt[tt] = 1;
    fa[tt] = fb[tt] = {0};
    pa[tt] = u, pb[tt] = v;
    return ed[v] = tt++;
}
int cp(int u, int v) {
    pa[tt] = pa[u], pb[tt] = pb[v];
    w[tt] = w[u] + w[v], lt[tt] = lt[u] + lt[v];
    da[tt] = std::max(da[u], lt[u] + da[v]);
    fa[tt] = fa[u], fa[tt].resize(da[tt]+1);
    for (int i=1; i<=da[v]; i++) fa[tt][lt[u]+i] += fa[v][i];
    db[tt] = std::max(db[v], lt[v] + db[u]);
    fb[tt] = fb[v], fb[tt].resize(db[tt]+1);
    for (int i=1; i<=db[u]; i++) fb[tt][lt[v]+i] += fb[u][i];
    fa[tt][lt[u]] += a[pa[v]], fb[tt][lt[v]] += a[pb[u]];
    return f[ls[tt] = u] = f[rs[tt] = v] = tt, tt++;
}
int rk(int u, int v) { int k = a[pb[v]];
    pa[tt] = pa[u], pb[tt] = pb[u], tp[tt] = 1;
    w[tt] = w[u] + w[v], lt[tt] = lt[u];
    da[tt] = std::max({da[u], da[v], lt[v]});
    fa[tt] = fa[u], fa[tt].resize(da[tt]+1);
    for (int i=1; i<=da[v]; i++) fa[tt][i] += fa[v][i];
    db[tt] = std::max({db[u], lt[u] + da[v], lt[u] + lt[v]});
    fb[tt] = fb[u], fb[tt].resize(db[tt]+1);
    for (int i=1; i<=da[v]; i++) fb[tt][lt[u]+i] += fa[v][i];
    fa[tt][lt[v]] += a[pb[v]], fb[tt][lt[u]+lt[v]] += a[pb[v]];
    return f[ls[tt] = u] = f[rs[tt] = v] = tt, tt++;
}
namespace Build {
    int o[N], t[N], p[N+1], ct;
    struct cmp{bool operator()(int x, int y){return w[x]>w[y];}};
    int dc(int l, int r) {
        if (l == r - 1) return o[l];
        for (int i=l, k=p[l]+p[r]>>1; i<r; i++)
            if (p[i] > k) return cp(dc(l, i), dc(i, r));
        return cp(dc(l, r-1), o[r-1]);
    }
    int bd(int c) {
        if (!~sn[c]) return -1;
        std::priority_queue<int, std::vector<int>, cmp>q;
        for (int u=c, x, y; ~sn[u]; u=sn[u]) {
            for (auto[v, f] : g[u]) if (f && v != sn[u])
                x = nw(u, v), y = bd(v), q.push(~y ? cp(x, y) : x);
            for (; q.size() > 1; q.push(rk(x, y)))
                x = q.top(), q.pop(), y = q.top(), q.pop();
            if (t[u] = nw(u, sn[u]), q.size())
                t[u] = rk(t[u], q.top()), q.pop();
        }
        for (ct=0; ~sn[c]; c=sn[c], ct++)
            p[ct+1] = p[ct] + w[o[ct]=t[c]];
        return dc(0, ct);
    }
}
int main() {
    std::ios::sync_with_stdio(0), std::cin.tie(0);
    int n, m, rt; std::cin >> n >> m;
    for (int i=0; i<n; i++) std::cin >> a[i];
    for (int i=1, u, v; i<n; i++) std::cin >> u >> v,
        g[--u].emplace_back(--v, 0), g[v].emplace_back(u, 0);
    dfs(0), f[rt=Build::bd(0)] = -1;
    for (int i=0; i<tt; i++) FenT::acc(fa[i]), FenT::acc(fb[i]);
    for (int i=0, j, k; i<LT-1; i++) for (j=0, k=1<<i; k<=ct-(1<<i); j++, k++)
        st[i+1][j] = d[st[i][j]] < d[st[i][k]] ? st[i][j] : st[i][k];
    for (int op, x, y, t, ans = 0; m--;)
        if (std::cin >> op >> x >> y, x = (x ^ ans) - 1, y ^= ans, !op) {
            for (t=ed[x], ans=0; t!=rt; t=f[t]) {
                int d = t==rs[f[t]], p = (tp[f[t]]||d?pa:pb)[t], k = ds(x, p);
                if (k < y) ans += FenT::qr((tp[f[t]]||!d?fa:fb)[(d?ls:rs)[f[t]]], y-k);
                if (p = pb[(tp[f[t]]?rs:ls)[f[t]]], ds(x, p) <= y) ans += a[p];
            }
            if (ds(x, pa[t]) <= y) ans += a[pa[t]];
            if (ds(x, pb[t]) <= y) ans += a[pb[t]];
            printf("%d\n", ans);
        } else for (t=ed[x], y-=a[x], a[x]+=y; ~t; t=f[t]) if (x != pa[t] && x != pb[t])
            FenT::ad(fa[t], ds(pa[t], x), y), FenT::ad(fb[t], ds(pb[t], x), y);
}
```
