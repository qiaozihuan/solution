由于求的是总和，我们可以拆贡献，计算每个元素出现在 C 中的方案数。假设我们枚举的是 $x$，那么 $x$ 有贡献当且仅当出现以下两种情况之一：

- $x$ 被直接从队列里面扔进答案集合中了。
- $x$ 先被扔到了栈里，再被扔到了答案集合中。

第一种情况是简单的，第二种情况我们只关心 $x$ 在栈中是从上往下第几个元素。直接做 dp，状态是三维的，转移 $\mathcal{O}(1)$，可以做到 $\mathcal{O}(n^4)$。

状态维数很难压缩了，考虑将枚举元素的这个过程干掉。注意到这个 dp 中，只有当某一步把某个元素从队列中取出时，我们才需要知道“当前被考虑的元素是谁”。因此可以不显式枚举 $x$，而是在 dp 过程中，枚举到某次弹队列时，再决定当前弹出的元素是否作为贡献元素。

设 $f_{i,j}$ 表示：考虑了前 $i$ 个操作，队列弹出了 $j$ 个元素的方案数。这个 dp 不关心具体选哪个元素作为贡献，转移只需按三种操作直接模拟，可以简单 $\mathcal{O}(n^2)$ 做掉。再设 $g_{i,j,k}$ 表示：考虑了前 $i$ 个操作，队列弹出了 $j$ 个，当前考虑的元素 $x$ 在栈中上方还有 $k$ 个元素，或者不在栈内（此时 $k=n$）时，答案是多少。那么从 $f_{i-1,j}$ 向 $g$ 转移时：

- 若当前执行操作 $1$，并且队列非空，则可以把当前弹出的 $a_{j+1}$ 选为贡献元素，丢进答案集合，以 $f_{i-1,j}$ 的系数转移到 $g_{i,j+1,n}$。
- 若当前执行操作 $2$，并且队列非空，同样地可以选当前弹出的 $a_{j+1}$，丢进栈里面，以 $f_{i-1,j}$ 的系数转移到 $g_{i,j+1,0}$。

$g$ 自身的转移同样简单模拟三种操作即可。最终答案就是所有 $g_{m,i,n}$ 的和，时间复杂度 $\mathcal{O}(n^3)$，可以通过。

```cpp
#include <bits/stdc++.h>

using namespace std;

typedef long long ll;

const int mod = 998244353;

inline void cadd(int &x, int y) { x += y, x < mod || (x -= mod); }

int T, n, m, a[210], b[410];

int f[410][210], g[410][210][210];

int main() {
	for (scanf("%d%*d", &T); T--; ) {
		scanf("%d%d", &n, &m);
		for (int i = 1; i <= n; i++) scanf("%d", &a[i]);
		for (int i = 1; i <= m; i++) scanf("%d", &b[i]);
		memset(f, 0, sizeof f), memset(g, 0, sizeof g);
		f[0][0] = 1;
		for (int i = 1; i <= m; i++) {
			for (int j = 0; j <= n; j++) {
				if (!f[i - 1][j]) continue; int x = f[i - 1][j];
				if (b[i] & 1) cadd(f[i][min(j + 1, n)], x);
				if (b[i] & 2) cadd(f[i][min(j + 1, n)], x);
				if (b[i] & 4) cadd(f[i][j], x);
			}
		}
		for (int i = 1; i <= m; i++) {
			for (int j = 0; j <= n; j++) {
				int x = f[i - 1][j]; if (!x) continue;
				if (b[i] & 1) if (j < n) g[i][j + 1][n] = (g[i][j + 1][n] + (ll)a[j + 1] * x) % mod;
				if (b[i] & 2) if (j < n) g[i][j + 1][0] = (g[i][j + 1][0] + (ll)a[j + 1] * x) % mod;
				for (int k = 0; k <= n; k++) {
					int y = g[i - 1][j][k]; if (!y) continue;
					if (b[i] & 1) cadd(g[i][min(j + 1, n)][k], y);
					if (b[i] & 2) {
                        if (j == n) cadd(g[i][j][k], y);
                        else cadd(g[i][j + 1][min(k + 1, n)], y);
					}
					if (b[i] & 4) {
						if (!k || k == n) cadd(g[i][j][n], y);
						else cadd(g[i][j][k - 1], y);
					}
				}
			}
		}
		int ans = 0;
		for (int i = 0; i <= n; i++) cadd(ans, g[m][i][n]);
		printf("%d\n", ans);
	}
}
```
