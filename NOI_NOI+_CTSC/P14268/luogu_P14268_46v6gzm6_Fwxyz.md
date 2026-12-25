### 解题思路
考虑静态计算答案：钦定 $i$ 作为右端点考虑算正常的区间的个数，显然直接维护左边第一个为 0 的位置，即为 $pre_i$，那么答案为 $\sum\limits_{i=1}^n{i-pre_i}$，没有则为 0。

考虑动态维护这个东西。对于全都变成 0，其实并不会影响答案。同时发现，只需要维护对于每个 $i$ 最小的 $pre_i'$，曾今正常的答案就为 $\sum\limits_{i=1}^n{i-pre_i'}$。那么考虑对于全都变成 1 的怎么修改答案。显然我们可以将从 $l$ 开始的一段后缀的 $pre_i$ 更新为 $l$ 左边最靠右的 0 的位置（先不考虑怎么求这个位置 $pos$），那么可以将 $pre_i'=\min(pre_i',pre_i)$，具体地，我们直接维护 $pre_i'$，然后对于这一段的 $pre_i'=\min(pre_i',pos)$。

那么我们考虑怎么求 $pos$ 和可更新的区间右端点。注意到它们分别是 $l$ 左边最靠右的 0 的位置和 $r$ 右边最靠左的 0 的位置的前一个。这个东西显然具有可二分性，故直接用另一颗线段树维护区间赋值和线段树上二分这两个位置即可。

### 具体实现
```cpp
#include <bits/stdc++.h>
#define int long long
using i64 = long long;
using ui64 = unsigned long long;
using namespace std;
const int N = 3e5 + 5;
int T = 1, n, q;

#define ls (x << 1)
#define rs (x << 1 | 1)
int mx[N << 2], se[N << 2], cnt[N << 2], t[N << 2], tmx[N << 2];
i64 s[N << 2];
void addtag (int x, int l, int r, int d)
{
	s[x] += (r - l + 1 - cnt[x]) * d;
	if (se[x] > -1e18)
		se[x] += d;
	t[x] += d;
}
void addtmx (int x, int l, int r, int d)
{
	s[x] += cnt[x] * d;
	mx[x] += d;
	tmx[x] += d;
}
void pushup (int x)
{
	s[x] = s[ls] + s[rs];
	mx[x] = max (mx[ls], mx[rs]);
	cnt[x] = 0;
	if (mx[x] == mx[ls])
		cnt[x] += cnt[ls],
		se[x] = max (se[ls], mx[rs]);
	if (mx[x] == mx[rs])
		cnt[x] += cnt[rs],
		se[x] = max (se[rs], mx[ls]);
	if (mx[ls] == mx[rs])
		se[x] = max (se[ls], se[rs]);
}
void pushdown (int x, int l, int r)
{
	int mxx = max (mx[ls], mx[rs]), mid = l + r >> 1;
	if (mxx == mx[ls])
		addtmx (ls, l, mid, tmx[x]),
		addtag (ls, l, mid, t[x]);
	else
		addtmx (ls, l, mid, t[x]),
		addtag (ls, l, mid, t[x]);
	if (mxx == mx[rs])
		addtmx (rs, mid + 1, r, tmx[x]),
		addtag (rs, mid + 1, r, t[x]);
	else
		addtmx (rs, mid + 1, r, t[x]),
		addtag (rs, mid + 1, r, t[x]);
	t[x] = tmx[x] = 0;
}
void build (int x, int l, int r)
{
	if (l == r)
		return se[x] = -1e18, cnt[x] = 1, void ();
	int mid = l + r >> 1;
	build (ls, l, mid);
	build (rs, mid + 1, r);
}
void GetMin (int x, int l, int r, int L, int R, int d)
{
	if (mx[x] <= d)
		return;
	if (L <= l && r <= R && se[x] <= d)
		return addtmx (x, l, r, d - mx[x]);
	pushdown (x, l, r);
	int mid = l + r >> 1;
	if (L <= mid)
		GetMin (ls, l, mid, L, R, d);
	if (mid < R)
		GetMin (rs, mid + 1, r, L, R, d);
	pushup (x);
}
void modify (int x, int l, int r, int L, int R, int d)
{
	if (L <= l && r <= R)
		return addtag (x, l, r, d), addtmx (x, l, r, d);
	pushdown (x, l, r);
	int mid = l + r >> 1;
	if (L <= mid)
		modify (ls, l, mid, L, R, d);
	if (mid < R)
		modify (rs, mid + 1, r, L, R, d);
	pushup (x);
}
i64 query (int x, int l, int r, int L, int R)
{
	if (L <= l && r <= R)
		return s[x];
	pushdown (x, l, r);
	int mid = l + r >> 1;
	i64 res = 0;
	if (L <= mid)
		res += query (ls, l, mid, L, R);
	if (mid < R)
		res += query (rs, mid + 1, r, L, R);
	return res;
}

int c[N << 2], mn[N << 2];
bool fl[N << 2];
void Covtag (int x, int d)
{
	fl[x] = 1;
	c[x] = mn[x] = d;
}
void Pushup (int x)
	{mn[x] = min (mn[ls], mn[rs]);}
void Pushdown (int x)
{
	if (fl[x])
		Covtag (ls, c[x]),
		Covtag (rs, c[x]);
	fl[x] = 0;
}
void Cover (int x, int l, int r, int L, int R, int d)
{
	if (L <= l && r <= R)
		return Covtag (x, d);
	Pushdown (x);
	int mid = l + r >> 1;
	if (L <= mid)
		Cover (ls, l, mid, L, R, d);
	if (mid < R)
		Cover (rs, mid + 1, r, L, R, d);
	Pushup (x);
}
int Findr (int x, int l, int r, int L, int R)
{
	if (R < l || r < L || mn[x] == 1)
		return -1;
	if (l == r)
		return l;
	Pushdown (x);
	int mid = l + r >> 1, tmp = Findr (ls, l, mid, L, R);
	if (tmp == -1)
		return Findr (rs, mid + 1, r, L, R);
	return tmp;
}
int Findl (int x, int l, int r, int L, int R)
{
	if (R < l || r < L || mn[x] == 1)
		return -1;
	if (l == r)
		return l;
	Pushdown (x);
	int mid = l + r >> 1, tmp = Findl (rs, mid + 1, r, L, R);
	if (tmp == -1)
		return Findl (ls, l, mid, L, R);
	return tmp;
}

string ss;
void solve ()
{
	cin >> n >> q >> ss;
	for (int i = 1; i <= n; ++ i)
		Cover (1, 1, n, i, i, ss[i] - '0');
	build (1, 1, n);
	for (int i = 1; i <= n; ++ i)
	{
		if (ss[i] ^ '0')
		{
			int pos = Findr (1, 1, n, i, n);
			if (pos == -1)
				pos = n + 1;
			-- pos;
			modify (1, 1, n, i, pos, i - 1);
			i = pos;
		}
		else
			modify (1, 1, n, i, i, i);
	}
	cout << 1ll * n * (n + 1) / 2ll - s[1] << '\n';
	while (q --)
	{
		int l, r, c;
		cin >> l >> r >> c;
		if (c == 0)
			Cover (1, 1, n, l, r, 0);
		if (c == 1)
		{
			Cover (1, 1, n, l, r, 1);
			int posr = Findr (1, 1, n, r, n), posl = Findl (1, 1, n, 1, l);
			if (posr == -1)
				posr = n + 1;
			-- posr;
			if (posl == -1)
				++ posl;
			++ posl;
			GetMin (1, 1, n, posl, posr, posl - 1);
		}
		cout << 1ll * n * (n + 1) / 2ll - s[1] << '\n';
	}
}
signed main ()
{
	while (T --)
		solve ();
	return 0;
}
```
