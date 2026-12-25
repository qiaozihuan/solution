简单题。

一个方便处理的套路：处理 $\operatorname{LCA}=x$ 的点对，如果贡献是可以差分的，那么我们换成处理所有 $\in subtree(x)$ 的点对，然后差分，减去所有儿子的值即可。

考虑根（全局）怎么做。

显然处理 $\gcd=x$ 可以思考莫反。

题目要求 $\gcd>1$ 的部分，可以自然的做单步容斥，总的情况减去 $\gcd=1$ 的部分。

为了方便，我们钦定所有点对是有序对且 $u$ 可以等于 $v$，输出答案的时候减去 $a_x \neq 1$ 的情况并除以 $2$。

莫反启动！

$$ \sum_{x,y} a_x a_y[\gcd(a_x,a_y)=1] $$

$$ \sum_{x,y} a_x a_y \sum_{d|\gcd(a_x,a_y)} \mu(d) $$

$$ \sum_{d} \mu(d) \sum_{d|\gcd(a_x,a_y)} a_x a_y $$

$$ \sum_{d} \mu(d) \sum_{d|a_x,d|a_y} a_x a_y $$

$$ \sum_{d} \mu(d) (\sum_{d|a_x} a_x)^2 $$

这个式子足够简洁到进行维护了。

获得全局做法，考虑如何拓展到树上。我们要在树上合并两个集合的类似物，直接考虑树上启发式合并。

我们称 $\sum_{d|a_x} a_x=sum_d$

具体的，我们加入一个 $x$ 的时候，上述式子 $sum_d$ 产生变化的 $d$ 显然满足 $d|a_x$。

我们一开始先 $O(V\ln V)$ 的时间复杂度预处理所有数的因数是哪些，那么我们存在一个时间复杂度为 $O(n\log n d(i))$ 的做法。$5 \times 10^5$ 下 $\max d(i)$ 为 $200$，显然过不去。

考虑莫反经典剪枝，如果 $mu(d)=0$ 那么它不会产生任何贡献。

此时，只有不含平方因子的 $d$ 参与计算即可。那么对于一个数，计算这些因数的个数。考虑原数质因数分解，那么因数对于一个质因子他的指数只能选 $0$ 或者 $1$。所以，我们的单次操作是 $O(2^{\omega(i)})$ 的，$5 \times 10^5$ 下最大值为 $64$。

然后用非递归树上启发式合并加个快读就过了。

```cpp
#include <bits/stdc++.h>
#define mod 998244353
#define N 200010
#define int long long
#define V 500010
using namespace std;
int n;
int a[N];
int ans[N], sm[N];
int siz[N];
vector<int> E[N];
int fp[V];
vector<int> prm;
int mu[V];
vector<int> ft[V];
int son[N];
inline void euler()
{
	mu[1] = 1;
	for (int i = 2; i <= 5e5; i++)
	{
		if (!fp[i]) prm.push_back(i), mu[i] = -1;
		for (int p : prm)
		{
			if (i * p > 5e5) break;
			fp[i * p] = 1;
			if (i % p) mu[i * p] = -mu[i];
			else break;
		}
	}
	for (int i = 1; i <= 5e5; i++)
		if (mu[i])
			for (int j = i; j <= 5e5; j += i)
				ft[j].push_back(i);
}
void init(int u, int f)
{
	sm[u] = a[u], siz[u] = 1;
	for (int v : E[u]) if (v != f) init(v, u), sm[u] += sm[v], siz[u] += siz[v];
	if (siz[u] > siz[son[f]]) son[f] = u;
}
int dfn[N], ed[N], dfc, dfh[N];
bool fg[N];
void dfs(int u, int f)
{
	dfh[dfn[u] = ++dfc] = u;
	if (!son[u]) return (void)(ed[u] = dfc);
	dfs(son[u], u);
	for (int v : E[u]) if (v != son[u] && v != f) dfs(v, u), fg[v] = 1;
	ed[u] = dfc;
}
int res;
int sum[V];
inline void add(int p, int v)
{
	if (mu[p] == 1) res = (res + 2 * sum[p] * v + v * v) % mod;
	else res = (res - (2 * sum[p] * v + v * v) % mod + mod) % mod;
	sum[p] = (sum[p] + v) % mod;
}
inline void sub(int p, int v)
{
	sum[p] = (sum[p] - v + mod) % mod;
	if (mu[p] == 1) res = (res - (2 * sum[p] * v + v * v) % mod + mod) % mod;
	else res = (res + 2 * sum[p] * v + v * v) % mod;
}
inline void ins(int v) { for (int x : ft[v]) add(x, v); }
inline void del(int v) { for (int x : ft[v]) sub(x, v); }
void dfs2(int u, int f)
{
	ans[f] = (ans[f] - ans[u] + mod) % mod;
	for (int v : E[u]) if (v != f) dfs2(v, u);
	if (a[u] != 1) ans[u] = (ans[u] - a[u] * a[u] % mod + mod) % mod;
}
signed main()
{
	euler();
	ios::sync_with_stdio(0); cin.tie(0); cout.tie(0);
	cin >> n;
	for (int i = 1; i <= n; i++) cin >> a[i];
	static int u, v;
	for (int i = 1; i < n; i++) cin >> u >> v, E[u].push_back(v), E[v].push_back(u);
	init(1, 0); dfs(1, 0);
	for (int i = n; i; i--)
	{
		int u = dfh[i];
		ins(a[u]);
		if (son[u]) for (int j = ed[u]; j > ed[son[u]]; j--) ins(a[dfh[j]]);
		sm[u] %= mod;
		ans[u] = (sm[u] * sm[u] - res + mod) % mod;
		if (fg[u]) for (int j = dfn[u]; j <= ed[u]; j++) del(a[dfh[j]]);
	}
	dfs2(1, 0);
	for (int i = 1; i <= n; i++) cout << ans[i] * 499122177 % mod << '\n';
	return 0;
}
```
