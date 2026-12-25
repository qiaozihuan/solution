看到很多大佬都是直接 dfs 做的，太强了，我的插头 dp 甘拜下风。

### Solution

首先用插头 dp 的话我们要考虑如何转成插头 dp 可做的。考虑一共有两种海报，一种是 $2\times3$，另一种是 $3\times2$，表面上只是反转了一下，但其实必须要区别一下。我们对于每个海报中相邻两个格子之间的“插头”编号：

![](https://cdn.luogu.com.cn/upload/image_hosting/nh9bo1g1.png)

这样就可以直接套上插头 dp 的板子进行插头 dp 了，只是此时用的是 $8$ 进制，状态会爆 int，所以需要开 long long。

### AC Code

```cpp
#include <bits/stdc++.h>
using namespace std;
#define x first
#define y second
#define mp(Tx, Ty) make_pair(Tx, Ty)
#define For(Ti, Ta, Tb) for(auto Ti = (Ta); Ti <= (Tb); Ti++)
#define Dec(Ti, Ta, Tb) for(auto Ti = (Ta); Ti >= (Tb); Ti--)
#define debug(...) fprintf(stderr, __VA_ARGS__)
#define range(Tx) begin(Tx),end(Tx)
const int N = 3000, M = N * 2 + 7;
int n, m;
int g[155][15];
long long h[2][M];
int q[2][N], f[2][M], cnt[2];
int find(int cur, long long x) {
	int t = x % M;
	while (h[cur][t] != -1 && h[cur][t] != x) if (++t == M) t = 0;
	return t;
}
void insert(int cur, long long state, int w) {
	int t = find(cur, state);
	if (h[cur][t] == -1) {
		h[cur][t] = state, q[cur][++cnt[cur]] = t;
		f[cur][t] = w;
	} else f[cur][t] = max(f[cur][t], w);
}
int get(long long state, int k) {
	return state >> k * 3 & 7;
}
long long make(int k, int x) {
	return (long long)x << k * 3;
}
signed main() {
	cin.tie(nullptr)->sync_with_stdio(false);
	cin >> n >> m;
	int end_x = 0, end_y = 0;
	For(i, 1, n) For(j, 1, m) {
		cin >> g[i][j];
		if (!g[i][j]) end_x = i, end_y = j;
		g[i][j] = 1 - g[i][j];
	}
	int cur = 0;
	memset(h, -1, sizeof(h));
	insert(cur, 0, 0);
	int res = 0;
	For(i, 1, n) {
		For(j, 1, cnt[cur]) h[cur][q[cur][j]] <<= 3;
		For(j, 1, m) {
			int last = cur;
			cur ^= 1, cnt[cur] = 0;
			memset(h[cur], -1, sizeof(h[cur]));
			For(k, 1, cnt[last]) {
				long long state = h[last][q[last][k]];
				int w = f[last][q[last][k]];
				int x = get(state, j - 1), y = get(state, j);
				if (!g[i][j]) {
					if (!x && !y) insert(cur, state, w);
				} else if (!x && !y) {
					if (state == 0 && i == end_x && j == end_y) res = max(res, w);
					insert(cur, state, w);
					if (g[i + 1][j] && g[i][j + 1]) insert(cur, state + make(j - 1, 1) + make(j, 1), w);
					if (g[i + 1][j] && g[i][j + 1]) insert(cur, state + make(j - 1, 4) + make(j, 5), w);
				} else if (x == 1 && !y) {
					if (g[i + 1][j] && g[i][j + 1]) insert(cur, state + make(j - 1, 1) + make(j, 2), w);
				} else if (x == 2 && !y) {
					if (g[i + 1][j]) insert(cur, state + make(j - 1, 1), w);
				} else if (!x && y == 1) {
					if (g[i][j + 1]) insert(cur, state + make(j, 2), w);
				} else if (x == 3 && y == 2) {
					if (g[i][j + 1]) insert(cur, state - make(j - 1, 3) + make(j, 2), w);
				} else if (x == 4 && y == 3) {
					if (state == make(j - 1, 4) + make(j, 3) && i == end_x && j == end_y) res = max(res, w + 1);
					insert(cur, state - make(j - 1, 4) - make(j, 3), w + 1);
				} else if (x == 5 && !y) {
					if (g[i + 1][j]) insert(cur, state, w);
				} else if (!x && y == 4) {
					if (g[i + 1][j] && g[i][j + 1]) insert(cur, state + make(j - 1, 6) + make(j, 2), w);
				} else if (x == 6 && y == 5) {
					if (g[i + 1][j]) insert(cur, state + make(j - 1, 1) - make(j, 5), w);
				} else if (!x && y == 6) {
					if (g[i][j + 1]) insert(cur, state + make(j, 1), w);
				} else if (x == 7 && y == 7) {
					if (state == make(j - 1, 7) + make(j, 7) && i == end_x && j == end_y) res = max(res, w + 1); 
					insert(cur, state - make(j - 1, 7) - make(j, 7), w + 1);
				}
			}
		}
	}
	cout << res;
	return 0;
} 
```

竟然抢到了次优解。
