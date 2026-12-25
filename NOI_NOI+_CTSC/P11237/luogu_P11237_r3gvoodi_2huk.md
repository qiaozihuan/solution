令警察初始在点 $a$，小偷初始在点 $b$。

两人跑的一定都是简单路径。警察没啥好说的，小偷在哪个方向就往哪跑。小偷的路程一定是先沿着 $b$ 到 $a$ 的简单路径跑，然后某点分叉出去，径直朝着最远的叶子跑。

先考虑 $v_1 \le v_2$。小偷可以直接跑到这个叶子，然后等着被抓。不妨令 $a$ 为根，设 $d_i$ 表示 $i$ 往下最远能跑多少。枚举这个分叉点 $i$，那么警察抓到小偷的时间就是 $\frac{dep_i+d_i}{v_1}$，其中 $dep_i$ 表示 $i$ 到 $a$ 的长度。这里 $d_i$ 不需要保证来自不同子树，因为如果最远的叶子来自 $b$ 所在子树，分叉点往下移一位一定不劣。因此问题变成求 $dep_i+d_i$ 的最大值。注意到 $i$ 越靠近根这个值越大（$dep_i+d_i$ 的实际意义就是警察从根跑到 $i$ 然后往下任意跑，如果 $i$ 更靠近根，分叉的机会就更多，跑的路程就越大）。但 $i$ 也不能太靠近根，因为这样小偷会在 $a,b$ 的简单路径上相撞。因此直接二分得到最浅的 $i$ 即可。

如果根不是 $a$ 影响的只有 $d_i$。分讨一下 $a,i$ 是否有祖先后代关系，预处理最大次大之类的就能求出来了。

然后考虑 $v_1 > v_2$。这里的问题是小偷可能在跑到叶子前就被抓了。假设分叉点在 $i$，那么被抓的时间就是 $\min(\frac{dep_i+d_i}{v_1},\frac{dis(a,i)-dis(b,i)}{v_1-v_2})$。$i$ 从 $a$ 枚举到 $b$ 时，前者是不升的，后者是不降的，因此它们 min 的最大值一定取在交点，因此二分得到交点即可。这里不需要判断警察和小偷是否会在路径上相交，因为此时 $dis(a,i)-dis(b,i)$ 是负数，肯定不优。

复杂度是二分+求路径上第 $i$ 个点，2log。如果用 $\mathcal O(1)$ 的树上 k 级祖先就可以做到 1log。如果把全局的二分改成一段一段重链往上跳，确定 $i$ 所在重链段后再二分，此时求树上 k 级祖先是容易 $\mathcal O(1)$ 的（直接用 dfs 序），也可以 1log。不过这道题 2log 也能过，精细实现一下，让二分内部只做一次树上 k 级祖先就能跑的很快了。

:::success[Code]
```cpp
#include <bits/stdc++.h>

using namespace std;

typedef long long ll;

vector<array<ll, 2>> police_thief(vector<int> A, vector<int> B, vector<int> D, vector<int> P, vector<int> V1, vector<int> T, vector<int> V2);

const int N = 1e5 + 10;

int n, q, top[N], son[N], dep[N], fa[N], sz[N], id[N], di[N], ts, fw[N];
ll dw[N][2], up[N], sum[N];
vector<pair<int, int>> g[N];

void dfs1(int u, int F) {
	fa[u] = F, sz[u] = 1, dep[u] = dep[F] + 1;
	for (auto [v, w] : g[u])
		if (v != F) {
			sum[v] = sum[u] + w;
			fw[v] = w;
			dfs1(v, u);
			sz[u] += sz[v];
			if (sz[v] > sz[son[u]]) son[u] = v;
			if (dw[v][0] + w >= dw[u][0]) dw[u][1] = dw[u][0], dw[u][0] = dw[v][0] + w;
			else if (dw[v][0] + w > dw[u][1]) dw[u][1] = dw[v][0] + w;
		}
}

void dfs2(int u, int t) {
	top[u] = t, id[u] = ++ ts, di[ts] = u;
	if (son[u]) {
		dfs2(son[u], t);
		for (auto [v, w] : g[u])
			if (v != fa[u] && v != son[u]) dfs2(v, v);
	}
}

void dfs3(int u, int F) {
	for (auto [v, w] : g[u])
		if (v != F) {
			up[v] = max(up[u], dw[u][0] == dw[v][0] + w ? dw[u][1] : dw[u][0]) + w;
			dfs3(v, u);
		}
}

int lca(int a, int b) {
	while (top[a] != top[b]) {
		if (dep[top[a]] < dep[top[b]]) swap(a, b);
		a = fa[top[a]];
	}
	return dep[a] < dep[b] ? a : b;
}

int kth(int a, int k) {
	k = dep[a] - k;
	while (dep[top[a]] > k) a = fa[top[a]];
	return di[id[a] - (dep[a] - k)];
}

struct Frac {
	ll a, b;
	Frac() { a = b = 0; }
	Frac(ll _a, ll _b) { a = _a, b = _b; }
	bool operator <(const Frac &h) const {
		if (b == 0) return 1;
		if (h.b == 0) return 0;
		return (__int128)a * h.b < (__int128)b * h.a;
	}
	bool operator ==(const Frac &h) const {
		return a == h.a && b == h.b;
	}
};

array<ll, 2> solve(int a, int v1, int b, int v2) {
	int p = lca(a, b);
	int len = dep[a] + dep[b] - 2 * dep[p] + 1;
	ll tot = sum[a] + sum[b] - 2 * sum[p];
	
	auto calc = [&](int k) {
		// b->a路径上的第k个点
		return k <= dep[b] - dep[p] + 1 ? kth(b, k - 1) : kth(a, len - k);
	};
	
	auto sumB = [&](int k, int x) {
		// b->a路径上的点，前k个点边权和
		return k <= dep[b] - dep[p] + 1 ? sum[b] - sum[x] : sum[b] + sum[x] - 2 * sum[p];
	};
	
	auto work = [&](int k, int x) {
		// 以a为根时，x的子树内最远点
		if (x == a) return dw[x][0];
		if (k < dep[b] - dep[p] + 1) {
			return dw[x][0];
		} else {
			int y = kth(a, len - k - 1);
			return max(dw[x][0] == dw[y][0] + fw[y] ? dw[x][1] : dw[x][0], up[x]);
		}
	};
	
	if (v1 <= v2) {
		int lo = 1, hi = len, res = -1, o;
		while (lo <= hi) {
			int mid = lo + hi >> 1;
			int x = calc(mid);
			ll L = sumB(mid, x);
			ll R = tot - L;
			if (L * v1 < R * v2) {
				res = mid;
				lo = mid + 1;
				o = x;
			} else {
				hi = mid - 1;
			}
		}
		assert(~res);
		return {tot - sumB(res, o) + work(res, o), v1};
	} else {
		int lo = 1, hi = len, res = 0;
		while (lo <= hi) {
			int mid = lo + hi >> 1;
			int x = calc(mid);
			ll B = sumB(mid, x);
			ll A = tot - B;
			if ((A + work(mid, x)) * (v1 - v2) <= (A - B) * v1) {
				res = mid;
				lo = mid + 1;
			} else {
				hi = mid - 1;
			}
		}
		Frac ans;
		if (res) {
			int x = calc(res);
			ll B = sumB(res, x);
			ll A = tot - B;
			ans = min(Frac(A + work(res, x), v1), Frac(A - B, v1 - v2));
		}
		if (res < len) {
			res ++ ;
			int x = calc(res);
			ll B = sumB(res, x);
			ll A = tot - B;
			ans = max(ans, min(Frac(A + work(res, x), v1), Frac(A - B, v1 - v2)));
			res -- ;
		}
		if (res > 1) {
			res -- ;
			int x = calc(res);
			ll B = sumB(res, x);
			ll A = tot - B;
			ans = max(ans, min(Frac(A + work(res, x), v1), Frac(A - B, v1 - v2)));
		}
		return {ans.a, ans.b};
	}
}

vector<array<ll, 2>> police_thief(vector<int> A, vector<int> B, vector<int> D, vector<int> P, vector<int> V1, vector<int> T, vector<int> V2) {
	n = A.size() + 1, q = P.size();
	for (int i = 0; i < n - 1; ++ i ) {
		int a = A[i], b = B[i], c = D[i];
		a ++, b ++ ;
		g[a].emplace_back(b, c), g[b].emplace_back(a, c);
	}
	
	dfs1(1, 0), dfs2(1, 1), dfs3(1, 0);
	
	vector<array<ll, 2>> res;
	for (int i = 0; i < q; ++ i ) {
		res.push_back(solve(P[i] + 1, V1[i], T[i] + 1, V2[i]));
	}
	return res;
}

// signed main() {
	// int n, q;
	// cin >> n >> q;
	// vector<int> A, B, D, P, V1, T, V2;
	// for (int i = 1; i < n; ++ i ) {
		// int a, b, c;
		// cin >> a >> b >> c;
		// A.push_back(a), B.push_back(b), D.push_back(c);
	// }
	// for (int i = 1; i <= q; ++ i ) {
		// int a, b, c, d;
		// cin >> a >> b >> c >> d;
		// P.push_back(a), V1.push_back(b), T.push_back(c), V2.push_back(d);
	// }
	// auto res = police_thief(A, B, D, P, V1, T, V2);
	// for (auto e : res) cout << e[0] << ' ' << e[1] << '\n';
	// return 0;
// }
```
