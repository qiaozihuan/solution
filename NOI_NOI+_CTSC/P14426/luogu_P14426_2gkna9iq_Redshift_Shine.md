最新的一道带 cdq 分治 tag 的题目，评价是顶级缝合题。

首先将所有点按横坐标升序排序。

接着分治，将范围内的点按横坐标值分为左部点和右部点，之后按纵坐标升序排序。按顺序枚举，在此顺序之下，任何被另一左部点偏序的左部点都无法与右部点结合做出任何贡献，同时位于目前右部点左侧的右部点将会阻碍其下的左部点与右部点结合产生贡献。

左部点使用单调栈维护即可，右部点在树状数组上维护即可。

显然可以先完成内部左右两侧的分治后直接将两侧的点归并排序。

时间复杂度 $O(n\log^2 n)$。

:::info[代码]

```c++
#include <algorithm>
#include <cstring>
#include <iostream>
using namespace std;
const int N = 2e5 + 10;
using ull = unsigned long long;
const ull msk = (1ull << 32) - 1;
ull n, x[N], y[N], xd[N], yd[N];
ull arr[N], buf[N], stk[N], idx, res;
using uin = unsigned int;
uin tr[N], vis[N], vidx;
void update(uin x, uin v)
{
	while (x <= n)
	{
		if (vis[x] != vidx)
			vis[x] = vidx, tr[x] = 0;
		tr[x] = max(tr[x], v);
		x += (x & -x);
	}
}
uin query(uin x)
{
	uin res = 0;
	while (x)
	{
		if (vis[x] == vidx)
			res = max(res, tr[x]);
		x -= (x & -x);
	}
	return res;
}
void solve(int l, int r)
{
	if (l == r)
		return;
	int mid = (l + r) >> 1;
	solve(l, mid);
	solve(mid + 1, r);
	merge(arr + l, arr + mid + 1, arr + mid + 1, arr + r + 1, buf);
	memcpy(arr + l, buf, (r - l + 1) << 3);
	idx = 0;
	vidx++;
	ull p = 0;
	for (int i = l; i <= r; i++)
	{
		if ((arr[i] & msk) <= mid)
		{
			while (idx and (arr[i] & msk) > (stk[idx] & msk))
				idx--;
			stk[++idx] = arr[i];
			continue;
		}
		p = query(arr[i] & msk);
		update(arr[i] & msk, arr[i] >> 32);
		p = lower_bound(stk + 1, stk + idx + 1, p << 32) - stk;
		res += idx - p + 1;
	}
}
int main()
{
	cin.tie(0);
	cout.tie(0);
	ios::sync_with_stdio(0);
	cin >> n;
	for (int i = 1; i <= n; i++)
		cin >> x[i] >> y[i];
	memcpy(xd + 1, x + 1, n << 3);
	memcpy(yd + 1, y + 1, n << 3);
	sort(xd + 1, xd + n + 1);
	sort(yd + 1, yd + n + 1);
	for (int i = 1; i <= n; i++)
		x[i] = lower_bound(xd + 1, xd + n + 1, x[i]) - xd;
	for (int i = 1; i <= n; i++)
		y[i] = lower_bound(yd + 1, yd + n + 1, y[i]) - yd;
	for (int i = 1; i <= n; i++)
		arr[i] = ((x[i] << 32) | y[i]);
	sort(arr + 1, arr + n + 1);
	for (int i = 1; i <= n; i++)
		arr[i] = (((arr[i] & msk) << 32) | (arr[i] >> 32));
	solve(1, n);
	cout << res << '\n';
}
```

:::
