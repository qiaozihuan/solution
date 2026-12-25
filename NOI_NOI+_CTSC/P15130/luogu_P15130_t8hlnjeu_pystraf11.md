# Description
给定 $h_1\sim h_n$，$q$ 次查询 $l,r$ 求对于 $i\in [l,r]$，$(i,h_i)$ 构成的上凸包点数。

# Limitations
$1\le n,q\le 10^5$

$1\le h_i\le 10^{12}$

$1\le l\le r\le n$

$1\text{s},512\text{MB}$

# Solution
视 $n,q$ 同阶。考虑对 $[l,r]$ 猫树分治，那么每层需要建立 $\text{mid}$ 向两边的凸包，处理查询时需要合并两个凸包。

考虑建立，我们不可能把每个 $i$ 的凸包都存下来，考虑让每个 $i$ 向当时的前驱连边，会形成一棵以 $\text{mid}$ 为根的树，每个 $i$ 的凸包对应一条根链。

考虑合并，我们需要找两个凸包的公切线，在左半倍增跳 $x$，对每个 $x$ 在右半倍增跳 $y$ 找最优切点来 check，单次复杂度 $O(\log^ 2n)$。

于是总时间复杂度 $O(n\log^2 n)$，空间复杂度 $O(n\log n)$。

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

signed main() {
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	
	int n; cin >> n; vector<i64> a(n);
	for (int i = 0; i < n; i++) cin >> a[i];
	
	int q; cin >> q; vector<int> L(q), R(q);
	for (int i = 0; i < q; i++) {
		cin >> L[i] >> R[i], L[i]--, R[i]--;
	}
	
	int m = __lg(n) + 1;
	vector anc(n, vector<int>(m, -1));
	auto check = [&](int x, int y, int z) {
		return (a[y] - a[x]) * (z - y) <= (a[z] - a[y]) * (y - x);
	};
	
	auto jump = [&](int x, int y) {
		int s = 1;
		for (int i = m - 1; i >= 0; i--) {
			int z = anc[y][i]; 
			if (z != -1 && anc[z][0] != -1 && !check(x, anc[z][0], z)) s += 1 << i, y = z; 
		}
		if (anc[y][0] != -1 && !check(x, anc[y][0], y)) y = anc[y][0], s++;
		return make_pair(anc[x][0] == -1 || check(x, anc[x][0], y) ? s : -1, y);
	};
	
	auto query = [&](int x, int y) {
		int s = 1;
		for (int j = m - 1; j >= 0; j--) {
			if (anc[x][j] != -1 && jump(anc[x][j], y).first == -1)
				s += 1 << j, x = anc[x][j];
		}
		if (anc[x][0] != -1 && jump(x, y).first == -1) x = anc[x][0], s++; auto z = jump(x, y);
		return z.first + s - 1 - (z.second == x);
	};
	
	vector<int> ans(q);
	auto solve = [&](auto &&self, int l, int r, const vector<int>& rec) -> void {
		if (l == r || rec.empty()) return;
		const int mid = (l + r) >> 1;
		vector<int> recl, recr, cur;
		for (auto j : rec) {
			if (R[j] <= mid) recl.push_back(j);
			else if (L[j] > mid) recr.push_back(j);
			else cur.push_back(j);
		}
		
		vector<int> h;
		for (int i = mid; i <= r; i++) {
			while (h.size() > 1 && check(h[h.size() - 2], h.back(), i)) h.pop_back();
			anc[i][0] = h.empty() ? -1 : h.back();
			h.push_back(i);
		}
		
		h.clear();
		for (int i = mid; i >= l; i--) {
			while (h.size() > 1 && check(i, h.back(), h[h.size() - 2])) h.pop_back();
			anc[i][0] = h.empty() ? -1 : h.back();
			h.push_back(i);
		}
		
		for (int j = 1; j < m; j++)
			for (int i = l; i <= r; i++) {
				int p = anc[i][j - 1];
				anc[i][j] = p == -1 ? -1 : anc[p][j - 1];
			}
		
		for (auto j : cur) ans[j] = query(L[j], R[j]);
		self(self, l, mid, recl), self(self, mid + 1, r, recr);
	};
	
	vector<int> rec(q);
	iota(rec.begin(), rec.end(), 0);
	solve(solve, 0, n - 1, rec);
	for (int i = 0; i < q; i++) cout << ans[i] << '\n';
	return 0;
}
```
::::
