首先我们有两个树形 DP 做法，让每个点权值为 $a_u+x$，子连通块的权值是点权值的乘积，令 $F_{u,k}$ 为以 $u$ 为根的大小为 $k$ 的子连通块权值之和

$$
F_{u,k}\leftarrow \sum_{i+j=k}F_{u,i}F_{v,j}
$$

查询答案的时候查询 $\sum_{u=1}^{n}\sum_{k=1}^{n}F_{u,k}(k)$ 即可。不知道复杂度是 $\mathcal O(n^4)$ 还是 $\mathcal O(n^3)$。

然后是第二个做法，枚举 $s=1,2,3,\cdots, n$，令每个点权值为 $a_u+j$，子连通块的权值是点权值的乘积，令 $f_{u,k}$ 为以 $u$ 为根的大小为 $k$ 的子连通块权值之和。

$$
f_{u,k}\leftarrow \sum_{i+j=k}f_{u,i}f_{v,j}
$$

每次可以令答案加上 $\sum_{u=1}^{n}f_{u,s}$。显然这是 $\mathcal O(n^3)$ 的。

考虑利用上模数为 $U^V$ 的性质，这就是说，子连通块大小 $\operatorname{siz}(u)$ 是 $U$ 的倍数，那么没有必要维护次数 $>V$ 的项。

对于一般的 $x$，我们将其写成 $x=kU+s$，不难注意到本质不同的 $s$ 只有 $U$ 种。

我们把第一个做法和第二个做法拼起来，对每个 $s=0,1,\cdots, U-1$ 做一次，令每个点权值是 $a_u+s+x$，这样询问 $F(kU)$ 的时候就相当于询问了原先的 $F(kU+s)$。我们的询问总是 $U$ 的倍数，所以只用保留次数 $<V$ 的项。

剩下的部分还是一样，令 $F_{u,k}$ 为以 $u$ 为根的大小为 $k$ 的子连通块权值之和

$$
F_{u,k}\leftarrow \sum_{i+j=k}F_{u,i}F_{v,j}
$$

询问 $\sum_{u=1}^{n}\sum_{k,kU\le n}F_{u,kU+s}(kU)$ 即可。

时间复杂度 $\mathcal O(n^2UV^2)$。

```cpp
// 哇，还要卡常
// Code by Heratino & Nelofus
#include <bits/stdc++.h>
using i64 = long long;

//{{{
template<typename T>
inline void chkmin(T &a, const T &b) {if (a > b)	a = b;}
template<typename T>
inline void chkmax(T &a, const T &b) {if (a < b)	a = b;}
//}}}

int mod;
inline int fpow(int x, int k) {
	int res = 1;
	for (; k; k >>= 1, x = 1ll * x * x)
		if (k & 1)
			res = 1ll * res * x;
	return res;
}
inline int Add(const int &x, const int &y) {return x + y >= mod ? x + y - mod : x + y;}
inline int Mul(const int &x, const int &y) {return 1ll * x * y % mod;}
inline void AddTo(int &x, const int &y) {x = Add(x, y);}
inline void MulTo(int &x, const int &y) {x = Mul(x, y);}
template<typename... Ts>
inline int Add(Ts... args) {
	int __len = sizeof...(args);
	int b[__len] = {args...};
	int ans = 0;
	for (int i = 0; i < __len; i++)	AddTo(ans, b[i]);
	return ans;
}
template<typename... Ts>
inline int Mul(Ts... args) {
	int __len = sizeof...(args);
	int b[__len] = {args...};
	int ans = 1;
	for (int i = 0; i < __len; i++)	MulTo(ans, b[i]);
	return ans;
}

constexpr int N = 2e3 + 10;
constexpr int M = 6;
int n, U, V;
int f[N], a[N];
int siz[N];
int F[N][N][M];
__int128 G[N][M];
i64 tm[M];
int main() {
#ifdef HeratinoNelofus
	freopen("input.txt", "r", stdin);
#endif
	std::ios::sync_with_stdio(false);
	std::cin.tie(nullptr);

	std::cin >> n >> U >> V;
	mod = fpow(U, V);
	for (int i = 2; i <= n; i++)
		std::cin >> f[i];
	for (int i = 1; i <= n; i++)
		std::cin >> a[i];
	for (int i = 1; i <= n; i++)
		a[i] %= mod;

	int ans = 0;
	for (int s = 0; s < U; s++) {
		memset(F, 0, sizeof(F));

		for (int i = 1; i <= n; i++)
			siz[i] = 1, F[i][0][0] = 1, F[i][1][0] = Add(a[i], s), F[i][1][1] = 1;

		for (int v = n; v >= 2; v--) {
			int u = f[v];
			for (int i = 0; i <= siz[u] + siz[v]; i++)
				for (int j = 0; j < V; j++)
					G[i][j] = 0;
			// 卷积
			// u 至少要选一个点，不要把下面的继承了
			for (int i = 1; i <= siz[u]; i++)
				for (int j = 0; j <= siz[v]; j++) {
					memset(tm, 0, sizeof(tm));
					for (int k1 = 0; k1 < V; k1++)
						for (int k2 = 0; k1 + k2 < V; k2++)
							tm[k1 + k2] += 1ll * F[u][i][k1] * F[v][j][k2];
					for (int k = 0; k < V; k++)
						G[i + j][k] += tm[k];
				}
			for (int i = 1; i <= siz[u] + siz[v]; i++)
				for (int k = 0; k < V; k++)
					F[u][i][k] = G[i][k] % mod;
			siz[u] += siz[v];
		}
		for (int k = 0; k * U + s <= n; k++) {
			if (s == 0 && k == 0)
				continue;
			__int128 tmp = 0;
			for (int p = 1; p <= n; p++) {
				__int128 t = 1;
				for (int j = 0; j < V; j++) {
					tmp += F[p][k * U + s][j] * t;
					t *= k * U;
				}
			}
			AddTo(ans, tmp % mod);
		}
	}
	std::cout << ans << '\n';
	return 0;
}
```
