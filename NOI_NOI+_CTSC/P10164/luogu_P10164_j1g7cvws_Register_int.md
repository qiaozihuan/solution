给一个更加自然的解释，不需要任何优化。

首先这个交换的限制可以描述为：$1$ 的个数与原序列相同，设不同的位置数为 $x$，代价为 $x/2$。只要状态里带一个 $1$ 的个数即可。如果只记两维状态，可以预见的是，后面去转移极长 $1$ 段会有很大的困难，因为你不知道这个 $1$ 会不会和上面连一起，所以还要再记一个末尾的值。不妨直接设 $dp_{i,j,0/1}$ 表示：对于前 $i$ 位，填入了 $j$ 个 $1$，最后一个数是 $0/1$，与原串不同位置数个数的最小值。

$0$ 的话一个一个填就好了。考虑极长 $1$ 段长度严格递增的限制，有一个很经典的技巧：**按照 $1$ 段从短到长填入**。我们在 dp 的最外层枚举连续段的长度，内层进行转移，先填 $1$ 再在后面接 $0$。这样可以保证，我们在末尾接入长为 $k$ 的段时，其之前的段长必定都 $<k$。直接做的话，状态数为 $\mathcal{O}(n^2)$，总共枚举 $O(n)$ 个段长进行转移，故时间复杂度为 $\mathcal{O}(n^3)$，常数极小。

:::info[Code]
```cpp
#include <bits/stdc++.h>

using namespace std;

typedef long long ll;

const int MAXN = 8e2 + 10;

int n, f[MAXN][MAXN][2], c[MAXN]; char s[MAXN];

int main() {
	scanf("%s", s + 1), n = strlen(s + 1);
	memset(f, 0x3f, sizeof f);
	for (int i = 1; i <= n; i++) c[i] = c[i - 1] + (s[i] & 1);
	for (int i = 0; i <= n; i++) f[i][0][0] = c[i]; int m = c[n];
	for (int k = 1; k <= n; k++) {
		for (int i = k; i <= n; i++) {
			for (int j = k; j <= m; j++) {
				int w = k - c[i] + c[i - k];
				f[i][j][1] = min(f[i][j][1], f[i - k][j - k][0] + w);
			}
		}
		for (int i = k + 1; i <= n; i++) {
			for (int j = k; j <= m; j++) {
				f[i][j][0] = min(f[i][j][0],
					min(f[i - 1][j][0], f[i - 1][j][1]) + (s[i] & 1));
			}
		}
	}
	printf("%d", min(f[n][c[n]][0], f[n][c[n]][1]) >> 1);
}
```
:::
