### $O(n(n+q)\log^2 m)$

比较显然，考虑直接暴力计算两个位置的贡献，可以用二分套二分做到 $O(\log^2 m)$ 单次查询，由于 $m$ 很小，可能可以获得很多分。

### $O(n(n+q)\log m)$

其实这个很接近通过了（极限大概 $5s$）。考虑优化单次计算。设目前计算 $x,y$ 的贡献，设 $x,y$ 分别选了 $c_x,c_y$ 个，此时满足 $c_x+c_y=m$。设**排序之后**的前缀和是 $s_{x,i}$ 而答案就是：

$$
\min(s_{x,c_x}+s_{y,c_y})
$$

由于是排序后，因此 $s_i(x)$ 是凸的，上面那个类似于闵和的东西也是凸的，因此可以直接二分斜率做到 $O(\log n)$。

### $O(m(n+q)\log n)$

发现贡献只会有 $m$ 种，考虑对贡献位置 $p\le m$ 求所有答案为 $p$ 的贡献。发现斜率 $k_i$ 实际上是 $a_{x,i}-a_{y,m-i}$，也就是说 $a_{x,i}<a_{y,m-i}$ 的 $y$ 都会被计算，直接开 $m$ 棵树状数组离散化维护 $a_{x,i}$ 的贡献，拆贡献算算前缀和即可。

注意：

- 答案最大为 $5\times 10^{18}$，在二倍计算中会爆炸，要开 __int128。
- 离散化要排序后再加入，否则会错。

:::success[AC Code]
```cpp
#include <bits/stdc++.h>
#define ll long long
using namespace std;
const int N = 1e4 + 5 , K = (N << 1) - 1, M = 100 , L = 1.2e7 + 5 , V = 1e9;
int n , m , q , a[N][M];
ll sum[N];

struct Seg
{
	int idx = 0 , cnt[M][N << 1];
	ll tr[M][N << 1];
	void upd (int p , int x , int w)
	{
		while (x)
		{
			tr[p][x] += w;
			cnt[p][x] += (w < 0 ? -1 : 1);
			x -= x & -x;
		}
	}
	ll qry (int p , int x)
	{
		ll ans = 0;
		while (x <= K)
		{
			ans += tr[p][x];
			x += x & -x;
		}
		return ans;
	}
	int Count (int p , int x)
	{
		int ans = 0;
		while (x <= K)
		{
			ans += cnt[p][x];
			x += x & -x;
		}
		return ans;
	}
} Tr;
vector <int> S[M];
int POS (int j , int x)
{
	return lower_bound (S[j].begin () , S[j].end () , x) - S[j].begin () + 1;
}
inline ll calc (int x , int i)
{
	int j = m - i - 1;
	return 1ll * a[x][i] * Tr.Count (j , POS (j , a[x][i] + 1)) - Tr.qry (j , POS (j , a[x][i] + 1));
}
int pos[N] , b[N][M];
signed main ()
{
	ios::sync_with_stdio (0);
	cin.tie (0) , cout.tie (0);
	cin >> n >> m >> q;
	for (int i = 1;i <= n;i ++)
	{
		for (int j = 0;j < m;j ++)
			cin >> a[i][j];
		sort (a[i] , a[i] + m);
		for (int j = 0;j < m;j ++)
			sum[i] += a[i][j] , S[j].push_back (a[i][j]);
	}
	for (int i = 1;i <= q;i ++)
	{
		cin >> pos[i];
		for (int j = 0;j < m;j ++) cin >> b[i][j];
		sort (b[i] , b[i] + m);
		for (int j = 0;j < m;j ++) S[j].push_back (b[i][j]);
	}
	for (int j = 0;j < m;j ++) sort (S[j].begin () , S[j].end ());
	unsigned ll ans = 0;
	ll Sum = 0;
	for (int i = 1;i <= n;i ++) Sum += sum[i];
	for (int i = 1;i <= n;i ++)
		for (int j = 0;j < m;j ++)
			Tr.upd (j , POS (j , a[i][j]) , a[i][j]);
	for (int i = 1;i <= n;i ++)
	{
		Sum -= sum[i];
		for (int j = 0;j < m;j ++) Tr.upd (j , POS (j , a[i][j]) , -a[i][j]);
		for (int j = 0;j < m;j ++) ans += calc (i , j);
		for (int j = 0;j < m;j ++) Tr.upd (j , POS (j , a[i][j]) , a[i][j]);
		ans += Sum;
		Sum += sum[i];
	}
	cout << (ll)(ans / 2) << '\n';
	for (int k = 1;k <= q;k ++)
	{
		int i = pos[k];
		Sum -= sum[i];
		for (int j = 0;j < m;j ++) Tr.upd (j , POS (j , a[i][j]) , -a[i][j]);
		for (int j = 0;j < m;j ++) ans -= calc (i , j) << 1;
		ans -= Sum << 1;
		for (int j = 0;j < m;j ++) a[i][j] = b[k][j];
		sum[i] = 0;
		for (int j = 0;j < m;j ++)
			sum[i] += a[i][j];
		for (int j = 0;j < m;j ++) ans += calc (i , j) << 1;
		ans += Sum << 1;
		for (int j = 0;j < m;j ++) Tr.upd (j , POS (j , a[i][j]) , a[i][j]);
		Sum += sum[i];
		cout << (ll)(ans / 2) << '\n';
	}
	return 0;
}
```
:::
