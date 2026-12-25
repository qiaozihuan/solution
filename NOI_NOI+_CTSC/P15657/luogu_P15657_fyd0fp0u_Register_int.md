小清新构造。

直接跳转到最困难的情况：$m$ 为奇数，两个 $a_i=a_j=(m+1)/2$ 满足 $i-j+1$ 为偶数。考虑这个时候怎么处理。

发现中间的 $a$ 需要干的事情，无非就是把奇数棋盘格一步步往偶数棋盘格换。可以发现，其实我们并不关心 $1$ 具体在哪，只关心奇数和偶数位置上 $1$ 的个数。这启发我们去设计这样一个构造：对于每一行，我们求出奇棋盘格上 $1$ 的个数 $b_i$ 与偶棋盘格上的个数 $a_i-b_i$。只要推出 $b_i$ 的限制就解决了。

不难发现只有行内与行间会有限制：

1. 对于本行，显然要满足 $0\le b_i\le a_i$。特例是 $a_i=(m+1)/2$ 的情况，此时 $b_i$ 的值是确定的。
2. 对于相邻行，我们需要留出足够多的空间。以某个偶数 $i$ 为例，限制相当于 $b_i,b_{i+1}$ 两行的已用空间之和 $\le (m+1)/2$，即 $b_{i+1}+(a_i-b_i)\le (m+1)/2$ 且 $b_i+(a_{i+1}-b_{i+1})\le (m-1)/2$。

容易发现是标准的差分约束形式。$l_i\le b_i\le r_i$ 的限制可以通过建立超级源点 $S$ 并连接 $(S,i,r),(i,S,-l)$ 解决。点数与边数都是 $\mathcal{O}(n)$ 的，可以用你喜欢的算法求解差分约束。

这样我们就求出来了 $b_i$，按照 $b_i$ 构造 $01$ 矩阵即可。时间复杂度 $\mathcal{O}(nm)$。

```cpp
#include <bits/stdc++.h>

using namespace std;

const int MAXN = 1e3 + 10;

vector<pair<int, int>> g[MAXN];

int n, m, a[MAXN], dis[MAXN]; char s[MAXN][MAXN];

int main() {
	scanf("%d%d", &n, &m);
	for (int i = 1; i <= n; i++) scanf("%d", &a[i]);
	for (int i = 1; i <= n; i++) if (a[i] > m + 1 >> 1) return puts("-1"), 0;
	for (int i = 1; i <= n; i++) {
		for (int j = 1; j <= m; j++) s[i][j] = '0';
	}
	if (~m & 1) {
		for (int i = 1; i <= n; i++) {
			for (int j = 0; j < a[i]; j++) s[i][(j << 1 | (i & 1)) + 1] = '1';
			printf("%s\n", s[i] + 1);
		}
		return 0;
	}
	for (int i = 1; i <= n; i++) {
		int l = 0, r = a[i];
		if (a[i] == m + 1 >> 1) i & 1 ? l = a[i] : r = 0;
		g[0].emplace_back(i, r), g[i].emplace_back(0, -l);
	}
	for (int i = 1; i < n; i++) g[i].emplace_back(i + 1, (m + (~i & 1) >> 1) - a[i]);
	for (int i = 2; i <= n; i++) g[i].emplace_back(i - 1, (m + (~i & 1) >> 1) - a[i]);
	memset(dis, 0x3f, sizeof dis), *dis = 0;
	for (int i = 0; i <= n; i++) {
		for (int u = 0; u <= n; u++) {
			for (auto _ : g[u]) {
				int v = _.first, w = _.second;
				dis[v] = min(dis[v], dis[u] + w);
			}
		}
	}
	for (int u = 0; u <= n; u++) {
		for (auto _ : g[u]) {
			int v = _.first, w = _.second;
			if (dis[v] > dis[u] + w) return puts("-1"), 0;
		}
	}
	for (int i = 1; i <= n; i++) {
		for (int j = 0; j < dis[i]; j++) {
			s[i][(j << 1 | (~i & 1)) + 1] = '1';
		}
		for (int j = 0; j < a[i] - dis[i]; j++) {
			s[i][m - (j << 1 | (i & 1))] = '1';
		}
		printf("%s\n", s[i] + 1);
	}
}
```
