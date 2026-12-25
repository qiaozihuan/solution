一开始以为每行只能放一个区间，然后根本不会做。

设所有位置中，最多有 $k$ 个区间同时覆盖某个位置。答案为 $\max(0,2k-n-1)$。

考虑证明这是答案的下界。考虑被 $k$ 个区间覆盖的位置。这些色块必须放在不同的行上，其余 $n-k$ 行最多将它们分成 $n-k+1$ 段，因此至少有 $k-(n-k+1)=2k-n-1$ 个色块纵向相连。

接下来就是如何构造出下界。先按左端点排序，用小根堆维护每组最后一个区间的右端点：
- 若最小右端点小于当前左端点，就把当前区间加入该组。
- 否则新建一组。
这样得到恰好 $k$ 组，每组内区间互不相交，可以放在同一行。

所有包含至少两个区间的组放在前面，每组后面留一行空行，剩下的组用剩余空行尽量隔开。

设有 $b$ 个多区间组，$s$ 个单区间组，则有 $k=s+b,2b+s \le n$。第一步后，还剩 $n-k-b$ 行空行，$n-k-b=n-(s+b)-b=n-(2b+s) \ge 0$。所以第一步一定够用。最终只可能在单区间组之间产生贡献，答案为 $\max(0,s-(n-k-b)-1)=\max(0,2k-n-1)$。我们就构造出了方案。时间复杂度 $O(n \log n)$。

```cpp
struct node {
	int l, r, id;
}a[N];
inline bool cmp(node a, node b) {
	return a.l < b.l;
}
inline void solve() {
	cin >> n;
	for (int i = 1; i <= n; i ++) {
		cin >> a[i].l >> a[i].r;
		a[i].id = i;
		E[i].clear();
	}
	sort (a + 1, a + n + 1, cmp);
	priority_queue<pair<int, int>, vector<pair<int, int> >, greater<pair<int, int> > > q;
	k = 0;
	for (int i = 1; i <= n; i ++) {
		int x;
		if (q.size() && q.top().first < a[i].l) {
			x = q.top().second;
			q.pop();
		} else x = ++ k;
		E[x].push_back(a[i].id);
		q.push({a[i].r, x});
	}
	int p = 1, b = 0;
	for (int i = 1; i <= k; i ++)
		if (E[i].size() > 1) {
			for (int x : E[i]) t[x] = p;
			p += 2;
			b ++;
		}
	int m = n - k - b;
	for (int i = 1; i <= k; i ++)
		if (E[i].size() == 1) {
			t[E[i].front()] = p ++;
			if (m > 0) p ++, m --;
		}
	cout << max(0, 2 * k - n - 1) << '\n';
	for (int i = 1; i <= n; i ++) cout << t[i] << ' ';
	cout << '\n';
}
signed main() {
	ios :: sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	cin >> T;
	while (T --) solve();
	return 0;
}
```
