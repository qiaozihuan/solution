感受一下，没有什么强力的性质，也没有什么妙妙转化。

有点难过，那只能使用最朴素的思路了，暴力询问。

于是考虑分治，记三元组 $(l, r, s)$ 分别表示当前带确定区间左右端点以及确定在当前区间中的集合。

考虑将整个区间分为左半边和右半边，从待确定集合中拿两个数，分别**放满**左半边和右半边，然后询问。如果返回 $0$，说明两个反了，如果是 $2$，说明刚好，如果是一，就说明两个数在同一半边里，于是把两个数合并，这里可以使用启发式合并。

简要分析一下复杂度应该是两只 $\log$ 的。询问次数大概是 $6000$ 左右，可以通过。

```cpp
const int N = 1e3 + 7;
int n;
int ans[N], tst[N];
vector<int> a[N];

#define mid (l + r >> 1)
inline void f(int l, int r, vector<int> v) {
	if (l == r) return ans[l] = *v.begin(), void();
	vector<int> t[N];
	for (auto it : v) t[it].eb(it);
	auto p1 = v.begin();
	auto p2 = v.rbegin();
	vector<int> L, R;
	while (*p1 != *p2) {
		cout << 0 << ' ';
		rep(i, 1, mid) cout << *p1 << ' ';
		rep(i, mid + 1, n) cout << *p2 << ' ';
		cout << '\n';
		int c;
		cin >> c;
		if (c == 0) {
			for (auto it : t[*p2]) L.eb(it);
			for (auto it : t[*p1]) R.eb(it);
			p1 = next(p1);
			if (*p1 == *p2) break;
			p2 = next(p2);
		} else if (c == 2) {
			for (auto it : t[*p2]) R.eb(it);
			for (auto it : t[*p1]) L.eb(it);
			p1 = next(p1);
			if (*p1 == *p2) break;
			p2 = next(p2);
		} else {
			if (t[*p1].size() > t[*p2].size()) {
				for (auto it : t[*p2]) t[*p1].eb(it);
				p2 = next(p2);
				if (*p1 == *p2) break;
			} else {
				for (auto it : t[*p1]) t[*p2].eb(it);
				p1 = next(p1);
				if (*p1 == *p2) break;
			}
		}
	}
	if (L.size() < mid - l + 1) for (auto it : t[*p1]) L.eb(it);
	if (R.size() < r - mid) for (auto it : t[*p1]) R.eb(it);
	f(l, mid, L), f(mid + 1, r, R);
}

signed main() {
    // std::ios::sync_with_stdio(false);   
    // std::cin.tie(0);
    // std::cout.tie(0);

    cin >> n;
	vector<int> a;
	rep(i, 1, n) a.eb(i);
	f(1, n, a);
	cout << 1 << ' ';
	rep(i, 1, n) cout << ans[i] << ' ';

    return 0;
}
```
