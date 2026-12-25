# [P5559 失昼城的守星使](https://www.luogu.com.cn/problem/P5559)
## 题意
给定一棵 $n$ 个点的有编号带边权树和一个点集 $S$。  
有 $m$ 次操作，分为两种类型。  
类型 $1$：将点 $u$ 加入或者移出 $S$。如果 $u$ 原本在 $S$ 中则移出，否则加入。  
类型 $2$：给出 $u,v$，询问 $\sum_{x \in S}\operatorname{dis}(x,path_{u,v})$。  
其中 $\operatorname{dis}(x,path_{u,v})$ 定义为 $\min_{p \in path_{u,v}} \operatorname{dis}(x,p)$，$\operatorname{dis}(u,v)$ 定义为 $u$ 到 $v$ 简单路径上的边权和。
## Solution
先考虑如何快速计算 $\operatorname{dis}(x,path_{u,v})$。

~~通过人类智慧~~注意到 $\operatorname{dis}(x,path_{u,v})=\frac{\operatorname{dis}(x,u)+\operatorname{dis}(x,v)-\operatorname{dis}(u,v)}{2}$，尝试证明：

记从 $x$ 走到 $u$ 或 $v$ 过程中第一个在 $path_{u,v}$ 上的节点为 $y$。  
显然 $p=y$ 时取到了最小值。因为如果再继续走边权和不降，这样显然是不优的。

则有 $\operatorname{dis}(x,path_{u,v})=\operatorname{dis}(x,y)$。  
由于 $y$ 在 $path_{u,v}$ 上，那么有 $\operatorname{dis}(x,u)=\operatorname{dis}(x,y)+\operatorname{dis}(y,u)$，$v$ 同理。  
进行代入可以得到右式也为 $\operatorname{dis}(x,y)$。

证毕。

然后考虑如何快速求出 $\sum_{x \in S}\frac{\operatorname{dis}(x,u)+\operatorname{dis}(x,v)-\operatorname{dis}(u,v)}{2}$。

使用 $\operatorname{dis}(u,v)=dist_u+dist_v-2dist_{\operatorname{lca}(u,v)}$，代入可以得到原式等于 $\sum_{x \in S}dist_x-dist_{\operatorname{lca}(u,x)}-dist_{\operatorname{lca}(x,v)}+dist_{\operatorname{lca}(u,v)}$。

可以分开维护。  
第一项 $\sum dist_x$ 可以在修改 $S$ 的时候直接维护。  
第二项和第三项可以使用一个经典 trick。  
将 $u$ 加入 $S$ 的时候便将 $path_{u,1}$ 上的边的权值 $a_e$ 加一（不是边权），移出时令这些 $a_e$ 减一。  
$\sum_{e \in path_{u,1}}a_ew_e$ 就是 $\sum_{x \in S} dist_{\operatorname{lca}(u,x)}$。  
可以使用树剖加上线段树维护。  
第四项只需要求出 $\operatorname{lca}(u,v)$ 即可。

至此，问题就解决了。
### 复杂度
时间：修改和查询都是 $O(\log^2n)$ 的，树剖预处理 $O(n)$，加上最开始的加入集合，总复杂度 $O((n+m)\log^2n)$。  
空间：显然为 $O(n+m)$。
## 代码
由于只用路径修改和查询，将每一条重链单独开了一棵线段树，可以减小常数。  
代码把四项的统计都放在一个函数里了，可能有一点乱~~不过跑的快一点~~。
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define rep(a,b,c) for(int a=(b);a<=(c);++a)
#define per(a,b,c) for(int a=(b);a>=(c);--a)
const int N = 2e5 + 5;
int n, q, typ;
int head[N], nxt[N << 1], to[N << 1], wt[N << 1], cnte;
inline void addedge(int u, int v, int w){
	nxt[++cnte] = head[u];
	to[cnte] = v;
	wt[cnte] = w;
	head[u] = cnte;
}
int fa[N], sz[N], dep[N], we[N], hson[N];
ll dis[N];
int top[N], bot[N], dfn[N], nod[N], cnt;
void dfs1(int u, int pr){
	fa[u] = pr;
	sz[u] = 1;
	dep[u] = dep[pr] + 1;
	for (int i = head[u]; i; i = nxt[i]){
		int v = to[i];
		if (v == pr) continue;
		we[v] = wt[i];
		dis[v] = dis[u] + wt[i];
		dfs1(v, u);
		sz[u] += sz[v];
		if (sz[hson[u]] < sz[v]) hson[u] = v;
	}
}
void dfs2(int u, int tp){
	top[u] = tp;
	bot[u] = u;
	dfn[u] = ++cnt;
	nod[cnt] = u;
	if (!hson[u]) return;
	dfs2(hson[u], tp);
	bot[u] = bot[hson[u]];
	for (int i = head[u]; i; i = nxt[i]){
		int v = to[i];
		if (v != fa[u] && v != hson[u]) dfs2(v, v);
	}
}
struct node {
	int lson, rson;
	ll sum, s;
	int tg;
} t[N<<2];
int rt[N], ct;
#define ls(x) (t[x].lson)
#define rs(x) (t[x].rson)
inline void build(int & p, int pl, int pr){
	p = ++ct;
	if (pl == pr){
		t[p].s = we[nod[pl]];
		return;
	}
	int mid = (pl + pr) >> 1;
	build(ls(p), pl, mid);
	build(rs(p), mid + 1, pr);
	t[p].s = t[ls(p)].s + t[rs(p)].s;
}
inline void upd(int p, int pl, int pr, int l, int r, int v){
	if (l <= pl && pr <= r){
		t[p].sum += t[p].s * v;
		t[p].tg += v;
		return;
	}
	int mid = (pl + pr) >> 1;
	if (l <= mid) upd(ls(p), pl, mid, l, r, v);
	if (r > mid) upd(rs(p), mid + 1, pr, l, r, v);
	t[p].sum = t[ls(p)].sum + t[rs(p)].sum + t[p].s * t[p].tg;
}
inline ll query(int p, int pl, int pr, int l, int r, int tag){
	if (l <= pl && pr <= r) return t[p].sum + t[p].s * tag;
	tag += t[p].tg;
	ll res = 0;
	int mid = (pl + pr) >> 1;
	if (l <= mid) res += query(ls(p), pl, mid, l, r, tag);
	if (r > mid) res += query(rs(p), mid + 1, pr, l, r, tag);
	return res;
}
int tot;
ll sumd;
void updt(int u, int v){
	while (u){
		upd(rt[top[u]], dfn[top[u]], dfn[bot[u]], dfn[top[u]], dfn[u], v);
		u = fa[top[u]];
	}
}
ll qy(int u, int v){
	ll res = sumd;
	while (top[u] != top[v]){
		if (dep[top[u]] > dep[top[v]]) res -= query(rt[top[u]], dfn[top[u]], dfn[bot[u]], dfn[top[u]], dfn[u], 0), u = fa[top[u]];
		else res -= query(rt[top[v]], dfn[top[v]], dfn[bot[v]], dfn[top[v]], dfn[v], 0), v = fa[top[v]];
	}
	if (u != v){
		if (dep[u] > dep[v]) res -= query(rt[top[u]], dfn[top[u]], dfn[bot[u]], dfn[v] + 1, dfn[u], 0), u = v;
		else res -= query(rt[top[v]], dfn[top[v]], dfn[bot[v]], dfn[u] + 1, dfn[v], 0), v = u;
	}
	res += dis[u] * tot;
	while (u){
		res -= 2LL * query(rt[top[u]], dfn[top[u]], dfn[bot[u]], dfn[top[u]], dfn[u], 0);
		u = fa[top[u]];
	}
	return res;
}
int a[N];
int main(){
	ios::sync_with_stdio(false);
	cin.tie(nullptr); cout.tie(nullptr);
	cin >> n >> q >> typ;
	rep(i, 2, n){
		int u, v, w;
		cin >> u >> v >> w;
		addedge(u, v, w);
		addedge(v, u, w);
	}
	dfs1(1, 0);
	dfs2(1, 1);
	rep(u, 1, n) if (top[u] == u) build(rt[u], dfn[u], dfn[bot[u]]);
	rep(u, 1, n){
		cin >> a[u];
		if (a[u]) updt(u, 1), tot++, sumd += dis[u];
	}
	while (q--){
		int op, x, y;
		cin >> op;
		if (op == 1){
			cin >> x;
			if (a[x])--tot, sumd -= dis[x], updt(x,-1);
			else++tot, sumd += dis[x], updt(x, 1);
			a[x] ^= 1;
		}
		else {
			cin >> x >> y;
			cout << qy(x, y) <<  '\n';
		}
	}
	return 0;
}
```
