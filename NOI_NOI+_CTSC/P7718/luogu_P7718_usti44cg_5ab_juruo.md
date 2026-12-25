给一种 $O(2^nn^2)$ 的做法。

首先还是将数组差分，然后把一次操作视为连一条边，算上 $0,n$ 两个点，整个图就是一个森林，且 $0,n$ 不在一个连通块内。此时给定树结构的话，可以唯一推出每条边的边权。

最小化边数等价于最大化连通块数。先不考虑所有与 $0,n$ 有连边的连通块，则在其余的连通块中，点权和均为 $0$。设 $f_{S,c}$ 为，当前选了的点的集合为 $S$，最后一个集合的大小为 $c$ 时，最大的连通块数及方案数。转移时枚举下一个点，同时若当前 $S$ 的和为 $0$，则将 $c$ 置零，连通块数加一，方案数乘上 $c^{c-2}/c!$（一个大小为 $c$ 的集合会被枚举 $c!$ 次）。

统计答案时，枚举与 $0,n$ 有连边的点集 $S$，假装 $0,n$ 在一个连通块，则这一部分的连边方案数为 $2(|S|+2)^{|S|-1}$。若最大能产生 $k$ 个和为 $0$ 的连通块，则还要给答案除掉 $k!$。

最后还要乘上操作次数的阶乘，因为操作顺序不一样是两种方案。

```cpp
using ll = long long;
const int max_n = 18, max_s = 1 << max_n, mod = 1e9 + 7;

struct info
{
	int mx, cnt;
	info(int _x = -1, int _y = -1) : mx(_x), cnt(_y) { }
	void add(const info& ox)
	{
		if (ox.mx > mx)
			*this = ox;
		else if (ox.mx == mx)
			cnt = (cnt + ox.cnt) % mod;
	}
	info ext(int x) {
		return { mx, int(1ll * cnt * x % mod) };
	}
};

int a[max_n], fac[max_n], ifac[max_n];
ll sm[max_s];
info f[max_s / 2][max_n], g[max_s];

ll qpow(ll bs, ll ix)
{
	ll cur = 1, mul = bs, ret = 1;
	while (cur <= ix)
	{
		if (cur & ix)
			ret = (ret * mul) % mod;
		mul = (mul * mul) % mod;
		cur <<= 1;
	}
	
	return ret;
}

signed main()
{
	ios_base::sync_with_stdio(false);
	cin.tie(nullptr);
	
	int n;
	
	cin >> n;
	for (int i = 0; i < n; i++)
		cin >> a[i];
	for (int i = 1; i < n; i++)
		a[i - 1] = a[i] - a[i - 1];
	n--;
	
	int lim = 1 << n;
	for (int i = 1; i < lim; i++)
	{
		int x = __lg(i);
		sm[i] = sm[i ^ (1 << x)] + a[x];
	}
	
	fac[0] = 1;
	for (int i = 0; i < n; i++)
		fac[i + 1] = 1ll * fac[i] * (i + 1) % mod;
	ifac[n] = qpow(fac[n], mod - 2);
	for (int i = n; i > 0; i--)
		ifac[i - 1] = 1ll * ifac[i] * i % mod;
	
	for (int i = 0; i < n; i++)
		f[1 << i][1] = { 0, 1 };
	g[0] = { 0, 1 };
	for (int i = 1; i < lim; i++)
	{
		if (sm[i] == 0)
		{
			for (int k = 1; k <= n; k++)
				g[i].add(f[i][k].ext(1ll * qpow(k, k - 2) * ifac[k] % mod));
			g[i].mx++;
			for (int x = 0; x < n; x++)
				if ((((lim - 1) ^ i) >> x) & 1)
					f[i | (1 << x)][1].add(g[i]);
		}
		for (int c = __builtin_popcount(i); c > 0; c--)
			for (int k = 0; k < n; k++) if (!((i >> k) & 1))
				f[i | (1 << k)][c + 1].add(f[i][c]);
	}
	
	info ans = { -1, 0 };
	for (int i = 0; i < lim; i++)
	{
		info t = g[i];
		int x = __builtin_popcount((lim - 1) ^ i);
		t.cnt = 1ll * t.cnt * (x ? 2 * qpow(x + 2, x - 1) : 1) % mod;
		ans.add(t);
	}
	cout << n - ans.mx << "\n" << 1ll * ans.cnt * fac[n - ans.mx] % mod * ifac[ans.mx] % mod << "\n";
	
	return 0;
}
```
