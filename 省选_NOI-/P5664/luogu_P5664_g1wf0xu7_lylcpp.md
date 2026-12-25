## 16 pts

针对只有两种食材，考虑枚举三进制数，$1$ 代表第一种食材，$2$ 代表第二种食材，$0$ 代表不选。

```cpp
#include<iostream>
#include<cstdio>
#include<cstring>
#include<cmath>
#include<algorithm>
#define int long long

using namespace std;

const int mod = 998244353, maxn = 19;
int n, m, a[maxn][maxn], ans;

signed main() {
	scanf("%lld%lld", &n, &m);
	for (int i = 1; i <= n; i++) {
		for (int j = 1; j <= m; j++)
			scanf("%lld", &a[i][j]);
	}
	if (m == 2) {
		int maxx = pow(3, n);
		for (int i = 1; i < maxx; i++) {
			int tmp = i, c0 = 0, c1 = 0, c2 = 0, ff = 0;
			int res1 = 1, res2 = 1;
			while (tmp) {
				ff++;
				if (tmp % 3 == 1) {
					c1++;
					res1 *= a[ff][1], res1 %= mod;
				}
				else if (tmp % 3 == 2) {
					c2++;
					res2 *= a[ff][2], res2 %= mod;
				}
				tmp /= 3;
			}
			if (c1 == c2) 
				ans = (ans + res1 * res2 % mod) % mod;
		}
		printf("%lld\n", ans % mod);
	}
	return 0;
}
``````

`res1 * res2` 的原理是是乘法原理。

## 64 pts

针对 $m \le 3$ 采用 `dp`。设 $f_{i,a,b,c}$ 表示考虑到第 $i$ 种食材，用食材 $1$ 烧 $a$ 道菜，食材 $2$ 烧 $b$ 道菜，食材 $3$ 烧 $c$ 道菜。于是就有转移：

```cpp
int val = f[i-1][a][b][c];
if (a >= 1) val = (val + w[i][1] * f[i-1][a-1][b][c]) % mod;
if (b >= 1) val = (val + w[i][2] * f[i-1][a][b-1][c]) % mod;
if (c >= 1) val = (val + w[i][3] * f[i-1][a][b][c-1]) % mod;
f[i][a][b][c] = val;
``````

```cpp
#include<iostream>
#include<cstdio>
#include<cstring>
#include<cmath>
#include<algorithm>
#define int long long

using namespace std;

const int N = 49, maxm = 4, mod = 998244353;
int n, m, w[N][maxm], f[N][N][N][N], ans;

signed main() {
	scanf("%d%d", &n, &m);
	for (int i = 1; i <= n; i++) {
		for (int j = 1; j <= m; j++) {
			scanf("%d", &w[i][j]);
		}
	}
	if (m > 3) return 0;
	f[0][0][0][0] = 1;
	for (int i = 1; i <= n; i++) {
		for (int a = 0; a <= i; a++) {
			for (int b = 0; b <= i; b++) {
				for (int c = 0; c <= i; c++) {
					int val = f[i-1][a][b][c];
					if (a >= 1) val = (val + w[i][1] * f[i-1][a-1][b][c]) % mod;
					if (b >= 1) val = (val + w[i][2] * f[i-1][a][b-1][c]) % mod;
					if (c >= 1) val = (val + w[i][3] * f[i-1][a][b][c-1]) % mod;
					f[i][a][b][c] = val;
				}
			}
		}
	}
	for (int a = 0; a <= n; a++) {
		for (int b = 0; b <= n; b++) {
			for (int c = 0; c <= n; c++) {
				int k = a + b + c;
				if (k >= 1 && a <= k / 2 && b <= k / 2 && c <= k / 2) {
					ans += f[n][a][b][c], ans %= mod;
				}
			}
		}
	}
	printf("%lld\n", ans);
	return 0;
}
``````

`w[i][1] * f[i-1][a-1][b][c]` 的意思是前 $i-1$ 种烹饪方式，烧 $a-1$ 道食材 $1$ 的菜，乘上 `w[i][1]`，原理依旧是乘法原理。

## 84 pts

假设 $f_{i,j}$ 表示用前 $i$ 种方法，做 $j$ 道菜 (不考虑要求 $3$) 的方案数，$g_{i, j, k}$ 表示用前 $i$ 种方法，某种食材做了 $j$ 道菜，其他食材做了 $k$ 道菜。

枚举这个某种食材，然后枚举 $j$ 和 $k$，接着转移。

```cpp
int val = g[i-1][j][k];
if (j > 0) val = (val + g[i-1][j-1][k] * a[i][x]) % mod;
if (k > 0) val = (val + g[i-1][j][k-1] * (s[i] - a[i][x])) % mod;
g[i][j][k] = val;
``````

```cpp
#include<iostream>
#include<cstdio>
#include<cstring>
#include<algorithm>
#define int long long

using namespace std;

const int N = 49, M = 509, mod = 998244353;
int f[N][M]; // 用前 i 种方法，做 j 道菜 (不考虑要求 3) 的方案数 
int g[N][N][N]; // 用前 i 种方法，某种食材做了 j 道菜，其他食材做了 k 道菜 
int n, m, a[N][M], s[N], ans;

signed main() {
	scanf("%lld%lld", &n, &m);
	for (int i = 1; i <= n; i++) {
		for (int j = 1; j <= m; j++) {
			scanf("%lld", &a[i][j]);
			s[i] += a[i][j];
		}
	}
	f[0][0] = 1;
	for (int i = 1; i <= n; i++) {
		for (int j = 0; j <= i; j++) {
			if (j == 0) f[i][j] = f[i-1][j];
			f[i][j] = (f[i-1][j] + f[i-1][j-1] * s[i] % mod) % mod;
		}
	}
	for (int j = 1; j <= n; j++)
		ans = (ans + f[n][j]) % mod;
	g[0][0][0] = 1;
	for (int x = 1; x <= m; x++) {
		for (int i = 1; i <= n; i++) {
			for (int j = 0; j <= i; j++) {
				for (int k = 0; k <= i - j; k++) { // j + k <= i
					int val = g[i-1][j][k];
					if (j > 0) val = (val + g[i-1][j-1][k] * a[i][x]) % mod;
					if (k > 0) val = (val + g[i-1][j][k-1] * (s[i] - a[i][x])) % mod;
					g[i][j][k] = val;
				}
			}
		}
		// j > k 不符合要求 3
		for (int j = 1; j <= n; j++) {
			for (int k = 0; k < j; k++)
				ans = (ans - g[n][j][k] + mod) % mod;
		} 
	}
	printf("%lld\n", ans);
	return 0;
}
``````

## 100 pts

```cpp
int f[N][M]; // 用前 i 种方法，做 j 道菜 (不考虑要求 3) 的方案数 
int g[N][N << 1]; // 用前 i 种方法，某种食材做了 j 道菜，其他食材做了 k 道菜 
``````

```cpp
#include<iostream>
#include<cstdio>
#include<cstring>
#include<algorithm>
#define int long long

using namespace std;

const int N = 102, M = 2003, mod = 998244353;
int f[N][M]; // 用前 i 种方法，做 j 道菜 (不考虑要求 3) 的方案数 
int g[N][N << 1]; // 用前 i 种方法，某种食材做了 j 道菜，其他食材做了 k 道菜 
int n, m, a[N][M], s[N], ans;
int t1, t2;

signed main() {
	scanf("%lld%lld", &n, &m);
	for (int i = 1; i <= n; i++) {
		for (int j = 1; j <= m; j++) {
			scanf("%lld", &a[i][j]);
			s[i] += a[i][j], s[i] %= mod;
		}
	}
	f[0][0] = 1;
	for (int i = 1; i <= n; i++) {
		for (int j = 0; j <= i; j++) {
			if (j == 0) f[i][j] = f[i-1][j];
			f[i][j] = (f[i-1][j] + f[i-1][j-1] * s[i] % mod) % mod;
		}
	}
	for (int j = 1; j <= n; j++)
		t1 = (t1 + f[n][j]) % mod;
	for (int x = 1; x <= m; x++) {
		memset(g, 0, sizeof(g));
		g[0][n] = 1;
		for (int i = 1; i <= n; i++) {
			for (int j = n - i; j <= n + i; j++) {
				int val = g[i-1][j];
				val = (val + g[i-1][j-1] * a[i][x]) % mod;
				val = (val + g[i-1][j+1] * (s[i] - a[i][x])) % mod;
				g[i][j] = val;
			}
		}
		for (int j = n + 1; j <= 2 * n; j++) 
			t2 = (t2 + g[n][j]) % mod;
	}
	printf("%lld\n", (t1 - t2 + mod) % mod);
	return 0;
}
``````
