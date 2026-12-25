本题解介绍了一种 $O(nd\log V)$ 的做法，不需要刻意卡常即可通过。

诶诶诶，这竟然是紫题吗，感觉赛时没费多大力气就能想到做法。

首先注意到 $0\le d\le 100$，直接枚举 $d$ 然后赋值在树上做即可。询问相当于求点 $u$ 到子树内所有点的值之和。

感觉这个比较像[由乃的 OJ](https://www.luogu.com.cn/problem/P5354)。不过那个题只是查询两个点的，所以可以压位，本题要查询一堆点的，所以拆开做更方便。

设 $f_{x,i,0/1}$ 表示若 $a_x$ 第 $i$ 位为 $0/1$，则子树内有多少个 $(u,v)$ 的值满足第 $i$ 位为 $1$。有转移：

$$f_{x,k,i}=\sum_{y\in son(x)}f_{y,k,i\oplus v}+(i\oplus v)$$

其中 $v$ 是 $a_y$ 的第 $k$ 位，$\oplus$ 是写在 $x\to y$ 边上的运算符号。

对于一个查询，考虑拆位计算答案。设 $a_x$ 第 $k$ 位为 $w$。

- 对于按位或和：如果 $f_{x,k,w}>0$，则说明答案的第 $k$ 位为 $1$。

- 对于按位与和：如果 $f_{x,k,w}=siz_x-1$，即 $x$ 到所有子树内除了其本身的点的值第 $k$ 位均为 $1$，此时答案第 $k$ 位为 $1$。

- 对于按位异或和：如果 $f_{x,k,w}$ 为奇数，则第 $k$ 位为 $1$，原理同上。

复杂度为 $O(nd\log V+q\log V)$。

::::info[Code]

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N = 1e5 + 10;
int n, q, qu[N], f[N][61][2], qd[N];
int sz[N], trans[2][2][3], mk[N];
ll a[N], _a[N], ans[N][3];
vector<pair<int, int>> G[N];
vector<int> vec[N];
void add(int x, int y, int z) {
	G[x].push_back({y, z});
} 
void clear() {
	for (int i = 1; i <= n; i++) {
		for (int k = 0; k <= 60; k++) {
			for (int v = 0; v <= 1; v++) f[i][k][v] = 0;
		}
		sz[i] = mk[i] = 0;
	}
	return;
}
void dfs(int x, int fa) {
	sz[x] = 1;
	for (auto [y, z] : G[x]) {
		if (y == fa) continue;
		dfs(y, x); int v, w;
		sz[x] += sz[y];
		for (int k = 0; k <= 60; k++) {
			v = ((a[y] >> k) & 1);
			for (int i = 0; i <= 1; i++) {
				w = trans[i][v][z];
				f[x][k][i] += f[y][k][w] + w;
			}
		}
	}
	if (mk[x]) {
		int id = mk[x], v;
		for (int k = 0; k <= 60; k++) {
			v = ((a[x] >> k) & 1);
			if (f[x][k][v]) ans[id][0] += (1ll << k);
			if (f[x][k][v] == sz[x] - 1) ans[id][1] += (1ll << k);
			if (f[x][k][v] & 1) ans[id][2] += (1ll << k);
		}
	}
	return;
}
void work(int d) {
	for (int i = 1; i <= n; i++) {
		a[i] = _a[i] + 1ll * i * d;
	}
	for (auto i : vec[d]) mk[qu[i]] = i;
	dfs(1, 0); clear(); return;
}
map<pair<int, int>, int> from;
int main() {
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	for (int i = 0; i <= 1; i++) {
		for (int j = 0; j <= 1; j++) {
			trans[i][j][0] = i | j;
			trans[i][j][1] = i & j;
			trans[i][j][2] = i ^ j;
		}
	}
	cin >> n >> q;
	for (int i = 1; i <= n; i++) cin >> _a[i];
	for (int i = 2, o, f; i <= n; i++) {
		cin >> f >> o;
		add(f, i, o), add(i, f, o);
	}
	for (int i = 1, d; i <= q; i++) {
		cin >> qd[i] >> qu[i];
		if (!from.count({qd[i], qu[i]})) {
			from[{qd[i], qu[i]}] = i;
			vec[qd[i]].push_back(i);
		} 
	}
	for (int d = 0; d <= 100; d++) work(d);
	for (int i = 1; i <= q; i++) {
		int x = from[{qd[i], qu[i]}];
		cout << ans[x][0] << " " << ans[x][1] << " " << ans[x][2] << '\n';
	}
	return 0;
}
```
::::

如有错误，请指出。
