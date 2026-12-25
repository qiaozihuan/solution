首先观察到题目中的 $L$ 很大，而这个东西的计数看着就不是很存在通项公式的亚子，注意到每一层可能的状态仅和上下相邻两层有关，故考虑矩阵快速幂优化 DP。

考虑状压每一层的状态，然后发现 $2^x$ 很大，搞一下就会发现合法的状态很少，仅有 $3571$ 种，然后再搞一下又发现合法状态中的本质不同（即经过旋转后的图形）的数量仅有 $211$ 种~~啊，这是毕业的味道~~，而 $211^3=9393931\approx9\times10^6$ 完全在可接受范围内了。

考虑矩阵仅存储压缩后的状态，转移时枚举当前层合法状态与下一层合法状态，然后就错了，原因是每个转移会多 $\times\text{与改状态同构的状态数量次}$，其实很好理解，就是原本 $A$ 转移到 $B$，现在所有和 $A$ 相似的 $C$ 都转移到了 $B$，而模数又是个质数，于是直接除掉。

然后就暴力矩阵快速幂就行了，时间复杂度 $\Theta\left(211^3\log{L}\right)$。

~~~cpp
#include <bits/stdc++.h>

using namespace std;

typedef long long i64;
typedef __int128 i128;

const int maxn = 3575; 
const int maxs = (1 << 17) + 5;
const int p = 998244353;

i64 l;

int n, tot, tag[maxs], hsh[maxs];

vector<int> sta, id;

struct matrix
{
	int m[215][215];
	matrix operator*(const matrix& rhs) const
	{
		matrix res;
		for (int i = 1; i <= tot; ++i)
		{
			for (int j = 1; j <= tot; ++j)
			{
				i128 now = 0;
				for (int k = 1; k <= tot; ++k)
					now += (i64)m[i][k] * rhs.m[k][j];
				res.m[i][j] = now % p;
			}
		}
		return res;
	}
} U, T;

int read()
{
	int res = 0, ch = getchar();
	for (; !isdigit(ch); ch = getchar())
		;
	for (; isdigit(ch); ch = getchar())
		res = (res << 3) + (res << 1) + (ch & 15);
	return res;
}

int qpow(int x, int y)
{
	int res = 1;
	while (y)
	{
		if (y & 1)
			res = (i64)res * x % p;
		x = (i64)x * x % p;
		y >>= 1; 
	}
	return res;
}

int main()
{
	scanf("%lld%d", &l, &n);
	for (int s = 0; s < 1 << n; ++s)
	{
		if ((s & 1) && (s & 1 << n - 1) || (s & s << 1))
			continue;
		sta.push_back(s);
		if (tag[s])
			id.push_back(tag[s]);
		else
		{
			id.push_back(++tot);
			for (int i = 0; i < n; ++i)
			{
				s = s >> 1 | (s & 1) * (1 << n - 1);
				tag[s] = tot; 
			}
		}
		++hsh[*id.rbegin()];
	}
	for (int i = 0; i < sta.size(); ++i)
	{
		int w = qpow(hsh[id[i]], p - 2);
		for (int j = 0; j < sta.size(); ++j)
		{
			if (sta[i] & sta[j])
				continue;
			T.m[id[i]][id[j]] = (T.m[id[i]][id[j]] + w) % p;
		}
	}
	U.m[1][1] = 1;
	while (l)
	{
		if (l & 1)
			U = U * T;
		T = T * T;
		l >>= 1;
	}
	int ans = 0;
	for (int i = 1; i <= tot; ++i)
		ans = (ans + U.m[1][i]) % p;
	printf("%d\n", ans);
	return 0;
}
~~~
