签到题？

考虑暴力怎么写，将坐标离散化之后会得到一块块小矩形。由于一个给出矩形的 $4$ 种可能情况所覆盖的格子互不重复，如果确定了一块小矩形要覆盖，那么每个给出矩形的状态也会因此确定下来。使用随机赋权哈希，将对应状态的哈希值用 umap 存下来，把面积累加上去即可做到 $\mathcal O(n^3)$。

考虑优化，发现一个事实：横纵坐标是独立的，因此可以把 $x$ 和 $y$ 分开考虑，沿用上面的做法可以做到 $\mathcal O(n^2)$。

考虑进一步优化，把给出的区间搞下来扫描线，从左往右枚举每一个小段，当进入或离开一个区间时，该区间的状态会随之改变，直接更新哈希值即可，瓶颈在排序，时间复杂度为 $\mathcal O(n\log n)$。

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef unsigned long long ull;
const int N = 1e6 + 5;
int n, w, h, l[N], u[N], r[N], d[N], t, x[N], c; pair<int, int> b[N]; ull v1[N], v2[N];
int calc(int l[], int r[], int m) {
	x[t = 1] = 0, x[++t] = m, c = 0; unordered_map<ull, int> mp;
	for (int i = 1; i <= n; i++) x[++t] = l[i], x[++t] = r[i];
	sort(x + 1, x + 1 + t), t = unique(x + 1, x + 1 + t) - x - 1;
	for (int i = 1; i <= n; i++) b[++c] = {lower_bound(x + 1, x + 1 + t, l[i]) - x, i}, b[++c] = {lower_bound(x + 1, x + 1 + t, r[i]) - x, -i};
	sort(b + 1, b + 1 + c); mt19937_64 rnd(time(0)); ull h = 0;
	for (int i = 1; i <= n; i++) v1[i] = rnd(), v2[i] = rnd(), h += v1[i];
	for (int i = 1, j = 1, v; i < t; i++) {
		while (j <= c && b[j].first <= i) v = abs(b[j].second), h += (v == b[j++].second ? 1 : -1) * (v2[v] - v1[v]);
		mp[h] += x[i + 1] - x[i];
	}
	int ans = 0; for (auto [x, y] : mp) ans = max(ans, y); return ans;
}
int main() {
	ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
	cin >> n >> w >> h;
	for (int i = 1; i <= n; i++) cin >> l[i] >> u[i] >> r[i] >> d[i];
	cout << (ull)calc(l, r, w) * calc(u, d, h);
}
```
