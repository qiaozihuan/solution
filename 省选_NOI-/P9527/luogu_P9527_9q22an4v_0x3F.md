~~NOIP 考前写题解涨 rp~~

题目大意：一棵 $n(\le2\times10^5)$ 个节点的树，点有点权，给出模数 $l$（不一定为素数），进行 $q(\le 4\times10^5)$ 次操作：

1. 将距离点 $x$ 不超过 $d(\le 40)$ 的点的点权乘以 $w$。

2. 查询点 $x$ 的点权。

非常有趣，我们考虑把距离 $x$ 不超过 $d$ 的点拆成一系列某一个点的 $k$ 级祖先的并集，如图所示。

![](https://z1.ax1x.com/2023/11/17/pito78g.png)

这样在每个点的祖先上打标记就可以了，时间复杂度为 $O(nd)$，注意边界情况即可。

代码如下：

```cpp
#include <bits/stdc++.h>
using namespace std;
const int _ = 2e5 + 10;
const int __ = 4e5 + 10;
int n, l, q, e, h[_], hd[_], nx[__], to[__], fa[_], tg[_][41];
inline void add(int u, int v) {
	e++;
	nx[e] = hd[u];
	to[e] = v;
	hd[u] = e;
}
void dfs(int x, int f) {
	for (int i = hd[x]; i; i = nx[i]) {
		int y = to[i];
		if (y != f) {
			fa[y] = x;
			dfs(y, x);
		}
	}
}
int main() {
	cin >> n >> l;
	for (int i = 1; i < n; i++) {
		int u, v;
		cin >> u >> v;
		add(u, v);
		add(v, u);
	}
	for (int i = 1; i <= n; i++) {
		cin >> h[i];
	}
	for (int i = 1; i <= n; i++) {
		for (int j = 0; j <= 40; j++) {
			tg[i][j] = 1;
		}
	}
	dfs(1, 0);
	cin >> q;
	while (q--) {
		int o;
		cin >> o;
		switch (o) {
			case 1: {
				int x, d, w;
				cin >> x >> d >> w;
				while (d >= 0) {
					tg[x][d] = (long long) tg[x][d] * w % l;
					if (d >= 1) tg[x][d-1] = (long long) tg[x][d-1] * w % l;
					if (x == 1) {
						for (int i = 0; i <= d - 2; i++) {
							tg[x][i] = (long long) tg[x][i] * w % l;
						}
						break;
					}
					d--;
					x = fa[x];
				}
				break;
			}
			case 2: {
				int x;
				cin >> x;
				int ans = h[x];
				for (int i = 0; x && i <= 40; i++, x = fa[x]) {
					ans = (long long) ans * tg[x][i] % l;
				}
				cout << ans << endl;
				break;
			}
		}
	}
	return 0;
}
```
