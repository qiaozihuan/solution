# Description
给定 $a_1\sim a_n$，$q$ 次查询 $l_j,r_j,k_j$，求

$$\sum_{i\in [l_j,r_j-k_j)}\min a[i,i+k_j)$$

# Limitations
$1\le n,q\le 10^5,1\le a_i\le 10^9$

$1\le l_j\le r_j\le n,1\le k_j\le r_j-l_j+1$

$2\text{s},512\text{MB}$

# Solution
图形法，下面的图中只有第一象限。视 $n,q$ 同阶，用单调栈求出每个 $a_i$ 作为 $\min$ 的极大区间 $(L_i,R_i)$。建坐标系，横轴为 $l$ 纵轴为 $k$，那么是一个平行四边形，底长 $i-L_i$，高 $R_i-i$。

![](https://cdn.luogu.com.cn/upload/image_hosting/wtsxcc18.png)

容易差分成四块，每块是下面的图形（只画了其中一块）：
![](https://cdn.luogu.com.cn/upload/image_hosting/9l2s8lbr.png)

仍然不好维护，拆成两块后缀：
![](https://cdn.luogu.com.cn/upload/image_hosting/eovkta2r.png)

现在是对阴影部分加，再减去深色的矩形，查询是求第 $k_k$ 行上的 $[l_j,r_j]$ 区间和。由于阴影部分是斜 $45^\circ$ 的，要旋转坐标轴，点变为 $(l+k,k)$。对 $k$ 轴做扫描线，用 BIT 维护两块区域的区间和即可，复杂度 $O(n\log n)$。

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

inline int lowbit(int x) {
	return x & (-x);
}

struct Fenwick {
	int n;
	vector<i64> c1, c2;
	
	inline Fenwick() {}
	inline Fenwick(int _n): n(_n) { c1.resize(n), c2.resize(n); }
	
	inline void add(int x, i64 k) {
		for (int i = x + 1; i <= n; i += lowbit(i)) {
			c1[i - 1] += k;
			c2[i - 1] += k * x;
		}
	}
	
	inline i64 ask(int x) {
		i64 res = 0;
		for (int i = x + 1; i; i -= lowbit(i)) {
			res += c1[i - 1] * (x + 1) - c2[i - 1];
		}
		return res;
	}
	
	inline void update(int l, int r, i64 v) {
		add(l, v);
		add(r + 1, -v);
	}
	
	inline i64 sum(int l, int r) {
		return ask(r) - ask(l - 1);
	}
};

signed main() {
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	
	int n, q;
	cin >> n >> q;
	
	vector<int> a(n);
	for (int i = 0; i < n; i++) cin >> a[i];
	
	vector<vector<array<int, 3>>> qry(n + 1);
	for (int i = 0, l, r, k; i < q; i++) {
		cin >> l >> r >> k;
		l--, r--;
		qry[k].push_back({l, r - k + 1, i});
	}
	
	vector<int> L(n);
	{
		stack<int> stk;
		for (int i = 0; i < n; i++) {
			while (!stk.empty() && a[stk.top()] >= a[i]) stk.pop();
			L[i] = stk.empty() ? -1 : stk.top();
			stk.push(i);
		}
	}
	
	vector<int> R(n);
	{
		stack<int> stk;
		for (int i = n - 1; i >= 0; i--) {
			while (!stk.empty() && a[stk.top()] > a[i]) stk.pop();
			R[i] = stk.empty() ? n : stk.top();
			stk.push(i);
		}
	}
	
	vector<vector<pair<int, int>>> mdf(n + 1);
	auto upd = [&](int l, int r, int x) {
		if (l == -1 || r - l + 1 > n) return;
		mdf[r - l + 1].push_back({l, x});
	};
	
	for (int i = 0; i < n; i++) {
		upd(i, i, a[i]), upd(L[i], i, -a[i]);
		upd(i, R[i], -a[i]), upd(L[i], R[i], a[i]);
	}
	
	Fenwick t1(n * 2), t2(n * 2);
	vector<i64> ans(q);
	for (int k = 1; k <= n; k++) {
		for (auto [i, x] : mdf[k])
			t1.add(i + 1, -x), t2.add(i + k, x);
		for (auto [l, r, id] : qry[k])
			ans[id] = t1.sum(l, r) + t2.sum(l + k, r + k);
	}
	
	for (int i = 0; i < q; i++) cout << ans[i] << '\n';
	return 0;
}
```
::::
