钦定 $1$ 为根树形 dp。

二叉树可以劈叉，还能倒立，我们考虑分讨。

设 $f_{u,j,0}$ 表示以 $u$ 为一棵小二叉树的根，深度为 $j$，如图为 $f_{u,3,0}$。

![](https://cdn.luogu.com.cn/upload/image_hosting/tprp8660.png)

设 $f_{u,j,1}$，表示小二叉树的父亲在原树的儿子里，其中一个二叉树儿子在原树儿子里而另一个是原树的父亲，$f_{u,1,1}$ 例外，这种情况没有儿子，$j$ 表示的是自己及再往上的二叉树深度，如图分别是 $f_{u,1,1}$ 和 $f_{u,2,1}$。

![](https://cdn.luogu.com.cn/upload/image_hosting/qogxweld.png)

设 $f_{u,j,2}$ 表示自己是小二叉树的根，自己的一个儿子在原树儿子中，另一个是原树父亲，$j$ 定义如同 $f_{u,j,1}$，如图是 $f_{u,2,2}$。

![](https://cdn.luogu.com.cn/upload/image_hosting/bsy9srhm.png)

设 $cnt_u$ 表示二叉树倒立的情况，这种情况其与父亲之间的边必须断，如图。

![](https://cdn.luogu.com.cn/upload/image_hosting/jpczhlzm.png)

转移相当于在儿子中选择父亲和儿子的过程，$f_{u,1,0}$ 和 $f_{u,1,1}$ 特判，别的直接背包即可。

完全二叉树深度不超过 $\log n$，时间复杂度 $O(n\log n)$，代码。

```cpp
#include <bits/stdc++.h>

#define int long long

using namespace std;

const int N = 1e5 + 5, mod = 1e9 + 7;

int T, n;

vector <int> g[N];

int f[N][21][3], cnt[N];

int G[3], F[3][2], now[N];

void dfs (int u, int fa) {
	if (g[u].size() - bool(fa) == 0) {
		f[u][1][0] = 1;
		return;
	} 
    for (int v : g[u]) {
    	if (v == fa) continue;
    	dfs(v, u);
	}
	f[u][1][0] = 1; 
	for (int v : g[u]) {
		if (v == fa) continue;
		int sum = 0;
		for (int j = 1; j <= 20; ++ j ) (sum += f[v][j][0]) %= mod;
		(sum += f[v][1][1]) %= mod; 
		(sum += cnt[v]) %= mod;
		now[v] = sum;
		(f[u][1][0] *= sum) %= mod;
	}
	for (int j = 2; j <= 20; ++ j ) {
		memset(G, 0, sizeof(G));
		G[0] = 1;
		for (int v : g[u]) {
	    	if (v == fa) continue;
	    	int sum = now[v];
	    	for (int i = 2; i >= 0; -- i ) {
	    		(G[i] *= sum) %= mod;
	    		if (i) (G[i] += G[i - 1] * f[v][j - 1][0]) %= mod;
			}
		}
		f[u][j][0] = G[2];
	}
	memset(G, 0, sizeof(G));
	G[0] = 1;
	for (int v : g[u]) {
		if (v == fa) continue;
		int sum = now[v];
		for (int i = 1; i >= 0; -- i ) {
			(G[i] *= sum) %= mod;
			if (i) (G[i] += G[i - 1] * (f[v][2][1] + f[v][2][2])) %= mod;
		}
	}
	f[u][1][1] = G[1];
	for (int j = 2; j <= 19; ++ j ) {
		memset(F, 0, sizeof(F));
		F[0][0] = 1;
		for (int v : g[u]) {
	    	if (v == fa) continue;
	    	int sum = now[v];
		    for (int x = 1; x >= 0; -- x )
		        for (int y = 1; y >= 0; -- y ) {
		        	(F[x][y] *= sum) %= mod;
		        	if (x) (F[x][y] += F[x - 1][y] * f[v][j - 1][0]) %= mod;
		        	if (y) (F[x][y] += F[x][y - 1] * (f[v][j + 1][1] + f[v][j + 1][2])) %= mod;
				}
		        
		}
		f[u][j][1] = F[1][1];
	}
    for (int j = 2; j <= 20; ++ j ) {
    	memset(G, 0, sizeof(G));
    	G[0] = 1;
    	for (int v : g[u]) {
    		if (v == fa) continue;
    		int sum = now[v];
		    for (int i = 1; i >= 0; -- i ) {
		    	(G[i] *= sum) %= mod;
		    	if (i) (G[i] += G[i - 1] * f[v][j - 1][0]) %= mod;
			}
 		}
 		f[u][j][2] = G[1];
	}
	for (int j = 1; j <= 18; ++ j ) {
		memset(F, 0, sizeof(F));
		F[0][0] = 1;
		for (int v : g[u]) {
			if (v == fa) continue;
			int sum = now[v];
		    for (int x = 2; x >= 0; -- x )
		        for (int y = 1; y >= 0; -- y ) {
		        	(F[x][y] *= sum) %= mod;
		        	if (x) (F[x][y] += F[x - 1][y] * f[v][j][0]) %= mod;
		        	if (y) (F[x][y] += F[x][y - 1] * (f[v][j + 2][1] + f[v][j + 2][2])) %= mod;
				}
		    
		} 
		(cnt[u] += F[2][1]) %= mod;
	}
	return;
}

signed main() {
	ios :: sync_with_stdio(0), cin.tie(0), cout.tie(0);
	
	cin >> T;
	while (T -- ) {
		cin >> n;
		for (int i = 1; i <= n; ++ i ) g[i].clear(), cnt[i] = 0;
		for (int i = 1, u, v; i < n; ++ i ) {
			cin >> u >> v;
			g[u].push_back(v);
			g[v].push_back(u);
		}
		for (int u = 1; u <= n; ++ u )
		    for (int i = 0; i <= 20; ++ i )
                for (int j = 0; j < 3; ++ j )
		            f[u][i][j] = 0;
		    
		dfs(1, 0);
		int res = 0;
		for (int i = 1; i <= 20; ++ i ) (res += f[1][i][0]) %= mod;
	    (res += f[1][1][1]) %= mod;
	    (res += cnt[1]) %= mod; 
	    cout << res << '\n';
	}
	
	return 0;
} 
```
