不是我怎么做出来这道题的？？？下称白格子为「传送门」。

设我们通过了任意一个传送门后到达终点的期望步数为 $P$，因为被传送到任何一个传送门的概率相同。显然有式子 $P = \frac{\sum E}{|C|}$，其中 $C$ 是所有传送门构成的集合。

当我们从一个传送门中出来时，肯定是以最少的步数再次传送或前往终点。显然那些无法直接到达终点的传送门格子只能选择前者，但我们无法确定与终点处于同一个连通块中的传送门选择哪一个，不妨设我们从传送门集合 $C_g$ 出来时选择直接前往终点。

我们发现，从传送门出来后再次传送所需的距离不会超过 $2$（可以走一步然后再走回来），故而我们尝试分讨：

- 集合 $C_0$：走一步就能进入下一个传送门、即周围有其它传送门的传送门集合，期望步数 $1 + P$。
- 集合 $C_1$：需要走两步才能再次传送、周围没有其他传送门的传送门集合，期望步数 $2 + P$。
- 集合 $C_g$：从这些传送门直接前往终点，期望步数 $d_{x, y}$（为以 $(n, m)$ 为起点的最短距离）。

有方程：

$$
P = \frac{c_0}{c}\times (1 + P) + \frac{c_1}{c} \times (2 + P) + \frac{c_g}{c} \times \frac{\sum d}{c_g},
$$

可以轻松解得：

$$
P = \frac{c_0 + 2c_1 + \sum d}{c - c_0 - c_1} = \frac{c_0 + 2c_1 + \sum d}{c_g}.
$$

显然 $C_g$ 确定后 $C_0, C_1$ 都是可以确定的，故我们考虑 $C_g$ 变化后 $P$ 是如何变化的。观察到 $C_g$ 增加一个传送门 $(i, j)$，分母的变化量为 $1$，分子的变化量是 $d - t_{i, j} - 1$（$t_{i, j}$ 即传送门 $(i, j)$ 周围是否有其他传送门）。

由于分子分母同时变，无法确定什么时候最小，故而考虑枚举 $c_g = |C_g|$，贪心地按照分子变化量从小到大依次加入，就做完了。

时间复杂度 $\mathcal{O}(nm)$，足以通过此题。

:::success[code]

几个细节：

- $P$ 不是最终答案，需要再加上起点到任意传送门的最短距离。
- 起点有可能可以不经过任何传送门到达终点，需要考虑这种情况。
- `long long` 问题。

```cpp
#include <bits/stdc++.h>
using i64 = long long;
//#define int long long
#define inf (0x3f3f3f3f)
#define pii std::pair< int, int >
const int N = 1e3 + 5, di[4][2] = {{1, 0}, {-1, 0}, {0, 1}, {0, -1}};
struct ph { int l, r, v; };
bool operator<(ph x, ph y) { return x.v < y.v; }
int n, m, pt[2], d[2][N][N]; char c[N][N]; std::vector< ph > por;
struct frac {  // 分数结构体 
	i64 x, y;  // x / y
	void U() { i64 g = std::__gcd(x, y); x /= g, y /= g; }
	frac() { x = 0, y = 1; }
	frac(i64 v) { x = v, y = 1; }
	frac(i64 u, i64 v) { x = u, y = v; }
}; bool operator<(frac x, frac y) { return (__int128_t)(x.x * y.y) < (__int128_t)( y.x * x.y); }
inline int PT(int u, int v) {  // (u, v) 周围是否有其他传送门 
	for (int k = 0; k < 4; ++k) {
		int tu = u + di[k][0], tv = v + di[k][1];
		if (tu < 1 || tv < 1 || tu > n || tv > m) continue;
		if (c[tu][tv] == 'B') return 0;
	} return 1;
} inline void bfs(int o, int u, int v) {  // bfs 
	std::memset(d[o], 0x3f, sizeof(d[o])), d[o][u][v] = 0;
	std::queue< ph > q; q.push({u, v, 0});
	while (q.size()) {
		int x = q.front().l, y = q.front().r; q.pop();
		if (c[x][y] == 'B') continue;
		for (int k = 0; k < 4; ++k) {
			int tx = x + di[k][0], ty = y + di[k][1];
			if (tx > 0 && ty > 0 && tx <= n && ty <= m && d[o][tx][ty] > d[o][x][y] + 1)
				d[o][tx][ty] = d[o][x][y] + 1, q.push({tx, ty, d[o][tx][ty]});
		}
	}
} signed main() {
//	freopen("path.in", "r", stdin), freopen("path.out", "w", stdout);
	std::ios::sync_with_stdio(0), std::cin.tie(0), std::cout.tie(0);
	int T; std::cin >> T; while (T--) {
		por.clear(), pt[0] = pt[1] = 0, std::cin >> n >> m;
		for (int i = 1; i <= n; ++i) for (int j = 1; j <= m; ++j) std::cin >> c[i][j];
		bfs(0, n, m), bfs(1, 1, 1); int mn = inf;
		for (int i = 1; i <= n; ++i) for (int j = 1; j <= m; ++j) if (c[i][j] == 'B') por.push_back({i, j, d[0][i][j] - PT(i, j)});
		for (int i = 1; i <= n; ++i) for (int j = 1; j <= m; ++j) if (c[i][j] == 'B') ++pt[PT(i, j)], mn = std::min(mn, d[1][i][j]);
		std::sort(por.begin(), por.end());  // 按照关键字排序 
		i64 tod = 0; frac A(d[0][1][1] != inf ? d[0][1][1] : -1);
		for (int i = 0; i < por.size(); ++i) {
			if (por[i].v + 1 >= inf) break; --pt[PT(por[i].l, por[i].r)];
			i64 c0 = pt[0], c1 = pt[1], cg = i + 1; tod += d[0][por[i].l][por[i].r];
			i64 fr1 = 2ll * c1 + c0 + tod + cg * mn, fr2 = cg; frac q(fr1, fr2);
			if (A.x == -1 || q < A) A = q;
		} A.U(), std::cout << A.x << "/" << A.y << "\n";
	}
	return 0;
}
```
:::
