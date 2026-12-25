不妨钦定先执行所有操作 2。如何判定一个局面合法？设 $f_i$ 为 $i$ 执行完操作 2 后的权值，那么有 $f_i \le 0$ 且 $f_{fa(i)} \ge f_i$，构造就是从上往下执行操作 1。

设 $x_u$ 为 $u$ 的子树总共有几次操作 2。限制相当于 $x_u \ge a_u$ 和 $a_u - x_u \ge a_v - x_v$。

不难发现一棵树能执行的总操作次数是一个区间，因此设 $l_u$ 和 $r_u$ 表示操作次数的上下界，考虑转移。

比较显然的转移有 $\max(a_u, \sum l_v) \le l_u \le r_u \le \sum r_v$，现在只考虑 $a_u - x_u \ge a_v - x_v$ 这个限制。

我们不太好通过这个直接得出 $x_u$ 的范围，尝试枚举 $s = x_u$。

- 有 $a_u - s \ge a_v - x_v \ge a_v - r_v$，因此马上可以得到 $s \le a_u - a_v + r_v$。
- 有 $\sum \max(l_v,a_v - a_u + s) \le s$，因为要保证 $x_u$ 可以通过 $\sum x_v$ 得到。

前面的限制可以 $\mathrm{O}(1)$ 求，最后一个限制直接二分即可。无解就是存在 $l_u > r_u$。时间复杂度 $\mathrm{O}(n \log V)$。

注意过程中的值要时刻对 inf 取 min，否则可能会爆 long long。

### Code

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;
const int N = 1e5 + 10;
const ll INF = 1e18;
int n, isOK;
ll a[N], l[N], r[N];
vector<int> G[N];
void Solve() {
	cin >> n;
	for(int i = 2, x; i <= n; ++i)
		cin >> x, G[x].push_back(i);
	for(int i = 1; i <= n; ++i)
		cin >> a[i];
	isOK = 1;
	for(int u = n; u >= 1; --u) {
		if(G[u].empty()) {
			l[u] = max((ll)0, a[u]), r[u] = INF;
			continue;
		}
		ll mn = INF;
		for(int v : G[u]) {
			l[u] = l[u] + l[v];
			r[u] = min(r[u] + r[v], INF);
			mn = min(mn, a[u] - a[v] + r[v]);
		}
		l[u] = max(l[u], a[u]);
		r[u] = min(r[u], mn);
		ll lef = l[u], rig = r[u], pos = l[u] - 1;
		while(lef <= rig) {
			ll mid = (lef + rig) / 2, sum = 0;
			for(int v : G[u]) {
				sum += max(l[v], mid - a[u] + a[v]);
				if(sum > mid) break;
			}
			if(sum <= mid) pos = mid, lef = mid + 1;
			else rig = mid - 1;
		}
		r[u] = pos;
		if(l[u] > r[u]) {
			isOK = 0; break;
		}
	}
	if(isOK) printf("Huoyu\n");
	else printf("Shuiniao\n");
	for(int i = 1; i <= n; ++i)
		l[i] = r[i] = 0, G[i].resize(0);
}
int main() {
	cin.tie(0)->sync_with_stdio(0);
	int id, t; cin >> id >> t;
	while(t--) Solve();
	return 0;
}
```
