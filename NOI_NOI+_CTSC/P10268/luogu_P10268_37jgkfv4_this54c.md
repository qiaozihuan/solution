并不需要神秘的时间戳并查集。

发现加边是好做的，其他的操作都不好直接维护。看到 $n=10^5$ 直接考虑回滚莫队。介绍一下回滚莫队，还是分块，每次查询的时候若左右端点都在块内直接暴力，然后把左端点所在块内部相同的询问放一起，枚举每个块并扫描线右端点，查询时存下当前状态，并暴力加入右端点，查询结束后回溯状态。

然而本题实际上并不需要可回溯并查集或者时间戳并查集。只需要对于左端点询问的时候，使用另一个并查集，那么清空和预处理的时间复杂度都是单根号的。

到这里使用路径压缩与按秩合并的并查集已经可以做到 $O(n\sqrt n \alpha(n))$ 了。

实际实现时构造数据卡掉路径压缩但不按秩合并的数据非常困难，所以实现时加入了按秩合并反而增大常数，跑的更慢了。

```cpp
#include <bits/stdc++.h>
#define N 200010
#define int long long
#define mod 1000000007
using namespace std;
int n, m, q, iv, k;
int a[N];
inline int qp(int b, int p)
{
	int res = 1;
	for (; p; p >>= 1, b = b * b % mod)
		if (p & 1)
			res = res * b % mod;
	return res;
}
int bl[N];
pair<int, int> lnk[N];
int ans[N];
vector<tuple<int, int, int>> qry[N];
namespace U2
{
	int f[N], sum[N], siz[N], res;
	inline int ff(int x) { return f[x] == x ? x : (f[x] = ff(f[x])); }
	inline void merg(int u, int v)
	{
		u = ff(u), v = ff(v);
		if (u == v) return;
		if (siz[u] < siz[v]) swap(u, v);
		res = (res + sum[u] * sum[v]) % mod;
		f[v] = u, sum[u] = (sum[u] + sum[v]) % mod, siz[u] += siz[v];
	}
}
namespace U1
{
	int f[N], sum[N], siz[N], res;
	inline int ff(int x) { return f[x] == x ? x : (f[x] = ff(f[x])); }
	inline void merg(int u, int v)
	{
		if (!f[u]) f[u] = u, sum[u] = U2::sum[u], siz[u] = 1;
		else u = ff(u);
		if (!f[v]) f[v] = v, sum[v] = U2::sum[v], siz[v] = 1;
		else v = ff(v);
		if (u == v) return;
		if (siz[u] < siz[v]) swap(u, v);
		res = (res + sum[u] * sum[v]) % mod;
		f[v] = u, sum[u] = (sum[u] + sum[v]) % mod, siz[u] += siz[v];
	}
}
signed main()
{
	cin >> n >> m >> q;
	for (int i = 1; i <= n; i++) cin >> a[i], U2::sum[i] = a[i];
	iv = qp((n * (n - 1) / 2) % mod, mod - 2);
	for (int i = 1; i <= m; i++) cin >> lnk[i].first >> lnk[i].second;
	k = sqrt(m);
	for (int i = 1; i <= m; i++) bl[i] = (i - 1) / k + 1;
	static int l, r;
	for (int i = 1; i <= q; i++)
	{
		cin >> l >> r;
		if (bl[l] == bl[r])
		{
			U1::res = 0;
			for (int i = l; i <= r; i++) U1::merg(lnk[i].first, lnk[i].second);
			ans[i] = U1::res;
			for (int i = l; i <= r; i++) U1::f[lnk[i].first] = U1::f[lnk[i].second] = 0;
		}
		else qry[bl[l]].emplace_back(r, l, i);
	}
	for (int j = 1; j <= bl[m]; j++)
	{
		U2::res = 0;
		for (int i = 1; i <= n; i++) U2::f[i] = i, U2::sum[i] = a[i], U2::siz[i] = 1;
		sort(qry[j].begin(), qry[j].end());
		for (int i = j * k + 1, p = 0; i <= m; i++)
		{
			U2::merg(lnk[i].first, lnk[i].second);
			while (p < qry[j].size() && get<0>(qry[j][p]) == i)
			{
				auto [r, l, ps] = qry[j][p];
				U1::res = 0;
				for (int i = l; i <= j * k; i++) U1::merg(U2::ff(lnk[i].first), U2::ff(lnk[i].second));
				ans[ps] = (U1::res + U2::res) % mod;
				for (int i = l; i <= j * k; i++) U1::f[U2::ff(lnk[i].first)] = U1::f[U2::ff(lnk[i].second)] = 0;
				p++;
			}
		}
	}
	for (int i = 1; i <= q; i++) cout << ans[i] * iv % mod << '\n';
	return 0;
}
```
