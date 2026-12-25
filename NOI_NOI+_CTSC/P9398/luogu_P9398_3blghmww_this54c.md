口胡五分钟，调试三小时。

下位紫。

先思考原始答案，不会求原始答案一定不会 $c=0$ 的答案。

考虑这样一件事情。我们把子树按照有限制的节点分为若干个连通块。划分方式为断掉有限制节点和父亲节点的边。发现连通块之间的限制互不干扰。于是连通块内部的所有情况可以直接使用组合数计算。

不难发现查询二是简单的，去除所有有限制儿子节点的贡献，再重新算一下子树根连通块的贡献即可。

对于查询一，我们发现难点在于计算一个求和。设 $siz$ 为根连通块大小，$b$ 为跟连通块限制要放多少个黑点。

- 对于根连通块无限制的情况。

$$ \sum_{i=0}^{c} 2^{i+siz}=2^{siz} \sum_{i=0}^{c} 2^i = 2^{siz}(2^{c+1}-1)$$

- 对于根连通块有限制的情况。

$$ \sum_{i=0}^{c} C_{i+siz}^{b} $$

这种情况下比较难处理，但是我们结合组合数递推公式添一项。

$$ C_{siz}^{b+1} - C_{siz}^{b+1} + \sum_{i=0}^{c} C_{i+siz}^{b} $$

发现求和的第一项可以递推下一个。

$$ C_{siz}^{b+1} + C_{siz}^{b} - C_{siz}^{b+1} + \sum_{i=1}^{c} C_{i+siz}^{b} = C_{siz+1}^{b+1} - C_{siz}^{b+1} + \sum_{i=1}^{c} C_{i+siz}^{b} $$

然后你发现这样下去，第一个项可以一直匹配求和的第一个组合数，然后一直结合下去，最终式子如下。

$$ C_{siz+c+1}^{b+1}-C_{siz}^{b+1} $$

到这里一次询问的所有东西都可以线性预处理和 $O(1)$ 询问了。

小细节：阶乘，逆元，二的幂预处理都需要开两倍。

于是本题就做完了。

```cpp
#include <bits/stdc++.h>
#define int long long
#define mod 998244353
#define N 600010
#define mx 600005
using namespace std;
int n, m, q;
vector<int> nxt[N];
int res[N], ans, rs[N];
int pw[N], fac[N], inv[N];
int val[N];
int mul[N], siz[N], occ[N];
inline int C(int n, int m)
{
	if (n < 0 || m < 0 || n < m) return 0;
	return fac[n] * inv[m] % mod * inv[n - m] % mod;
}
inline int qp(int b, int p)
{
	int res = 1;
	for (; p; p >>= 1, b = b * b % mod)
		if (p & 1)
			res = res * b % mod;
	return res;
}
int sum[N], sm[N];
int sk[N];
int rv[N], pv[N];
void dfs(int u, int f)
{
	siz[u] = 1, mul[u] = 1, rv[u] = val[u], rs[u] = 1;
	for (int v : nxt[u])
		if (v != f)
			dfs(v, u), mul[u] = mul[u] * mul[v] % mod, siz[u] += siz[v], occ[u] += occ[v], rv[u] -= pv[v], pv[u] += pv[v];
	res[u] = mul[u];
	rs[f] = rs[f] * res[u] % mod;
	sk[u] = siz[u] - occ[u];
	if (~val[u])
	{
		mul[u] = mul[u] * C(sk[u], rv[u]) % mod;
		sum[f] += sk[u], occ[u] = siz[u];
		sm[f] += rv[u];
		pv[u] = val[u];
	}
}
signed main()
{
	cin >> n >> m;
	static int u, v;
	for (int i = 1; i < n; i++) cin >> u >> v, nxt[u].push_back(v), nxt[v].push_back(u);
	for (int i = 1; i <= n; i++) val[i] = -1;
	pw[0] = 1;
	for (int i = 1; i <= 600005; i++) pw[i] = pw[i - 1] * 2 % mod;
	fac[0] = 1;
	for (int i = 1; i <= 600005; i++) fac[i] = fac[i - 1] * i % mod;
	inv[600005] = qp(fac[600005], mod - 2);
	for (int i = 600005; i; i--) inv[i - 1] = inv[i] * i % mod;
	static int x, y;
	for (int i = 1; i <= m; i++) cin >> x >> y, val[x] = y;
	dfs(1, 0);
	cin >> q;
	static char op;
	for (int i = 1; i <= q; i++)
	{
		cin >> op >> x;
		int vl;
		if (op == 'Z') cin >> y, vl = res[x] * ((~val[x]) ? (C(sk[x] + y + 1, rv[x] + 1) - C(sk[x], rv[x] + 1) + mod) : (pw[sk[x]] * (pw[y + 1] - 1 + mod) % mod)) % mod * qp(y + 1, mod - 2) % mod;
		else vl = rs[x] * ((~val[x]) ? (C(sk[x] + sum[x], rv[x] + sm[x])) : (pw[sk[x] + sum[x]])) % mod;
		ans ^= vl * i;
	}
	cout << ans;
	return 0;
}
```
