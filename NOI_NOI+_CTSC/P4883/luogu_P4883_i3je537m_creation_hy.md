经典套路，翻转区间容易想到平衡树，修改看上去比较麻烦，但是容易发现异或每位是独立运算的（没有进位），所以可以维护子树内有多少个节点第 $i$ 位为 $1$，然后修改的时候对于每个 $d$ 为 $1$ 的位做翻转，即 `cnt[i]=tot_size-cnt[i]`。

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N = 2e5 + 5;
int n, m, L[N], R[N], sz[N], pri[N], tot;
int val[N], rev[N], tag[N], cnt[N][21], rt;
mt19937 rnd(19260817);
inline int insert(int x)
{
	sz[++tot] = 1, val[tot] = x, pri[tot] = rnd();
	for (int i = 0; i <= 20; i++)
		cnt[tot][i] = x >> i & 1;
	return tot;
}
inline void push_up(int x)
{
	sz[x] = sz[L[x]] + sz[R[x]] + 1;
	for (int i = 0; i <= 20; i++)
		cnt[x][i] = cnt[L[x]][i] + cnt[R[x]][i] + (val[x] >> i & 1);
}
inline void Rev(int x) { rev[x] ^= 1, swap(L[x], R[x]); }
inline void Xor(int x, int k)
{
	tag[x] ^= k, val[x] ^= k;
	for (int i = 0; i <= 20; i++)
		if (k >> i & 1)
			cnt[x][i] = sz[x] - cnt[x][i];
}
inline void push_down(int x)
{
	if (rev[x])
		Rev(L[x]), Rev(R[x]), rev[x] = 0;
	if (tag[x])
		Xor(L[x], tag[x]), Xor(R[x], tag[x]), tag[x] = 0;
}
inline int merge(int x, int y)
{
	if (!x || !y)
		return x + y;
	if (pri[x] < pri[y])
	{
		push_down(x);
		R[x] = merge(R[x], y);
		push_up(x);
		return x;
	}
	else
	{
		push_down(y);
		L[y] = merge(x, L[y]);
		push_up(y);
		return y;
	}
}
inline void split(int p, int k, int &x, int &y)
{
	if (!p)
	{
		x = y = 0;
		return;
	}
	push_down(p);
	if (sz[L[p]] >= k)
		y = p, split(L[y], k, x, L[y]);
	else
		x = p, split(R[x], k - sz[L[p]] - 1, R[x], y);
	push_up(p);
}
int main()
{
	ios::sync_with_stdio(false);
	cin.tie(nullptr);
	cin >> n >> m;
	for (int i = 1, x; i <= n; i++)
		cin >> x, rt = merge(rt, insert(x));
	while (m--)
	{
		int op, l, r, k, x, y, z;
		cin >> op >> l >> r;
		split(rt, r, y, z), split(y, l - 1, x, y);
		if (op == 1)
			Rev(y);
		else if (op == 2)
			cin >> k, Xor(y, k);
		else
		{
			ll res = 0;
			for (int i = 0; i <= 20; i++)
				res += (ll)cnt[y][i] << i;
			cout << res << '\n';
		}
		rt = merge(x, merge(y, z));
	}
	return 0;
}
```
