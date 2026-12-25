首先考虑将 $s$ 变为 $t$ 的最小次数。

如果 $s$ 和 $t$ 的 $1$ 的个数不同，那么肯定无法转化。

我们将每一个 $s_i=1,s_j=0,t_i=0,t_j=1$ 的位置，$i,j$ 交换，这样就一定是最优解，最优解为 $s$ 与 $t$ 中不相同字符个数除以 $2$。

---

所以现在就要找到一个好的字符串 $t$，使得 $s$ 与 $t$ 不相同字符个数最小。

考虑 dp，设 $f_{i,j,k,0/1}$ 表示考虑到第 $i$ 位，当前选了 $j$ 个 $1$，上一个 $1$ 的连续段长度位 $k$，末尾填 $0/1$ 的最小不同字符数。

转移考虑填 $0$ 或填 $1$，填 $0$ 可以做到 3D-0D，一位一位的填。填 $1$ 可以做到 3D-1D，需要一段一段的填。

我们发现填 $1$ 的过程可以用前缀 $\min$ 优化，就可以做到 $O(n^3)$ 的时间复杂度。

但是空间会炸，我们又发现优化后的转移可以用滚动数组将 $k$ 优化掉，所以空间复杂度变为了 $O(n^2)$，可以通过。

```cpp
#include <bits/stdc++.h>
#define Chkmin(x, y) (x = min(x, y))

using namespace std;

const int MaxN = 805;

int n, sum[MaxN][2], f[MaxN][MaxN][2][2], g[MaxN][MaxN], ans = 1e9;
string s;

int main() {
	ios::sync_with_stdio(0), cin.tie(0);
	cin >> s, n = s.size(), s = ' ' + s;
	for (int i = 1; i <= n; i++) {
		sum[i][0] = sum[i - 1][0] + (s[i] == '0');
		sum[i][1] = sum[i - 1][1] + (s[i] == '1');
	}
	memset(f, 0x3f, sizeof(f));
	memset(g, 0x3f, sizeof(g));
	f[0][0][0][0] = f[0][0][0][1] = 0;
	g[0][0] = 0;
	for (int i = 1; i <= n; i++) {
		f[i][0][0][0] = sum[i][1];
		g[i][0] = sum[i][1];
	}
	ans = min({ans, f[n][sum[n][1]][0][0], f[n][sum[n][1]][0][1]});
	for (int k = 1, now, pre; k <= n; k++) {
		now = k & 1, pre = !now;
		for (int i = k; i <= n; i++) {
			for (int j = k; j <= i; j++) {
				Chkmin(f[i][j][now][0], min(f[i - 1][j][now][0], f[i - 1][j][now][1]) + (s[i] == '1'));
				Chkmin(f[i][j][now][1], g[i - k][j - k] + sum[i][0] - sum[i - k][0]);
			}
		}
		for (int i = k - 1; i <= n; i++) {
			for (int j = k - 1; j <= i; j++) {
				g[i][j] = min(g[i][j], f[i][j][now][0]);
				f[i][j][pre][0] = f[i][j][pre][1] = 1e9;
			}
		}
		ans = min({ans, f[n][sum[n][1]][now][0], f[n][sum[n][1]][now][1]});
	}
	cout << ans / 2;
	return 0;
}
```
