# [P10659 BZOJ3159 决战](https://www.luogu.com.cn/problem/P10659)
## 题意
给定一棵 $n$ 个点，以 $r$ 为根的带编号树。  
每个节点有点权，初始都为 $0$。  
有 $m$ 次操作，分别为：  
1. 路径加。  
2. 求路径和。
3. 求路径最大值。
4. 求路径最小值。
5. 路径翻转（保证端点之间存在祖先后代关系）。

##### 数据范围：$1 \le n,m \le 50000,1 \le w \le 1000$。
其中 $w$ 为路径加的值。
## Solution
##### 前置知识：树链剖分、FHQ-Treap。

先关注操作。

前四个操作显然很一般，树剖套 DS 维护就行了。

不一般的是操作五：路径翻转。

如果你会[文艺平衡树](https://www.luogu.com.cn/problem/P3391)，容易想到使用平衡树维护区间翻转。  
但是如果放到路径上应该如何处理？

关注到端点之间存在祖先后代关系，所以在树剖向上跳的过程中的区间是不交且端点 dfs 序递减的。

所以可以按树剖的 dfs 序建 FHQ-Treap，并在分裂和合并的时候维护其他四个操作。

翻转时就可以把路径上的节点全部分裂出来，组成一棵新的 FHQ-Treap。

然后只需要把这个新的 FHQ-Treap 整体翻转，再塞回去就可以了~~听起来是不是很简单~~。

#### 复杂度
时间：树剖一个 $O(\log n)$，平衡树再加一个 $O(\log n)$，预处理 $O(n\log n)$（单调栈建树可以做到 $O(n)$），总复杂度 $O(n\log n+m\log^2n)$。  
空间：$O(n+m)$。
## 代码
这里给出路径翻转的代码。
```cpp
int stk[N], st;
void updinv(int u, int v){
	int root = 0;
	int L, R, p;
	st = 0;
	while (top[u] != top[v]){
		if (dep[top[u]] < dep[top[v]]) swap(u, v);
		stk[++st] = u;
		split(rt, dfn[u], L, R);
		split(L, dfn[top[u]] - 1, L, p);
		rt = merge(L, R);
		root = merge(p, root);
		u = fa[top[u]];
	}
	if (dep[u] < dep[v]) swap(u, v);
	split(rt, dfn[u], L, R);
	split(L, dfn[v] - 1, L, p);
	rt = merge(L, R);
	root = merge(p, root);
	t[root].tag ^= 1;
	split(rt, dfn[v] - 1, L, R);
	split(root, dfn[u] - dfn[v] + 1, p, root);
	rt = merge(merge(L, p), R);
	per(i, st, 1){
		int u = stk[i];
		split(rt, dfn[top[u]] - 1, L, R);
		split(root, dfn[u] - dfn[top[u]] + 1, p, root);
		rt = merge(merge(L, p), R);
	}
}
```
`split(rt,x,L,R)` 表示将以 `rt` 为根的子树按排名 `x` 分裂为 `L` 和 `R` 两棵新树，其中 `L` 内是排名小于等于 `x` 的点。  
`merge` 表示合并以 `L` 和以 `R` 为根的两棵子树，返回合并后的根。

先看第一部分：
```cpp
  while (top[u] != top[v]){
		if (dep[top[u]] < dep[top[v]]) swap(u, v);
		stk[++st] = u;
		split(rt, dfn[u], L, R);
		split(L, dfn[top[u]] - 1, L, p);
		rt = merge(L, R);
		root = merge(p, root);
		u = fa[top[u]];
	}
	if (dep[u] < dep[v]) swap(u, v);
	split(rt, dfn[u], L, R);
	split(L, dfn[v] - 1, L, p);
	rt = merge(L, R);
	root = merge(p, root);
```
在向上跳的同时将路径上的节点分裂了出来。  
因为在向上跳的过程中重链上区间的 dfn 是递减的，所以需要把新的区间接到新 FHQ-Treap 的左边，以保证得到的 FHQ-Treap 按 dfn 序仍为升序。

然后将新树翻转：
```cpp
	t[root].tag ^= 1;
```

再把区间拼回去：
```cpp
	split(rt, dfn[v] - 1, L, R);
	split(root, dfn[u] - dfn[v] + 1, p, root);
	rt = merge(merge(L, p), R);
	per(i, st, 1){
		int u = stk[i];
		split(rt, dfn[top[u]] - 1, L, R);
		split(root, dfn[u] - dfn[top[u]] + 1, p, root);
		rt = merge(merge(L, p), R);
	}
```
需要逆序拼接，因为在把原 FHQ-Treap 按区间左端点分裂的时候需要满足左端点左边的区间都已经被加入，否则排名会出问题。  
因为需要逆序拼接，使用了栈储存跳的时候经过的节点。祖先所在的重链特殊处理。

完整代码：
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define rep(a,b,c) for(int a=(b);a<=(c);a++)
#define per(a,b,c) for(int a=(b);a>=(c);a--)
mt19937 rd(time(0));
const int N = 5e4 + 5, INF = 0x3f3f3f3f;
int n, m, RT;
struct node {
	int lson, rson;
	int pri;
	int sz, tag;
	int val;
	ll sum;
	int mx, mn, tg;
} t[N];
int rt, cnt;
#define ls(x) (t[x].lson)
#define rs(x) (t[x].rson)
inline int newnode(){
	t[++cnt] = {0, 0, rd(), 1, 0, 0, 0, 0, 0, 0};
	return cnt;
}
inline void add(int p, int d){
	t[p].val += d;
	t[p].sum += t[p].sz * d;
	t[p].mx += d;
	t[p].mn += d;
	t[p].tg += d;
}
inline void down(int p){
	if (t[p].tag){
		t[p].tag = 0;
		if (ls(p)) t[ls(p)].tag ^= 1;
		if (rs(p)) t[rs(p)].tag ^= 1;
		swap(ls(p), rs(p));
	}
	if (t[p].tg){
		if (ls(p)) add(ls(p), t[p].tg);
		if (rs(p)) add(rs(p), t[p].tg);
		t[p].tg = 0;
	}
}
inline void up(int p){
	t[p].sz = t[ls(p)].sz + t[rs(p)].sz + 1;
	t[p].sum = t[p].val + ((ls(p)) ? t[ls(p)].sum : 0) + ((rs(p)) ? t[rs(p)].sum : 0);
	t[p].mx = max({t[p].val, ((ls(p)) ? t[ls(p)].mx :-INF), ((rs(p)) ? t[rs(p)].mx :-INF)});
	t[p].mn = min({t[p].val, ((ls(p)) ? t[ls(p)].mn : INF), ((rs(p)) ? t[rs(p)].mn : INF)});
}
inline void split(int p, int x, int & l, int & r){
	if (!p){l = r = 0; return;}
	down(p);
	if (x <= t[ls(p)].sz){
		r = p;
		split(ls(p), x, l, ls(p));
	}
	else {
		l = p;
		split(rs(p), x - t[ls(p)].sz - 1, rs(p), r);
	}
	up(p);
}
inline int merge(int l, int r){
	if (!l || !r) return l + r;
	if (t[l].pri > t[r].pri){
		down(l);
		rs(l) = merge(rs(l), r);
		up(l);
		return l;
	}
	else {
		down(r);
		ls(r) = merge(l, ls(r));
		up(r);
		return r;
	}
}
int head[N], nxt[N << 1], to[N << 1], cnte;
inline void addedge(int u, int v){
	nxt[++cnte] = head[u];
	to[cnte] = v;
	head[u] = cnte;
}
int fa[N], sz[N], dep[N], hson[N];
int top[N], dfn[N], nod[N], ct;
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
	rt = merge(rt, newnode());
	top[u] = tp;
	dfn[u] = ++ct;
	nod[ct] = u;
	if (!hson[u]) return;
	dfs2(hson[u], tp);
	for (int i = head[u]; i; i = nxt[i]){
		int v = to[i];
		if (v != fa[u] && v != hson[u]) dfs2(v, v);
	}
}
inline void add(int l, int r, int d){
	int L, R, p;
	split(rt, r, L, R);
	split(L, l - 1, L, p);
	add(p, d);
	rt = merge(merge(L, p), R);
}
void updadd(int u, int v, int d){
	while (top[u] != top[v]){
		if (dep[top[u]] < dep[top[v]]) swap(u, v);
		add(dfn[top[u]], dfn[u], d);
		u = fa[top[u]];
	}
	if (dep[u] < dep[v]) swap(u, v);
	add(dfn[v], dfn[u], d);
}
inline ll qsum(int l, int r){
	int L, R, p;
	split(rt, r, L, R);
	split(L, l - 1, L, p);
	ll res = t[p].sum;
	rt = merge(merge(L, p), R);
	return res;
}
ll qysum(int u, int v){
	ll ans = 0;
	while (top[u] != top[v]){
		if (dep[top[u]] < dep[top[v]]) swap(u, v);
		ans += qsum(dfn[top[u]], dfn[u]);
		u = fa[top[u]];
	}
	if (dep[u] < dep[v]) swap(u, v);
	return ans + qsum(dfn[v], dfn[u]);
}
inline int qmx(int l, int r){
	int L, R, p;
	split(rt, r, L, R);
	split(L, l - 1, L, p);
	int res = t[p].mx;
	rt = merge(merge(L, p), R);
	return res;
}
int qymx(int u, int v){
	int res =-INF;
	while (top[u] != top[v]){
		if (dep[top[u]] < dep[top[v]]) swap(u, v);
		res = max(res, qmx(dfn[top[u]], dfn[u]));
		u = fa[top[u]];
	}
	if (dep[u] < dep[v]) swap(u, v);
	return max(res, qmx(dfn[v], dfn[u]));
}
inline int qmn(int l, int r){
	int L, R, p;
	split(rt, r, L, R);
	split(L, l - 1, L, p);
	int res = t[p].mn;
	rt = merge(merge(L, p), R);
	return res;
}
int qymn(int u, int v){
	int res = INF;
	while (top[u] != top[v]){
		if (dep[top[u]] < dep[top[v]]) swap(u, v);
		res = min(res, qmn(dfn[top[u]], dfn[u]));
		u = fa[top[u]];
	}
	if (dep[u] < dep[v]) swap(u, v);
	return min(res, qmn(dfn[v], dfn[u]));
}
int stk[N], st;
void updinv(int u, int v){
	int root = 0;
	int L, R, p;
	st = 0;
	while (top[u] != top[v]){
		if (dep[top[u]] < dep[top[v]]) swap(u, v);
		stk[++st] = u;
		split(rt, dfn[u], L, R);
		split(L, dfn[top[u]] - 1, L, p);
		rt = merge(L, R);
		root = merge(p, root);
		u = fa[top[u]];
	}
	if (dep[u] < dep[v]) swap(u, v);
	split(rt, dfn[u], L, R);
	split(L, dfn[v] - 1, L, p);
	rt = merge(L, R);
	root = merge(p, root);
	t[root].tag ^= 1;
	split(rt, dfn[v] - 1, L, R);
	split(root, dfn[u] - dfn[v] + 1, p, root);
	rt = merge(merge(L, p), R);
	per(i, st, 1){
		int u = stk[i];
		split(rt, dfn[top[u]] - 1, L, R);
		split(root, dfn[u] - dfn[top[u]] + 1, p, root);
		rt = merge(merge(L, p), R);
	}
}
int main(){
	ios::sync_with_stdio(false);
	cin.tie(nullptr); cout.tie(nullptr);
	cin >> n >> m >> RT;
	t[0].mx =-INF, t[0].mn = INF;
	rep(i, 2, n){
		int u, v;
		cin >> u >> v;
		addedge(u, v);
		addedge(v, u);
	}
	dfs1(RT, 0);
	dfs2(RT, RT);
	while (m--){
		string op;
		int u, v, x;
		cin >> op >> u >> v;
		if (op ==  "Increase") cin >> x, updadd(u, v, x);
		else if (op ==  "Sum") cout << qysum(u, v) <<  '\n';
		else if (op ==  "Major") cout << qymx(u, v) <<  '\n';
		else if (op ==  "Minor") cout << qymn(u, v) <<  '\n';
		else if (op ==  "Invert") updinv(u, v);
	}
	return 0;
}
```
码量稍大，但是难打的也就 FHQ-Treap 和路径翻转，其他都比较无脑。
