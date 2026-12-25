# [P4679 [ZJOI2011] 道馆之战](https://www.luogu.com.cn/problem/P4679)
怎么题解区都是线段树维护一堆信息，感觉不是很好想，提供一个矩阵加速状态机 DP 做法。
## 题意
给定一棵 $n$ 个点的树，每个节点分为 A、B 两个区域。  
每个区域为冰块（`.`）或障碍物（`#`），障碍物不可以走。  
沿着边行走的时候不能更换区域。

$m$ 次操作，分为两种类型。
- 类型 1：修改点 $u$ 的两个区域。
- 类型 2：从 $u$ 走到 $v$，询问可以经过的最大冰块区域数量（只能经过路径上的点）。

数据范围：$1\le n \le 5 \times 10^4$，$1\le m \le 10^5$。
## 求解
先考虑序列上怎么做。  
不妨考虑 DP。  
设 $f_{u,A/B}$ 为处于节点 $u$ 的 $A/B$ 区域时，经过的冰块数量的最大值。  
令 $g_u$ 为走到 $u$ 时的答案。

从 $u$ 走到 $v$ 时，显然转移与节点的区域情况有关。  
开始分讨。

1. 当 $v$ 为 `..` 时：  
有 $f_{v,A}=\max\{-\infty,f_{u,A}+1,f_{u,B}+2\}$，$f_{v,B}=\max\{-\infty,f_{u,A}+2,f_{u,B}+1\}$，$g_v=\max\{-\infty,f_{v,A},f_{v,B},g_{u}\}$。  
解释：走到 $(v,A)$ 有 $(u,A) \rightarrow (v,A)$，$(u,B) \rightarrow (v,B) \rightarrow (v,A)$ 两种方式，对应 $f_{v,A}$ 的两个转移。  
$f_{v,B}$ 同理。  
用 $f_{v,A}$ 与 $f_{v,B}$ 更新 $g_u$ 得到 $g_v$。  
2. 当 $v$ 为 `.#` 时：  
有 $f_{v,A}=\max\{-\infty,f_{u,A}+1\}$，$f_{v,B}=-\infty$，$g_v=\max\{-\infty,f_{v,A},g_u\}$。  
解释：走到 $(v,A)$ 只能 $(u,A) \rightarrow (v,A)$。  
$(v,B)$ 走不了。  
用 $f_{v,A}$ 更新 $g_u$ 得到 $g_v$。
3. 当 $v$ 为 `#.` 时：  
有 $f_{v,A}=-\infty$，$f_{v,B}=\max\{-\infty,f_{u,B}+1\}$，$g_v=\max\{-\infty,f_{v,B},g_u\}$。  
解释：走到 $(v,B)$ 只能 $(u,B) \rightarrow (v,B)$。  
$(v,A)$ 走不了。  
用 $f_{v,B}$ 更新 $g_u$ 得到 $g_v$。
4. 当 $v$ 为 `##` 时：
有 $f_{v,A}=f_{v,B}=-\infty$，$g_v=g_u$。  
解释：都走不了。  
保留 $g_u$。

最终的 $g_v$ 就是答案。

发现转移方程都是 max-plus 的形式，而且只与上一个状态有关。  
考虑使用矩阵加速。

定义矩阵乘法为 max-plus 形式。

将状态用矩阵表示为 $\begin{bmatrix}f_{u,A}&f_{u,B}&g_u\end{bmatrix}$，那么上面四种情况的转移对应的矩阵分别为：  

1：$\begin{bmatrix}1&2&2\\2&1&2\\-\infty&-\infty&0\end{bmatrix}$

2：$\begin{bmatrix}1&-\infty&1\\-\infty&-\infty&-\infty\\-\infty&-\infty&0\end{bmatrix}$

3：$\begin{bmatrix}-\infty&-\infty&-\infty\\-\infty&1&1\\-\infty&-\infty&0\end{bmatrix}$

4：$\begin{bmatrix}-\infty&-\infty&-\infty\\-\infty&-\infty&-\infty\\-\infty&-\infty&0\end{bmatrix}$

初始的状态为 $\begin{bmatrix}0&0&0\end{bmatrix}$。

进行转移只要把路径上所有的转移矩阵全部乘一遍就行了，最后取所得矩阵 $M$ 的 $g_v$ 即可。

只需要对每一个节点维护一个矩阵，使用线段树维护区间从左到右的乘积 $mul1$ 和从右到左的 $mul2$ 即可。  
修改时，直接更新叶子节点的矩阵，然后更新祖先节点维护的乘积即可。  
查询时，根据查询的方向选择矩阵相乘得到总转移矩阵，再让初始矩阵与转移矩阵相乘即可得到最终的矩阵 $M$，答案就是 $M_{0,2}$。

放回树上，只需要使用树链剖分将路径转到序列上即可。  
需要注意查询时区间合并顺序问题，从 $u$ 走到 $\operatorname{lca}(u,v)$ 过程中 dfn 减小，需要从右往左乘，再走到 $v$ 的过程中 dfn 增大，需要从左往右乘。

### 复杂度分析
时间：  
树剖预处理 $O(n)$，线段树建树 $O(na^3)$，修改 $O(a^3\log n)$，查询 $O(a^3 \log^2 n)$。  
总复杂度 $O(a^3(n+C\log n+Q\log^2n))$，其中 $Q$ 为查询次数，$C$ 为修改次数。

空间：  
树剖相关 $O(n)$，线段树 $O(a^2n)$，修改 $O(1)$，查询 $O(a^2)$。  
总复杂度 $O(a^2(n+Q)+C)$。

其中 $a$ 为矩阵边长，值为 $3$。

## 代码
有一个小优化，由于只有单点修改和路径查询，可以对每一条重链单独开一棵线段树，需要使用动态开点线段树。对常数有一定优化。
```cpp
#include<bits/stdc++.h>
using namespace std;
#define rep(a,b,c) for(int a=(b);a<=(c);++a)
#define per(a,b,c) for(int a=(b);a>=(c);--a)
const int N = 5e4 + 5, INF = 0x3f3f3f3f;
int n, m;
int head[N], nxt[N << 1], to[N << 1], cnte;
inline void addedge(int u, int v){
	nxt[++cnte] = head[u];
	to[cnte] = v;
	head[u] = cnte;
}
char c[N][2];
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
	int a[3][3];
};
const mat I = {{{0,-INF,-INF}, {-INF, 0,-INF}, {-INF,-INF, 0}}},
E = {{{-INF,-INF,-INF}, {-INF,-INF,-INF}, {-INF,-INF,-INF}}};
mat operator * (const mat & x, const mat & y){
	mat res = E;
	rep(k, 0, 2) rep(i, 0, 2){
		int v = x.a[i][k];
		if (v !=-INF) rep(j, 0, 2) res.a[i][j] = max(res.a[i][j], v + y.a[k][j]);
	}
	return res;
}
const mat F[2][2] = {
	{
		{{{1, 2, 2}, {2, 1, 2}, {-INF,-INF, 0}}},
		{{{1,-INF, 1}, {-INF,-INF,-INF}, {-INF,-INF, 0}}}
	}
	,
	{
		{{{-INF,-INF,-INF}, {-INF, 1, 1}, {-INF,-INF, 0}}},
		{{{-INF,-INF,-INF}, {-INF,-INF,-INF}, {-INF,-INF, 0}}}
	}
};
struct node {
	mat mul1, mul2;
	int lson, rson;
} t[N<<2];
const node EN = {I, I, 0, 0};
int rt[N], ct;
#define ls(x) (t[x].lson)
#define rs(x) (t[x].rson)
inline int func(char ch){return ch ==  '#' ? 1 : 0;}
inline node Node(int l, int r){
	return {F[l][r], F[l][r], 0, 0};
}
inline node merge(node l, node r, int lson = 0, int rson = 0){
	return {l.mul1 * r.mul1, r.mul2 * l.mul2, lson, rson};
}
inline void build(int & p, int pl, int pr){
	p = ++ct;
	if (pl == pr){
		int u = nod[pl];
		t[p] = Node(func(c[u][0]), func(c[u][1]));
		return;
	}
	int mid = (pl + pr) >> 1;
	build(ls(p), pl, mid);
	build(rs(p), mid + 1, pr);
	t[p] = merge(t[ls(p)], t[rs(p)], ls(p), rs(p));
}
inline void upd(int p, int pl, int pr, int x, char l, char r){
	if (pl == pr){
		t[p] = Node(func(l), func(r));
		return;
	}
	int mid = (pl + pr) >> 1;
	if (x <= mid) upd(ls(p), pl, mid, x, l, r);
	else upd(rs(p), mid + 1, pr, x, l, r);
	t[p] = merge(t[ls(p)], t[rs(p)], ls(p), rs(p));
}
inline node query(int p, int pl, int pr, int l, int r){
	if (l <= pl && pr <= r) return t[p];
	node res = EN;
	int mid = (pl + pr) >> 1;
	if (l <= mid) res = merge(res, query(ls(p), pl, mid, l, r));
	if (r > mid) res = merge(res, query(rs(p), mid + 1, pr, l, r));
	return res;
}
int qy(int u, int v){
	mat f0 = {{{0, 0, 0}, {-INF,-INF,-INF}, {-INF,-INF,-INF}}};
	node ures = EN, vres = EN;
	while (top[u] != top[v]){
		if (dep[top[u]] > dep[top[v]]) ures = merge(query(rt[top[u]], dfn[top[u]], dfn[bot[u]], dfn[top[u]], dfn[u]), ures), u = fa[top[u]];
		else vres = merge(query(rt[top[v]], dfn[top[v]], dfn[bot[v]], dfn[top[v]], dfn[v]), vres), v = fa[top[v]];
	}
	if (dep[u] > dep[v]) ures = merge(query(rt[top[u]], dfn[top[u]], dfn[bot[u]], dfn[v], dfn[u]), ures);
	else vres = merge(query(rt[top[v]], dfn[top[v]], dfn[bot[v]], dfn[u], dfn[v]), vres);
	return(f0 * ures.mul2 * vres.mul1).a[0][2];
}
int main(){
	ios::sync_with_stdio(false);
	cin.tie(nullptr); cout.tie(nullptr);
	cin >> n >> m;
	rep(i, 2, n){
		int u, v;
		cin >> u >> v;
		addedge(u, v);
		addedge(v, u);
	}
	rep(i, 1, n) cin >> c[i][0] >> c[i][1];
	dfs1(1, 0);
	dfs2(1, 1);
	rep(u, 1, n) if (top[u] == u) build(rt[u], dfn[u], dfn[bot[u]]);
	while (m--){
		char op, l, r;
		int u, v;
		cin >> op;
		if (op ==  'C'){
			cin >> u >> l >> r;
			c[u][0] = l, c[u][1] = r;
			upd(rt[top[u]], dfn[top[u]], dfn[bot[u]], dfn[u], l, r);
		}
		else {
			cin >> u >> v;
			cout << qy(u, v) <<  '\n';
		}
	}
	return 0;
}
```
