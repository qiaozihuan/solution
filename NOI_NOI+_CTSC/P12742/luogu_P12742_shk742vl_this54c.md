神秘题。生成函数力大砖飞。

考虑暴力，很明显枚举两个不能经过的点，然后跑 DP 即可。这个 DP 太简单了不过多描述。

然后是一个稍微好一点的暴力。我们枚举起点不能经过，然后容斥终点。发现不合法路径一定是形如从起点出发，走到终点并在终点走了若干个环。有经典单步容斥，我们将总情况减去钦定一定走一个环的情况。发现钦定走一个环的情况就是将总情况和走一个环的情况拼起来，再加上维护路径长度，就是个卷积。

现在考虑如何计算走一个环的情况。考虑钦定走了 $k$ 个环，先随便猜个容斥系数 $(-1)^k$，发现是对的。可以考虑每种方案被统计的贡献，显然每个方案会在中间重复走的终点的点集的子集中被统计，所以每个方案的贡献就是 $\sum_{T\in S}(-1)^{|T|}=[|S|=0]$。因此这个容斥的正确性显然。

然后我们的时间复杂度应该是 $O(n^4k+n^2k^3)$ 的。~~我看时限 $10s$ 以为是正解呢，于是我卡了一会发现过了。~~

考虑优化。首先后半部分的容斥，把这个东西看成生成函数 $F$，那么我们要求的结果就是：

$$F-F^2+F^3-F^4\cdots=1-\frac{1}{1+F}$$

不难发现，右边这个部分可以直接上 $O(k^2)$ 的多项式求逆。由于多项式求逆的条件是第一个数有逆元，而这里第一个数是 $1$ 肯定有逆元，于是可以解决。

然后瓶颈在于前面那个时间复杂度。发现直接做没法优化，因为不弱于矩阵乘法。发现我们实质是要求从一个点到另一个点在不经过某个点的生成函数，而这个东西非常像我们的这个容斥。同理，我们定义生成函数 $F_{u,v}$ 表示从 $u$ 走到 $v$ 的生成函数，于是直接上容斥。

只经过一次起点，从起点到终点的生成函数为 $F_{s,t}-F_{s,s}F_{s,t}+F_{s,s}^2F_{s,t}\cdots=\frac{F_{s,t}}{1+F_{s,s}}$。

不经过起点，从终点到终点的生成函数为 $F_{t,t}-F_{t,s}F_{s,t}+F_{t,s}F_{s,s}F_{s,t}-F_{t,s}F_{s,s}^2F_{s,t}\cdots=F_{t,t}-\frac{F_{t,s}F_{s,t}}{1+F_{s,s}}$。

这两个式子依旧是多项式求逆。于是我们的时间复杂度变成了 $O(n^3k+n^2k^2)$。不知道为什么生成函数还跑挺快？

这期告诉我们，生成函数太好用了，赶紧去学生成函数。

```cpp
#include <bits/stdc++.h>
#define N 110
#define K 60
#define int long long
using namespace std;
int mod;
int sum[N][N][K];
int ans[N][N][K];
vector<int> nxt[N];
int n, m, q;
int res[K];
inline void add(int& x, int y) { x += y; if (x >= mod) x -= mod; }
int f[K], g[K];
signed main()
{
	ios::sync_with_stdio(0); cin.tie(0);
	cin >> n >> m >> mod;
	static int u, v;
	for (int i = 1; i <= m; i++) cin >> u >> v, nxt[u].push_back(v);
	for (int i = 1; i <= n; i++) sum[i][i][0] = 1;
	for (int k = 1; k <= 50; k++)
		for (int i = 1; i <= n; i++)
			for (int j = 1; j <= n; j++)
				for (int it = 0; it < nxt[j].size(); it++)
					add(sum[i][nxt[j][it]][k], sum[i][j][k - 1]);
	for (int s = 1; s <= n; s++)
	{
		memset(f, 0, sizeof f);
		f[0] = 1;
		for (int k = 1; k <= 50; k++)
			for (int i = 1; i <= k; i++)
				add(f[k], mod - (long long)sum[s][s][i] * f[k - i] % mod);
		for (int t = 1; t <= n; t++)
		{
			if (s == t) continue;
			memset(res, 0, sizeof res);
			for (int k = 1; k <= 50; k++)
				for (int i = 1; i <= k; i++)
					add(ans[s][t][k], (long long)sum[s][t][i] * f[k - i] % mod);
			for (int k = 1; k <= 50; k++)
				for (int i = 1; i < k; i++)
					add(res[k], (long long)sum[s][t][i] * sum[t][s][k - i] % mod);
			for (int k = 50; k; k--)
				for (int i = 1; i < k; i++)
					add(res[k], (long long)res[i] * f[k - i] % mod);
			for (int k = 1; k <= 50; k++) res[k] = (sum[t][t][k] - res[k] + mod) % mod;
			swap(g, res);
			memset(res, 0, sizeof res);
			g[0] = res[0] = 1;
			for (int k = 1; k <= 50; k++)
				for (int i = 1; i <= k; i++)
					add(res[k], mod - (long long)g[i] * res[k - i] % mod);
			res[0] = 0;
			for (int k = 1; k <= 50; k++) res[k] = (mod - res[k]) % mod;
			for (int k = 50; k; k--)
				for (int i = 1; i <= k; i++)
					add(ans[s][t][k], mod - (long long)res[i] * ans[s][t][k - i] % mod);
		}
	}
	cin >> q;
	static int s, t, k;
	while (q--) cin >> s >> t >> k, fprintf(stdout, "%d\n", ans[s][t][k]);
	return 0;
}
```
