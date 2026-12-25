可以发现蓝色路径和红色路径是相反的，所以只需要先考虑一种颜色。

设 $f_{i, a, b, c, d}$ 表示考虑到前 $i$ 个，有 $a$ 条白到白，$b$ 条白到黑，$c$ 条黑到白，$d$ 条黑到黑的蓝色路径数量。

每次转移在原有的路径上插入一个点，由于是从大到小插入，所以点的大小关系可以得知，分为以下情况进行转移：

- 不插入路径；
- 单独成一条新路径；
- 插在一条路径的开头；
- 插在一条路径的结尾；
- 放在两条路径中间，即合并这两条路径。

考虑把 $1$ 和 $2$ 放到路径中。枚举四种情况，发现黑到黑的路径是不能存在的，白到黑的路径与黑到白的路径已经定向，白到白还没定向，所以总方案数为 $\displaystyle \sum_{a + b + c\le n} f_{n, a, b, c, 0} \times 2^a\times(a + b + c)!$。

```cpp
for(ll i = 3; i <= n; i++) {
	for(ll a = 0; a <= i; a++) for(ll b = 0; a + b <= i; b++) for(ll c = 0; a + b + c <= i; c++) for(ll d = 0; a + b + c + d <= i; d++) 
		g[a][b][c][d] = f[a][b][c][d], f[a][b][c][d] = 0;
	for(ll a = 0; a <= i; a++) for(ll b = 0; a + b <= i; b++) for(ll c = 0; a + b + c <= i; c++) for(ll d = 0; a + b + c + d <= i; d++) {
		add(f[a][b][c][d], g[a][b][c][d]);
		if(str[i - 1] == 'B') {
			add(f[a][b][c][d + 1], g[a][b][c][d]);								// 1
			if(a) add(f[a - 1][b + 1][c][d], g[a][b][c][d] * a);				// (0->0)->1
			if(c) add(f[a][b][c - 1][d + 1], g[a][b][c][d] * c);				// (1->0)->1
			if(c) add(f[a][b][c][d], g[a][b][c][d] * c);						// 1->(1->0)
			if(d) add(f[a][b][c][d], g[a][b][c][d] * d);						// 1->(1->1)
			if(a && c) add(f[a][b][c - 1][d], g[a][b][c][d] * a * c);			// (0->0)->1->(1->0)
			if(a && d) add(f[a - 1][b + 1][c][d - 1], g[a][b][c][d] * a * d);	// (0->0)->1->(1->1)
			if(c >= 2) add(f[a][b][c - 1][d], g[a][b][c][d] * c * (c - 1));		// (1->0)->1->(1->0)
			if(c && d) add(f[a][b][c - 1][d], g[a][b][c][d] * c * d);			// (1->0)->1->(1->1)
		} else {
			add(f[a + 1][b][c][d], g[a][b][c][d]);								// 0
			if(b) add(f[a + 1][b - 1][c][d], g[a][b][c][d] * b);				// (0->1)->0
			if(d) add(f[a][b][c + 1][d - 1], g[a][b][c][d] * d);				// (1->1)->0
			if(a) add(f[a][b][c][d], g[a][b][c][d] * a);						// 0->(0->0)
			if(b) add(f[a][b][c][d], g[a][b][c][d] * b);						// 0->(0->1)
			if(b && a) add(f[a][b - 1][c][d], g[a][b][c][d] * b * a);			// (0->1)->0->(0->0)
			if(b >= 2) add(f[a][b - 1][c][d], g[a][b][c][d] * b * (b - 1));		// (0->1)->0->(0->1)
			if(d && a) add(f[a - 1][b][c + 1][d - 1], g[a][b][c][d] * d * a);	// (1->1)->0->(0->0)
			if(d && b) add(f[a][b - 1][c][d], g[a][b][c][d] * d * b);			// (1->1)->0->(0->1)
		}
	}
}
for(ll a = 0; a <= n; a++) for(ll b = 0; a + b <= n; b++) for(ll c = 0; a + b + c <= n; c++) 
	add(ans, f[a][b][c][0] * p[a] % mod * fac[a + b + c] % mod);
cout << ans << '\n';
```
