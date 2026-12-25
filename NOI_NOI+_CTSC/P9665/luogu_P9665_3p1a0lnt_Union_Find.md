好玩的数据结构题，下次再也不折磨自己了。

首先注意到，同一种颜色的点相当于一个点集，而我们知道树上最远点对有一个基本性质。

>如果存在两个点集 $S_1,S_2$，设 $u(S)$ 和 $v(S)$ 表示点集 $S$ 的最远两个点，那么 $u(S_1 \cup S_2),v(S_1 \cup S_2) \in \{u(S_1),v(S_1),u(S_2),v(S_2)\}$

所以我们可以知道如果我们要查询不同颜色的最远点，就可以按颜色将点分成两个集合，分别求 $u(S),v(S)$，然后合并。

这种方法，要不然就是 cdq 分治，要不然就是线段树，这题很明显是线段树。

考虑线段树上的节点 $[l,r]$ 存储 $(u,v)$ 表示颜色区间 $[l,r]$ 中最远的两个点，不要求不同色。然后在存储一个 $dis$ 表示颜色区间 $[l,r]$ 中最远点对的距离，这里要求点对颜色不同。

这样子我们就可以合并了。

```cpp
ST operator + (const ST &x, const ST &y){
	ST ans, a = x, b = y;
	if (!a.u){// 如果有一个儿子没有点，就直接返回另一个
		if (col[b.u] != col[b.v]) b.dist = dis(b.u, b.v);// 如果 u 和 v 颜色不同，就可以合并
		return b;
	}if (!b.u){// 同理
		if (col[a.u] != col[a.v]) a.dist = dis(a.u, a.v);
		return a;
	}
	ll d1 = dis(a.u, a.v), d2 = dis(b.u, b.v), d3 = dis(a.u, b.u), 
		d4 = dis(a.v, b.v), d5 = dis(a.u, b.v), d6 = dis(a.v, b.u), diss = 0;
	if (d1 >= diss) ans.u = a.u, ans.v = a.v, diss = d1;
	if (d2 >= diss) ans.u = b.u, ans.v = b.v, diss = d2;
	if (d3 >= diss) ans.u = a.u, ans.v = b.u, diss = d3;
	if (d4 >= diss) ans.u = a.v, ans.v = b.v, diss = d4;
	if (d5 >= diss) ans.u = a.u, ans.v = b.v, diss = d5;
	if (d6 >= diss) ans.u = a.v, ans.v = b.u, diss = d6;
    // 以上处理 u 和 v
	ans.dist = max(a.dist, b.dist);
	if (d1 >= ans.dist && col[a.u] != col[a.v]) ans.dist = d1;
	if (d2 >= ans.dist && col[b.u] != col[b.v]) ans.dist = d2;
	if (d3 >= ans.dist) ans.dist = d3;// 因为如果分别选了两个儿子的点，颜色就一定不同
	if (d4 >= ans.dist) ans.dist = d4;
	if (d5 >= ans.dist) ans.dist = d5;
	if (d6 >= ans.dist) ans.dist = d6;
	return ans;
}
```

但是这样子怎么处理叶子节点呢？我们要知道对于一种颜色中最远的两个点。同样使用上面的性质，建立线段树。

我们称前面那个线段树是大线段树，后面那个线段树是小线段树。小线段树节点 $[l,r]$ 表示编号 $[l,r]$ 的点最远的点，用一样的方法合并儿子信息。

但是每个颜色的答案都不同，所以要使用动态开点线段树。这样子我们就支持修改一个点的颜色了。

```cpp
il void sets(int &p){p = ++ep, ls[p] = rs[p] = tr[p].u = tr[p].v = 0;}
void add(int &p, int l, int r, int x, int k){
	if (!p) sets(p);
	if (l == r) return tr[p].u = tr[p].v = k, void(0);
	int mid = (l + r) >> 1;
	if (x <= mid) add(ls[p], l, mid, x, k);
	else add(rs[p], mid + 1, r, x, k);
	if (!ls[p]) tr[p] = tr[rs[p]];// 没有儿子就不用了
	else if (!rs[p]) tr[p] = tr[ls[p]];
	else tr[p] = tr[ls[p]] + tr[rs[p]];
}
```

然后就可以在大线段树上单点修改了。

```cpp
void upd(int &p, int l, int r, int x, int u, int v){
	if (!p) sets(p);
	if (l == r) return tr[p].u = u, tr[p].v = v, void(0);
	int mid = (l + r) >> 1;
	if (x <= mid) upd(ls[p], l, mid, x, u, v);
	else upd(rs[p], mid + 1, r, x, u, v);
	if (!ls[p]) tr[p] = tr[rs[p]];
	else if (!rs[p]) tr[p] = tr[ls[p]];
	else tr[p] = tr[ls[p]] + tr[rs[p]];
}
```

为了方便处理距离，我们可以把询问离线下来，先求 LCA。当然，如果使用倍增求 LCA，时间复杂度是 $O(n \log^2 n)$ 的，所以我们要使用 ST 表和欧拉序求 LCA，这样时间复杂度就是 $O(n \log n)$ 了。

有一点写代码的建议，可以把大线段树写到动态开点线段树上，单独开一个跟用，因为大线段树的合并和小线段树几乎一样，这样子写代码和 debug 都很方便。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define ll long long
#define il inline
#define N 500005
#define M 3000005
#define max(x, y) (x > y ? x : y)
#define min(x, y) (x < y ? x : y)
il int rd(){
	int s = 0, w = 1;
	char ch = getchar();
	for (;ch < '0' || ch > '9'; ch = getchar()) if (ch == '-') w = -1;
	for (;ch >= '0' && ch <= '9'; ch = getchar()) s = ((s << 1) + (s << 3) + ch - '0');
	return s * w;
}
int n, m, col[N], rt[N], ls[M << 2], rs[M << 2], ep;
int head[N], nxt[N << 1], to[N << 1], ww[N << 1], en;
ll dik[N];
il void add_edge(ll u, ll v, ll w){nxt[++en] = head[u], head[u] = en, to[en] = v, ww[en] = w;}
struct LCA{
	int dfn[N], pos[N], cnt, minn[N << 1][25], lg[N << 1];
	void dfs(int u, int fa){
		minn[++cnt][0] = u, pos[u] = cnt;
		for (int i = head[u]; i; i = nxt[i]) if (to[i] != fa)
			dik[to[i]] = dik[u] + ww[i], dfs(to[i], u), minn[++cnt][0] = u;
	}il int mink(int l, int r){
		if (l > r) swap(l, r);
		int p = lg[r - l + 1], u = minn[l][p], v = minn[r - (1 << p) + 1][p];
		return dik[u] < dik[v] ? u : v;
	}il int lca(int u, int v){return mink(pos[u], pos[v]);}
	il void init(){
		for (int j = 1; (1 << j) <= cnt; j++) for (int i = 1; i + (1 << j) - 1 <= cnt; i++){
			ll u = minn[i][j - 1], v = minn[i + (1 << (j - 1))][j - 1];
			minn[i][j] = dik[u] < dik[v] ? u : v;
		}
	}
}t1;
il ll dis(int u, int v){return dik[u] + dik[v] - dik[t1.lca(u, v)] * 2;}
struct ST{
	int u, v;
	ll dist;
}tr[M << 2];
ST operator + (const ST &x, const ST &y){
	ST ans, a = x, b = y;
	if (!a.u){
		if (col[b.u] != col[b.v]) b.dist = dis(b.u, b.v);
		return b;
	}if (!b.u){
		if (col[a.u] != col[a.v]) a.dist = dis(a.u, a.v);
		return a;
	}
	ll d1 = dis(a.u, a.v), d2 = dis(b.u, b.v), d3 = dis(a.u, b.u), 
		d4 = dis(a.v, b.v), d5 = dis(a.u, b.v), d6 = dis(a.v, b.u), diss = 0;
	if (d1 >= diss) ans.u = a.u, ans.v = a.v, diss = d1;
	if (d2 >= diss) ans.u = b.u, ans.v = b.v, diss = d2;
	if (d3 >= diss) ans.u = a.u, ans.v = b.u, diss = d3;
	if (d4 >= diss) ans.u = a.v, ans.v = b.v, diss = d4;
	if (d5 >= diss) ans.u = a.u, ans.v = b.v, diss = d5;
	if (d6 >= diss) ans.u = a.v, ans.v = b.u, diss = d6;
	ans.dist = max(a.dist, b.dist);
	if (d1 >= ans.dist && col[a.u] != col[a.v]) ans.dist = d1;
	if (d2 >= ans.dist && col[b.u] != col[b.v]) ans.dist = d2;
	if (d3 >= ans.dist) ans.dist = d3;
	if (d4 >= ans.dist) ans.dist = d4;
	if (d5 >= ans.dist) ans.dist = d5;
	if (d6 >= ans.dist) ans.dist = d6;
	return ans;
}il void sets(int &p){p = ++ep, ls[p] = rs[p] = tr[p].u = tr[p].v = 0;}
void add(int &p, int l, int r, int x, int k){
	if (!p) sets(p);
	if (l == r) return tr[p].u = tr[p].v = k, void(0);
	int mid = (l + r) >> 1;
	if (x <= mid) add(ls[p], l, mid, x, k);
	else add(rs[p], mid + 1, r, x, k);
	if (!ls[p]) tr[p] = tr[rs[p]];
	else if (!rs[p]) tr[p] = tr[ls[p]];
	else tr[p] = tr[ls[p]] + tr[rs[p]];
}void upd(int &p, int l, int r, int x, int u, int v){
	if (!p) sets(p);
	if (l == r) return tr[p].u = u, tr[p].v = v, void(0);
	int mid = (l + r) >> 1;
	if (x <= mid) upd(ls[p], l, mid, x, u, v);
	else upd(rs[p], mid + 1, r, x, u, v);
	if (!ls[p]) tr[p] = tr[rs[p]];
	else if (!rs[p]) tr[p] = tr[ls[p]];
	else tr[p] = tr[ls[p]] + tr[rs[p]];
}struct Q{
	int x, c;
}q[N];
signed main(){
	for (int i = 2; i <= 1000000; i++) t1.lg[i] = t1.lg[i >> 1] + 1;
	for (int T = rd(); T--;){
		m = rd(), col[1] = rd(), n = 1, ep = t1.cnt = en = 0;
		for (int i = 1; i <= m; i++){
			int op = rd(), u = rd(), c = rd();
			if (op == 0){
				int d = rd();
				add_edge(++n, u, d), add_edge(u, n, d), q[i] = Q{n, c};
			}else q[i] = Q{u, c};
		}t1.dfs(1, 0), t1.init();
		add(rt[col[1]], 1, n, 1, 1), upd(rt[0], 1, m, col[1], 1, 1);
		for (int i = 1; i <= m; i++){
			ll u = q[i].x, c = q[i].c;
			if (col[u]) add(rt[col[u]], 1, n, u, 0), upd(rt[0], 1, m, col[u], tr[rt[col[u]]].u, tr[rt[col[u]]].v);
			col[u] = c;
			add(rt[col[u]], 1, n, u, u), upd(rt[0], 1, m, col[u], tr[rt[col[u]]].u, tr[rt[col[u]]].v);
			printf ("%lld\n", tr[rt[0]].dist);
		}for (int i = 0; i <= m + 1; i++) head[i] = rt[i] = col[i] = 0;
		for (int i = 1; i <= ep; i++) ls[i] = rs[i] = tr[i].u = tr[i].v = tr[i].dist = 0;
	}
	return 0;
}
```
