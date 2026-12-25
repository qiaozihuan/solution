## Solution

考虑把 $u\rightarrow v$ 转化成好做一点的形式。

首先发现如果经过 $x\rightarrow y\rightarrow x$，那么相当于没走，因为换两次相当于没换。

所以记 $w=\operatorname{lca}(u,v)$，$u\rightarrow v$ 可以拆成 $u\rightarrow 1,1\rightarrow w,fa_w\rightarrow 1,1\rightarrow v$。

接下来需要处理 $1\rightarrow x$ 或 $x\rightarrow 1$ 的答案，考虑把询问挂到对应点上然后离线做。

具体地，维护一个排列 $c$，$c_i=x$ 表示走到当前的点 $u$，$x$ 经过一系列变换后变成 $i$。同时维护排列 $d$ 满足 $c_{d_i}=1$。

那么走到点 $u$ 相当于交换 $c_{a_u}$ 和 $c_{b_u}$，向上跳就是把当前的权值改成 $c_x$，向下跳就是改成 $d_x$。

复杂度 $O(q\log n)$，瓶颈在求 lca。

## Code

```cpp
// Code By CommandSR (uid 844860)
#include <bits/stdc++.h>
#define int long long
#define db double
#define pb push_back
#define pii pair<int,int>
#define fi first
#define se second
#define sz(x) ((int)x.size())
#define F(i,a,b) for (int i=(a);i<=(b);++i)
#define D(i,a,b) for (int i=(a);i>=(b);--i)
#define FIO ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
using namespace std;
void ckmax(int &x,int y) {if(y>x)x=y;}
void ckmin(int &x,int y) {if(y<x)x=y;}
void rd(int &x) {x=0;bool f=0;char ch=getchar();while(ch<'0'||ch>'9'){if(ch=='-')f=1;ch=getchar();}while(ch>='0'&&ch<='9')x=(x<<1)+(x<<3)+(ch^48),ch=getchar();if(f)x=~x+1;}
void wr(int x) {if(x<0)putchar('-'),x=~x+1;if(x>9)wr(x/10);putchar(x%10+'0');}
const int N = 1e6 + 5;
int n, a[N], b[N], siz[N], top[N], dep[N], fa[N], wc[N];
vector<int> g[N];
void dfs1(int u, int p) {
	fa[u] = p, dep[u] = dep[p] + 1, siz[u] = 1;
	for (int v : g[u]) {
		if (v == p) continue;
		dfs1(v, u);
		siz[u] += siz[v];
		if (siz[v] > siz[wc[u]]) wc[u] = v;
	}
}
void dfs2(int u, int o) {
	top[u] = o;
	if (!wc[u]) return;
	dfs2(wc[u], o);
	for (int v : g[u]) {
		if (v == fa[u] || v == wc[u]) continue;
		dfs2(v, v);
	}
}
int lca(int u, int v) {
	while (top[u] != top[v]) (dep[top[u]] >= dep[top[v]] ? u = fa[top[u]] : v = fa[top[v]]);
	return (dep[u] < dep[v] ? u : v);
}
int q;
int eu[N], ev[N], ex[N], c[N], d[N]; // c_i=x: x->i
vector<pii> h[N];
void dfs3(int u) {
	swap(c[a[u]], c[b[u]]);
	swap(d[c[a[u]]], d[c[b[u]]]);
	for (pii v : h[u]) ex[v.fi] = c[v.se];
	for (int v : g[u]) if (v != fa[u]) dfs3(v);
	swap(d[c[a[u]]], d[c[b[u]]]);
	swap(c[a[u]], c[b[u]]);
}
void dfs4(int u) {
	swap(c[a[u]], c[b[u]]);
	swap(d[c[a[u]]], d[c[b[u]]]);
	for (pii v : h[u]) ex[v.fi] = d[v.se];
	for (int v : g[u]) if (v != fa[u]) dfs4(v);
	swap(d[c[a[u]]], d[c[b[u]]]);
	swap(c[a[u]], c[b[u]]);
}
void clr() {
	F(i, 1, n) c[i] = d[i] = i, h[i].clear();
}
void sol() {
	cin >> n >> q;
	F(i, 1, n) cin >> a[i];
	F(i, 1, n) cin >> b[i];
	F(_, 1, n-1) {
		int u, v; cin >> u >> v;
		g[u].pb(v), g[v].pb(u);
	}
	dfs1(1, 0), dfs2(1, 1);
	F(i, 1, q) {
		cin >> eu[i] >> ev[i] >> ex[i];
	}
	clr();
	F(i, 1, q) h[eu[i]].pb({i, ex[i]});
	dfs3(1);
	clr();
	F(i, 1, q) h[lca(eu[i],ev[i])].pb({i, ex[i]});
	dfs4(1);
	clr();
	F(i, 1, q) h[fa[lca(eu[i],ev[i])]].pb({i, ex[i]});
	dfs3(1);
	clr();
	F(i, 1, q) h[ev[i]].pb({i, ex[i]});
	dfs4(1);
	F(i, 1, q) cout << ex[i] << '\n';
}
bool Med;
signed main() {
	FIO
	int T = 1; 
	F(_, 1, T) sol();
	return 0;
}
```
