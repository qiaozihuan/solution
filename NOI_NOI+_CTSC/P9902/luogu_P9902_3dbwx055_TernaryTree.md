关于我不会 $\Theta(n3^k)$ 只会 $\Theta(n2^k)$ 这件事。

最大流转最小割。

考虑前 $i$ 个点的答案为 $f_i$。现在我们要扩展到 $f_{i+1}$，怎么处理？显然这会加入 $[i-k+1,i]$ 到 $i+1$ 的一些边。发现不太好转移，但是 $k$ 较小所以我们把 $[i-k+1,i]$ 这段区间状压起来，状态修改为 $f_{i,S}$。$S$ 的二进制下从低到高第 $j$ 位表示，源点能否到达 $i-j$ 这个位置。

转移时，枚举 $i+1$ 能否被源点到达。如果可以，我们不需要割掉任何一条边，直接由 $f_{i,S}$ 转移。如果不可以，那么对于 $f_{i,S}$ 中 $S$ 每一个 $1$，都要割掉到 $i+1$ 的边。这个可以 $\Theta(n2^k)$ 递推地预处理，记为 $g_{i,S}$：$S$ 为 $1$ 的位置到 $i+1$ 的边权和。此时原 dp 的转移来自 $f_{i,S}+g_{i,S}$。

做完了。

```cpp
#include <bits/stdc++.h>

using namespace std;

const int maxn = 8e4 + 10;
const int inf = 2e9;
const int maxk = 8;

int n, m, k, ans = inf;
int tot[maxn][maxk];
int f[maxn][1 << maxk];
int g[maxn][1 << maxk];

signed main() {
	cin >> n >> m >> k;
	const int U = (1 << k), msk = U - 1;
	for (int i = 1, u, v, w; i <= m; i++) {
		cin >> u >> v >> w;
		tot[u][v - u] += w;
	}
	for (int i = 1; i <= n; i++) {
		for (int s = 1; s < U; s++) {
			int j = __builtin_ctz(s);
			g[i][s] = g[i][s ^ (1 << j)] + (i - j >= 1 ? tot[i - j][j + 1] : 0);
		}
	}
	memset(f, 0x3f, sizeof(f));
	for (int s = 0; s < (1 << k); s++) {
		if (s & 1) f[1][s] = 0;
	}
	for (int i = 1; i < n; i++) {
		for (int s = 0; s < U; s++) {
			f[i + 1][(s << 1 | 1) & msk] = min(f[i + 1][(s << 1 | 1) & msk], f[i][s]);
			f[i + 1][(s << 1) & msk] = min(f[i + 1][(s << 1) & msk], f[i][s] + g[i][s]);
		}
	}
	for (int s = 0; s < (1 << k); s++) {
		if (!(s & 1)) ans = min(ans, f[n][s]);
	}
	cout << ans << endl;
	return 0;
}

```
