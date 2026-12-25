显然一定是凸包上一条边凹陷进去变成两条边夹一个点，且这个点要离这条边尽量近，所以是在内凸包上。

外层凸包求出来然后旋转卡壳即可。

（说实话我一直不是很认同“旋转卡壳”这个名称，我认为这就是一种类似两个数组两个指针的归并类似物啊？？）

```cpp
#include <iostream>
#include <cmath>
#include <algorithm>
#define int long long
using namespace std;
struct P {
	int x, y;
	int id;
}p[100010], pp[100010], hull[100010];
int cc(P a, P b) { return a.x * b.y - a.y * b.x; }
bool cmp(P a, P b) {
	if(a.x != b.x) return a.x < b.x;
	return a.y < b.y;
}
P mvec(P a, P b) { return {b.x - a.x, b.y - a.y, 0}; }
int stk[100010];
bool vis[100010], del[100010];
signed main() {
	ios::sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	int T;
	cin >> T;
	while(T--) {
		int n;
		cin >> n;
		for(int i = 1; i <= n; i++) cin >> p[i].x >> p[i].y, p[i].id = i, pp[i] = p[i];
		sort(p + 1, p + n + 1, cmp);
		int h = 1;
		stk[h] = 1;
		for(int i = 2; i <= n; i++) {
			while(h > 1 && cc(mvec(p[stk[h - 1]], p[stk[h]]), mvec(p[stk[h]], p[i])) <= 0) vis[stk[h]] = 0, h--;
			vis[i] = 1;
			stk[++h] = i;
		}
		int sl = h;
		for(int i = n - 1; i >= 1; i--) {
			if(vis[i]) continue;
			while(h > sl && cc(mvec(p[stk[h - 1]], p[stk[h]]), mvec(p[stk[h]], p[i])) <= 0) vis[stk[h]] = 0, h--;
			vis[i] = 1;
			stk[++h] = i;
		}
		int ch = h - 1;
		for(int i = 1; i < h; i++) del[p[stk[i]].id] = 1, hull[i] = p[stk[i]];
		for(int i = 1; i <= n; i++) stk[i] = vis[i] = 0;
		// 外层凸包
		cerr << ch << '\n';
		if(ch == n) {
			cout << "-1\n";
			for(int i = 1; i <= n; i++) del[i] = p[i].x = p[i].y = p[i].id = 0, pp[i] = hull[i] = p[i];
			continue;
		}
		int N = 0;
		for(int i = 1; i <= n; i++) {
			if(del[i]) continue;
			p[++N] = pp[i];
		}
		sort(p + 1, p + N + 1, cmp);
		h = 1;
		stk[h] = 1;
		for(int i = 2; i <= N; i++) {
			while(h > 1 && cc(mvec(p[stk[h - 1]], p[stk[h]]), mvec(p[stk[h]], p[i])) <= 0) vis[stk[h]] = 0, h--;
			vis[i] = 1;
			stk[++h] = i;
		}
		sl = h;
		for(int i = N - 1; i >= 1; i--) {
			if(vis[i]) continue;
			while(h > sl && cc(mvec(p[stk[h - 1]], p[stk[h]]), mvec(p[stk[h]], p[i])) <= 0) vis[stk[h]] = 0, h--;
			vis[i] = 1;
			stk[++h] = i;
		}
		if(h > 1 && stk[h] == stk[1]) h--;
		int cp = 1, mn = 5e18;
		for(int i = 1; i <= ch; i++) {
			while(h > 1 && abs(cc(mvec(hull[i], hull[i % ch + 1]), mvec(hull[i % ch + 1], p[stk[cp]]))) > abs(cc(mvec(hull[i], hull[i % ch + 1]), mvec(hull[i % ch + 1], p[stk[cp % h + 1]]))))
				cp = cp % h + 1;
			mn = min(mn, abs(cc(mvec(hull[i], hull[i % ch + 1]), mvec(hull[i % ch + 1], p[stk[cp]]))));
		}
		int ans = 0;
		for(int i = 1; i <= ch; i++) ans += cc(hull[i], hull[i % ch + 1]);
		cout << ans - mn << '\n';
		for(int i = 1; i <= n; i++) del[i] = p[i].x = p[i].y = p[i].id = 0, pp[i] = hull[i] = p[i];
		for(int i = 1; i <= n; i++) stk[i] = vis[i] = 0;
	}
	return 0;
}
```
