提供一种和所有现有题解截然不同的做法。

## Description

[传送门](https://www.luogu.com.cn/problem/P9600)

## Solution

先考虑只有一个主要城市怎么做。令唯一的主要城市为 $X$，$d_u$ 为 $u$ 到根的路径长度。

**考虑贪心**，将所有点按 $d$ 排序并依次加入。由于 $d$ 较小的点先于 $d$ 较大的点被加入，因此符合树上依赖关系，贪心是正确的。

使用优先队列可以做到 $O(n \log n)$。

---

考虑有两个主要城市 $X, Y$ 怎么做。

考虑先对 $X$ 跑前述做法，得到 $\{a_0, a_1, \cdots, a_n\}$，其中 $a_i$ 表示前 $i$ 个加入的城市的 $d$ 的总和。同理，对 $Y$ 求出 $\{b_0, b_1, \cdots, b_n\}$，那么，答案为满足 $a_i + b_j \le K$ 的最大 $i + j$，可通过双指针求出。

**但这个做法是错的**。原因也很显然，若 $u$ 可达 $X,Y$，则 $\text{dis}(u, X) + \text{dis}(u, Y)$ 会被累加进总和，而非正确的 $\max(\text{dis}(u, X), \text{dis}(u, Y))$，导致最终算出的答案会**偏小**。

另一方面，若**不存在点均可达 $\boldsymbol{X}$ 和 $\boldsymbol{\text{Y}}$**，则此算法是正确的。下面只需考虑，如果存在这样的点，我们该怎么做。

---

令 $X$ 到 $Y$ 路径上的点依次为 $p_1, p_2, \cdots, p_k$，则存在 $t$ 满足 $p[1, t]$ 距 $X$ 较近，而 $p(t, k]$ 距 $Y$ 较近。由于存在点均可达 $X, Y$，因此 $p[1, t]$ 均可达 $X$，$p(t, k]$ 均可达 $Y$，**这一部分的代价可预先加上**。

令 $a_i, b_i$ 分别为使 $i$ 可达 $X,Y$ 的**额外代价**。考虑以 $X$ 到 $Y$ 的链为根，对于链上任意一点 $u$，在 $u$ 的子树内，**祖先的 $\boldsymbol{a}$ 必大于子孙的 $\boldsymbol{a}$**，$b$ 同理。

根据这个性质，问题可以直接被转化为：求序列 $x$，满足所有 $x$ 中元素均 $\in \{0,1,2\}$，在 $\sum_i  c_{i,x_i} \le K$ 的前提下，最大化 $\sum_i x_i$。其中

$$c_{i,j} = \begin{cases} 0 \ (j = 0) \\ \min(a_i, b_i) \ (j = 1) \\ \max(a_i, b_i) \ (j = 2) \end{cases}$$

---

这似乎是个经典问题，但又似乎并不简单。

考虑将所有 $i$ 按 $\max(a_i, b_i)$ 排序，则存在某个最优解 $x$，使得不存在 $i_1, i_2$，满足 $i_1$ 排序后在 $i_2$ 前面且 $x_{i_1} = 0, x_{i_2} = 2$。

枚举分界点，钦定左侧所有 $x_i$ 均 $\in \{1, 2\}$，右侧所有 $x_i$ 均 $\in \{0, 1\}$，先将左侧所有 $x$ 设为 $1$，右侧所有 $x$ 设为 $0$，再进行调整，每次选择增量最小的位置，将 $x$ 增大 $1$，时刻确保 $\sum_i  c_{i,x_i} \le K$ 即可。

暴力实现是 $O(n^2)$ 的。通过扫描线 + 动态开点线段树上二分，可以优化至 $O(n \log V)$，其中 $V = \max_u \{d_u\}$，足以通过本题。

## Code

```cpp
#include "closing.h"
#include "bits/stdc++.h"
#define ll long long
using namespace std;
const int MAXN = 2e5 + 5;
const ll V = 2e11, LGV = 40, inf = 2e18;

int N, X, Y, ans, fa[MAXN]; vector<pair<int, int>> Tr[MAXN];
bool inp[MAXN]; ll K, suf[MAXN], dis[MAXN], disX[MAXN], disY[MAXN];

struct node{
	ll x, y;
	bool operator < (const node &A) const {return y > A.y; }
}a[MAXN];
struct cmp {
	bool operator() (const int x, const int y) {return dis[x] > dis[y]; }
};
class Segment_tree {
private:
	int tot, root;
	struct segtree_node{
		int ls, rs, cnt; ll sum;
		segtree_node() {ls = rs = cnt = sum = 0;}
	}tr[MAXN * LGV];
	int newnode() {
		tr[++tot] = segtree_node();
		return tot;
	}
	void upd_add(ll nl, ll l, ll r, int &rt, int op) {
		if (!rt)  rt = newnode();
		tr[rt].cnt += op;
		tr[rt].sum += nl * op;

		if (l ^ r) {
			ll mid = (l + r) >> 1;
			if (nl <= mid)  upd_add(nl, l, mid, tr[rt].ls, op);
			else upd_add(nl, mid + 1, r, tr[rt].rs, op);
		}
	}
public:
	void clear() {tot = root = 0;}
	void insert(ll x) {
		if (x < inf - V)  upd_add(x, 0, V, root, 1);
	}
	void erase(ll x) {
		if (x < inf - V)  upd_add(x, 0, V, root, -1);
	}
	int query(ll maxsum) {
		if (maxsum < 0)  return -N;
		if (tr[root].sum <= maxsum)  return tr[root].cnt;

		ll l = 0, r = V, rt = root, res = 0;
		while (l < r) {
			if (!rt)  return res;

			ll mid = (l + r) >> 1;
			if (tr[tr[rt].ls].sum <= maxsum) {
				maxsum -= tr[tr[rt].ls].sum;
				res += tr[tr[rt].ls].cnt;
				rt = tr[rt].rs;
				l = mid + 1;
			}
			else {
				rt = tr[rt].ls;
				r = mid;
			}
		}
		return res + maxsum / l;
	}
}sgt;

void Add(int u, int v, int w) {
	Tr[u].emplace_back(v, w);
	Tr[v].emplace_back(u, w);
}
int solve_pairs(ll K) {
	int res = 0;
	for (int i = 1; i <= N; i++) {
		if (a[i].x > a[i].y)  swap(a[i].x, a[i].y);
	}
	sort(a + 1, a + N + 1);
	for (int i = 1; i <= N; i++)  sgt.insert(a[i].y - a[i].x);
	for (int i = N; i >= 1; i--)  suf[i] = min(suf[i + 1] + a[i].x, inf);
	for (int r = 0; r <= N; r++) {
		if (r) {
			sgt.erase(a[r].y - a[r].x);
			sgt.insert(a[r].x);
		}
		res = max(res, N - r + sgt.query(K - suf[r + 1]));
	}
	sgt.clear(), fill(suf, suf + N + 1, 0);
	return res;
}
void solve_disjoint() {
	auto get_vec = [&](int rt) {
		vector<ll> res;
		priority_queue<int, vector<int>, cmp> pq;
		function<void(int, int, ll)> get_dis = [&](int u, int F, ll dist) {
			dis[u] = dist, fa[u] = F;
			for (auto &[v, w] : Tr[u]) {
				if (v ^ F)  get_dis(v, u, dist + w);
			}
		};
		get_dis(rt, 0, 0), pq.emplace(rt), res.emplace_back(0);
		while (!pq.empty()) {
			int u = pq.top(); pq.pop(), res.emplace_back(dis[u]);
			for (auto &[v, w] : Tr[u]) {
				if (v ^ fa[u])  pq.emplace(v);
			}
		}
		for (int i = 1; i <= N; i++)  res[i] += res[i - 1];
		return res;
	};
	vector<ll> A = get_vec(X), B = get_vec(Y);
	for (int i = 0, j = N; i <= N && A[i] <= K; i++) {
		while (j > 0 && A[i] + B[j] > K)  j--;
		ans = max(ans, i + j);
	}
}
void solve_intersect() {
	ll retK = K; vector<int> stk, path;
	function<void(int, int, ll)> dfsX = [&](int u, int F, ll dist) {
		disX[u] = dist;
		stk.emplace_back(u);
		if (u == Y)  path = stk;
		for (auto &[v, w] : Tr[u]) {
			if (v ^ F)  dfsX(v, u, dist + w);
		}
		stk.pop_back();
	};
	function<void(int, int, ll)> dfsY = [&](int u, int F, ll dist) {
		disY[u] = dist;
		for (auto &[v, w] : Tr[u]) {
			if (v ^ F)  dfsY(v, u, dist + w);
		}
	};
	dfsX(X, 0, 0), dfsY(Y, 0, 0);

	for (int x : path)  inp[x] = true;
	for (int x : path) {
		function<void(int, int)> dfs = [&](int u, int F) {
			if (u == x)  a[u] = node{abs(disY[u] - disX[u]), inf};
			else a[u] = node{disX[u], disY[u]};

			for (auto &[v, w] : Tr[u]) {
				if ((v ^ F) && !inp[v])  dfs(v, u);
			}
		};
		dfs(x, 0);
		retK -= min(disX[x], disY[x]);
	}
	if (retK >= 0)  ans = max(ans, solve_pairs(retK) + (int)path.size());
	for (int x : path)  inp[x] = false;
}
int max_score(int _N, int _X, int _Y, ll _K, vector<int> _U, vector<int> _V, vector<int> _W) {
	N = _N, X = _X + 1, Y = _Y + 1, K = _K;
	for (int u = 1; u <= N; u++)  Tr[u].clear();
	for (int i = 0; i < N - 1; i++)  Add(_U[i] + 1, _V[i] + 1, _W[i]);

	ans = 0;
	solve_disjoint();
	solve_intersect();
	return ans;
}
```
