### 解题思路
首先容易想到考虑枚举长度 $i$，一个位置 $j$ 合法，当且仅当 $k\in[j,j+i-1]$ 都有 $s_k=s_{k+i}$。

我们考虑转化这个东西，把它变成对于每个位置，维护是否有 $s_j\neq s_{j+i}$，那么就变成找是否有 $i$ 个连续的 $0$。这个东西，可以用 `std::bitset` 简单维护，对于连续的 $0$，我们直接手写 `bitset` 后使用 `__builtin_ctzll` 和 `__builtin_clzll` 计算前后缀 $0$ 统计即可。

一个可行的优化是当对于 $i$ 小于 `bitset` 字长时直接暴力即可。

### 具体实现

笔者封装了 `bitset` 并且没有使用优化，跑得很慢，代码仅为参考。

```cpp
#include <bits/stdc++.h>
#define tests
using i64 = long long;
using ui64 = unsigned long long;
const int N = 1e5 + 5;
int T = 1, n;
std::string s;

struct Bitset
{
	ui64 b[(N >> 6) + 10];
	Bitset ()
		{memset(b, 0, sizeof (b));}
	void Set (int pos, bool tmp)
	{
		int p = (pos >> 6);
		pos &= 63;
		if (tmp)
			b[p] |= (1ull << pos);
		else
			b[p] &= ~(1ull << pos);
	}
	bool Val (int pos) const
		{return ((b[pos >> 6] >> (pos & 63)) & 1);}
	Bitset operator | (const Bitset &a) const
	{
		Bitset res;
		int lim = ((n + 63) >> 6);
		for (int i = 0; i < lim; ++ i)
			res.b[i] = b[i] | a.b[i];
		return res;
	}
	Bitset operator & (const Bitset &a) const
	{
		Bitset res;
		int lim = ((n + 63) >> 6);
		for (int i = 0; i < lim; ++ i)
			res.b[i] = b[i] & a.b[i];
		return res;
	}
	Bitset operator ^ (const Bitset &a) const
	{
		Bitset res;
		int lim = ((n + 63) >> 6);
		for (int i = 0; i < lim; ++ i)
			res.b[i] = b[i] ^ a.b[i];
		return res;
	}
	Bitset operator << (int k) const
	{
		Bitset res;
		if (k >= n || k < 0)
			return res;
		int tt = (k >> 6), rem = (k & 63), lim = ((n + 63) >> 6);
		if (rem == 0)
			for (int i = 0; i < lim - tt; ++ i)
				res.b[i + tt] = b[i];
		else
		{
			for (int i = 0; i < lim - tt; ++ i)
			{
				res.b[i + tt] |= (b[i] << rem);
				if (i + tt + 1 < lim)
					res.b[i + tt + 1] |= (b[i] >> (64 - rem));
			}
		}
		int tail = (n & 63);
		if (tail)
			res.b[lim - 1] &= ((1ull << tail) - 1);
		return res;
	}
	Bitset operator >> (int k) const
	{
		Bitset res;
		if (k >= n || k < 0)
			return res;
		int tt = (k >> 6), rem = (k & 63), lim = ((n + 63) >> 6);
		if (rem == 0)
			for (int i = 0; i < lim - tt; ++ i)
				res.b[i] = b[i + tt];
		else
		{
			for (int i = 0; i < lim - tt; ++ i)
			{
				res.b[i] = (b[i + tt] >> rem);
				if (i + tt + 1 < lim)
					res.b[i] |= (b[i + tt + 1] << (64 - rem));
			}
		}
		return res;
	}
};
void solve ()
{
	Bitset p0, p1;
	std::cin >> n >> s;
	for (int i = 0; i < n; ++ i)
		p0.Set (i, (s[i] == '0')),
		p1.Set (i, (s[i] == '1'));
	for (int i = (n >> 1); i; -- i)
	{
		Bitset tmp = (((p0 >> i) & p1) | ((p1 >> i) & p0));
		int t = n - i, lim = ((t - 1) >> 6), len = 0;
		bool fl = false;
		for (int j = 0; j <= lim; ++ j)
		{
			ui64 val = tmp.b[j];
			if (j == lim && (t & 63))
				val |= (~0ull) << (t & 63);
			if (val)
			{
				int bg = __builtin_ctzll (val);
				if (len + bg >= i)
				{
					fl = true;
					break;
				}
				if (i < 64)
				{
					ui64 v = (val & (val - 1));
					int las = bg;
					while (v)
					{
						int pos = __builtin_ctzll (v);
						if (pos - las - 1 >= i)
						{
							fl = true;
							break;
						}
						las = pos;
						v &= (v - 1);
					}
					if (fl)
						break;
				}
				len = __builtin_clzll (val);
			}
			else
			{
				len += 64;
				if (len >= i)
				{
					fl = true;
					break;
				}
			}
		}
		if (fl)
			return std::cout << i << '\n', void ();
	}
	std::cout << "0\n";
}
signed main ()
{
	std::ios::sync_with_stdio (0);
	std::cin.tie (0);
	#ifdef tests
		std::cin >> T;
	#endif
	while (T --)
		solve ();
	return 0;
}
```
