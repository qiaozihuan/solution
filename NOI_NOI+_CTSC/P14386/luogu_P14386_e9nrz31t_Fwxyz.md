### 解题思路
考虑用 0 和 1 表示是否选取某个数，然后通过选出的数组合出 $x$，那么我们考虑将异或作为该运算。

如果已知每个位置的权值，得出答案是容易的，直接往线性基里面丢就可以了。但是对于一定的权值，我们并不能保证这个东西一定有解。于是我们考虑随机化，给每个位置随机赋权，感受一下这个东西应该正确率比较高。

还原时使用相同的种子即可。

注意判 $x=0$。

### 具体实现
```cpp
#include <bits/stdc++.h>
using i64 = long long;
using ui64 = unsigned long long;
const int N = 200;

i64 w[N];
bool vis[N];
extern "C" void Set(int pos, int bit);

i64 b[N];
std::bitset <200> v[N];
void Insert (i64 x, std::bitset <200> Set)
{
	for (int i = 62; i >= 0; -- i)
		if (x >> i & 1)
			if (b[i] == x)
				return;
			else if (! b[i])
				return b[i] = x, v[i] = Set, void ();
			else
				x ^= b[i],
				Set ^= v[i];
}
std::pair <bool, std::bitset <200> > Get (i64 x)
{
	std::bitset <200> res;
	res.reset ();
	for (int i = 62; i >= 0; -- i)
		if (x >> i & 1)
			if (b[i] == x)
				return {1, res ^ v[i]};
			else if (! b[i])
				return {0, res};
			else
				x ^= b[i],
				res ^= v[i];
	return {0, res};
}
extern "C" void Anna (int n, i64 x, int k, int p[]) {
  if (x == 0)
  {
    for (int i = 0; i < n; ++ i)
      Set (i, 0);
    return;
  }
	for (int i = 0; i < 65; ++ i)
		b[i] = 0,
		v[i].reset ();
	std::mt19937 rd (20111124);
	for (int i = 0; i < n; ++ i)
		w[i] = ((1ll * rd () * rd ()) & ((1ll << 63) - 1)),
		vis[i] = 0;
	for (int i = 0; i < k; ++ i)
		vis[p[i]] = 1;
	std::bitset <200> tmp;
	for (int i = 0; i < n; ++ i)
		if (! vis[i])
		{
			tmp.reset ();
			tmp[i] = 1;
			Insert (w[i], tmp);
			auto pr = Get (x);
			if (pr.first)
			{
				for (int j = 0; j < n; ++ j)
					Set (j, pr.second[j]);
				return;
			}
		}
}
extern "C" i64 Bruno (int n, int a[]) {
	i64 x = 0;
	std::mt19937 rd (20111124);
	for (int i = 0; i < n; ++ i)
	{
		w[i] = ((1ll * rd () * rd ()) & ((1ll << 63) - 1));
		if (a[i])
			x ^= w[i];
	}
	return x;
}
```
