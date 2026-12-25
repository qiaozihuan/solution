显然的一点是一个被选定的点至多只能管两个位置。

~~然后倒闭。~~

一开始的想法是认为相当于将这棵树划分成 $k$ 个块计数，然而发现接着算贡献会算重，那么换个思路想状态。

首先肯定是这个点还是不选，然后是若选，有没有覆盖未选点，若没选，有没有被覆盖，以上的讨论都在同一子树进行。那么就定义 $f_{u, i, b}$ 表示 $u$ 中子树选 $i$ 个点，对应点状态 $b \in \{0, 1, 2, 3\}$ 上面四种情况，跑一个树上背包即可。

给出核心代码。

```
int add (ll x, ll y) {
	return (x + y) % mod;
}

void treedp (int u, int fa) {
	sz[u] = 1;
	f[u].assign(2, array<int,4>{0,0,0,0});
	f[u][1][1] = 1;
	f[u][0][2] = 1;
	for (int v : g[u]) {
		if (v == fa) continue;
		treedp (v, u);
		int new_sz = sz[u] + sz[v];
		tmp.assign(new_sz + 1, array<int,4>{0,0,0,0});
		for (int i = 0; i <= sz[u]; ++ i)
			for (int j = 0; j <= sz[v]; ++ j) {
				int val = add (f[v][j][3], add (f[v][j][0], f[v][j][1]));
				tmp[i + j][0] = add (tmp[i + j][0], add (1ll * f[u][i][0] * val % mod, 1ll * f[u][i][1] * f[v][j][2] % mod));
				tmp[i + j][1] = add (tmp[i + j][1], 1ll * f[u][i][1] * val % mod);
				tmp[i + j][2] = add (tmp[i + j][2], 1ll * f[u][i][2] * add (f[v][j][0], f[v][j][3]) % mod);
				tmp[i + j][3] = add (tmp[i + j][3], add (1ll * f[u][i][3] * val % mod, 1ll * f[u][i][2] * f[v][j][1] % mod));
			}
		sz[u] = new_sz;
		f[u].assign(tmp.begin(), tmp.begin() + sz[u] + 1);
	}
}
```
