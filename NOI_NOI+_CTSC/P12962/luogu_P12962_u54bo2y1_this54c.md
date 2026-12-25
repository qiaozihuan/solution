后缀数组。

先跑后缀数组出 height 数组。

考虑二分最长长度，发现长度 $len$ 合法当且仅当 A 的前 $p-len+1$ 个后缀和 B 的这个后缀的 LCP 长度的最大值不小于 $len$。

考虑如何得到最大值。LCP 长度等于 height 数组上的区间 min，因此对于一个 B 的后缀，可能成为最长 LCP 的 A 的后缀一定是后缀数组中前面或者后面距离这个后缀最近的。

于是我们直接二分 $len$ 后二分出最近的位置，然后就做完了。

时间复杂度 $O(n\log n+q\log^2n)$。

```cpp
#include <bits/stdc++.h>
#define N 200010
using namespace std;
int n, q;
int la, lb;
char s[N];
int x[N], y[N], t[N], sa[N], m, cnt, rk[N], ht[N], st[21][N], mn[21][N], lg[N];
char a[N], b[N];
inline void getsa()
{
	m = 127;
	for (int i = 1; i <= m; i++) t[i] = 0;
	for (int i = 1; i <= n; i++) t[x[i] = s[i]]++;
	for (int i = 1; i <= m; i++) t[i] += t[i - 1];
	for (int i = n; i; i--) sa[t[x[i]]--] = i;
	for (int k = 1; k <= n; k <<= 1)
	{
		cnt = 0;
		for (int i = n - k + 1; i <= n; i++) y[++cnt] = i;
		for (int i = 1; i <= n; i++) if (sa[i] > k) y[++cnt] = sa[i] - k;
		for (int i = 1; i <= m; i++) t[i] = 0;
		for (int i = 1; i <= n; i++) t[x[i]]++;
		for (int i = 1; i <= m; i++) t[i] += t[i - 1];
		for (int i = n; i; i--) sa[t[x[y[i]]]--] = y[i];
		for (int i = 1; i <= n; i++) y[i] = x[i];
		m = x[sa[1]] = 1;
		for (int i = 2; i <= n; i++)
			if (y[sa[i]] == y[sa[i - 1]] && y[sa[i] + k] == y[sa[i - 1] + k]) x[sa[i]] = m;
			else x[sa[i]] = ++m;
		if (n == m) return;
	}
}
inline void getht()
{
	for (int i = 1; i <= n; i++) rk[sa[i]] = i;
	for (int i = 1, k = 0; i <= n; i++)
	{
		if (rk[i] == 1) continue;
		if (k) k--;
		int j = sa[rk[i] - 1];
		while (i + k <= n && j + k <= n && s[i + k] == s[j + k]) k++;
		ht[rk[i]] = k;
	}
}
inline void getst()
{
	for (int i = 1; i <= n; i++) st[0][i] = ht[i];
	for (int i = 1; i <= lg[n]; i++)
		for (int j = 1; j + (1 << i) - 1 <= n; j++)
			st[i][j] = min(st[i - 1][j], st[i - 1][j + (1 << i - 1)]), mn[i][j] = min(mn[i - 1][j], mn[i - 1][j + (1 << i - 1)]);
}
inline int lcp(int x, int y)
{
	if (x == y) return 1e9;
	if (x > y) swap(x, y);
	int k = lg[y - x++];
	return min(st[k][x], st[k][y - (1 << k) + 1]);
}
inline int mnp(int l, int r)
{
	int k = lg[r - l + 1];
	return min(mn[k][l], mn[k][r - (1 << k) + 1]);
}
inline int bs1(int p, int v)
{
	int l = 1, r = p - 1, res = 0;
	while (l <= r)
	{
		int mid = (l + r) >> 1;
		if (mnp(mid, p) <= v) res = mid, l = mid + 1;
		else r = mid - 1;
	}
	return res;
}
inline int bs2(int p, int v)
{
	int l = p + 1, r = n, res = 0;
	while (l <= r)
	{
		int mid = (l + r) >> 1;
		if (mnp(p, mid) <= v) res = mid, r = mid - 1;
		else l = mid + 1;
	}
	return res;
}
inline bool chk(int len, int x, int y)
{
	y = rk[y + la + 1];
	x -= len - 1;
	int l = bs1(y, x);
	int r = bs2(y, x);
	if (l != 0 && lcp(l, y) >= len) return 1;
	if (r != 0 && lcp(y, r) >= len) return 1;
	return 0;
}
inline void Main(int t)
{
	cin >> a + 1 >> b + 1;
	la = strlen(a + 1), lb = strlen(b + 1);
	n = la + 1 + lb;
	for (int i = 1; i <= la; i++) s[i] = a[i];
	s[la + 1] = '{';
	for (int i = 1; i <= lb; i++) s[la + 1 + i] = b[i];
	getsa(); getht();
	for (int i = 1; i <= n; i++) mn[0][i] = 1e9;
	for (int i = 1; i <= la; i++) mn[0][rk[i]] = i;
	getst();
	static int x, y;
	cin >> q;
	printf("Case #%d: ", t);
	while (q--)
	{
		cin >> x >> y, y = lb - y + 1;
		int l = 1, r = la, mid, res = 0;
		while (l <= r)
		{
			mid = (l + r) >> 1;
			if (chk(mid, x, y)) res = mid, l = mid + 1;
			else r = mid - 1;
		}
		cout << res << ' ';
	}
	cout << '\n';
}
int main()
{
	lg[0] = -1;
	for (int i = 1; i <= 2e5 + 1; i++) lg[i] = lg[i >> 1] + 1;
	int t;
	cin >> t;
	for (int i = 1; i <= t; i++) Main(i);
	return 0;
}
```
