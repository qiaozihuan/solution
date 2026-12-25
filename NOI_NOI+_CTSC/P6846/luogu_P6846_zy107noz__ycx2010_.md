## Solution

若改变了 $k$ 条边能变为有向无环图，那么反转另外 $m-k$ 条边也一定能得到有向无环图，所以平均反转 $\frac{m}{2}$ 条边，转化为求有向无环图的个数。

设 $f_S$ 表示原图 $G$ 中包含点集 $S$ 的导出子图的方案数。

假设 $T$ 为拓扑图上的第一层点，也就是没有入边的点，那么这些点一定要满足 $T$ 为独立集，发现这样会有重复，所以用容斥得到

$$f_S = \sum _{T\subseteq S} (-1)^{|T|+1} f_{S\backslash T}$$

时间复杂度 $O(3^n)$。

## code

```cpp
#include <bits/stdc++.h>
using namespace std;

const int N = 20, mod = 998244353;
int g[N][N], bit[1 << N], f[1 << N], ok[1 << N];

int main() {
	int n, m;
	scanf("%d%d", &n, &m);
	for (int i = 1; i <= m; i ++ ) {
		int a, b;
		scanf("%d%d", &a, &b);
		g[a][b] = g[b][a] = 1;
	}
	vector<int> v;
	for (int i = 1; i < (1 << n); i ++ ) {
		for (int j = 0; j < n; j ++ )
			if (i >> j & 1)
				bit[i] ++ ;
		ok[i] = 1;
		for (int j = 0; j < n; j ++ )
			if (i >> j & 1)
				for (int k = j + 1; k < n; k ++ )
					if ((i >> k & 1) && g[j + 1][k + 1])
						ok[i] = 0;
	}
	f[0] = 1;
	for (int i = 1; i < (1 << n); i ++ )
		for (int j = i; j; j = (j - 1) & i)
			if (ok[j])
				f[i] = (f[i] + ((bit[j] & 1) ? f[i ^ j] : 1ll * (mod - 1) * f[i ^ j] % mod)) % mod;
	printf("%d\n", 1ll * f[(1 << n) - 1] * m % mod * (mod + 1 >> 1) % mod);
	return 0;
}
```
