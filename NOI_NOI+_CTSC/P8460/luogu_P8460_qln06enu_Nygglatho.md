注意到，一个点 $(x,y)$ 成为「顶点」，那么连接这个多边形的边就会在这个点转 $90^\circ$。

那么，这个点 $(x,y)$ 就可以连接第 $x$ 行的**任意一点**，以及第 $y$ 列的任意一点。

不妨构建一个无向图，将第 $i$ 行抽象为无向图中第 $i$ 个点，第 $i$ 列抽象为无向图中第 $i+n$ 个点。

那么，原来网格中的 $(x,y)$ 可以连接第 $x$ 行以及第 $y$ 列，即构建的无向图中点 $x$ 以及点 $y+n$。

考虑连接多边形的性质，可以发现，这个多边形的顶点是类似于这样的：$[(a_1,b_1),(a_1,b_2),(a_2,b_2),\cdots,(a_1,b_1)]$。换句话说，**相邻两个点横纵坐标仅有一个发生了改变。**

由于这个性质，这个多边形的点 $a_1$ 可以连接 $b_1+n,b_2+n$，而 $a_2$ 又可以连接 $b_2+n,\cdots$，最后通过 $b_1+n$ 回到 $a_1$。这显然是一个**环**的形状。

接下来可以将原问题转化一下：

- 加入一条边 $(x,y+n)$；
- 删除一条边 $(x,y+n)$；
- 在每次操作之后，输出图中是否有环。

这是一个非常经典的 Trick：[线段树分治](https://oi-wiki.org/topic/segment-tree-offline/)。使用线段树分治解决。

具体地，将询问离线下来，那么第 $i$ 时刻加入操作产生的边会持续至删除操作时刻 $j$ 前面一时刻（即 $j-1$），特别地，如果一开始就存在且不是第 $1$ 时刻就被删除，那么为加入时间为 $1$，如果没有被删除，那么持续至 $k$。

然后维护一个记录每个时刻含有的边的线段树，具体地，整体维护一个可撤销并查集，对于在 $[l,r]$ 区间内存在的边 $(x,y+n)$，将这条边加入至可撤销并查集中。并且并查集判断有没有环，有环则 $[l,r]$ 区间直接输出 $\tt Yes$。最后在遍历别的时刻的时候将操作撤销，直到线段树中没有仅存在于上一时刻的边即可。由于线段树的结构，使用栈可以高效地维护。

```cpp
#include "bits/stdc++.h"
#define IOS ios::sync_with_stdio(false); cin.tie(0); cout.tie(0);
#define ll long long
#define ull unsigned long long

#define OPEN freopen (".in", "r", stdin); freopen (".out", "w", stdout);
#define DATA freopen (".in", "w", stdout);

#define pc __builtin_popcount
#define db double
#define pii pair<int, int>
#define fi first
#define se second

#define F(i,x,y) for (int i = (x); i <= (y); ++i)
#define D(i,x,y) for (int i = (x); i >= (y); --i)

#define lttm iterator
#define fp iterator
#define srs rterator
#define moon iterator

namespace Maths {
	ll fac[560000];

	void init() {

		fac[0] = 1ll;

		F(i, 1, 500000) fac[i] = fac[i - 1] * i % mod;
	}

	ll qpow(ll x, ll y) {
		if (y == 0ll) return 1ll;

		ll w = qpow(x, y / 2ll);

		if (y % 2ll) return (w * w % mod) * x % mod;
		else return w * w % mod;
	}

	inline ll C(ll x, ll y) {
		return (fac[x] * qpow(fac[y], mod - 2ll) % mod) * qpow(fac[x - y], mod - 2ll) % mod;
	}

	inline ll div(ll x) {
		return qpow(x, mod - 2ll);
	}
}

int n, m, k;

struct Dsu {
	int fa[680000], siz[680000];
	
	void Init () {
		F(i, 1, n << 1) fa[i] = i, siz[i] = 1;
	}
	
	int Find (int x) {
		if (x == fa[x]) return x;
		return Find(fa[x]);
	}
	
	stack <tuple <int, int, int, int> > opt;
	
	int Merge (int x, int y, int l, int r) {
		int tx = Find(x), ty = Find(y);
		if (tx == ty) {
			return 1;//判断是否已经连通
		}
		
		if (siz[tx] > siz[ty]) {
			fa[ty] = tx;
			siz[tx] += siz[ty];
			
			opt.push({tx, ty, l, r});
		} else {
			fa[tx] = ty;
			siz[ty] += siz[tx];
			
			opt.push({ty, tx, l, r});
		}
		return 0;
	}
	
	void Del (int x, int y) {
		fa[y] = y;
		siz[x] -= siz[y];
	}
	
	void Remove (int l, int r) {
		while (! opt.empty()) {
			if (get<3> (opt.top()) >= l) break ;
			
			Del (get<0> (opt.top()), get<1> (opt.top()));
			
			opt.pop();
		}
	}
};//可撤销并查集

map <pii, int> mp;

pii pt[310000];

int ans[680000];

namespace Sgt{
	vector <pii > d[680000];
	
	Dsu Hoshino;
	
	void Add (int l, int r, int s, int t, int p, pii v) {
		if (l <= s && t <= r) {
			d[p].push_back(v);
			return ;
		}
		
		int m = (s + t) >> 1;
		if (l <= m) Add (l, r, s, m, p << 1, v);
		if (m < r) Add (l, r, m + 1, t, p << 1 | 1, v);
	}
	
	void Dfs (int l, int r, int p) {
		Hoshino.Remove(l, r);//撤销
		int flg = 0;
		for (auto i : d[p]) {
			int ct = Hoshino.Merge (i.first, i.second + n, l, r);//已经连通，再加一条边之后一定会产生环
			flg |= ct;
			if (flg) break ;
		}
		if (flg) {
			F(i, l, r) ans[i] = 1;
			return ;
		}
		if (l == r) return ;
		int m = (l + r) >> 1;
		Dfs (l, m, p << 1);
		Dfs (m + 1, r, p << 1 | 1);
	}
}//线段树分治

int main() {
	IOS
	
	cin >> n >> m;
	Sgt::Hoshino.Init();
	
	F(i, 1, m) cin >> pt[i].first >> pt[i].second, mp[pt[i]] = 1;
	cin >> k;
	F(i, 1, k) {
		int x, y;
		cin >> x >> y;
		if (mp[{x, y}] != 0) {
			if (i != 1) Sgt::Add(mp[{x, y}], i - 1, 1, k, 1, {x, y});
			mp[{x, y}] = 0;
		} else {
			mp[{x, y}] = i;//转换操作
		}
	}
	for (map <pii, int> :: fp five_pebbles = mp.begin(); five_pebbles != mp.end(); ++ five_pebbles) {
		if (five_pebbles -> second != 0) {
			Sgt::Add (five_pebbles -> second, k, 1, k, 1, five_pebbles -> first);
		}
	}
	Sgt::Dfs (1, k, 1);
	
	F(i, 1, k) {
		if (ans[i]) cout << "Yes\n";
		else cout << "No\n";
	}
}
```
