以下称一组为在同一行的颜色。

那么首先发现如果两组颜色没有交集，那么把它们合在一起显然是不劣的，所以我们分出来的组一定是两两有交的。

如何实现这个呢？

我们可以把颜色按左端点升序排序，然后枚举每个节点，如果他的左端点大于当前右端点最小的那一个组，就把它放到这个组里，否则，只能让他单开一组了。

用一个优先队列可做到 $O(n\log n)$。

接下来考虑如何安排这些组。

设组数为 $tot$。

因为两两有交，所以只要两个组相邻，就会产生代价。

那我们肯定先把组放到奇数行的位置。

但如果 $n < 2tot - 1$ 的话，有些组就只能往偶数行放。

队友给出了一个从前往后放的做法，但是假了。

实际上，如果 $n$ 为偶数，那么我们从后往前放偶数行，被放在最后一行的格子只会有 $1$ 代价，比从前往后要优。

分析一下，总代价就是 $tot - 1 - (n-tot) = 2tot - 1 - n$。

其实就是总共有 $n - tot$ 个空行，要给 $n-1$ 个相邻组隔开，隔不开的相邻组就会产生代价。

当然还要和 $0$ 比大小，因为有可能不会产生代价，赛时因为这个吃了发罚时。

代码：
```cpp
#include<bits/stdc++.h>
#define ll long long
#define ull unsigned ll
#define pii pair<ll, ll>
#define ld long double
#define Suika 0
#define rep(i, j, k) for(int i=j;i<=k;i++)
#define dow(i, j, k) for(int i=j;i>=k;i--)
using namespace std;
const int N = 4e5 + 10;
const int M = 1e9;
const int mod = 998244353;
const ld eps = 1e-12;
const ll inv2 = 500000004;
const ull B = 13331;
int t, n, l[N], r[N], ans[N];
pair<int, pair<int, int>> a[N];
int ord[N], cnt;
int main() {
//	freopen("talent.in", "r", stdin);
//	freopen("talent.out", "w", stdout);
	ios::sync_with_stdio(Suika);
	cin.tie(Suika);
	cout.tie(Suika);
	cin >> t;
	while (t--) {
		cin >> n;
		rep(i, 1, n) cin >> l[i] >> r[i];
		rep(i, 1, n) a[i] = {l[i], {r[i], i}};
		sort(a + 1, a + n + 1);
		priority_queue<pair<ll, int>, vector<pair<ll, int>>, greater<pair<ll, int>>> q;
		int tot = 0;
		rep(i, 1, n) {
			int l = a[i].first, r = a[i].second.first, idx = a[i].second.second;
			if (!q.empty() && q.top().first < l) {
				auto tp = q.top(); q.pop();
				ans[idx] = tp.second;
				q.push({r, tp.second});
			} else {
				ans[idx] = ++tot;
				q.push({r, tot});
			}
		}
		cout << max(tot * 2 - n - 1, 0) << "\n";
		cnt = 0;
		for (int i = 1; i <= n && cnt < tot; i += 2) ord[++cnt] = i;
		for (int i = n - (n & 1); i >= 1 && cnt < tot; i -= 2) ord[++cnt] = i;
		sort(ord + 1, ord + cnt + 1);
		// rep(i, 1, n) cout << ord[i] << " ";
		// cout << "\n";
		rep(i, 1, n) cout << ord[ans[i]] << " ";
		cout << "\n";
	}
//	cerr << "\n" << (sizeof(dp) / 1024 / 1024);
	return Suika;
}
```
