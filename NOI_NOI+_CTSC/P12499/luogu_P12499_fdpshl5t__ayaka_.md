诈骗。

### 思路

转换三次式子即可。

首先入手会发现 $g(u,v)$ 以及 $\frac{1}{2} \operatorname{dis}(u,v)$这个东西很恶心，遂把式子整体乘一个 $2\times n$。转换出来是这样的：

$$2\times \sum_{x=1}^n f(x,u,v) \ge n\times \operatorname{dis}(u,v) + 2nk$$

然后考虑到 $n\times \operatorname{dis}(u,v)=\sum_{x=1}^n f(x,u,v)+f(x,v,u)$，则式子再变为：

$$\sum_{x=1}^n f(x,u,v) \ge \sum_{x=1}^n f(x,v,u) + 2nk$$

移项后得：

$$\sum_{x=1}^n f(x,u,v)-f(x,v,u) \ge  2nk$$

最后发现 $f(x,u,v)-f(x,v,u)=\operatorname{dis}(x,v)-\operatorname{dis}(x,u)$，得出最终式子：

$$\sum_{x=1}^n \operatorname{dis}(x,v)-\operatorname{dis}(x,u) \ge  2nk$$

设 $\sum_{x=1}^n\operatorname{dis}(x,u) = d_u$，换根求出所有的 $d_u$ 后双指针即可。

### 代码


```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
int T, n, k, x, y, z, d[2000005], son[2000005], h[2000005], ans;
vector<pair<int, int>> e[2000005];
int dfs(int u, int fa) {
	int res = 0;
	for (auto i : e[u]) {
		int v = i.first, w = i.second;
		if (v == fa) continue;
		res += dfs(v, u) + w;
		son[u] += son[v];
		h[v] = w;
	}
	return res;
}
void dp(int u, int fa) {
	d[u] = d[fa] - h[u] * son[u] + h[u] * (son[1] - son[u]);
	for (auto i : e[u]) {
		int v = i.first;
		if (v == fa) continue;
		dp(v, u);
	}
	return ;
}
signed main() {
	cin >> T;
	while (T--) {
		ans = 0;
		cin >> n >> k;
		for (int i = 1; i <= n; i++) e[i].clear(), d[i] = h[i] = 0, son[i] = 1;
		k = 2 * n * k;
		for (int i = 1; i < n; i++) {
			cin >> x >> y >> z;
			e[x].push_back({y, z});
			e[y].push_back({x, z});
		}
		d[0] = dfs(1, 0);
		dp(1, 0);
		sort(d + 1, d + n + 1);
		d[n + 1] = 0x3f3f3f3f3f3f;
		for (int i = 1, j = 1; i <= n; i++) {
			while (j <= n && d[j] - d[i] < k) j++;
			ans += n - j + 1;
		}
		cout << ans << "\n";
	}
	return 0;
}
```
