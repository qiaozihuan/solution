先预处理出起始点为 $P_i$ 终止点为 $P_j$ 时下一个点是什么。这样就能建出一个有 $n(n-1)$ 个点的基环树。然后 bitset 维护每个环上有什么点、以及每个点到环的路径上有什么点，答案就能求了，这部分容易做到 $\mathcal O(\frac{n^3}w)$。

考虑怎么快速求下一个点。枚举终止点 $j$。然后我们把剩下的 $n-1$ 个点绕着 $P_j$ 逆时针排个序。然后我们要快速求从 $\overrightarrow{P_iP_j}$ 方向逆时针旋转第一个碰到的点是哪个。求出来之后再往后数的第 $t$ 个点就是所求。二分太麻烦了。考虑直接把每个 $P_i$ 关于 $P_j$ 的对称点加进来一块排序。一个“对称点”后面的第 $t$ 个“原始点”可以双指针求出，复杂度 $\mathcal O(n^2)$。

怎么把一堆点绕着 $P_j$ 逆时针排序？我们将 $P_j$ 右边的点按照斜率升序排序，斜率相同时“对称点”在前“原始点”在后，还是相同时横坐标小在前大在后。左边同理。横坐标恰好与 $P_j$ 相同的也按照类似的规则排序，最后四个数组顺着合起来即可。

:::success[Code]
```cpp
#include <bits/stdc++.h>

using namespace std;

#define int long long
typedef __int128 i128;

const int N = 2010, M = 1e6 + 10;

int n, t, p[N];
signed to[M];
vector<signed> g[M];
int cnt, id[M];
bitset<1000> st[M], A, B, ts[M];
bool vis[M], cyc[M];

struct Node {
	int x, y;
}a[N];

void dfs(int u) {
	vis[u] = 1;
	st[u] = A, ts[u] = B;
	
	int c = B[u / n];
	B[u / n] = 1;
	for (int v : g[u])
		if (!cyc[v]) {
			dfs(v);
		}
	B[u / n] = c;
}

signed main() {
	freopen("speckle.in", "r", stdin);
	freopen("speckle.out", "w", stdout);
	cin >> n >> t;
	for (int i = 0; i < n; ++ i ) {
		cin >> a[i].x >> a[i].y;
	}
	memset(to, -1, sizeof to);
	for (int i = 0; i < n; ++ i ) {
		for (int j = 0; j < n; ++ j ) a[j + n] = {a[i].x * 2 - a[j].x, a[i].y * 2 - a[j].y};
		
		vector<int> A, B, C, D;
		for (int j = 0; j < 2 * n; ++ j ) if (a[j].x > a[i].x) A.push_back(j);
		sort(A.begin(), A.end(),
			[&](int u, int v) {
				const int ux = a[u].x - a[i].x;
				const int uy = a[u].y - a[i].y;
				const int vx = a[v].x - a[i].x;
				const int vy = a[v].y - a[i].y;
				return (i128)uy * vx == (i128)vy * ux ? (u < n) == (v < n) ? ux < vx : u > v : (i128)uy * vx < (i128)vy * ux;
			});
		
		for (int j = 0; j < 2 * n; ++ j ) if (a[j].x < a[i].x) B.push_back(j);
		sort(B.begin(), B.end(),
			[&](int u, int v) {
				const int ux = a[u].x - a[i].x;
				const int uy = a[u].y - a[i].y;
				const int vx = a[v].x - a[i].x;
				const int vy = a[v].y - a[i].y;
				return (i128)uy * vx == (i128)vy * ux ? (u < n) == (v < n) ? ux > vx : u > v : (i128)uy * vx < (i128)vy * ux;
			});
		
		for (int j = 0; j < 2 * n; ++ j ) if (a[j].x == a[i].x && a[j].y > a[i].y) C.push_back(j);
		for (int j = 0; j < 2 * n; ++ j ) if (a[j].x == a[i].x && a[j].y < a[i].y) D.push_back(j);
		sort(C.begin(), C.end(),
			[&](int u, int v) {
				return (u < n) == (v < n) ? a[u].y < a[v].y : u > v;
			});
		sort(D.begin(), D.end(),
			[&](int u, int v) {
				return (u < n) == (v < n) ? a[u].y > a[v].y : u > v;
			});
		
		int cnt = 0;
		for (int i : A) p[cnt ++ ] = i;
		for (int i : C) p[cnt ++ ] = i;
		for (int i : B) p[cnt ++ ] = i;
		for (int i : D) p[cnt ++ ] = i;
		
		int j = 0, cur = 0;
		while (cur < t) cur += p[j] < n, j = (j + 1) % cnt;
		for (int k = 0; k < cnt; ++ k ) {
			if (p[k] < n) {
				cur -- ;
				while (cur < t) cur += p[j] < n, j = (j + 1) % cnt;
			} else {
				to[(p[k] - n) * n + i] = i * n + p[(j - 1 + cnt) % cnt];
			}
		}
	}
	
	for (int i = 0; i < n * n; ++ i )
		if (~to[i]) {
			g[to[i]].push_back(i);
		}
	
	for (int i = 0; i < n * n; ++ i )
		if (~to[i] && !vis[i]) {
			int u = i;
			while (~u && !vis[u]) vis[u] = 1, u = to[u];
			
			int v = u;
			++ cnt;
			vector<int> vec;
			A.reset();
			do {
				A[v / n] = 1;
				vec.push_back(v);
				cyc[v] = 1;
				v = to[v];
			} while (v != u);
			
			for (int v : vec) B = A, dfs(v);
		}
	
	for (int i = 0; i < n; ++ i ) {
		bool o = 0, oo = 0;
		for (int j = 0; !o && j < n; ++ j )
			if (i != j && st[i * n + j][i]) o = 1;
		if (o) cout << 'G';
		else {
			for (int j = 0; !oo && j < n; ++ j )
				if (i != j && ts[i * n + j][i]) oo = 1;
			if (oo) cout << 'B';
			else cout << 'R';
		}
	}
	
	return 0;
}
```
