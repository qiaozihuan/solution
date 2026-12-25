狠狠容斥做法。

对原图拆点，每个点拆成入点和出点，问题转化为计数满足左右部点度数均为 $2$，且没有重边以及 $(i,i)$ 边的二分图个数。

若不考虑不存在 $(i,i)$ 边的限制，那么可以直接 dp 记 $f_{i,j,k}$ 表示考虑前 $i$ 个出点连完边，当前所有的入点中度数为 $0$ 的有 $k$ 个，度数 $\le 1$ 的有 $j$ 个，每次选择两个入点转移即可，转移是 $O(1)$ 的，初始 $f_{0,n,n}=1$，最后答案为 $f_{n,0,0}$。容易发现这是一个格路一样的东西，一对 $j,k$ 对应的 $i$ 是固定的，所以我们可以直接算 $f_{j,k}$，复杂度其实是 $O(n^2)$。

考虑不能有 $(i,i)$ 边的自环，容斥。先钦定有 $p$ 个点连了 $(i,i)$，一个 trivial 的想法是把上面的 dp 直接贴上来做一遍，不过钦定前 $p$ 个点是已经连了 $(i,i)$ 边的，所以这些点只有一的出度，初始 $f_{0,n,n-p}=1$，最后答案依然为 $f_{n,0,0}$，容斥系数为 $(-1)^p\binom{n}{p}$，但是注意到这 $p$ 个点在 dp 中依然可能再次连一条 $(i,i)$ 的自环。故容斥计算 $p$ 的答案，再枚举一个 $q\le p$ 表示钦定连两条 $(i,i)$，那么在 dp 中让前 $q$ 个点不能连边，中间 $p-q$ 个点连一条边，后面依然两条边，起点 $f_{0,n-q,n-p}=1$。容斥系数 $(-1)^q\binom{p}{q}$。这样直接做是 $O(n^5)$。

类似于上文中限制较松情况的优化，首先注意到前面 $q$ 个完全不转移的可以直接不记录。先 dp 出最后二度点连边的方案，从后往前，改记 $f_{i,j}$ 表示有 $i$ 个入点已经连的度数 $\le 1$，$j$ 个为 $0$，都是连二度做到最后的方案数，再记 $g_{t,i,j}$ 表示从 $(i,j)$ 先连 $t$ 个一度点，然后做到最后的方案数，转移都是 $O(1)$，前面容斥可以直接调用 $g_{p-q,n-q,n-p}$，这样做到复杂度 $O(n^3)$。

如果直接存下 $g$ 空间 $O(n^3)$，有点小卡，不过可以把容斥的查询离线下来然后滚动做到 $O(n^2)$ 空间。

```cpp
#include <bits/stdc++.h>
#define LL long long
#define ull unsigned long long
#define uint unsigned int
using namespace std;
const int N = 510;
ull Qpow(ull x, ull k, ull P) {
	ull res = 1, tmp = x;
	for (; k; k >>= 1, tmp = tmp * tmp % P) if (k & 1) res = res * tmp % P;
	return res;
}
int n; ull P;

ull fact[N], inv[N];
ull comb(int n, int m) { return (n < m ? 0 : fact[n] * inv[m] % P * inv[n - m]) % P; }

ull F[N][N]; uint G[N][N][N];

int main() {
	freopen(".in", "r", stdin); freopen(".out", "w", stdout);
	ios::sync_with_stdio(false); cin.tie(0), cout.tie(0);
	cin >> n >> P;

	fact[0] = 1;
	for (int i = 1; i <= n; i ++) fact[i] = fact[i - 1] * i % P;
	inv[n] = Qpow(fact[n], P - 2, P);
	for (int i = n; i >= 1; i --) inv[i - 1] = inv[i] * i % P;


	for (int j = 0; j <= n; j ++) for (int k = 0; k <= j; k ++) {
		if (!j && !k) { F[j][k] = 1; continue; }
		if (j - k >= 2) F[j][k] += 1ull * (j - k) * (j - k - 1) / 2 % P * F[j - 2][k] % P;
		if (k >= 2) F[j][k] += 1ull * k * (k - 1) / 2 % P * F[j][k - 2] % P;
		if (j > k && k) F[j][k] += 1ull * (j - k) * k % P * F[j - 1][k - 1] % P;
		F[j][k] %= P;
	}
	
	for (int j = 0; j <= n; j ++) for (int k = 0; k <= j; k ++) G[0][j][k] = F[j][k];
	for (int i = 1; i <= n; i ++) for (int j = 0; j <= n; j ++) for (int k = 0; k <= j; k ++) {
		ull cur = 0;
		if (j > k) cur += 1ull * G[i - 1][j - 1][k] * (j - k) % P;
		if (k) cur += 1ull * G[i - 1][j][k - 1] * k % P;
		G[i][j][k] = cur % P;
	}

	ull Ans = 0;
	for (int p = 0; p <= n; p ++) {
		ull res = 0;
		for (int q = 0; q <= p; q ++) {
			ull cur = comb(n, p) * comb(p, q) % P * G[p - q][n - q][n - p] % P;
			if (q & 1) res += P - cur;
			else res += cur;
		}
		if (p & 1) Ans += P - res % P;
		else Ans += res % P;
	}
	cout << Ans % P << "\n";

	return 0;
}
```
