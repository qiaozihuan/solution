## [P3950 部落冲突](https://www.luogu.com.cn/problem/P3950)题解

## 前言
看着线段树就找到了这题（~~结果一眼想用平衡树~~）。

## 题意简述
给定一棵树，需要维护 $m$ 个操作，操作分为三类：
1. `C p q`：断开节点 $p$ 与 $q$ 之间的边。
2. `U x`：恢复第 $x$ 次操作 1 所切断的那条边。
3. `Q p q`：询问 $p$ 与 $q$ 是否联通。

## 解法
我们知道这种带切边与连边的树上问题必然可用 LCT 解决，我们又知道 LCT 需用 Splay 解决，~~可我只会 FHQ 啊~~，那怎么办呢？

### FHQ 维护树上的链
直接大胆在 FHQ 上大写暴力，对于维护的每条实/虚链直接暴力去跳即可（为了观赏方便我写成了极像 LCT 的代码）。同时由于虚实链间会变化（需要打懒标记），这也就是本题中 FHQ 能和 Splay 一样做出此题的原因。

于是就有下面的代码：
::::error[80pts TLE 代码]
```
#include <bits/stdc++.h>
#define rep(i, a, b) for (int i = (a); i <= (b); i++)
#define lop(i, a, b) for (int i = (a); i < (b); i++)
#define dwn(i, a, b) for (int i = (a); i >= (b); i--)
#define mp(a, b) make_pair(a, b)
#define pr pair<int, int>
#define fir first
#define sec second
#define pb push_back
#define iosfst ios::sync_with_stdio(false);cin.tie(0), cout.tie(0)
using namespace std;
const int N = 3e5 + 10;
bool fx[N];
int n, m, top;
vector<pr> war;
struct FHQ_Treap{
	int lsn, rsn, pri, tag, fa, uni;
} tr[N];
void updateroot(int p) {
	if (tr[p].lsn) tr[tr[p].lsn].fa = p;
	if (tr[p].rsn) tr[tr[p].rsn].fa = p; 
	return;
}
bool isroot(int p) { return (tr[tr[p].fa].lsn != p && tr[tr[p].fa].rsn != p) || !tr[p].fa; }
void reverse(int p) {
	swap(tr[p].lsn, tr[p].rsn);
	tr[p].tag ^= 1;
	return;
}
void pushdown(int p) {
	if (!tr[p].tag) return;
	swap(tr[p].lsn, tr[p].rsn);
	tr[tr[p].lsn].tag ^= 1, tr[tr[p].rsn].tag ^= 1;
	tr[p].tag = 0;
	return; 
}
int merge(int L, int R) {
	if (L == 0 || R == 0) return L + R;
	if (tr[L].pri < tr[R].pri) {
		pushdown(L);
		tr[L].rsn = merge(tr[L].rsn, R);
		updateroot(L);
		return L;
	}
	else {
		pushdown(R);
		tr[R].lsn = merge(L, tr[R].lsn);
		updateroot(R);
		return R;
	}
}
void split(int p, int &L, int &R){
	if(!top) return pushdown(p), L = p, R = tr[p].rsn, tr[p].rsn = 0, updateroot(p), void();
	bool d = fx[top--];
	d ^= tr[p].tag, pushdown(p);
	if(d) R = p, split(tr[p].lsn, L, tr[p].lsn);
	else L = p,split(tr[p].rsn, tr[p].rsn, R);
	updateroot(p);
	return;
}
int findroot(int p) {
	top = 0;
	while (!isroot(p)) fx[++top] = (tr[tr[p].fa].lsn == p), p = tr[p].fa;
	return p;
}
int findminn(int p) {
	p = findroot(p), pushdown(p);
	while(tr[p].lsn) p = tr[p].lsn, pushdown(p);
	return p;
}
int access(int p) {
	int lst = 0;
	while(p) {
		int L, R;
		split(findroot(p), L, R);
		tr[findminn(lst)].uni = 0;
		lst = merge(L, lst);
		tr[findminn(R)].uni = p;
		p = tr[findminn(lst)].uni;
	}
	return lst;
}
int root(int p) { return findminn(access(p)); }
void changeroot(int p) { tr[access(p)].tag ^= 1; }
void link(int x, int y) { changeroot(x), tr[x].uni = y; }
void cut(int x, int y) { changeroot(x), access(y), access(x), tr[y].uni = 0; }
signed main() {
	iosfst;
    srand(time(0));
	cin >> n >> m;
	lop (i, 1, n) {
		int u, v; cin >> u >> v;
		link(u, v);
	}
	while (m--) {
		char op; cin >> op;
		if (op == 'Q') {
			int x, y; cin >> x >> y;
			cout << (root(x) == root(y) ? "Yes" : "No") << '\n';
		}
		else if (op == 'C') {
			int x, y; cin >> x >> y;
			war.pb(mp(x, y));
			cut(x, y);
		}
		else {
			int x; cin >> x;
			pr y = war[x - 1];
			link(y.fir, y.sec);
		}
	}
	return 0;
}

```
::::
那为什么 TLE 了呢？

我们审视一下说明/提示部分：
> 对于 $30\%$ 的数据，$n, m\leq 6\times10^3$。
> 
> 对于另 $30\%$ 的数据，保证部落之间的地理关系是一条链，且 $i$ 与 $i + 1$ 之间有一条道路。
> 
> 对于另 $30\%$ 的数据，$n, m\leq 10^5$。
> 
> 对于 $100\%$ 的数据，$1\leq n, m\leq 3\times10^5$。

可以看到有成链的数据，这对于 FHQ 的链式维护的时间复杂度显然是致命的，会退化成 $O(n^2)$。 

### 修正
我们将成链数据单独拿出使用线段树优化。

对于判断每两个点是否联通，我们只需要统计两个点之间是否有被删除的边即可。

因此我们需要维护的**是边而非点**，于是我们以每条边的右端点在链中的位置 $f_i$ 为该条边的编号

然后卡下常就可以通过本题啦！！！

::::success[AC Code]
```
#include <bits/stdc++.h>
#define rep(i, a, b) for (int i = (a); i <= (b); i++)
#define lop(i, a, b) for (int i = (a); i < (b); i++)
#define dwn(i, a, b) for (int i = (a); i >= (b); i--)
#define mp(a, b) make_pair(a, b)
#define pr pair<int, int>
#define fir first
#define sec second
#define pb push_back
#define iosfst ios::sync_with_stdio(false);cin.tie(0), cout.tie(0)
using namespace std;
const int N = 3e5 + 10;
bool fx[N];
int n, m, top, f[N], cnt[N], tt[N << 2], in[N];
vector<pr> war;
vector<int> G[N];
struct FHQ_Treap{
	int lsn, rsn, pri, tag, fa, uni;
} tr[N];
inline void updateroot(int p) {
	if (tr[p].lsn) tr[tr[p].lsn].fa = p;
	if (tr[p].rsn) tr[tr[p].rsn].fa = p; 
	return;
}
inline bool isroot(int p) { return (tr[tr[p].fa].lsn != p && tr[tr[p].fa].rsn != p) || !tr[p].fa; }
inline void reverse(int p) {
	swap(tr[p].lsn, tr[p].rsn);
	tr[p].tag ^= 1;
	return;
}
inline void pushdown(int p) {
	if (!tr[p].tag) return;
	swap(tr[p].lsn, tr[p].rsn);
	tr[tr[p].lsn].tag ^= 1, tr[tr[p].rsn].tag ^= 1;
	tr[p].tag = 0;
	return; 
}
inline int merge(int L, int R) {
	if (L == 0 || R == 0) return L + R;
	if (tr[L].pri < tr[R].pri) {
		pushdown(L);
		tr[L].rsn = merge(tr[L].rsn, R);
		updateroot(L);
		return L;
	}
	else {
		pushdown(R);
		tr[R].lsn = merge(L, tr[R].lsn);
		updateroot(R);
		return R;
	}
}
inline void split(int p, int &L, int &R){
	if(!top) return pushdown(p), L = p, R = tr[p].rsn, tr[p].rsn = 0, updateroot(p), void();
	bool d = fx[top--];
	d ^= tr[p].tag, pushdown(p);
	if(d) R = p, split(tr[p].lsn, L, tr[p].lsn);
	else L = p,split(tr[p].rsn, tr[p].rsn, R);
	updateroot(p);
	return;
}
inline int findroot(int p) {
	top = 0;
	while (!isroot(p)) fx[++top] = (tr[tr[p].fa].lsn == p), p = tr[p].fa;
	return p;
}
inline int findminn(int p) {
	p = findroot(p), pushdown(p);
	while(tr[p].lsn) p = tr[p].lsn, pushdown(p);
	return p;
}
inline int access(int p) {
	int lst = 0;
	while(p) {
		int L, R;
		split(findroot(p), L, R);
		tr[findminn(lst)].uni = 0;
		lst = merge(L, lst);
		tr[findminn(R)].uni = p;
		p = tr[findminn(lst)].uni;
	}
	return lst;
}
inline int root(int p) { return findminn(access(p)); }
inline void changeroot(int p) { tr[access(p)].tag ^= 1; }
inline void link(int x, int y) { changeroot(x), tr[x].uni = y; }
inline void cut(int x, int y) { changeroot(x), access(y), access(x), tr[y].uni = 0; }
inline void dfs(int s, int fa, int dep) {
	f[s] = dep;
	lop (i, 0, G[s].size()) {
		int to = G[s][i];
		if (to == fa) continue;
		dfs(to, s, dep + 1);	
	}
	return;
}
inline void pushup(int p) {
	tt[p] = (tt[p << 1] | tt[p << 1 | 1]); 
	return;
}
inline void update(int p, int l, int r, int x, int k) {
	if (l == r) {
		tt[p] = k;
		return;
	}
	int mid = l + r >> 1;
	if (x <= mid) update(p << 1, l, mid, x, k);
	if (x > mid) update(p << 1 | 1, mid + 1, r, x, k);
	pushup(p);
	return;
}
inline int query(int p, int l, int r, int s, int t) {
	if (s <= l && r <= t) return tt[p];
	int mid = l + r >> 1, res = 0;
	if (s <= mid) res += query(p << 1, l, mid, s, t);
	if (t > mid) res += query(p << 1 | 1, mid + 1, r, s, t);
	return res;
}
inline void solve() {
	int s;
	rep (i, 1, n) if (in[i] == 1) { s = i; break; }
	dfs(s, 0, 1);
	while (m--) {
		char op; cin >> op;
		if (op == 'Q') {
			int x, y; cin >> x >> y;
			x = f[x], y = f[y];
			if (x > y) swap(x, y);
			int cnt = query(1, 1, n, x + 1, y);
			if (cnt > 0) cout << "No\n";
			else cout << "Yes\n";
		}
		else if (op == 'C') {
			int x, y; cin >> x >> y;
			x = f[x], y = f[y];
			if (x > y) swap(x, y);
			war.pb(mp(x, y));
			update(1, 1, n, y, 1);
		}
		else {
			int x; cin >> x;
			pr y = war[x - 1];
			update(1, 1, n, y.sec, 0);
		}
	}
	return;
}
signed main() {
	iosfst;
	cin >> n >> m;
	lop (i, 1, n) {
		int u, v; cin >> u >> v;
		in[u]++, in[v]++;
		G[u].pb(v), G[v].pb(u);
		link(u, v);
	}
	rep (i, 1, n) cnt[in[i]]++;
	if (cnt[1] == 2 && cnt[2] == n - 2) {
		solve();
		return 0;
	}
	while (m--) {
		char op; cin >> op;
		if (op == 'Q') {
			int x, y; cin >> x >> y;
			cout << (root(x) == root(y) ? "Yes" : "No") << '\n';
		}
		else if (op == 'C') {
			int x, y; cin >> x >> y;
			war.pb(mp(x, y));
			cut(x, y);
		}
		else {
			int x; cin >> x;
			pr y = war[x - 1];
			link(y.fir, y.sec);
		}
	}
	return 0;
}

```
