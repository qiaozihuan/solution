# [P5478 [BJOI2015] 骑士的旅行](https://www.luogu.com.cn/problem/P5478)
## 题意
给定一棵 $n$ 个点的树，节点上有总共 $m$ 个值，需要完成 $q$ 次操作。
- 操作 1：询问 $u$ 到 $v$ 路径上的前 $k$ 大值。  
如果没有值，输出 $-1$；如果不足 $k$ 个，从大到小输出所有的值；否则从大到小输出这些值。
- 操作 2：将第 $x$ 个值所在节点修改为 $y$。
- 操作 3：将第 $x$ 个值修改为 $y$。
## 求解  
由于是路径询问，考虑树链剖分改到序列上。

注意到数据范围中关键的一点：$k \le 20$。  
考虑使用线段树维护区间前 $k$ 大值，合并的时候归并两个儿子，比普通线段树多一个 $O(k)$ 系数。  
每一个节点开一个 multiset 记录点上的值（手写平衡树也行但是我懒），修改和初始化直接取节点上前 $k$ 大值暴力重构线段树叶子节点就行。

具体细节可以参照代码。

### 复杂度分析
读入 $O(n+m+q)$。  
树剖 $O(n)$。  
初始化 multiset $O(m\log m)$。  
初始化线段树 $O(nk)$。  
查询 $O(k\log^2n+k)$。  
修改 $O(\log m+k\log n)$。

都在可接受范围内。

空间 $O(n+m+q+kn)$。
## 代码
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define rep(a,b,c) for(int a=(b);a<=(c);++a)
#define per(a,b,c) for(int a=(b);a>=(c);--a)
const int N = 4e4 + 5, K = 21;
int n, m, q, k;
int head[N], nxt[N << 1], to[N << 1], cnte;
inline void addedge(int u, int v){
	nxt[++cnte] = head[u];
	to[cnte] = v;
	head[u] = cnte;
}
int val[N], pos[N];
multiset<int> s[N];
int fa[N], sz[N], dep[N], hson[N];
int top[N], dfn[N], nod[N], cnt;
void dfs1(int u, int pr){
	fa[u] = pr;
	sz[u] = 1;
	dep[u] = dep[pr] + 1;
	for (int i = head[u]; i; i = nxt[i]){
		int v = to[i];
		if (v == pr) continue;
		dfs1(v, u);
		sz[u] += sz[v];
		if (!hson[u] || sz[hson[u]] < sz[v]) hson[u] = v;
	}
}
void dfs2(int u, int tp){
	top[u] = tp;
	dfn[u] = ++cnt;
	nod[cnt] = u;
	if (!hson[u]) return;
	dfs2(hson[u], tp);
	for (int i = head[u]; i; i = nxt[i]){
		int v = to[i];
		if (v != fa[u] && v != hson[u]) dfs2(v, v);
	}
}
struct node {
	int siz;
	int kn[K];
} t[N<<2];
const node emptynode = {0, {0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0}};
#define ls(x) (x<<1)
#define rs(x) (x<<1|1)
inline node merge(const node & x, const node & y){
	node res;
	res.siz = min(x.siz + y.siz, k);
	int l = 0, r = 0, p = 0;
	while (p < res.siz) res.kn[p++] = l < x.siz && (r == y.siz || x.kn[l] >= y.kn[r]) ? x.kn[l++] : y.kn[r++];
	return res;
}
inline void reset(int p, int u){
	t[p].siz = min(k, (int)s[u].size());
	auto it = s[u].end();
	int ptr = 0;
	while (ptr != t[p].siz) t[p].kn[ptr++] =*--it;
}
inline void up(int p){
	t[p] = merge(t[ls(p)], t[rs(p)]);
}
inline void build(int p, int pl, int pr){
	if (pl == pr){
		reset(p, nod[pl]);
		return;
	}
	int mid = (pl + pr) >> 1;
	build(ls(p), pl, mid);
	build(rs(p), mid + 1, pr);
	up(p);
}
inline void upd(int p, int pl, int pr, int x){
	if (pl == pr){
		reset(p, nod[pl]);
		return;
	}
	int mid = (pl + pr) >> 1;
	if (x <= mid) upd(ls(p), pl, mid, x);
	else upd(rs(p), mid + 1, pr, x);
	up(p);
}
inline node query(int p, int pl, int pr, int l, int r){
	if (l <= pl && pr <= r) return t[p];
	node res = emptynode;
	int mid = (pl + pr) >> 1;
	if (l <= mid) res = merge(res, query(ls(p), pl, mid, l, r));
	if (r > mid) res = merge(res, query(rs(p), mid + 1, pr, l, r));
	return res;
}
node qy(int u, int v){
	node res = emptynode;
	while (top[u] != top[v]){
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
	cin.tie(nullptr); cout.tie(nullptr);
	cin >> n;
	rep(i, 2, n){
		int u, v;
		cin >> u >> v;
		addedge(u, v);
		addedge(v, u);
	}
	dfs1(1, 0);
	dfs2(1, 1);
	cin >> m;
	rep(i, 1, m){
		int v, u;
		cin >> v >> u;
		val[i] = v;
		pos[i] = u;
		s[u].insert(v);
	}
	cin>>q>>k;
	build(1, 1, n);
	while (q--){
		int op, x, y;
		cin >> op >> x >> y;
		if (op == 1){
			node res = qy(x, y);
			if (res.siz) rep(i, 0, res.siz - 1) cout << res.kn[i] <<  ' ';
			else cout <<-1;
			cout <<  '\n';
		}
		else if (op == 2){
			int u = pos[x];
			s[u].erase(s[u].find(val[x]));
			upd(1, 1, n, dfn[u]);
			s[y].insert(val[x]);	
			upd(1, 1, n, dfn[y]);
			pos[x] = y;
		}
		else if (op == 3){
			int u = pos[x];
			s[u].erase(s[u].find(val[x]));
			s[u].insert(val[x] = y);
			upd(1, 1, n, dfn[u]);
		}
	}
	return 0;
}
```
加一点卡常和小优化跑到了最优解 rk1。  
[rk1 Record](https://www.luogu.com.cn/record/281962467)。
