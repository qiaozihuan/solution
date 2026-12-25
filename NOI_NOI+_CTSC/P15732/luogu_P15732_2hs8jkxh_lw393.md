NOIP 模拟赛出现 slope trick？

把 DP 式子写出来：

$$f_{i,j} = \min_{a+b=j} (f_{ls,a}+f_{rs,b}) + |a_i - j|$$

然后前面是一个 Minkowski 和形式，后面是一个一个绝对值函数。

我们知道 $i$ 没有儿子的时候，应当是凸的（因为是一次绝对值函数），然后在做完两个儿子的卷积以后，我们知道它还是凸的，最后，凸函数的叠加也还是凸的。

所以 $f_{i}$ 就是凸的。

这个时候就套路了，直接记录斜率变化点（slope trick），以及最低点的值即可。凸函数的 Minkowski 和可以直接 $O(n)$ 合并。

我的写法可能比较菜，多了个 $\log n$。

下面代码复杂度是 $O(2^nn\log n+qn^2\log n)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long

void solve() {
	int n; cin >> n;
	vector<int> a(1 << n);
	for(int i = 1; i < (1 << n); i++) cin >> a[i];
	vector<int> f(1 << n);
	vector<vector<int> > s(1 << n);
	for(int i = (1 << n) - 1; i >= 1; i--) {
		int ls = 2 * i, rs = 2 * i + 1;
		if(ls > (1 << n) - 1) { s[i] = {a[i], a[i]}; f[i] = 0; continue; }
		f[i] = f[ls] + f[rs]; 
		for(int j = 0; j < s[ls].size(); j++)
			s[i].push_back(s[ls][j] + s[rs][j]);
		int midl = s[i].size() / 2 - 1, midr = s[i].size() / 2;
		int L = s[i][midl], R = s[i][midr];
		if(a[i] < L) { f[i] += L - a[i]; }
		if(a[i] > R) { f[i] += a[i] - R; }
		s[i].push_back(a[i]), s[i].push_back(a[i]);
		sort(s[i].begin(), s[i].end(), less<int>());
	}
	int q; cin >> q;
	for(int i = 1; i <= q; i++) {
		int x, y; cin >> x >> y;
		a[x] = y;
		for(int i = x; i >= 1; i /= 2) {
			int ls = 2 * i, rs = 2 * i + 1;
			if(ls > (1 << n) - 1) { s[i] = {a[i], a[i]}; f[i] = 0; continue; }
			f[i] = f[ls] + f[rs]; s[i].clear();
			for(int j = 0; j < s[ls].size(); j++)
				s[i].push_back(s[ls][j] + s[rs][j]);
			int midl = s[i].size() / 2 - 1, midr = s[i].size() / 2;
			int L = s[i][midl], R = s[i][midr];
			if(a[i] < L) { f[i] += L - a[i]; }
			if(a[i] > R) { f[i] += a[i] - R; }
			s[i].push_back(a[i]), s[i].push_back(a[i]);
			sort(s[i].begin(), s[i].end(), less<int>());
		} cout << f[1] << '\n';
	}
}

signed main() {
	ios::sync_with_stdio(false);
	ios_base::sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	// For Problem with file IO
	// #ifndef CPH
	//   freopen(".in", "r", stdin);
	//   freopen(".out", "w", stdout);
	// #endif
	int t = 1;
	cin >> t >> t;
	while(t--) {
		solve();
	}
	return 0;
}
```
