有一个 key observation：考虑补图，补图一定是若干个完全图的并。考虑反证，若补图中存在 $(a,b),(a,c)$ 的边但不存在 $(b,c)$，由题意知不合法，得证。

然后就很好做了，预处理出 $g_S$ 表示 $S$ 内的点变成一个和外界不交的完全图的代价，$f_S$ 表示考虑完了 $S$ 内的点的最小代价，答案显然是 $f_{2^n-1}$。并且有转移：$f_S=\min\limits_{T\subset S}\{f_T+g_{S-T}\}$，枚举子集即可。

```cpp
#include <bits/stdc++.h>
using namespace std;

int n, m, f[65536], g[65536];
bool a[16][16];

signed main () {
	scanf("%d%d", &n, &m);
	for (int i = 0; i < n; i++) for (int j = 0; j < n; j++) a[i][j] = 1;
	for (int i = 1, u, v; i <= m; i++) {
		scanf("%d%d", &u, &v), u--, v--;
		a[u][v] = a[v][u] = 0;
	}
	for (int S = 0; S < (1 << n); S++) {
		for (int i = 0; i < n; i++) if ((S >> i) & 1) {
			for (int j = i + 1; j < n; j++) {
				if (i ^ j) g[S] += ((S >> j) & 1) ? (!a[i][j]) : a[i][j];
			}
		}
	}
	for (int S = 0; S < (1 << n); S++) {
		f[S] = g[S];
		for (int s = S; s; s = S & (s - 1)) {
			f[S] = min (f[S], f[S ^ s] + g[s]);
		}
	}
	return 0;
}
// Is this correct?
```
