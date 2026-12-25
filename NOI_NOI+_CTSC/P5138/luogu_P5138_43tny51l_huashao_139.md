引理：对于斐波那契数列第 $n + m$ 项，有定理 $\mathrm{Fib}_{n + m} = \mathrm{Fib}_{n + 1} \mathrm{Fib}_{m} + \mathrm{Fib}_{n}\mathrm{Fib}_{m - 1}$。

:::info[证明]

使用归纳法。

当 $m = 1$ 时，$\mathrm{Fib}_{n + 1} = \mathrm{Fib}_{n + 1} \mathrm{Fib}_{1} + \mathrm{Fib}_{n}\mathrm{Fib}_{0} = \mathrm{Fib}_{n + 1}$ 成立。

当 $m = 2$ 时，$\mathrm{Fib}_{n + 2} = \mathrm{Fib}_{n + 1} \mathrm{Fib}_{2} + \mathrm{Fib}_{n}\mathrm{Fib}_{1} = \mathrm{Fib}_{n + 1} + \mathrm{Fib}_{n} = \mathrm{Fib}_{n + 2}$ 成立。

---

假设 $m = k$，$m = k - 1$ 时成立，有：

$$
\begin{aligned}
\mathrm{Fib}_{n + k + 1} &= \mathrm{Fib}_{n + k} + \mathrm{Fib}_{n + k - 1} \\
&= \mathrm{Fib}_{n + 1} \mathrm{Fib}_{k} + \mathrm{Fib}_{n}\mathrm{Fib}_{k - 1} + \mathrm{Fib}_{n + 1} \mathrm{Fib}_{k - 1} + \mathrm{Fib}_{n}\mathrm{Fib}_{k - 2} \\
&= \mathrm{Fib}_{n + 1} (\mathrm{Fib}_{k} + \mathrm{Fib}_{k - 1}) + \mathrm{Fib}_{n} (\mathrm{Fib}_{k - 1} + \mathrm{Fib}_{k - 2}) \\
&= \mathrm{Fib}_{n + 1} \mathrm{Fib}_{k + 1} + \mathrm{Fib}_{n} \mathrm{Fib}_{k} \\
\end{aligned}
$$

成立。

因此 $\forall_{n \in\mathbb Z, m \in \mathbb N^+}, \mathrm{Fib}_{n + m} = \mathrm{Fib}_{n + 1} \mathrm{Fib}_{m} + \mathrm{Fib}_{n}\mathrm{Fib}_{m - 1}$。

可以进一步拓展到 $n, m \in\mathbb Z$ 的情况，这里就省略了。

:::

观察题目柿子：$\mathrm{Fib}_{D + k}$，发现：

$$
\begin{aligned}
\mathrm{Fib}_{D + k} &= \mathrm{Fib}_{\mathrm{dep}_u - \mathrm{dep}_x + k} \\
&= \mathrm{Fib}_{\mathrm{dep}_u + 1} \mathrm{Fib}_{k - \mathrm{dep}_x} + \mathrm{Fib}_{\mathrm{dep}_u}\mathrm{Fib}_{k - \mathrm{dep}_x - 1}
\end{aligned}
$$

又可以发现 $\mathrm{Fib}_{\mathrm{dep}_u + 1}$，$\mathrm{Fib}_{\mathrm{dep}_u}$ 为定值，可以用线段树打标记进行修改。  
具体的修改操作是对线段树的每一个节点预处理 $\sum \mathrm{Fib}_{\mathrm{dep}_u + 1}$，$\sum \mathrm{Fib}_{\mathrm{dep}_u}$ 的值，每次下传懒标记处理时乘上预处理的 $\sum \mathrm{Fib}_{\mathrm{dep}_u + 1}$，$\sum \mathrm{Fib}_{\mathrm{dep}_u}$。

---

注意到 $k \le 10^{18}$，不能暴力算，可以使用[矩阵快速幂](https://www.luogu.com.cn/problem/P1962)。  
再次注意到 $k - \mathrm{dep}_x - 1$ 可能小于 $0$，所以要处理[下标负数](https://www.luogu.com.cn/discuss/1360863)的情况。

:::info[丑陋的实现]

```cpp
#include <bits/stdc++.h>

using namespace std;

#define int long long

const int M = 5, mod = (int) 1e9 + 7;

inline int qpow (int a, int b)
{
	int res = 1;
	for (; b; (a *= a) %= mod, b >>= 1)
		if (b & 1)
			(res *= a) %= mod;
	return res;
}
struct matrix
{
	int h, w, a[M][M];
	inline void print ()
	{
		for (int i = 1; i <= h; i++, puts(""))
			for (int j = 1; j <= w; j++)
				printf("%lld ", a[i][j]);
	}
	inline friend matrix operator * (const matrix &a, const matrix &b)
	{
		matrix c; memset(c.a, 0, sizeof c.a); c.h = a.h, c.w = b.w;
		for (int i = 1; i <= c.h; i++)
			for (int j = 1; j <= c.w; j++)
				for (int k = 1; k <= a.w; k++)
					(c.a[i][j] += a.a[i][k] * b.a[k][j] % mod) %= mod;
		return c;
	}
	inline friend matrix qpow (matrix a, int b)
	{
		matrix res = a; --b;
		for (; b; a = a * a, b >>= 1)
			if (b & 1)
				res = res * a;
		return res;
	}
};
matrix base = { 2, 2, { {}, {0, 1, 1}, {0, 1} } };
inline int Fib (const int &n)
{
	if (n < 0) return qpow(mod - 1, - n + 1) * Fib(-n) % mod;
	if (n == 0) return 0;
	if (n <= 2) return 1;
	
	matrix ans = { 1, 2, { {}, {0, 1, 1} } };
	ans = ans * qpow(base, n - 2);
	return ans.a[1][1];
}

const int N = 100010;

vector <int> edge[N];

int fa[N], siz[N], son[N], dep[N];
inline void dfs1 (const int &u, const int &pa)
{
	fa[u] = pa, dep[u] = dep[pa] + 1, siz[u] = 1;
	for (auto v : edge[u])
	{
		if (v == pa) continue;
		dfs1(v, u);
		siz[u] += siz[v];
		if (siz[son[u]] < siz[v]) son[u] = v;
	}
}
int top[N], dfn[N], rnk[N], idx;
inline void dfs2 (const int &u, const int &t)
{
	top[u] = t, dfn[u] = ++idx, rnk[idx] = u;
	if (son[u]) dfs2(son[u], t);
	for (auto v : edge[u])
		if (v != fa[u] && v != son[u])
			dfs2(v, v);
}

#define ls ((u) << 1)
#define rs ((u) << 1 | 1)

struct Sgt
{
	int l, r, w, tag1, w1, tag2, w2;
	inline void push_tag1 (const int _tag1) { (tag1 += _tag1) %= mod, (w += w1 * _tag1) %= mod; }
	inline void push_tag2 (const int _tag2) { (tag2 += _tag2) %= mod, (w += w2 * _tag2) %= mod; }
} sgt[4 * N];
inline void push_up (const int &u) { sgt[u].w = (sgt[ls].w + sgt[rs].w) % mod; }
inline void push_down (const int &u)
{
	if (sgt[u].tag1) { sgt[ls].push_tag1(sgt[u].tag1), sgt[rs].push_tag1(sgt[u].tag1), sgt[u].tag1 = 0; }
	if (sgt[u].tag2) { sgt[ls].push_tag2(sgt[u].tag2), sgt[rs].push_tag2(sgt[u].tag2), sgt[u].tag2 = 0; }
}
inline void build (const int &u, const int &l, const int &r)
{
	sgt[u] = (Sgt) { l, r, 0, 0, Fib(dep[rnk[l]] + 1), 0, Fib(dep[rnk[l]]) };
	if (l == r) return ;
	int mid = l + r >> 1;
	build(ls, l, mid); build(rs, mid + 1, r);
	sgt[u].w1 = (sgt[ls].w1 + sgt[rs].w1) % mod;
	sgt[u].w2 = (sgt[ls].w2 + sgt[rs].w2) % mod;
	push_up(u);
}
inline void drange (const int &u, const int &l, const int &r, const int &tag1, const int &tag2)
{
	if (l <= sgt[u].l && sgt[u].r <= r) { sgt[u].push_tag1(tag1); sgt[u].push_tag2(tag2); return ; }
	push_down(u);
	int mid = sgt[u].l + sgt[u].r >> 1;
	if (l <= mid) drange(ls, l, r, tag1, tag2);
	if (r > mid)  drange(rs, l, r, tag1, tag2);
	push_up(u);
}
inline int qrange (const int &u, const int &l, const int &r)
{
	if (l <= sgt[u].l && sgt[u].r <= r) return sgt[u].w % mod;
	push_down(u);
	int mid = sgt[u].l + sgt[u].r >> 1, ans = 0;
	if (l <= mid) ans += qrange(ls, l, r);
	if (r > mid)  ans += qrange(rs, l, r);
	return ans % mod;
}

#undef ls
#undef rs

inline int qroad (int u, int v)
{
	int ans = 0;
	while (top[u] != top[v])
	{
		if (dep[top[u]] < dep[top[v]]) swap(u, v);
		ans += qrange(1, dfn[top[u]], dfn[u]);
		u = fa[top[u]];
	}
	if (dep[u] < dep[v]) swap(u, v);
	ans += qrange(1, dfn[v], dfn[u]);
	return ans % mod;
}
inline void dtree (const int &u, const int &w) { drange(1, dfn[u], dfn[u] + siz[u] - 1, Fib(w - dep[u]), Fib(w - dep[u] - 1)); }

int n, m;
signed main ()
{
	scanf("%lld %lld", &n, &m);
	for (int i = 1; i < n; i++)
	{
		int u, v;
		scanf("%lld %lld", &u, &v);
		edge[u].push_back(v); edge[v].push_back(u);
	}
	dfs1(1, 0); dfs2(1, 1); build(1, 1, n);
	
	while (m--)
	{
		char c; int x, y;
		scanf(" %c %lld %lld", &c, &x, &y);
		if (c == 'Q') printf("%lld\n", qroad(x, y));
		else dtree(x, y);
	}
	return 0;
}
```

:::
