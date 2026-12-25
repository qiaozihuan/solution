## 题意简化

给定一个包含 $n$ 个节点和 $m$ 条边的带权无向图，选择一个根节点并构造一棵生成树，使得总代价 $\sum_{k = 1}^{m}L \times K$ 最小，其中 $L$ 是边的长度而 $K$ 是根节点到该边起点路径上的节点数。

## 基本思路

注意到 $1 \le n \le 12$ 考虑状压 DP。

设 $f_{i, s}$ 表示前 $i$ 层，状态为 $s$ 的最小总代价，其中 $s$ 是状压下的二进制数，每一位表示每一个节点有没有被取到。

显然最后答案在对于每一个 $i$ 的 $f_{i, 2^n}$ 的最小值中。

考虑状态转移。

假设当前的状态 $s$ 从上一层的状态 $t$ 转移而来，当前层数为 $i$，花费代价为层数*边权，即 $calc(t, s) \times i$，则状态转移方程 $f_{i, s} = \min{f_{i-1, t}+calc(t, s) \times i}$。

那么如何实现 $calc$ 函数呢？

记 $calc(u, v)$ 为从 $u$ 状态转移到 $v$ 状态的代价（这里的“代价”是不考虑层数的，边权的代价），显然我们需要得到从 $u$ 状态转移到 $v$ 状态的过程中新访问到了哪些点，即 $s = u \oplus v$。

取出 $s$ 的每一位 $1$，再对于每一位 $1$，在 $u$ 中取出每一位 $1$，取距离最小值就是 $s$ 的这一位更新所需的代价，如果觉得我表达不清可以看代码：

```cpp
int calc(int u, int v) {
	int res = 0;
	int s = u ^ v;
	for (int i = 0; i < n; i++) {
		if (!(s & (1 << i))) continue ;
		int mn = 1e9;
		for (int j = 0; j < n; j++) {
			if (!(u & (1 << j))) continue ;
			mn = min(mn, g[i+1][j+1]);
		}
		res += mn;
	}
	return res;
}
```

还有最后一个问题，对于原状态 $t$ 和新状态 $s$ 显然 $t$ 是 $s$ 的子集，枚举子集在这里不展开讲，代码如下：

```cpp
for (int s = 3; s < NN; s++)
    for (int t = s; t; t = (t-1) & s)
```

根据二项式定理，枚举子集时间复杂度 $O(3^n)$。

算法整体时间复杂度 $O(n^2 \times 3^n)$。

## AC Code

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
const int N = 13;
int n, m, g[N][N], NN;
int f[N][1<<N];
int lowbit(int x) {return x & -x;}
int calc(int u, int v) {
	int res = 0;
	int s = u ^ v;
	for (int i = 0; i < n; i++) {
		if (!(s & (1 << i))) continue ;
		int mn = 1e9;
		for (int j = 0; j < n; j++) {
			if (!(u & (1 << j))) continue ;
			mn = min(mn, g[i+1][j+1]);
		}
		res += mn;
	}
	return res;
}
signed main() {
	cin >> n >> m;
	NN = (1 << n);
	memset(g, 0x3f, sizeof g);
	memset(f, 0x3f, sizeof f);
	for (int i = 1; i <= m; i++) {
		int u, v, w; cin >> u >> v >> w;
		if (u == v) continue ;
		g[u][v] = min(g[u][v], w);
		g[v][u] = min(g[v][u], w);
	}
	f[0][0] = 0;
	for (int i = 0; i < n; i++) f[0][1 << i] = 0;
	for (int i = 1; i <= n-1; i++) {
		for (int s = 3; s < NN; s++) {
			for (int t = s; t; t = (t-1) & s) {
				if (t == s) continue ;
				f[i][s] = min(f[i][s], f[i-1][t] + calc(t, s) * i);
			}
		}
	}
	int ans = 0x3f3f3f3f;
	for (int i = 0; i <= n; i++) ans = min(ans, f[i][NN-1]);
	cout << ans << '\n';
	return 0;
}
```

拒绝抄袭！
