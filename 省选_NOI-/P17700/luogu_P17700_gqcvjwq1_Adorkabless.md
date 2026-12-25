## 题意

$n\times m$ 网格，求满足条件的哈密顿路径数量。

- 任意两个已粉刷格子，在已粉刷区域内的最短路等于曼哈顿距离。

## 题解

满足条件的遍历只能是单调扩张的阶梯形。

- 二维网格有 4 组对称方向，每组对应一条只向右或者向下的格路，格路总数为组合数 $\binom{n+m-2}{n-1}$；

- 一维只有正反 2 种走法。

预处理阶乘与逆元，每组询问 $(O(1))$ 查询组合数。

## Code

```
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int mod = 1e9+7, N = 2000010;
int fac[N], inv[N];
int q(int a, int b) {
	if (b == 0) return 1;
	if (b == 1) return a % mod;
	int x = q(a, b / 2) % mod;
	if (b & 1) return x * x % mod * a % mod;
	return x * x % mod;
}
void pre() {
	fac[0] = 1;
	for (int i = 1; i < N; i++) fac[i] = fac[i - 1] * i % mod;
	inv[N - 1] = q(fac[N - 1], mod - 2);
	for (int i = N - 2; i >= 0; i--) inv[i] = inv[i + 1] * (i + 1) % mod;
}

int C(int a, int b) {
	if (b < 0 || b > a) return 0;
	return fac[a] * inv[b] % mod * inv[a - b] % mod;
}
signed main() {
	//freopen(".in", "r", stdin);
	//freopen(".out", "w", stdout);
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	pre();
	int T;
	cin >> T;
	while (T--) {
		int n, m;
		cin >> n >> m;
		if (n == 1 || m == 1) {
			cout << 2 << "\n";
		} else {
			int a = n + m - 2;
			int b = n - 1;
			int ans = 4 * C(n + m - 2, n - 1) % mod;
			cout << ans << "\n";
		}
	}
	return 0;
}
```
