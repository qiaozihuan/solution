首先 $O(n^3)$ 是简单的，直接设 $f_{u,j}$ 为节点 $u$ 选 $j$ 个点的方案数，那么先假设这个点不被选，那么 $f_{u,j+k}'\leftarrow f_{u,j}\times f_{v,k}$；最后选择 $u$，$f_{u,1}\leftarrow 1$。枚举根即可。

考虑换根，将 $u\to v$ 时减去 $v$ 的贡献即可。

难点在于分析时间复杂度。我们实现时两个循环分别为 $sz_u$ 和 $n-sz_u$，类似于两两点的距离和，于是时间复杂度是 $O(36n^2)$ 的。

:::success[AC code]
```cpp
const int N = 3008;
const int p = 1e9 + 7;
int n;
vector<int> G[N];
ll f[N][N];
ll tmp[N][N];
ll ans[N];
int sz[N];
void dfs(int u, int fa) {
	rep(j, 0, n) f[u][j] = 0;
	f[u][0] = 1;
	sz[u] = 1;
	for(auto v: G[u]) {
		if(v == fa) continue;
		dfs(v, u);
		f[v][1]++;
		rep(j, 0, sz[u]) tmp[u][j] = f[u][j], f[u][j] = 0;
		rep(j, 0, sz[u]) rep(k, 0, sz[v]) 
			f[u][j + k] = (f[u][j + k] + tmp[u][j] * f[v][k] % p) % p;
		sz[u] += sz[v];
	}
}
void solve(int u, int fa) {
	rep(j, 1, n) ans[j] = (ans[j] + f[u][j - 1]) % p;
	for(auto v: G[u]) {
		if(v == fa) continue;
		// 1. 从 f[u] 剥离 f[v]（f[v] 含"选 v"）
		sz[u] -= sz[v];
		rep(i, 0, sz[u]) {
			req(j, min(sz[v], i), 1) {
				f[u][i] = (f[u][i] - f[u][i - j] * f[v][j] % p + p) % p;
			}
		}
		rep(i, sz[u] + 1, n) f[u][i] = 0;
		
		f[v][1] = (f[v][1] - 1 + p) % p;
		f[u][1] = (f[u][1] + 1) % p;
		
		rep(j, 0, sz[v]) tmp[v][j] = f[v][j], f[v][j] = 0;
		rep(j, 0, sz[v]) rep(k, 0, sz[u])
		f[v][j + k] = (f[v][j + k] + tmp[v][j] * f[u][k] % p) % p;
		sz[v] += sz[u];
		
		solve(v, u);
		
		sz[v] -= sz[u];
		rep(i, 0, sz[v]) {
			req(j, min(sz[u], i), 1) {
				f[v][i] = (f[v][i] - f[v][i - j] * f[u][j] % p + p) % p;
			}
		}
		rep(i, sz[v] + 1, n) f[v][i] = 0;
		
		f[u][1] = (f[u][1] - 1 + p) % p;
		f[v][1] = (f[v][1] + 1) % p;

		rep(j, 0, sz[u]) tmp[u][j] = f[u][j], f[u][j] = 0;
		rep(j, 0, sz[u]) rep(k, 0, sz[v])
		f[u][j + k] = (f[u][j + k] + tmp[u][j] * f[v][k] % p) % p;
		sz[u] += sz[v];
	}
}
int main()
{
//	freopen("state.in", "r", stdin);
//	freopen("state.out", "w", stdout);	
	read(n);
	rep(i, 2, n) {
		int u, v;
		read(u), read(v);
		G[u].pb(v);
		G[v].pb(u);
	}
	dfs(1, 0);
	solve(1, 0);
//	ans[2] -= n;
	rep(k, 1, n) {
		print(ans[k]); 
		if(k < n) print(' ');
	}
	return 0;
}
``
:::
