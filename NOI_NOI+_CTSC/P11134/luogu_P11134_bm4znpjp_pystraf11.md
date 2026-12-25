# Description
给定 $n$ 组 $(l_i,r_i,a_i,b_i)$，构造无向图 $G$，对所有 $1\le u<v\le n$，若 $[l_u,r_u]$ 和 $[l_v,r_v]$ 相交，则在 $u,v$ 间连权值为 $a_u+a_v+|b_u-b_v|$ 的边，求 $G$ 的 MST，若 $G$ 不连通输出 $-1$。

本题有多测。

# Limitations
$1\le T\le 10^4$

$1\le \sum n\le 10^5$

$1\le l_i\le r_i\le 10^8$

$1\le a_i,b_i\le 10^8$

$5\text{s},512\text{MB}$

# Solution
这里需要引入同样用来求 MST 的 Boruvka 算法：

- 初始时每个点作为一个连通块。
- 对每个连通块，求出它连向其他连通块的边中权值最小的那一条，把这些边加入 MST。
- 重复上面，直到只剩一个连通块，此时的 MST 就是答案。

显然只会重复 $O(\log n)$ 轮，因此复杂度为 $O(n\log n)$。

这样看起来就好做多了，只需要快速找到最小权值边即可。

回到题目，我们把每个点所属的连通块看成它的颜色 $c$，那么问题变为对每个 $u$，求出满足 $c_u\ne c_v$ 且 $[l_u,r_u]$ 和 $[l_v,r_v]$ 有交的所有 $v$ 中 $a_u+a_v+|b_u-b_v|$ 的 $\min$。

拆掉绝对值分成 $b_u-b_v$ 和 $b_v-b_u$ 两种情况，下面讨论前者。

现在边权变为 $(a_u+b_u)+(a_v-b_v)$，按 $b_i$ 从小到大枚举 $u$，然后需要查询之前的所有满足 $[l_u,r_u]$ 和 $[l_v,r_v]$ 有交的 **异色** $v$ 的 $a_v-b_v$ 之 $\min$。

考虑维护 $a_v-b_v$ 的最小值和颜色不同的次小值，这样可以解决异色的限制，并且上述信息支持合并，用线段树维护，那么需要区间取 $\min$，区间求 $\min$，标记永久化即可，这样就解决掉了 $[l,r]$ 的限制。

注意判断无解，复杂度 $O(n\log^2 n)$，注意常数问题。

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

constexpr int I = 1e9;

struct Node {
	int l, r, a, b;
	Node() {}
	Node(int l, int r, int a, int b)
	    : l(l), r(r), a(a), b(b) {}
};

struct Data {
	int x, y, cx, cy;
	Data() : Data(I, I, -1, -1) {}
	Data(int x, int y, int cx, int cy) : x(x), y(y), cx(cx), cy(cy) {}
};

Data operator+(Data l, Data r) {
	if (l.x > r.x) swap(l, r);
	if (l.y > r.x && l.cx != r.cx) l.y = r.x, l.cy = r.cx;
	else if (l.y > r.y && l.cx != r.cy) l.y = r.y, l.cy = r.cy;
	return l;
}

struct SGT {
	int n;
	vector<Data> z, t;
	SGT() {}
	
	void init(int _n) {
		n = _n;
		z.assign(n << 2, {});
		t.assign(n << 2, {});
	}
	
	void U(int u, int l, int r, int L, int R, const Data& d) {
		t[u] = t[u] + d;
		if (L <= l && r <= R) {
			z[u] = z[u] + d;
			return;
		}
		
		const int mid = (l + r) >> 1;
		if (L <= mid) U(u << 1, l, mid, L, R, d);
		if (R > mid) U(u << 1 | 1, mid + 1, r, L, R, d);
	}
	
	void U(int l, int r, const Data& d) {
		U(1, 0, n - 1, l, r, d);
	}
	
	Data Q(int u, int l, int r, int L, int R) {
		Data res = z[u];
		if (L <= l && r <= R) {
			res = res + t[u];
			return res;
		}
		
		const int mid = (l + r) >> 1;
		if (L <= mid) res = res + Q(u << 1, l, mid, L, R);
		if (R > mid) res = res + Q(u << 1 | 1, mid + 1, r, L, R);
		return res;
	}
	
	Data Q(int l, int r) {
		return Q(1, 0, n - 1, l, r);
	}
};

void solve() {
	int n;
	cin >> n;
	
	vector<Node> nodes(n);
	vector<int> disc;
	for (int i = 0, l, r, a, b; i < n; i++) {
		cin >> l >> r >> a >> b;
		nodes[i] = {l, r, a, b};
		disc.push_back(l);
		disc.push_back(r);
	}
	
	if (n == 1) {
		cout << 0 << '\n';
		return;
	}
	
	sort(nodes.begin(), nodes.end(), [&](auto x, auto y) { return x.b < y.b; });
	
	sort(disc.begin(), disc.end());
	disc.erase(unique(disc.begin(), disc.end()), disc.end());
	
	for (int i = 0; i < n; i++) {
		nodes[i].l = lower_bound(disc.begin(), disc.end(), nodes[i].l) - disc.begin();
		nodes[i].r = lower_bound(disc.begin(), disc.end(), nodes[i].r) - disc.begin();
	}
	
	vector<int> f(n);
	int siz = n; i64 ans = 0;
	iota(f.begin(), f.end(), 0);
	auto find = [&](int x) {
		while (x != f[x]) x = f[x] = f[f[x]];
		return x;
	};
	
	auto unite = [&](int u, int v, i64 w) {
		u = find(u), v = find(v);
		if (u != v) f[u] = v, ans += w, siz--;
	};
	
	SGT tree;
	vector<pair<int, int>> out;
	while (true) {
		int tsiz = siz;
		tree.init(disc.size());
		out.assign(n, {I, -1});
		
		for (int i = 0; i < n; i++) {
			int u = find(i);
			Data res = tree.Q(nodes[i].l, nodes[i].r);
			i64 v1 = res.x + nodes[i].a + nodes[i].b;
			i64 v2 = res.y + nodes[i].a + nodes[i].b;
			
			if (res.cx != u) {
				chmin(out[u], {v1, res.cx});
				if (res.cx != -1) chmin(out[res.cx], {v1, u});
			}
			else if (res.cy != u) {
				chmin(out[u], {v2, res.cy});
				if (res.cy != -1) chmin(out[res.cy], {v2, u});
			}
			tree.U(nodes[i].l, nodes[i].r, {nodes[i].a - nodes[i].b, I, find(i), -1});
		}
		
		tree.init(disc.size());
		for (int i = n - 1; i >= 0; i--) {
			int u = find(i);
			Data res = tree.Q(nodes[i].l, nodes[i].r);
			i64 v1 = res.x + nodes[i].a - nodes[i].b;
			i64 v2 = res.y + nodes[i].a - nodes[i].b;
			
			if (res.cx != u) {
				chmin(out[u], {v1, res.cx});
				if (res.cx != -1) chmin(out[res.cx], {v1, u});
			}
			else if (res.cy != u) {
				chmin(out[u], {v2, res.cy});
				if (res.cy != -1) chmin(out[res.cy], {v2, u});
			}
			tree.U(nodes[i].l, nodes[i].r, {nodes[i].a + nodes[i].b, I, find(i), -1});
		}
		
		for (int i = 0; i < n; i++) {
			if (find(i) != i || out[i].second == -1) continue;
			unite(i, out[i].second, out[i].first);
		}
		
		if (tsiz == siz) {
			ans = -1;
			break;
		}
		if (siz == 1) break;
	}
	cout << ans << '\n';
}

signed main() {
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	
	int t;
	cin >> t;
	while (t--) solve();
	
	return 0;
}
```
::::
