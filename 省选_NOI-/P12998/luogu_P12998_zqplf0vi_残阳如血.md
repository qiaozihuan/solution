毒瘤。

套路地，考虑破环成链，注意两倍空间。

枚举区间起点 $i$，然后尝试找到区间右端点。可以发现答案并不具有连续的单调性，所以试着使用数据结构来维护。

对于每种颜色 $c$ 都存在一个可行区间 $[i,x]\cup[l,r]$，分别为颜色 $c$ 不出现的区间和颜色 $c$ 出现 $[A_i,B_i]$ 次的区间。我们在线段树上维护所有区间，统计每个点被多少个点覆盖，如果一个点被 $m$ 个区间同时覆盖则说明这个点是一个可行解。显然可以使用线段树来维护。

可以注意到 $i\to i+1$ 时只有位置 $i$ 的颜色区间会发生变化，更新这一个颜色即可。

代码感觉不是很好写，获取可行区间的细节有点多（也可能是我写丑了），需要一定的代码能力。

时间复杂度 $O(Tn\log n)$。

:::success[AC Code]
```cpp
#include <bits/stdc++.h>
using lint = long long;
using pii = std::pair<int, int>;
constexpr int N = 2e5 + 10;

lint ans;
std::vector<int> pos[N];
std::pair<pii, pii> lst[N];
int testcase, kase, n, m, a[N], L[N], R[N];

struct SegmentTree {
	struct Data {
		int max; // 最大值 
		int cnt; // 最大值出现次数
		int lzy; // 懒标记
	} tr[N << 2];
	
	void maketag(int u, int x) {
		tr[u].max += x;
		tr[u].lzy += x;
	}
	
	Data pushup(const Data &ls, const Data &rs) {
		Data res; res.cnt = res.lzy = 0;
		res.max = std::max(ls.max, rs.max);
		if (res.max == ls.max) res.cnt += ls.cnt;
		if (res.max == rs.max) res.cnt += rs.cnt;
		return res;
	}
	
	void pushdown(int u) {
		maketag(u << 1, tr[u].lzy);
		maketag(u << 1 | 1, tr[u].lzy);
		tr[u].lzy = 0;
	}
	
	void build(int u, int l, int r) {
		if (l == r) {
			tr[u].max = 0;
			tr[u].cnt = 1;
			tr[u].lzy = 0;
			return ;
		}
		int mid = l + r >> 1;
		build(u << 1, l, mid);
		build(u << 1 | 1, mid + 1, r);
		tr[u] = pushup(tr[u << 1], tr[u << 1 | 1]);
	}
	
	void modify(int u, int l, int r, int ql, int qr, int x) {
		if (ql <= l && r <= qr) {
			maketag(u, x);
			return ;
		}
		int mid = l + r >> 1;
		pushdown(u);
		if (ql <= mid) modify(u << 1, l, mid, ql, qr, x);
		if (qr > mid) modify(u << 1 | 1, mid + 1, r, ql, qr, x);
		tr[u] = pushup(tr[u << 1], tr[u << 1 | 1]);
	}
	
	Data query(int u, int l, int r, int ql, int qr) {
		if (ql <= l && r <= qr) return tr[u];
		pushdown(u);
		int mid = l + r >> 1;
		if (qr <= mid) return query(u << 1, l, mid, ql, qr);
		if (ql > mid) return query(u << 1 | 1, mid + 1, r, ql, qr);
		return pushup(query(u << 1, l, mid, ql, qr), query(u << 1 | 1, mid + 1, r, ql, qr));
	}
} T;

std::pair<pii, pii> get(int p, int color) {
	if (pos[color].empty()) return {{1, 2 * n + 1}, {2, 1}};
	
	auto it = std::lower_bound(pos[color].begin(), pos[color].end(), p);
	int u = it - pos[color].begin() - 1;
	
	if (L[color] == 0) {
		int idx = u + R[color] + 1;
		if (idx >= pos[color].size()) idx = 2 * n + 1;
		else idx = pos[color][u + R[color] + 1] - 1;
		return {{p, idx}, {2, 1}};
	} else {
		std::pair<pii, pii> res;
		res.first.first = p;
		if (it == pos[color].end()) res.first.second = 2 * n + 1;
		else res.first.second = *it - 1;
		
		if (u + L[color] >= pos[color].size()) res.second.first = 2 * n + 1;
		else res.second.first = pos[color][u + L[color]];
		
		if (u + R[color] + 1 >= pos[color].size()) res.second.second = 2 * n + 1;
		else res.second.second = pos[color][u + R[color] + 1] - 1;
		
		return res;
	}
}

void solve() {
	std::cin >> n >> m, ans = 0, std::cout << "Case #" << ++kase << ": ";
	T.build(1, 1, n * 2 + 1);
	for (int i = 1; i <= m; ++i) std::cin >> L[i] >> R[i], pos[i].clear();
	for (int i = 1; i <= n; ++i) {
		std::cin >> a[i], a[i + n] = a[i];
		pos[a[i]].emplace_back(i);
		pos[a[i]].emplace_back(i + n);
	}
	for (int i = 1; i <= m; ++i) std::sort(pos[i].begin(), pos[i].end());
	for (int i = 1; i <= m; ++i) {
		lst[i] = get(1, i);
		if (lst[i].first.first <= lst[i].first.second) T.modify(1, 1, n * 2 + 1, lst[i].first.first, lst[i].first.second, 1);
		if (lst[i].second.first <= lst[i].second.second) T.modify(1, 1, n * 2 + 1, lst[i].second.first, lst[i].second.second, 1);
	}
	for (int i = 1; i <= n; ++i) {
		auto u = T.query(1, 1, n * 2 + 1, i + 1, i + n - 2);
		if (u.max == m) ans += u.cnt;
		if (lst[a[i]].first.first <= lst[a[i]].first.second) T.modify(1, 1, n * 2 + 1, lst[a[i]].first.first, lst[a[i]].first.second, -1);
		if (lst[a[i]].second.first <= lst[a[i]].second.second) T.modify(1, 1, n * 2 + 1, lst[a[i]].second.first, lst[a[i]].second.second, -1);
		lst[a[i]] = get(i + 1, a[i]);
		if (lst[a[i]].first.first <= lst[a[i]].first.second) T.modify(1, 1, n * 2 + 1, lst[a[i]].first.first, lst[a[i]].first.second, 1);
		if (lst[a[i]].second.first <= lst[a[i]].second.second) T.modify(1, 1, n * 2 + 1, lst[a[i]].second.first, lst[a[i]].second.second, 1);
	}
	std::cout << ans << "\n";
}

int main() {
	std::cin.tie(0)->sync_with_stdio(0);
	for (std::cin >> testcase; testcase; --testcase) solve();
	std::cout.flush();
	return 0;
}
```
:::
