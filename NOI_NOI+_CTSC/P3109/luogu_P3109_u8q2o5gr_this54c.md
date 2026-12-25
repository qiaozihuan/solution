Computers are faster nowadays.

下文称 $s$ 为限制的长度。

一个显然的暴力是，由于限制长度比较小，因此可以状压 DP，每个店钦定他前五个祖先填什么，时间复杂度 $O(n10^s+m)$。

但是我们发现，转移的时候从儿子转移到父亲可以不记录第五个祖先的状态，而是钦定这一位状态可任意选，最后单步容斥减掉不合法情况。于是时间复杂度变为 $O(n10^{s-1}+m)$。

现在还存在卡空间的问题。一个经典套路是，对原树树链剖分，一条重链上的 DP 数组可以复用，于是空间复杂度从 $O(n10^{s-1}+m)$ 降低到 $O(\log n10^{s-1}+m)$。

然后现在计算机跑的更快了，所以随便卡卡就过了。

```cpp
#include <bits/stdc++.h>
#define N 20010
#define mod 1234567
using namespace std;
int n, m;
int dp[13][10010], tp, fa, p;
int* f;
int g[10010];
vector<int> nxt[N];
vector<int> val[N];
int siz[N], son[N], sum;
void init(int u)
{
	siz[u] = 1;
	for (int v : nxt[u])
	{
		init(v);
		siz[u] += siz[v];
		if (siz[v] > siz[son[u]]) son[u] = v;
	}
}
inline void add(int& x, int y) { x += y; if (x >= mod) x -= mod; }
int mx;
void dfs(int u)
{
	mx = max(mx, tp);
	if (!son[u])
	{
		for (int i = 0; i < 10000; i++) dp[tp][i] = 1;
		return;
	}
	dfs(son[u]);
	f = dp[tp];
	for (int i = 0; i < 1000; i++)
	{
		sum = (f[i] + f[i + 1000] + f[i + 2000] + f[i + 3000] + f[i + 4000] + f[i + 5000] + f[i + 6000] + f[i + 7000] + f[i + 8000] + f[i + 9000]) % mod;
		p = i * 10;
		g[p] = sum;
		g[p + 1] = sum;
		g[p + 2] = sum;
		g[p + 3] = sum;
		g[p + 4] = sum;
		g[p + 5] = sum;
		g[p + 6] = sum;
		g[p + 7] = sum;
		g[p + 8] = sum;
		g[p + 9] = sum;
	}
	for (int p : val[son[u]]) add(g[p % 10000], mod - f[p / 10]);
	memcpy(f, g, 40000);
	for (int v : nxt[u])
	{
		if (v == son[u]) continue;
		tp++;
		dfs(v);
		f = dp[tp];
		for (int i = 0; i < 1000; i++)
		{
			sum = (f[i] + f[i + 1000] + f[i + 2000] + f[i + 3000] + f[i + 4000] + f[i + 5000] + f[i + 6000] + f[i + 7000] + f[i + 8000] + f[i + 9000]) % mod;
			p = i * 10;
			g[p] = sum;
			g[p + 1] = sum;
			g[p + 2] = sum;
			g[p + 3] = sum;
			g[p + 4] = sum;
			g[p + 5] = sum;
			g[p + 6] = sum;
			g[p + 7] = sum;
			g[p + 8] = sum;
			g[p + 9] = sum;
		}
		for (int p : val[v]) add(g[p % 10000], mod - f[p / 10]);
		tp--;
		f = dp[tp];
		for (int i = 0; i < 10000; i++) f[i] = (long long)f[i] * g[i] % mod;
	}
}
int ans;
int res;
signed main()
{
	freopen("code.in", "r", stdin);
	freopen("code.out", "w", stdout);
	ios::sync_with_stdio(0); cin.tie(0); cout.tie(0);
	cin >> n >> m;
	for (int i = 2; i <= n; i++) cin >> fa, nxt[++fa].push_back(i);
	static int u, v;
	for (int i = 1; i <= m; i++) cin >> u >> v, val[++u].push_back(v);
	for (int i = 1; i <= n; i++) sort(val[i].begin(), val[i].end()), val[i].erase(unique(val[i].begin(), val[i].end()), val[i].end());
	init(1);
	dfs(1);
	f = dp[0];
	for (int i = 0; i < 10; i++) add(ans, f[i * 1000]);
	res = 1;
	for (int i = 1; i <= n; i++) res = res * 10 % mod;
	cout << (res - ans + mod) % mod;
	return 0;
}
```
