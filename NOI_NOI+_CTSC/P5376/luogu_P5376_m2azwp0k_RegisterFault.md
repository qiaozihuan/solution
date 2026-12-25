## 题意

给定一个 $n \times m$ 的网格图，上面有 $K$ 个障碍。起点在 $(1, 1)$。要求：

 - 不能经过障碍格子。
 
 - 可以向右，向上，或者向右上走。
 
 - 从网格图右侧或者上面走出都算走出网格。

求走出网格的总方案数对 $59393$ 取模的结果。

## 分析

一道很好的组合数学题。

首先，由于从网格右边和上边走出去都算走出网格，因此可以抽象为：从 $(1, 1)$ 走到 $(n + 1, m + 1)$ 的方案数。接下来，我们将限制由弱到强，逐步考虑。

 - **不考虑走障碍，也不考虑走斜线**。相当于一共走 $n + m$ 步，其中有 $n$ 步向上，其余向右。所以答案就是：

$$\binom{n + m}{n}$$

 - **不考虑走障碍，考虑走斜线**。一个很经典的思路就是：枚举走斜线的个数，假设为 $k$。那么剩下就需要走 $n - k$ 次向右，$m - k$ 次向上。设 $n_0 = n - k$，$m_0 = m - k$。那么仅走直线的方案数就是：
 
 $$\binom{n_0 + m_0}{n_0}$$

接下来考虑走斜线。根据插板法，相当于把 $k$ 个板子插到 $n_0 + m_0 + k$ 个空里，方案数为：

$$\binom{n_0 + m_0 + k}{k}$$

因此总方案数就是：

$$\sum \limits_{k = 0}^{\min(n, m)} \binom{n_0 + m_0}{n_0}\binom{n_0 + m_0 + k}{k}$$

 - **考虑走障碍，也考虑走斜线**。可以容斥一下，也就是：减去经过至少一个障碍的方案数，加上经过至少两个障碍的方案数……可以先对障碍按照横坐标排序，然后求出每两个点之间的方案数，最后再爆搜容斥一下。
 
 由于模数很小，可以使用卢卡斯定理求组合数。时间复杂度 $O(2 ^ k + m k ^ 2)$。
 
```cpp
#include <algorithm>
#include <iostream>
#include <cstring>
#include <cstdio>
#define int long long

using namespace std;

const int N = 100010, M = 25;
const int mod = 59393;

int fac[N], inv[N], c[M][M];
int n, m, ans, cnt, K, path[N];

struct Horse {
	int x, y;
	bool operator < (const Horse &t)const {
		if (x == t.x) return y < t.y;
		return x < t.x;
	}
}p[N];
int power(int a, int b = mod - 2) {
	if (b == 0) return 1; int ans = 1;
	for (; b; b >>= 1, a = a * a % mod)
		if (b & 1) ans = ans * a % mod; return ans;
}
int C(int n, int m) {
	return fac[n] * inv[n - m] % mod * inv[m] % mod;
}
int lucas(int n, int m) {
	if (m > n) return 0;
	if (!m) return 1;
	if (n < mod and m < mod)
		return C(n, m);
	return lucas(n % mod, m % mod) * lucas(n / mod, m / mod) % mod;
}
int solve(int n, int m) {
	int ans = 0;
	for (int k = 0; k <= min(n, m); k ++ ) {
		int n0 = n - k, m0 = m - k;
		(ans += lucas(n0 + m0 + k, k) * lucas(n0 + m0, n0) % mod) %= mod;
	} return ans;
}
void init() {
	for (int i = 1; i <= K; i ++ )
		for (int j = i + 1; j <= K; j ++ ) {
			if (p[j].y >= p[i].y)
				c[i][j] = solve(p[j].x - p[i].x, p[j].y - p[i].y);
		}
	for (int i = 1; i <= K; i ++ ) c[0][i] = solve(p[i].x - 1, p[i].y - 1);
	for (int i = 1; i <= K; i ++ ) c[i][K + 1] = solve(n + 1 - p[i].x, m + 1 - p[i].y);
}
void dfs(int u) {
	if (u > K) {
		int res = 1; path[ ++ cnt] = K + 1;
		for (int i = 1; i < cnt; i ++ )
			(res *= c[path[i]][path[i + 1]]) %= mod;
		if (cnt & 1) ans = (ans - res + mod) % mod;
		else ans = (ans + res) % mod;
		cnt -- ; return;
	}
	dfs(u + 1); path[ ++ cnt] = u; dfs(u + 1); path[cnt -- ] = 0;
}
signed main() {
	scanf("%lld%lld%lld", &n, &m, &K);
	fac[0] = inv[0] = 1ll; // init invs.
	for (int i = 1; i <= mod; i ++ )
		fac[i] = fac[i - 1] * i % mod;
	inv[mod - 1] = power(fac[mod - 1]);
	for (int i = mod - 2; i >= 1; i -- )
		inv[i] = inv[i + 1] * (i + 1) % mod;
	for (int i = 1; i <= K; i ++ )
		scanf("%lld%lld", &p[i].x, &p[i].y);
	sort(p + 1, p + K + 1);
	init(); ans += solve(n, m);
	cnt ++ ; dfs(1); // 容斥 
	printf("%lld\n", ans);
	return 0;
}
```
