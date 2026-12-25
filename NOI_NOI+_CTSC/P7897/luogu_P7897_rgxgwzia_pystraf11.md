# Description
给定一棵树 $T$，点有权值 $w_u$。

$q$ 次查询 $(u,x)$，求满足 $S\subseteq \text{subtree}(u)$ 且 $u\in S$ 的连通点集 $S$ 中，$\sum_{v\in S}(w_v+x)$ 的最大值。

# Limitations
$1\le n,q\le 10^6$

$|a_i|,|x|\le 10^8$

$1\le u\le n$

$3\text{s},2048\text{MB}$

# Solution
考虑一个暴力 `DP`：

$$f_u=(w_u+x)+\sum_{v\in \text{son}(u)}\max(f_v,0)$$

发现 $\max(f_v,0)$ 不好维护，考虑只在满足 $f_v\ge 0$ 时连边 $(u,v)$，那么就形成了一个森林，就不用取 $\max$ 了。

此时可推得 $f_u=\sum_{v\in \text{subtree}(u)} (w_v+x)$，直接维护子树大小 $\text{siz}(u)$ 和子树和 $\text{sum}(u)$ 即可求出答案。

现在只需要维护这个森林，考虑把询问离线，按照 $x$ 升序排序，那么就只需要加边（每条边只加一次）。

考虑一个点 $u$ 什么时候和父亲连边，根据上面的推导有 $\text{sum}(u)+x\times\text{siz}(u)\ge 0$，即 $x\ge l_u=-\text{sum}(u)/\text{siz}(u)$。用一个堆维护 $u$，每次把所有 $l_u\le x$ 的 $u$ 取出并连上边即可。

加边后需要修改 $\text{siz}(u)$ 和 $\text{sum}(u)$，显然影响范围是一条根链，差分一下就是点加子树和，并查集维护当前森林的根，再开两个 `BIT` 维护一下即可，总共 $O(n\log n)$。

堆一定要写 `priority_queue`，用 `multiset` 是过不了的。

::::info[code]
```cpp
#include <bits/stdc++.h>
using namespace std;

using i64 = long long;
using ui64 = unsigned long long;
using i128 = __int128;
using ui128 = unsigned __int128;
using f4 = float;
using f8 = double;
using f16 = long double;

template<class T>
bool chmax(T &a, const T &b){
	if(a < b){ a = b; return true; }
	return false;
}

template<class T>
bool chmin(T &a, const T &b){
	if(a > b){ a = b; return true; }
	return false;
}

namespace Fastio {}
using Fastio::qin;
using Fastio::qout;

inline int lowbit(int x) {
	return x & -x;
}

template<class T>
struct fenwick {};

using pli = pair<i64, int>;
struct Query {
	int u, x, id;
	Query() {}
	Query(int u, int x, int id) : u(u), x(x), id(id) {}
	bool operator<(const Query& oth) const {
		return x < oth.x;
	}
};

signed main() {
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	
	int n, q;
	qin >> n >> q;
	
	vector<int> par(n); par[0] = -1;
	vector<vector<int>> g(n);
	for (int i = 1; i < n; i++) {
		qin >> par[i], par[i]--;
		g[par[i]].push_back(i);
	}
	
	vector<int> L(n), R(n);
	int clock = 0;
	function<void(int)> dfs = [&](int u) {
		L[u] = clock++;
		for (auto v : g[u]) dfs(v);
		R[u] = clock - 1;
	};
	dfs(0);
	
	vector<bool> flag(n);
	flag[0] = true;
	
	priority_queue<pli, vector<pli>, greater<pli>> pq;
	fenwick<i64> fsum(n), fsiz(n);
	for (int i = 0, x; i < n; i++) {
		qin >> x;
		pq.emplace(-x, i);
		fsum.add(L[i], x);
		fsiz.add(L[i], 1);
		if (par[i] != -1) {
			fsum.add(L[par[i]], -x);
			fsiz.add(L[par[i]], -1);
		}
	}
	
	vector<Query> qry(q);
	for (int i = 0, u, x; i < q; i++) {
		qin >> u >> x, u--;
		qry[i] = {u, x, i};
	}
	sort(qry.begin(), qry.end());
	
	vector<int> f(n);
	iota(f.begin(), f.end(), 0);
	auto find = [&](int x) {
		while (x != f[x]) x = f[x] = f[f[x]];
		return x;
	};
	
	auto update = [&](int x) {
		while (!pq.empty() && pq.top().first <= x) {
			int u = pq.top().second; pq.pop();
			if (flag[u]) continue;
			while (par[u] != -1) {
				flag[u] = true;
				int v = find(par[u]);
				i64 sumu = fsum.ask(L[u], R[u]);
				i64 sizu = fsiz.ask(L[u], R[u]);
				fsum.add(L[par[u]], sumu);
				fsiz.add(L[par[u]], sizu);
				if (par[v] != -1) {
					fsum.add(L[par[v]], -sumu);
					fsiz.add(L[par[v]], -sizu);
				}
				f[u] = v;
				
				i64 sumv = fsum.ask(L[v], R[v]);
				i64 sizv = fsiz.ask(L[v], R[v]);
				if (sumv + sizv * x <= 0) {
					pq.emplace(sumv > 0 ? -sumv / sizv 
					                    : (-sumv + sizv - 1) / sizv, v);
					break;
				}
				u = v;
			}
		}
	};
	
	auto query = [&](int u, int x) {
		return x * fsiz.ask(L[u], R[u]) + fsum.ask(L[u], R[u]);
	};
	
	vector<i64> ans(q);
	for (auto [u, x, id] : qry) update(x), ans[id] = query(u, x);
	for (int i = 0; i < q; i++) qout << ans[i] << '\n';
	
	return 0;
}
```
::::
