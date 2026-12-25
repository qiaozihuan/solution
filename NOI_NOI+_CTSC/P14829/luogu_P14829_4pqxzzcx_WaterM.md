都说糖。场上效率太低导致的。
那么官解的做法是线段树上每个结点都是一个虚树，询问点也建到虚树里面去。然后 2log 变成 1log 也是套路的，建虚树用归并排序 + 单调栈。

这里讲另外一个思路。  
考虑扫描线，每次【点亮】树上 $a_i$ 的点。记 $a$ 中某个数目前出现最后一次的位置是 $p_i$，那么考虑更新答案，对于一个询问（因为是扫描线，只关心左端点了） $L,u$，考虑 $u$ 到根的路径上的每一个点是否可能成为答案。  
那一个简单的刻画是，在子树抠掉 $u$ 所在的那一块中，查询 $p$ 最大值是否 $\ge L$。

考虑重链剖分（链分治），对于一段重链，维护其轻子树内的信息。  
那每次扫描线加进来点，会更新 $p$；查询跳重链，可以看做：求一段前缀中，权值大于等于 $L$ 的最大编号。那直接对每个重链 CDQ 就是三个老哥的。

那对于跳重链的时候，重链底端的点，我是不能直接用轻子树信息的，因为这时候 $u$ 所在的也是轻子树，但我要把她抠掉。  
这样的点只有 $O(\log n)$ 个，怎么把子树拍到 DFS 序上，放到线段树上求区间 max。因为不是瓶颈，所以随便写了。

我觉得常数不大，因为一个是剖子，一个是 BIT。又有每次修改 $p$ 的值是递增的，所以好写一点，常数相应也会小。能不能过不知道。

upd: 过了，洛谷最慢点 4.85s，QOJ 最慢点 3.6s。出题人没卡剖子说是。放个代码。

:::info[code]
```cpp
/*
Make Hefei Great Again!
Make ZKDFZ Great (Again???)!
*/
#include <bits/stdc++.h>
using namespace std;
#define filename "xxx" 

#define inf 0x3f3f3f3f
#define Linf 0x3f3f3f3f3f3f3f3f
#define pii pair<int, int> 
#define all(v) v.begin(), v.end()
#define upw(i, a, b) for(int i = (a); i <= (b); ++i)
#define dnw(i, a, b) for(int i = (a); i >= (b); --i)

template<class T> bool vmax(T &a, T b) { return b > a ? a = b, true : false; }
template<class T> bool vmin(T &a, T b) { return b < a ? a = b, true : false; }
template<class T> void clear(T &x) { T().swap(x); }

const int N = 5e5+5;

int n, m, q, a[N];
vector<int> G[N];

int sz[N], son[N], par[N];
void DFS1(int u, int fa) {
	sz[u] = 1, par[u] = fa;
	for(auto v : G[u]) if(v != fa) {
		DFS1(v, u);
		sz[u] += sz[v];
		if(sz[v] > sz[son[u]]) son[u] = v;
	}
}
int top[N], pos[N];
vector<int> hvc[N];	//重链
int dfn[N], num;
void DFS2(int u, int t) {
	top[u] = t, pos[u] = hvc[t].size(), hvc[t].push_back(u);
	dfn[u] = ++num;
	if(son[u]) DFS2(son[u], t);
	for(auto v : G[u]) if(v != par[u] && v != son[u]) DFS2(v, v);
}

vector<tuple<int, int, int> > Queries[N];

struct Event {
	int opt, x, y, id;
};
vector<Event> Que[N];



int tr[N << 2];
void update(int p, int l, int r, int idx, int v) {
	if(l == r) return vmax(tr[p], v), void();
	int mid = l + r >>1;
	if(mid >= idx) update(p << 1, l, mid, idx, v);
	else update(p << 1 | 1, mid + 1, r, idx, v);
	tr[p] = max(tr[p << 1], tr[p << 1 | 1]);
}
int qmax(int p, int l, int r, int ql, int qr) {
	if(l == ql && r ==qr) return tr[p];
	int mid = l + r >> 1;
	if(mid >= qr) return qmax(p << 1, l, mid, ql, qr);
	if(mid < ql) return qmax(p << 1 | 1, mid + 1, r, ql, qr);
	return max(qmax(p << 1, l, mid, ql, mid), qmax(p << 1 | 1, mid + 1, r, mid + 1, qr));
}


int ans[N];
void addmodi(int u, int p) {
	update(1, 1, n, dfn[u], p);
	while(u) {
		// Que[top[u]].push_back({1, pos[u], p, 0});
		Que[top[u]].push_back({1, u, p, 0});
		// if(top[u] == 1) cerr << "C " << top[u] << ' ' <<  pos[u] << ' ' << p << "    " << u << '\n';
		u = par[top[u]];
	}
}
void addquery(int u, int L, int id) {
	int res = 0, last = 0;
	if(qmax(1, 1, n, dfn[u], dfn[u] + sz[u] - 1) >= L) vmax(res, u);
	while(u) {
		if(last) {
			int mx = qmax(1, 1, n, dfn[u], dfn[last] - 1);
			if(dfn[last] + sz[last] - 1 < dfn[u] + sz[u] - 1) vmax(mx, qmax(1, 1, n, dfn[last] + sz[last], dfn[u] + sz[u] - 1));
			if(mx >= L) vmax(res, u);
		}
		if(u != top[u]) {
			Que[top[u]].push_back({2, pos[u] - 1, L, id});
			// if(top[u] == 1) cerr << "Q " << top[u] << ' ' << pos[u] - 1 << ' ' << L << '\n';
		}
		last = top[u], u = par[top[u]];
	}
	vmax(ans[id], res);
}

int c[N], st[N * 20], sttop;
void add(int idx, int v) { for(++idx; idx <= n; idx += idx & -idx) vmax(c[idx], v), st[++sttop] = idx; }
int query(int idx) {
	int res = 0;
	for(++idx; idx; idx -= idx & -idx) vmax(res, c[idx]);
	return res;
}
void Clear() { while(sttop) c[st[sttop--]] = 0; }
void CDQ(int l, int r, vector<Event> &Que) {
	if(l == r) return;
	int mid = l + r >> 1;
	CDQ(l, mid, Que), CDQ(mid + 1, r, Que);
	// cerr << "                               " << l << ' ' << r << '\n';
	sort(Que.begin() + l, Que.begin() + mid + 1, [&] (const auto &a, const auto &b) { return a.y > b.y; });
	sort(Que.begin() + mid + 1, Que.begin() + r + 1, [&] (const auto &a, const auto &b) { return a.y > b.y; });
	// for(auto [opt, x, y, id] : Que) if(opt == 2) cerr << x << ' ' << y << ' ' << id << '\n';
	int p = l;
	upw(i, mid + 1, r) if(Que[i].opt == 2) {
		while(p <= mid && Que[p].y >= Que[i].y) {
			if(Que[p].opt == 1) add(pos[Que[p].x], Que[p].x);//, cerr << "??? " << Que[p].x << ' ' << pos[Que[p].x] << '\n';
			++p;
		}
		vmax(ans[Que[i].id], query(Que[i].x));
		// cerr << "ah ? " << Que[i].x << ' ' << Que[i].y << ' ' << Que[i].id << ' ' << query(pos[Que[p].x]) << '\n';
		// cerr << Que[p].x << '\n';
	}
	// cerr << "?\n";
	Clear();
}

void WaterM() {
	cin >> n >> m >> q;
	upw(i, 1, n - 1) {
		int u, v; scanf("%d%d", &u, &v);
		G[u].push_back(v), G[v].push_back(u);
	}
	upw(i, 1, m) scanf("%d", &a[i]);
	upw(i, 1, q) {
		int l, r, u; scanf("%d%d%d", &l, &r, &u);
		Queries[r].emplace_back(l, u, i);
	}
	DFS1(1, 0), DFS2(1, 1);
	// upw(i, 1, n) cerr << son[i] << ' ';
	cerr << '\n';
	upw(i, 1, m) {
		addmodi(a[i], i);
		for(auto [l, u, id] : Queries[i]) {
			addquery(u, l, id);
		}
	}
	// return;
	// upw(i, 1, n) {
		// cerr << "meow " << i << ": ";
		// for(auto u : hvc[i]) cerr << u << ' ';
		// cerr << '\n';
	// }
	upw(i, 1, n) if(!Que[i].empty()) CDQ(0, Que[i].size() - 1, Que[i]);
	upw(i, 1, q) printf("%d\n", ans[i]);
}

signed main() {
	// freopen(filename".in", "r", stdin), freopen(filename".out", "w", stdout);
	signed _ = 1;
	// scanf("%d", &_);
	upw(round, 1, _) WaterM();
	return 0;
}



```
:::
