## 思路

对于一颗树来说，重心一定在树的直径的中点。

假设基环树上点 $x$ 为树的重心，那么在环上一定存在一条没有被用到的边，即一条不存在于 $x$ 到树上任意一点最短路径上的边，我们在环上枚举这条边并将它拆掉，求一遍树的直径，于是答案就是所有直径长度求最小值再除以 $2$。

接下来的思路其他题解讲的很清楚了，这里就不说了。

## 代码

```cpp
#include <bits/stdc++.h>
#define int long long

using namespace std;

const int N = 1e5 + 10;
int n, len, ans, ans2;
int dp[N], s[N], ns[N], pre[N], pre2[N], suf[N], suf2[N], p1[N], p2[N];
int h[N], e[N * 2], w[N * 2], ne[N * 2], idx;
bool vis[N], c[N];
vector<int> circle, path;

void add(int a, int b, int c) {
	e[idx] = b, w[idx] = c, ne[idx] = h[a], h[a] = idx ++ ;
}

bool find_circle(int u, int fa, int v) {
	for (int i = h[u]; ~i; i = ne[i]) {
		int ver = e[i];
		if (ver == fa) continue;
		if (ver == v) return circle.push_back(v), path.push_back(w[i]), len += w[i], c[v] = true;
		if (find_circle(ver, u, v)) {
			circle.push_back(ver);
			path.push_back(w[i]), len += w[i];
			c[ver] = true;
			return true;
		}
	}
	return false;
}

bool dfs(int u, int fa) {
	vis[u] = true;
	for (int i = h[u]; ~i; i = ne[i]) {
		int ver = e[i];
		if (ver == fa) continue;
		if (vis[ver]) {
			find_circle(ver, -1, ver);
			return true;
		} if (dfs(ver, u)) return true;
	}
	return false;
}

void dfs2(int u, int fa) {
	int dp2 = 0;
	for (int i = h[u]; ~i; i = ne[i]) {
		int j = e[i];
		if (j == fa || c[j]) continue;
		dfs2(j, u);
		if (dp[j] + w[i] > dp[u]) dp2 = dp[u], dp[u] = dp[j] + w[i];
		else if (dp[j] + w[i] > dp2) dp2 = dp[j] + w[i];
	}
	ans2 = max(ans2, dp[u] + dp2);
}

signed main() {
	scanf("%lld", &n);
	memset(h, -1, sizeof h);
	for (int i = 1; i <= n; i ++ ) {
		int a, b, c;
		scanf("%lld%lld%lld", &a, &b, &c);
		add(a, b, c), add(b, a, c);
	}
	dfs(1, -1);
	for (int i : circle) dfs2(i, -1);
	for (int i = 1; i < circle.size(); i ++ ) s[i] = s[i - 1] + path[i - 1];
	for (int i = circle.size() - 2; i >= 0; i -- ) ns[i] = ns[i + 1] + path[i];
	for (int i = 0; i < circle.size(); i ++ ) {
		if (i == 0) {
			pre[i] = dp[circle[i]] + s[i];
			pre2[i] = dp[circle[i]] - s[i];	
		} else{
		    pre[i] = max(pre[i - 1], dp[circle[i]] + s[i]);
		    p1[i] = max(p1[i - 1], dp[circle[i]] + s[i] + pre2[i - 1]);
		    pre2[i] = max(pre2[i - 1], dp[circle[i]] - s[i]);
	    }
	}
	for (int i = circle.size() - 1; i >= 0; i -- ) {
		suf[i] = max(suf[i + 1], dp[circle[i]] + ns[i]);
		if (i < circle.size() - 1) p2[i] = max(p2[i + 1], dp[circle[i]] + ns[i] + suf2[i + 1]);
		suf2[i] = max(suf2[i + 1], dp[circle[i]] - ns[i]);
	}
	ans = max(ans2, p1[circle.size() - 1]);
	for (int i = 0; i < circle.size() - 1; i ++ )
		ans = min(ans, max(ans2, max(pre[i] + suf[i + 1] + path[path.size() - 1], max(p1[i], p2[i + 1]))));
	printf("%.1lf\n", ans / 2.0);
	return 0;
}
```
