# [P10599 BZOJ2164 采矿](https://www.luogu.com.cn/problem/P10599#ide)
## Description
给定一棵 $n$ 个点的以 $1$ 为根的树。  
背包有 $m$ 的体积。  

节点 $u$ 选择了 $x$ 的体积会有 $a_{u,x}$ 的价值。

有 $C$ 次操作，分为两种类型。  

类型 1：修改一个点 $u$ 的所有 $a_{u,x}$。  
类型 2：查询在 $u$ 子树内选若干个点放进背包（可以不选），在 $u$ 到 $v$ 的路径上选至多一个点放进背包（不包括 $u$，可以不选）的最大价值。

$1 \le n \le 20000,1 \le m \le 50,1 \le C \le 2000$。
## Solution
注意到 $m$ 很小，考虑直接 dp。  

定义 $f_x$ 为选择了若干个物品，物品总体积恰好为 $x$ 的最大价值。  
加入一个新的点 $u$，有转移 $f'_x=\max_{y=0}^x f_{y}+a_{u,y-x}$，复杂度 $O(m^2)$。  

定义 $g_x$ 为选择了恰好一个物品，体积恰好为 $x$ 的最大价值。  
加入一个新的点 $u$，有转移 $g'x=\max(g_x,a_{u,x})$，复杂度 $O(m)$。  

由于要在一条链和一个子树的并内选择点，可以考虑树剖加线段树维护。  

对于一个线段树节点，维护上文的 $f_x,g_x$ 表示在该节点区间对应的树上节点进行选择的答案。  
线段树节点的合并可以直接转移，复杂度 $O(m^2)$。  

因此单点修改可以 $O(m^2\log n)$ 完成。

那么只需要把子树合并的线段树节点 $x$ 和链合并的线段树节点 $y$ 求出来，然后枚举 $m$ 的分配得到答案。  
具体地，$ans=\max_{i=0}^m x(f_i)+y(g_{m-i})$。  

合并子树相当于区间查询，复杂度 $O(m^2\log n)$。  
树剖把链分成 $O(\log n)$ 个区间，查询复杂度 $O(m^2\log^2n)$。

时间复杂度 $O(m^2(n+C\log^2n))$，空间复杂度 $O(nm)$。

## Code
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define rep(a,b,c) for(int a=(b);a<=(c);++a)
#define per(a,b,c) for(int a=(b);a>=(c);--a)
#define edg(u,v) for(int V=head[u],v=to[V];V;v=to[V=nxt[V]])
const int N = 2e4 + 5, M = 51, X = 1 << 16, Y = INT_MAX;
int n, m, A, B, Q, C;
int a[N][M];
int tmp[M];
inline int get(){
	A = ((A ^ B) + (B / X) + (B * X)) & Y;
	B = ((A ^ B) + (A / X) + (A * X)) & Y;
	return(A ^ B) % Q;
}
void gen(int u){
	rep(i, 1, m) tmp[i] = get();
	sort(tmp + 1, tmp + m + 1);
	rep(i, 1, m) a[u][i] = tmp[i];
}
int head[N], nxt[N], to[N], cnte;
void addedge(int u, int v){
	nxt[++cnte] = head[u];
	head[u] = cnte;
	to[cnte] = v;
}
int fa[N], dep[N], sz[N], son[N];
int top[N], dfn[N], nod[N], cnt;
void dfs(int u, int tp){
	top[u] = tp;
	dfn[u] = ++cnt;
	nod[cnt] = u;
	if (!son[u]) return;
	dfs(son[u], tp);
	edg(u, v) if (v ^ son[u]) dfs(v, v);
}
struct node {
	ll f[M], g[M];
	node(){memset(this, 0, sizeof(node));}
} t[N<<2];
node merge(const node & l, const node & r){
	node res;
	rep(i, 1, m){
		res.g[i] = max(l.g[i], r.g[i]);
		rep(x, 0, i) res.f[i] = max(res.f[i], l.f[x] + r.f[i - x]);
	}
	return res;
}
#define ls(x) (x<<1)
#define rs(x) (x<<1|1)
#define mid ((pl+pr)>>1)
void up(int p){
	t[p] = merge(t[ls(p)], t[rs(p)]);
}
void build(int p, int pl, int pr){
	if (pl == pr){
		rep(i, 1, m) t[p].f[i] = t[p].g[i] = a[nod[pl]][i];
		return;
	}
	build(ls(p), pl, mid);
	build(rs(p), mid + 1, pr);
	up(p);
}
void upd(int p, int pl, int pr, int x){
	if (pl == pr){
		rep(i, 1, m) t[p].f[i] = t[p].g[i] = a[nod[pl]][i];
		return;
	}
	x <= mid ? upd(ls(p), pl, mid, x) : upd(rs(p), mid + 1, pr, x);
	up(p);
}
node query(int p, int pl, int pr, int l, int r){
	if (l <= pl && pr <= r) return t[p];
	if (r <= mid) return query(ls(p), pl, mid, l, r);
	if (l > mid) return query(rs(p), mid + 1, pr, l, r);
	return merge(query(ls(p), pl, mid, l, r), query(rs(p), mid + 1, pr, l, r));
}
node qry(int u, int v){
	node res;
	while (top[u] ^ top[v]){
		if (dep[top[u]] < dep[top[v]]) swap(u, v);
		res = merge(res, query(1, 1, n, dfn[top[u]], dfn[u]));
		u = fa[top[u]];
	}
	if (dep[u] > dep[v]) swap(u, v);
	res = merge(res, query(1, 1, n, dfn[u], dfn[v]));
	return res;
}
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	cin >> n >> m >> A >> B >> Q;
	rep(u, 2, n){
		cin >> fa[u];
		addedge(fa[u], u);
		dep[u] = dep[fa[u]] + 1;
	}
	rep(u, 1, n) sz[u] = 1;
	per(u, n, 1) edg(u, v) sz[u] += sz[v], son[u] = sz[son[u]] < sz[v] ? v : son[u];
	dfs(1, 1);
	rep(u, 1, n) gen(u);
	build(1, 1, n);
	cin >> C;
	while (C--){
		int op, u, v;
		cin >> op;
		if (!op){
			cin >> u;
			gen(u);
			upd(1, 1, n, dfn[u]);
		}
		else {
			cin >> u >> v;
			ll ans = 0;
			node x = query(1, 1, n, dfn[u], dfn[u] + sz[u] - 1), y;
			if (u ^ v) y = qry(fa[u], v);
			rep(i, 0, m) ans = max(ans, x.f[i] + y.g[m - i]);
			cout << ans <<  '\n';
		}
	}
	return 0;
}
```
