我们考虑钦定直径。

设 $f_{i,j,k,0/1,0/1}$ 表示 $(i,j)$ 之间确定了，到达 $i$ 的边是否确定，到达 $j$ 的边是否确定的答案。

然后考虑转移，可以思考我们要把一些数值浪费在其他地方，先计算能浪费多少，就是已经确定的点向周围能扩展的点数。如果还能浪费尝试浪费，然后枚举还能通往的 $i$ 或 $j$ 的出边，转移即可，记得考虑将 $i$ 或 $j$ 定死了的情况。

复杂度大概 $O(n^3)-O(n^4)$，代码：

```cpp
#include <bits/stdc++.h>

#define int long long

using namespace std;

const int N = 1e6 + 5;

int T, n, a[N], f[205][205][205][2][2], siz[N], dis[205][205];

vector <int> g[N];

void dfs1 (int u, int fa) {
	siz[u] = 1;
	for (int v : g[u]) {
		if (v == fa) continue;
		dfs1 (v, u);
		siz[u] += siz[v];
	}
	return;
}

void dfs2 (int rt, int u, int fa) {
	for (int v : g[u]) {
		if (v == fa) continue;
		dis[rt][v] = dis[rt][u] + 1;
		dfs2 (rt, v, u);
	}
	return;
}

int dfs (int i, int j, int k, int t1, int t2) {
	if (f[i][j][k][t1][t2] != -1) return f[i][j][k][t1][t2];
	int ans = 0;
	int t = n - ((1 - t1) * siz[i]) - ((1 - t2) * siz[j]) - dis[i][j] + 2;
    if (k - 1 - (dis[i][j] - 2) < t) ans = max(ans, dfs (i, j, k + 1, t1, t2));
    if (!t1) {
	    ans = max(ans, dfs (i, j, k + 1, 1, t2) + a[k]);
    	for (int v : g[i]) {
	    	if (dis[v][j] < dis[i][j]) continue;
	    	ans = max(ans, dfs (v, j, k + 1, t1, t2) + a[k]);
		}
	}
    if (!t2) { 	
		ans = max(ans, dfs (i, j, k + 1, t1, 1) + a[k]);
		for (int v : g[j]) {
			if (dis[v][i] < dis[i][j]) continue;
			ans = max(ans, dfs (i, v, k + 1, t1, t2) + a[k]);
		}
	}
	//cout << i << ' ' << j << ' ' << k << ' ' << t1 << ' ' << t2 << ' ' << ans << endl;
	return f[i][j][k][t1][t2] = ans;
}

signed main() {
//	freopen("diameter.in","r",stdin);
//	freopen("diameter.out","w",stdout);
	T = 1; 
	while (T -- ) {
		scanf("%lld", &n);
		for (int i = 1; i <= n; ++ i ) scanf("%lld", a + i);
		for (int i = 1; i <= n + 1; ++ i ) g[i].clear();
		for (int i = 1, u, v; i <= n; ++ i ) {
			scanf("%lld%lld", &u, &v);
			g[u].push_back(v);
			g[v].push_back(u);
		}
		if (n == 1) {
			printf("%lld\n", a[1]);
			continue;
		}
		for (int i = 1; i <= n + 1; ++ i )
		    for (int j = 1; j <= n + 1; ++ j )
		        for (int k = 1; k <= n; ++ k )
		            for (int t1 = 0; t1 < 2; ++ t1 )
					    for (int t2 = 0; t2 < 2; ++ t2 ) 
		                    f[i][j][k][t1][t2] = -1;
		
		int ans = 0;
		for (int i = 1; i <= n + 1; ++ i ) dfs2 (i, i, 0);
        for (int i = 1; i <= n + 1; ++ i ) {
        	dfs1 (i, 0);
        	for (int j : g[i])
        	    for (int k : g[i])
        	        if (j != k)
        	            ans = max(ans, dfs (j, k, 1, 0, 0));
        	  
		}
		printf("%lld\n", ans);
	}
	return 0;
}
```
