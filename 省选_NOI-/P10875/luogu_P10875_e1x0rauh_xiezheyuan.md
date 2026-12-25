## 简要题意

有一个 $n$ 个点的无向图，初始时都是散点。有 $m$ 条边，在第 $i$ 个时刻加入第 $i$ 条边。

有 $q$ 次询问，每次询问给出 $u,v$，询问最早在第几个时刻末，$u,v$ 位于同一个边双连通分量中，或指出不存在这样的时刻。

$2\leq n\leq 3\times10^5,0\leq m\leq 3\times10^5,1\leq q\leq 3\times10^5$

## 思路

首先考虑我们维护一个原图的某一个生成树（准确来说应该是生成森林），然后依次考虑每一条边：

- 如果这条边是树边，那么直接连接。
- 如果这条边是非树边（返祖边或横叉边） $(u,v)$，则此处构成了一个环。考虑生成树上的路径 $(u,v)$，每条边记录一个时间戳表示这条边最早位于一个环（即边双连通分量）内的时刻，则相当于对这条路径上所有没有时间戳的边加上一个时间戳。

最后回答询问的时候，我们只需要先判断 $u,v$ 是否连通或生成树上路径 $(u,v)$ 存在没有时间戳的边，然后求出路径上每条边的时间戳最大值。

考虑我们选用怎样的 DS 去维护这个信息。不难发现可以用重链剖分，考虑修改，我们相当于对一段区间所有 $\geq x$ 的元素推平为 $x$（假设没有时间戳的边，钦定一个时间戳 $+\infty$）。这是难以维护的，不过发现我们的 $x$ 是递增的，所以可以写一个暴力线段树的做法，在线段树上 dfs，如果遇到的节点代指的区间内都 $\lt x$，那么不必向下搜索，否则继续向下搜索。

容易发现这样的时间复杂度均摊是 $O(\log n)$ 的，可以接受。

整体时间复杂度 $O((m+q)\log^2 n)$ 可以通过本题。

## 代码

```cpp
#include <bits/stdc++.h>
//#define int long long
#define ls (i << 1)
#define rs (i << 1 | 1)
#define mid ((l + r) >> 1)
using namespace std;

const int N = 3e5 + 5;
int n, m, q, fa[N];
vector<int> g[N];
struct edge{ int u, v; } e[N];

int find(int x){ return fa[x] == x ? x : fa[x] = find(fa[x]); }
void merge(int x, int y){ fa[find(x)] = find(y); }

int dep[N], father[N], top[N], son[N], seg[N];

int dfs1(int u, int fa){
    int siz = 1, sonsiz = 0;
    dep[u] = dep[fa] + 1;
    father[u] = fa;
    for(auto v : g[u]){
        if(v == fa) continue;
        int vsiz = dfs1(v, u);
        siz += vsiz;
        if(vsiz > sonsiz) son[u] = v, sonsiz = vsiz;
    }
    return siz;
}

void dfs2(int u, int fa){
    if(son[u]){
        top[son[u]] = top[u];
        seg[son[u]] = ++seg[0];
        dfs2(son[u], u);
    }
    for(auto v : g[u]){
        if(v == fa || v == son[u]) continue;
        top[v] = v;
        seg[v] = ++seg[0];
        dfs2(v, u);
    }
}

int maxt[N << 2];

void build(int i, int l, int r){
    maxt[i] = INT_MAX;
    if(l == r) return;
    build(ls, l, mid);
    build(rs, mid + 1, r);
    maxt[i] = max(maxt[ls], maxt[rs]);
}

void update(int ql, int qr, int v, int i, int l, int r){
    if(ql > qr) return;
    if(maxt[i] < v) return;
    if(l == r){
        maxt[i] = v;
        return;
    }
    if(ql <= mid) update(ql, qr, v, ls, l, mid);
    if(qr > mid) update(ql, qr, v, rs, mid + 1, r);
    maxt[i] = max(maxt[ls], maxt[rs]);
}

int qmax(int ql, int qr, int i, int l, int r){
    if(ql > qr) return INT_MIN;
    if(ql <= l && r <= qr) return maxt[i];
    int res = INT_MIN;
    if(ql <= mid) res = max(res, qmax(ql, qr, ls, l, mid));
    if(qr > mid) res = max(res, qmax(ql, qr, rs, mid + 1, r));
    return res;
}

void UpdatePath(int x,int y,int v){
	while(top[x] != top[y]){
		if(dep[top[x]] < dep[top[y]]) swap(x, y);
		update(seg[top[x]], seg[x], v, 1, 1, seg[0]);
		x=father[top[x]];
	}
	if(dep[x] > dep[y]) swap(x,y);
	update(seg[x] + 1, seg[y], v, 1, 1, seg[0]);
}

int QueryMax(int x,int y){
    int ans = INT_MIN;
	while(top[x] != top[y]){
		if(dep[top[x]] < dep[top[y]]) swap(x, y);
		ans = max(qmax(seg[top[x]], seg[x], 1, 1, seg[0]), ans);
		x = father[top[x]];
	}
	if(dep[x] > dep[y]) swap(x, y);
	ans = max(ans, qmax(seg[x] + 1, seg[y], 1, 1, seg[0]));
	return ans;
}

signed main(){
    ios::sync_with_stdio(false);
    cin.tie(0);cout.tie(0);
    cin >> n >> m;
    iota(fa + 1, fa + n + 1, 1);
    for(int i=1;i<=m;i++){
        cin >> e[i].u >> e[i].v;
        if(find(e[i].u) == find(e[i].v)) continue;
        merge(e[i].u, e[i].v);
        g[e[i].u].push_back(e[i].v);
        g[e[i].v].push_back(e[i].u);
    }
    for(int i=1;i<=n;i++){
        if(!dep[i]){
            seg[i] = ++seg[0];
            top[i] = i;
            dfs1(i, 0);
            dfs2(i, 0);
        }
    }
    build(1, 1, seg[0]);
    iota(fa + 1, fa + n + 1, 1);
    for(int i=1;i<=m;i++){
        int u = e[i].u, v = e[i].v;
        if(find(u) != find(v)) merge(u, v);
        else UpdatePath(u, v, i);
    }
    cin >> q;
    while(q--){
        int x, y;
        cin >> x >> y;
        if(find(x) != find(y)){
            cout << -1 << '\n';
            continue;
        }
        int ret = QueryMax(x, y);
        cout << (ret > m ? -1 : ret) << '\n';
    }
    return 0;
}

// Written by xiezheyuan
```
