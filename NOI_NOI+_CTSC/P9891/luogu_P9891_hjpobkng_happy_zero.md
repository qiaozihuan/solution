发现 $m$ 很大无法入手，因此考虑对序列本身进行计数。对于 $0,1$ 的限制相对好处理，不包含 $1$ 的区间有 $s$ 个，则答案为 $s^m$。而要求包含所有的 $2$ 加进去就很难处理了，那么不妨将 $2$ 转化为 $0,1$。

将 $2$ 看做 $0$ 相当于可选可不选，$1$ 相当于一定不能选，结合要求恰好包含所有，即不能看作 $1$，因此想到容斥：有奇数个 $i$ 对答案的贡献系数为 $-1$，偶数则为 $1$。

自然而然地想到 dp。由于答案还与 $s$ 有关，且从 $a^m$ 转移到 $b^m$ 相对困难，因此还需要记录当前能选多少个区间。设 $f_{i,j,k}$ 表示前 $i$ 个数，可选区间个数为 $j$，将 $k$ 个 $2$ 选为 $1$ 的方案数。

转移是枚举下一个 $1$ 的位置 $p$（$p$ 可以是 $1$ 或 $0$），要求 $i+1\sim p-1$ 中没有 $1$，$f_{i,j,k}$ 转移到 $f_{p,j+\frac{(p-i)(p-i-1)}{2},k+[a_p==2]}$。状态是 $O(n^4)$，转移是 $O(n)$，总复杂度 $O(n^5)$。

常见优化：最终答案仅与 $k$ 的奇偶性有关，$k$ 一维只用记录 $0/1$ 表示模 $2$ 余数即可。

这样时间复杂度为 $O(n^4)$，空间复杂度 $O(n^3)$。

```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
const int N = 105;
const int P = 1e9 + 7;
int f[N][N * N][2], a[N];
inline int mod(int x) { return x >= P ? x - P : x; }
inline void add(int &x, int y) { x = mod(x + y); }
int qpow(int a, int b) {
	int res = 1;
	while (b) {
		if (b & 1) res = res * a % P;
		a = a * a % P, b >>= 1;
	}
	return res;
}
inline void solve() {
	int n, m; cin >> n >> m;
	for (int i = 1; i <= n; i++) cin >> a[i];
	for (int i = 0; i <= n + 1; i++)
		for (int j = 0; j <= i * (i + 1) / 2; j++)
			for (int k = 0; k < 2; k++) f[i][j][k] = 0;
	f[0][0][0] = 1, a[n + 1] = 1; // 设置边界
	for (int i = 0; i <= n; i++)
		for (int j = 0; j <= i * (i + 1) / 2; j++)
			for (int k = 0; k < 2; k++)
				for (int p = i + 1; p <= n + 1; p++) {
					int s = (p - i) * (p - i - 1) / 2;
					if (a[p] == 1) { add(f[p][j + s][k], f[i][j][k]); break; }
					if (a[p] == 2) add(f[p][j + s][k ^ 1], f[i][j][k]);
				}
	int ans = 0;
	for (int i = 0; i <= n * (n + 1) / 2; i++) 
		add(ans, mod(f[n + 1][i][0] - f[n + 1][i][1] + P) * qpow(i, m) % P);
	cout << ans << '\n';
}
signed main() {
	int T; cin >> T;
	while (T--) solve();
	return 0;
}
```
