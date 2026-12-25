前置知识：[Catalan 数](https://oi-wiki.org/math/combinatorics/catalan/)，启发式合并**的思想**。

### 解题思路
首先，我们会发现一个点能作为 `mid` 将进行分治，当且仅当 $[l,mid]$ 和 $(mid,r]$ 中 $P$ 值域不交，因为两边的遍历有优先级，所以一定会先遍历一边，把一边的值加入，所以两边值域不交。其次，我们会发现其实分治哪一边在选定断点后就是一定的，原因同上。

那么我们现在来考虑题目中的特殊性质：注意到左边的值域一定大于右边的值域，并且选择的断点其实是任意的。我们发现当前的区间的方案数为 $f_{l,r}=\sum\limits_{mid=l}^{r-1}{f_{l,mid}\times f_{mid+1,r}}$，注意到这个东西其实就是 Catalan 数，所以我们可以直接计数。

那么我们考虑推广到一般情况：发现对于每个断点，当前不选在下面也会选，因为因为递归下去值域仍然对应，也能作为断点。那么现在就可以将当前区间的答案写为 $C_m\times\prod\limits_{i=0}^{m-1}f_{p_i,p_{i+1}-1}$，其中 $m$ 为当前区间内断点的个数，$p$ 为断点集合，那么发现答案为所有遍历的区间的断点个数的 Catalan 数之积。如果直接暴力递归然后遍历每个断点之间的区间，复杂度最劣为 $\mathcal{O}(n^2)$。

考虑优化，感觉没有什么优化空间，但事实上是有的。

我们发现每次去对于每两个断点之间遍历是时间复杂度的瓶颈，因为这可能会让递归层数达到 $\mathcal{O}(n)$，考虑如何让递归层数尽量少。以下处理方式参考[这篇文章](https://www.luogu.com.cn/article/m2og0gdq)。

我们可以考虑每次从左右出发找一个较近的断点，直接递归下去，剩下的继续找。这样的复杂度为 $T(n)=T(n-i)+T(i)+\min(n-i,i)$，注意到每次剩余递归的区间至多是原区间一般，故复杂度正确。

### 具体实现
```cpp
#include <bits/stdc++.h>
using i64 = long long;
using ui64 = unsigned long long;
using namespace std;
const int N = 2e6 + 5, mod = 998244353;
int T = 1, n, a[N], mx[20][N], mn[20][N];
i64 cat[N], fac[N] = {1}, inv[N];
void Exgcd (int a, int b, int &x, int &y)
{
	if (! b)
		return x = 1, y = 0, void ();
	Exgcd (b, a % b, y, x);
	y -= a / b * x;
}
i64 C (int n, int m)
{
	if (! m)
		return 1;
	if (m > n || ! n)
		return 0;
	return fac[n] * inv[m] % mod * inv[n - m] % mod;
}
i64 Catalan (int x)
	{return ((C (2 * x, x) - C (2 * x, x + 1)) % mod + mod) % mod;}
void pre ()
{
	for (int i = 1; i <= n * 2; ++ i)
		fac[i] = 1ll * fac[i - 1] * i % mod;
	int x, y;
	Exgcd (fac[n * 2], mod, x, y);
	inv[n * 2] = (x % mod + mod) % mod;
	for (int i = n * 2 - 1; i >= 0; -- i)
		inv[i] = 1ll * inv[i + 1] * (i + 1) % mod;
	for (int j = 1; j <= n; ++ j)
		mn[0][j] = mx[0][j] = a[j];
	for (int i = 1, tmp = 2; tmp <= n; ++ i, tmp <<= 1)
		for (int j = 1; j + (1 << i) - 1 <= n; ++ j)
			mx[i][j] = max (mx[i - 1][j], mx[i - 1][j + (1 << i - 1)]),
			mn[i][j] = min (mn[i - 1][j], mn[i - 1][j + (1 << i - 1)]);
}
int Max (int l, int r)
{
	int f = log2 (r - l + 1);
	return max (mx[f][l], mx[f][r - (1 << f) + 1]);
}
int Min (int l, int r)
{
	int f = log2 (r - l + 1);
	return min (mn[f][l], mn[f][r - (1 << f) + 1]);
}
bool chk (int l, int p, int r)
	{return (a[l] < a[r] && Max (l, p) < Min (p + 1, r)) || (a[l] > a[r] && Min (l, p) > Max (p + 1, r));}
i64 calc (int l, int r)
{
	if (l == r)
		return 1;
	i64 res = 1;
	int cnt = 0;
	bool tag = (a[l] > a[r]);
	while ((a[l] < a[r]) ^ tag)
	{
		if (l == r)
			break;
		bool fl = 0;
		for (int i = 0; l + i < r - i; ++ i)
		{
			if (chk (l, l + i, r))
			{
				fl = 1;
				++ cnt;
				res = res * calc (l, l + i) % mod;
				l = l + i + 1;
				break;
			}
			else if (chk (l, r - i - 1, r))
			{
				++ cnt;
				fl = 1;
				res = res * calc (r - i, r) % mod;
				r = r - i - 1;
				break;
			}
		}
		if (! fl)
			return 0;
	}
	return res * calc (l, r) % mod * Catalan (cnt) % mod;
}
void solve ()
{
	cin >> n;
	for (int i = 1; i <= n; ++ i)
		cin >> a[i];
	pre ();
	cout << calc (1, n);
}
signed main ()
{
	ios::sync_with_stdio (0);
	cin.tie (0);
	while (T --)
		solve ();
	return 0;
}

```
