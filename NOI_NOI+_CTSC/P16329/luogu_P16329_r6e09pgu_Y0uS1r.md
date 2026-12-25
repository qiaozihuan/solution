将类型为 $1$ 的点视为 $b_i$ 个左括号，类型为 $0$ 的点视为 $b_i$ 个右括号，则原题中血量的变化可以视为括号匹配。那么，最终剩下的括号必然形如`)...)(...(`，且留下的括号对应的人都会存活。我们直接枚举最终左右括号的分界点，那么左右两边就独立了。

我们不妨只考虑左边，设 $f_{i,j,k}$ 表示 $[1,i]$，血量和是 $j$，剩下了 $k$ 个左括号的贡献之和。其中若前缀全消除完了，只剩下左括号（或者什么都不剩下），这个时候它就不会对后面产生任何影响了，直接乘上贡献并统一表示成 $k=0$ 就行。转移是平凡的，形如一个对角线和、反对角线和以及行和，直接前缀和优化即可。那么对于后缀也可以类似地处理出 $g_{i,j,k}$ 表示 $[i,n]$，血量和是 $j$，剩下了 $k$ 个右括号的贡献之和。

此时我们对于每一个分界点 $i$，直接合并 $f_i$ 和 $g_{i+1}$ 就行。但是这里注意，我们需要钦定 $i$ 这个点没有被消除干净，因为如果 $i$ 被消除干净了就会和后面的状态算重。

时间复杂度 $\mathcal O(n^3)$。
:::success[code]
```cpp
#include <bits/stdc++.h>
using namespace std;
const int N = 505, mod = 998244353; int n, m, a[N], p[N], s1[N<<1][N], s2[N][N], s3[N][N], f[2][N][N], g[2][N][N], h[N][N];
// s1[x][y] -> all status that satisfies j+k=x and j<=y
// s2[x][y] -> all status that satisfies j-k=x and j<=y
// s3[x][y] -> all status that satisfies j=x and k<=y
inline void add(int &x, int y) { x += y; if(x >= mod) x -= mod; }
int main() {
	scanf("%d%d", &n, &m);
	for(int i = 1; i <= n; i++) scanf("%d", &a[i]);
	for(int i = 1; i <= n; i++) scanf("%d", &p[i]);
	g[(n+1)&1][0][0] = 1, h[n+1][0] = 1; for(int i = 0; i <= m; i++) s1[0][i] = 1, s2[0][i] = 1, s3[0][i] = 1;
	for(int i = n; i >= 1; i--) {
		memset(g[i&1], 0, sizeof(g[i&1]));
		for(int j = 1; j <= m; j++) {
			for(int k = 1; k <= j; k++) {
				if(a[i] && j >= a[i]) {
					if(k + a[i] <= m) g[i&1][j][k] = g[(i+1)&1][j-a[i]][k+a[i]];
					if(k >= a[i]) add(g[i&1][j][k], g[(i+1)&1][j-a[i]][k-a[i]]);
				}
				else if(!a[i]) g[i&1][j][k] = (s1[j+k][j-1] + s2[j-k][j-1]) % mod;
			}
			if(a[i] && j >= a[i]) {
				add(g[i&1][j][0], s3[j-a[i]][a[i]-1] * 1ll * p[i] % mod);
				add(g[i&1][j][0], g[(i+1)&1][j-a[i]][a[i]]);
			}
			else if(!a[i]) {
				for(int x = 1; x <= j; x++) {
					add(g[i&1][j][0], s3[j-x][x-1] * 1ll * p[i] % mod);
					add(g[i&1][j][0], g[(i+1)&1][j-x][x]);
				}
			}
		}
		memset(s1, 0, sizeof(s1)); memset(s2, 0, sizeof(s2)); memset(s3, 0, sizeof(s3));
		for(int j = 1; j <= m; j++) for(int k = 0; k <= j; k++) add(s1[j+k][j], g[i&1][j][k]), add(s2[j-k][j], g[i&1][j][k]), add(s3[j][k], g[i&1][j][k]);
		for(int j = 1; j <= m * 2; j++) for(int k = 1; k <= m; k++) add(s1[j][k], s1[j][k-1]);
		for(int j = 0; j <= m; j++) for(int k = 1; k <= m; k++) add(s2[j][k], s2[j][k-1]), add(s3[j][k], s3[j][k-1]);
		for(int j = 1; j <= m; j++) h[i][j] = g[i&1][j][0];
	}
	int ans = h[1][m];
	memset(s1, 0, sizeof(s1)); memset(s2, 0, sizeof(s2)); memset(s3, 0, sizeof(s3));
	f[0][0][0] = 1; for(int i = 0; i <= m; i++) s1[0][i] = 1, s2[0][i] = 1, s3[0][i] = 1;
	for(int i = 1; i <= n; i++) {
		memset(f[i&1], 0, sizeof(f[i&1]));
		for(int j = 1; j <= m; j++) {
			for(int k = 1; k <= j; k++) {
				if(a[i] && j >= a[i]) {
					if(k + a[i] <= m) f[i&1][j][k] = f[(i-1)&1][j-a[i]][k+a[i]];
					if(k >= a[i]) add(f[i&1][j][k], f[(i-1)&1][j-a[i]][k-a[i]]);
				}
				else if(!a[i]) f[i&1][j][k] = (s1[j+k][j-1] + s2[j-k][j-1]) % mod;
			}
			if(a[i] && j >= a[i]) {
				add(f[i&1][j][0], s3[j-a[i]][a[i]-1] * 1ll * p[i] % mod);
				add(f[i&1][j][0], f[(i-1)&1][j-a[i]][a[i]]);
			}
			else if(!a[i]) {
				for(int x = 1; x <= j; x++) {
					add(f[i&1][j][0], s3[j-x][x-1] * 1ll * p[i] % mod);
					add(f[i&1][j][0], f[(i-1)&1][j-x][x]);
				}
			}
		}
		for(int j = 1; j <= m; j++) {
			int pre = 0;
			if(a[i] && j >= a[i]) add(pre, s3[j-a[i]][a[i]-1] * 1ll * p[i] % mod);
			else if(!a[i]) for(int x = 1; x <= j; x++) add(pre, s3[j-x][x-1] * 1ll * p[i] % mod);
			add(ans, pre * 1ll * h[i+1][m-j] % mod);
		}
		memset(s1, 0, sizeof(s1)); memset(s2, 0, sizeof(s2)); memset(s3, 0, sizeof(s3));
		for(int j = 1; j <= m; j++) for(int k = 0; k <= j; k++) add(s1[j+k][j], f[i&1][j][k]), add(s2[j-k][j], f[i&1][j][k]), add(s3[j][k], f[i&1][j][k]);
		for(int j = 1; j <= m * 2; j++) for(int k = 1; k <= m; k++) add(s1[j][k], s1[j][k-1]);
		for(int j = 0; j <= m; j++) for(int k = 1; k <= m; k++) add(s2[j][k], s2[j][k-1]);
		for(int j = 1; j <= m; j++) for(int k = 1; k <= m; k++) add(s3[j][k], s3[j][k-1]);
	}
	printf("%d\n", ans);
	return 0;
}
```
