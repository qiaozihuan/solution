非常暴力的做法。

设当前的点集为 $S$，考虑新加入一个点 $u$，判断是否可行。

设对于 $S$ 可以新加入的点个数为 $m$，则新加入一点 $u$ 的转移式就是：

$$dp_{S\cup \{u\}}\leftarrow dp_{S\cup \{u\}}+\dfrac{dp_S}{m}$$

最后看合法的最大 popcount 值就是最大独立集，加起来即可。时间为 $O(2^nn^2)$。

```cpp
#include <bits/stdc++.h>
#define int long long
#define pb push_back
using namespace std;
const int N = 21, M = (1 << 20) + 5, Mod = 998244353;
int qkpow(int a, int b) {
	if(b == 0) return 1;
	if(b & 1) return a * qkpow(a, b - 1) % Mod;
	int t = qkpow(a, b >> 1); return t * t % Mod; 
} 
int n, m, dp[M], sum, ans, maxn, num, phi[N];
bool vis[N][N], Vis[M]; bool can[N], f;  vector <int> G[N];
signed main() {
	cin >> n >> m; for(int i = 0;i <= n; ++i) phi[i] = qkpow(i, Mod - 2);
	for(int i = 1, x, y;i <= m; ++i) { 
		cin >> x >> y; vis[x][y] = vis[y][x] = 1; G[x].pb(y), G[y].pb(x); }
	dp[0] = 1; vector <int> g;
	for(int i = 0;i < (1 << n); ++i) { f = num = 0; g.clear();
		for(int i = 1;i <= n; ++i) can[i] = 0;
		for(int j = 1;j <= n; ++j) // 新加入
			if(!(i & (1 << (j - 1)))) { bool flag = 1;
				for(int k = 0;k < G[j].size(); ++k) 
					if(i & (1 << (G[j][k] - 1))) { flag = 0; break ; } 
				if(flag) f = 1, g.pb(j), num ++;
			}
		for(int j = 0;j < g.size(); ++j)
			dp[i | (1 << (g[j] - 1))] = (dp[i | (1 << (g[j] - 1))] + dp[i] * phi[num] % Mod);
		if(!f and dp[i]) 
		Vis[i] = 1, maxn = max(maxn, 1ll * __builtin_popcount(i));
	} 
	for(int i = 0;i < (1 << n); ++i)
		if(Vis[i] and maxn == 1ll * __builtin_popcount(i)) ans = (ans + dp[i]) % Mod;
	cout << ans;
	return 0;
}
/*
诈骗的，显然我们只需要算最终到达的状态数量就行了 
*/
```
