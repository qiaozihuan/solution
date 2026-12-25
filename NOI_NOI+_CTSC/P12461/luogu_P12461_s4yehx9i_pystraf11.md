# Description
给定一个 $n$ 点 $m$ 边，可能有重边的无向图 $G$，定义 $R(u)$ 为 $u$ 的邻域的可重集。维护 $w_1\sim w_n$，初始为全 $0$。

$q$ 次操作分两种：

- $1\;l\;r\;x$：对每个 $u\in [l,r],i\in R(u)$，将 $w_i$ 加 $x$。
- $2\;l\;r$：求 $u\in [l,r],i\in R(u)$，$w_i$ 之和模 $2^{64}$ 的值。

# Limitations
$1\le n,m,q\le 2\times 10^5$

$1\le l\le r\le n,0\le x\le 10^9$

$2\text{s},128\text{MB}$

# Solution
视 $n,m,q$ 同阶，把所有点的 $R(u)$ 拍平成一个序列 $a_i$，那么问题变为：区间 $i\in [l,r]$ 的 $w_{a_i}$ 加/求和，对 $a_i$ 分块，块长为 $B$。

散块加对散块和的贡献可以直接算掉。对剩下的部分，离线逐块处理，设当前块内 $x$ 出现了 $c_x$ 次，维护散块加对当前块和的贡献 $t_1$，当前块内加的标记 $t_2$。

则一次散块加 $(l,r,x)$ 会让 $t_1$ 加上 $x\times (\sum\limits_{i\in [l,r]} c_{a_i})$，整块加对查询 $(l,r)$ 的贡献是 $t_2\times (\sum\limits_{i\in [l,r]} c_{a_i})$，维护 $c_{a_i}$ 的前缀和即可。取 $B=O(\sqrt n)$，复杂度 $O(n\sqrt n)$，空间 $O(\sqrt n)$，由于常数原因，需要开大 $B$。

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

struct Query {
	int t, l, r, v;
	inline Query() {}
	inline Query(int _t, int _l, int _r, int _v) : t(_t), l(_l), r(_r), v(_v) {}
};

signed main() {
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	
	int n, m, q;
    cin >> n >> m >> q;
	vector<vector<int>> g(n);
	for (int i = 0, u, v; i < m; i++) {
		cin >> u >> v;
        u--, v--;
		g[u].push_back(v);
		g[v].push_back(u);
	}
	
	vector<int> u, fst(n), lst(n);
	for (int i = 0; i < n; i++) {
		fst[i] = u.size();
		for (auto j : g[i]) u.push_back(j);
		lst[i] = u.size() - 1;
	}
	
	const int K = u.size(), B = 4.5 * sqrt(K), blocks = (K + B - 1) / B;
	vector<int> bel(K), L(blocks), R(blocks);
	for (int i = 0; i < blocks; i++) {
		L[i] = i * B;
		R[i] = min(L[i] + B, K) - 1;
		for (int j = L[i]; j <= R[i]; j++) bel[j] = i;
	}

	vector<ui64> tmp(n);
	auto brute_add = [&](int l, int r, int v) {
		const int bl = bel[l], br = bel[r];
		auto add = [&](int l, int r, int v) {
			for (int i = l; i <= r; i++) tmp[u[i]] += v;
		};
		
		if (bl == br) add(l, r, v);
		else add(l, R[bl], v), add(L[br], r, v);
	};
	
	auto brute_query = [&](int l, int r) {
		const int bl = bel[l], br = bel[r];
		auto query = [&](int l, int r) {
			ui64 res = 0; 
			for (int i = l; i <= r; i++) res += tmp[u[i]];
			return res;
		}; 
		
		if (bl == br) return query(l, r);
		else return query(l, R[bl]) + query(L[br], r);
	};
	
	vector<Query> qry(q);
	vector<ui64> ans(q);
	for (int i = 0, op, l, r, v; i < q; i++) {
		cin >> op >> l >> r;
        l--, r--; if (op == 1) cin >> v;
		l = fst[l], r = lst[r];
		qry[i] = Query(op, l, r, v);
		
		if (l > r) continue;
		if (op == 1) brute_add(l, r, v);
		else ans[i] += brute_query(l, r);
	}
	
	vector<int> cnt(n), pre(K);
	auto solve = [&](int bl, int br) {
		for (int i = bl; i <= br; i++) cnt[u[i]]++;
		for (int i = 0; i < K; i++) pre[i] = (i ? pre[i - 1] : 0) + cnt[u[i]];
		
		ui64 t1 = 0, t2 = 0;
		auto get = [&](int l, int r) { return pre[r] - (l ? pre[l - 1] : 0); };
		auto add = [&](int l, int r, int v) { t1 += 1ull * get(l, r) * v; };
		auto query = [&](int l, int r) { return t2 * get(l, r); };
		
		for (int i = 0; i < q; i++) {
			auto & [op, l, r, v] = qry[i];
			if (l > r) continue;
			if (op == 1) {
				if (bel[l] == bel[r]) add(l, r, v);
				else {
					add(l, R[bel[l]], v);
					add(L[bel[r]], r, v);
					if (l < bl && r > br) t2 += v;
				}
			}
			else {
				ans[i] += query(l, r);
				if (l < bl && r > br) ans[i] += t1;
			}
		}
		
		for (int i = bl; i <= br; i++) cnt[u[i]]--;
	};
	
	for (int i = 0; i < blocks; i++) solve(L[i], R[i]);
	for (int i = 0; i < q; i++) {
		if (qry[i].t == 2) cout << ans[i] << '\n';
	}
	
	return 0;
}
```
::::
