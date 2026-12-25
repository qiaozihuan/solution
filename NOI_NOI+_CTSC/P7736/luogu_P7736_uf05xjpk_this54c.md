观察题面后，发现存在**点不相交**这一限制，又注意到 $n$ 很小，于是考虑 LGV 引理。

但是再一看这个边相交数量的条件好偏啊，同时我们还要解决 LGV 引理中 $(-1)^{σ(p)}$ 这一限制。

考虑无论是奇偶性还是排列逆序对数，都是可相加的条件，于是对于两条路径进行研究。

然后我们就发现了，对于起点为 $(i,j)$ 终点为 $(p_i,p_j)$ 的两条路径，因为这是一个多层的图且点不相交，所以一次边的“相交”会使得当前路径 $(i,j)$ 的左右顺序互换。于是，我们便神奇的将两条路径的交点个数奇偶性与两条路径终点对排列的逆序对贡献联系了起来，然后我们就发现了两条路径的交点如果为奇数，那么对终点逆序对数贡献为 $1$，反之亦然。于是题目中**有偶数个交点的路径方案数比有奇数个交点的路径方案数多多少个**这一结构实际上与 LGV 引理中的式子是完全等价的。

于是我们直接使用拓扑排序算出路径数量，再使用行列式求值就做完了。

```cpp
#include <bits/stdc++.h>
#define int long long
#define mod 998244353
#define N 210
using namespace std;
int t;
int n[N], m[N], k;
int f[N][N], g[N][N];
inline int qp(int b, int p)
{
	int res = 1;
	for (; p; p >>= 1, b = b * b % mod)
		if (p & 1)
			res = res * b % mod;
	return res;
}
inline void Main()
{
	cin >> k;
	for (int i = 1; i <= k; i++) cin >> n[i];
	for (int i = 1; i < k; i++) cin >> m[i];
	static int u, v;
	memset(f, 0, sizeof f);
	for (int i = 1; i <= n[1]; i++) f[i][i] = 1;
	for (int i = 1; i < k; i++)
	{
		while (m[i]--)
		{
			cin >> u >> v;
			for (int j = 1; j <= n[1]; j++) g[j][v] = (g[j][v] + f[j][u]) % mod;
		}
		memcpy(f, g, sizeof f);
		memset(g, 0, sizeof g);
	}
	bool fg = 0;
	for (int i = 1; i <= n[1]; i++)
		for (int j = i + 1; j <= n[1]; j++)
		{
			if (f[i][i] < f[j][i]) swap(f[i], f[j]), fg ^= 1;
			int v = f[j][i] * qp(f[i][i], mod - 2) % mod;
			for (int k = i; k <= n[1]; k++) f[j][k] = (f[j][k] - f[i][k] * v % mod + mod) % mod;
		}
	int res = 1;
	for (int i = 1; i <= n[1]; i++) res = res * f[i][i] % mod;
	if (fg) res = (mod - res) % mod;
	cout << res << endl;
}
signed main()
{
	cin >> t;
	while (t--) Main();
	return 0;
}
```
