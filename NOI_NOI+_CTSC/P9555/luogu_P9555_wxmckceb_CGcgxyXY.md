# [P9555 「CROI · R1」浣熊的阴阳鱼](https://www.luogu.com.cn/problem/P9555)
## 题意
有一棵 $n$ 个节点的树，每个节点上有一个物品，为 $0$ 或 $1$。  

现在有 $q$ 次操作，分为两种：  

第一种操作为翻转点 $u$ 物品的种类，即 $1$ 变为 $0$，$0$ 变为 $1$。  
第二种操作是从 $u$ 走到 $v$，有一个容量为 $2$ 的背包。  
每遇到一个物品时，如果包里有另一种物品则会消除这两个物品，得分加 $1$；否则将这个物品放到包里，放不下则不放。  
求出走完之后的得分。
## 求解
显然难点在查询。

由于不同类的物品会消除，所以背包状态只有五种（冒号前为状态编号）：
- 0：空。
- 1：有一个物品 $1$。
- 2：有一个物品 $0$。
- 3：有两个物品 $1$。
- 4：有两个物品 $0$。

如果我们遇到一个物品 $0$，状态会发生以下变化：  
$0 \rightarrow 2$，得分不变；  
$1 \rightarrow 0$，得分加 $1$；  
$2 \rightarrow 4$，得分不变；  
$3 \rightarrow 1$，得分加 $1$；  
$4 \rightarrow 4$，得分不变；

遇到一个 $1$ 的状态与上面类似。

考虑用 $f_{x}$ 表示状态为 $x$ 时的得分。  
那么就可以使用 max-plus 矩阵进行转移。  

参照上面推出物品 $0$ 和物品 $1$ 对应的转移矩阵：

物品 $0$：

$\begin{bmatrix}
-\infty&0&-\infty&-\infty&-\infty\\
-\infty&-\infty&-\infty&0&-\infty\\
1&-\infty&-\infty&-\infty&-\infty\\
-\infty&-\infty&-\infty&0&-\infty\\
-\infty&-\infty&1&-\infty&-\infty\\
\end{bmatrix}$

物品 $1$：

$\begin{bmatrix}
-\infty&-\infty&0&-\infty&-\infty\\
1&-\infty&-\infty&-\infty&-\infty\\
-\infty&-\infty&-\infty&-\infty&0\\
-\infty&1&-\infty&-\infty&-\infty\\
-\infty&-\infty&-\infty&-\infty&0\\
\end{bmatrix}$

开始时的矩阵为

$\begin{bmatrix}
0&-\infty&-\infty&-\infty&-\infty\\
\end{bmatrix}$

转移之后的答案就是矩阵内元素的最大值。  

显然可以使用树剖和线段树维护。

线段树的每一个节点需要维护区间从左到右依次相乘的积 $mul1$ 和区间从右向左依次相乘的积 $mul2$。

由于从 $u$ 到 $v$ 的过程中先向根走再向叶子走，dfn 会先变小再变大，对应先逆序乘再顺序乘。  
在树剖查询的时候需要注意区间合并的顺序。  

修改直接翻转然后更新线段树就可以。

具体细节可以看代码。
## 代码
由于只用维护单点和链的信息，可以每一条链开一个线段树减小常数（~~即使如此还是拿到了最劣解~~）。
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define rep(a,b,c) for(int a=(b);a<=(c);++a)
#define per(a,b,c) for(int a=(b);a>=(c);--a)
const int N = 1e5 + 5, M = 5, INF = 0x3f3f3f3f;
int n, q;
int val[N];
int head[N], nxt[N << 1], to[N << 1], cnte;
inline void addedge(int u, int v){
	nxt[++cnte] = head[u];
	to[cnte] = v;
	head[u] = cnte;
}
int fa[N], sz[N], dep[N], hson[N];
int top[N], bot[N], dfn[N], nod[N], cnt;
void dfs1(int u, int pr){
	fa[u] = pr;
	sz[u] = 1;
	dep[u] = dep[pr] + 1;
	for (int i = head[u]; i; i = nxt[i]){
		int v = to[i];
		if (v == pr) continue;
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
struct mat {
	int r, c;
	int a[M][M];
};
mat MAT(int R = 0, int C = 0){mat res; res.r = R, res.c = C; rep(i, 0, 4) rep(j, 0, 4) res.a[i][j] =-INF; return res;}
mat operator * (const mat & x, const mat & y){
	mat res = MAT(x.r, y.c);
	rep(k, 0, x.c - 1) rep(i, 0, x.r - 1){
		int v = x.a[i][k];
		if (v !=-INF) rep(j, 0, y.c - 1) res.a[i][j] = max(res.a[i][j], v + y.a[k][j]);
	}
	return res;
}
// empty,0,1,00,11
const mat M1 = {
	5, 5,
	{{-INF,-INF, 0,-INF,-INF},
		{1,-INF,-INF,-INF,-INF},
		{-INF,-INF,-INF,-INF, 0},
		{-INF, 1,-INF,-INF,-INF},
		{-INF,-INF,-INF,-INF,0}
	}
}
, M0 = {
	5, 5,
	{{-INF, 0,-INF,-INF,-INF},
		{-INF,-INF,-INF, 0,-INF},
		{1,-INF,-INF,-INF,-INF},
		{-INF,-INF,-INF, 0,-INF},
		{-INF,-INF, 1,-INF,-INF}
	}
}
, I = {
	5, 5,
	{{0,-INF,-INF,-INF,-INF},
		{-INF, 0,-INF,-INF,-INF},
		{-INF,-INF, 0,-INF,-INF},
		{-INF,-INF,-INF, 0,-INF},
		{-INF,-INF,-INF,-INF, 0}
	}
}
, F0 = {
	1, 5,
	{{0,-INF,-INF,-INF,-INF},
		{-INF,-INF,-INF,-INF,-INF},
		{-INF,-INF,-INF,-INF,-INF},
		{-INF,-INF,-INF,-INF,-INF},
		{-INF,-INF,-INF,-INF,-INF}
	}
};
struct node {
	mat m, revm;
	int lson, rson;
} t[N<<2];
#define ls(x) (t[x].lson)
#define rs(x) (t[x].rson)
int rt[N], ct;
inline void up(int p){
	t[p].m = t[ls(p)].m * t[rs(p)].m;
	t[p].revm = t[rs(p)].revm * t[ls(p)].revm;
}
inline void build(int & p, int pl, int pr){
	p = ++ct;
	if (pl == pr){
		t[p].m = t[p].revm = val[nod[pl]] ? M1 : M0;
		return;
	}
	int mid = (pl + pr) >> 1;
	build(ls(p), pl, mid);
	build(rs(p), mid + 1, pr);
	up(p);
}
inline void upd(int p, int pl, int pr, int x, int v){
	if (pl == pr){
		t[p].m = t[p].revm = v ? M1 : M0;
		return;
	}
	int mid = (pl + pr) >> 1;
	if (x <= mid) upd(ls(p), pl, mid, x, v);
	else upd(rs(p), mid + 1, pr, x, v);
	up(p);
}
inline node merge(const node & l, const node & r){
	return {l.m * r.m, r.revm * l.revm, 0, 0};
}
inline node query(int p, int pl, int pr, int l, int r){
	if (l <= pl && pr <= r) return t[p];
	node res = {I, I, 0, 0};
	int mid = (pl + pr) >> 1;
	if (l <= mid) res = merge(res, query(ls(p), pl, mid, l, r));
	if (r > mid) res = merge(res, query(rs(p), mid + 1, pr, l, r));
	return res;
}
int qy(int u, int v){
	node lres = {I, I, 0, 0}, rres = {I, I, 0, 0};
	while (top[u] != top[v]){
		if (dep[top[u]] > dep[top[v]]){
			lres = merge(query(rt[top[u]], dfn[top[u]], dfn[bot[u]], dfn[top[u]], dfn[u]), lres);
			u = fa[top[u]];
		}
		else {
			rres = merge(query(rt[top[v]], dfn[top[v]], dfn[bot[v]], dfn[top[v]], dfn[v]), rres);
			v = fa[top[v]];
		}
	}
	if (dep[u] > dep[v]) lres = merge(query(rt[top[u]], dfn[top[u]], dfn[bot[u]], dfn[v], dfn[u]), lres);
	else rres = merge(query(rt[top[v]], dfn[top[v]], dfn[bot[v]], dfn[u], dfn[v]), rres);
	mat res = F0 * lres.revm * rres.m;
	int ans = 0;
	rep(i, 0, 4) ans = max(ans, res.a[0][i]);
	return ans;
}
int main(){
	ios::sync_with_stdio(false);
	cin.tie(nullptr); cout.tie(nullptr);
	cin >> n >> q;
	rep(i, 1, n) cin >> val[i];
	rep(i, 2, n){
		int u, v;
		cin >> u >> v;
		addedge(u, v);
		addedge(v, u);
	}
	dfs1(1, 0);
	dfs2(1, 1);
	rep(u, 1, n) if (u == top[u]) build(rt[u], dfn[u], dfn[bot[u]]);
	while (q--){
		int op, u, v;
		cin >> op;
		if (op == 1){
			cin >> u;
			upd(rt[top[u]], dfn[top[u]], dfn[bot[u]], dfn[u], val[u] ^= 1);
		}
		else {
			cin >> u >> v;
			cout << qy(u, v) <<  '\n';
		}
	}
	return 0;
}
```
