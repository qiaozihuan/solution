不难想到一个可能不优的做法：动态规划求出最大独立线段集合，取其中一条线段为剩下所有线段的替换即可。

接下来考虑到如果存在更优的做法，那么我们一定能给集合里的每一条线段都找到一个“同伴”，使得替换为同伴后与其他线段仍然不交。那么用贪心思想，如果一条线段找不到同伴，就把他在合法的情况下替换为它后面的一条线段，再试一试即可。

如果有线段实在没有找到同伴，或者会跟前后已选定的线段冲突，说明没有更优解了。

```cpp
#include <bits/stdc++.h>
using namespace std;
const int N = 500010;
int n;
struct node {int l, r, id;} s[N];
inline bool cmp(node x, node y) {return x.r < y.r;}
int f[N], p[N], rec[N];
int hve[N], tot; bool is[N];
int mate[N], ans[N][2];
inline bool pd(int n1, int n2, int n3, int n4)
{
	return (!(n2 <= n3 || n4 <= n1));
}
int main()
{
	#ifdef LOCAL
	freopen("P9925.in", "r", stdin);
	freopen("P9925.out", "w", stdout);
	#endif
	ios::sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	cin >> n;
	for(int i = 1; i <= n; ++i) cin >> s[i].l >> s[i].r, s[i].id = i;
	sort(s + 1, s + n + 1, cmp);
	for(int i = 1; i <= n; ++i)
	{
		f[i] = 1;
		int l = 1, r = i - 1, fin = 0;
		while(l <= r)
		{
			int mid = (l + r) >> 1;
			if(s[mid].r <= s[i].l) fin = mid, l = mid + 1;
			else r = mid - 1;
		}
		f[i] = f[p[fin]] + 1;
		rec[i] = p[fin];
		if(f[i] > f[p[i - 1]]) p[i] = i;
		else p[i] = p[i - 1];
	}
	tot = f[p[n]];
	int pos = p[n];
	while(pos)
	{
		hve[tot] = pos;
		is[pos] = true;
		--tot;
		pos = rec[pos];
	}
	tot = f[p[n]];
	for(int i = 1; i < tot; ++i)
		ans[i][0] = s[hve[i]].id, ans[i][1] = s[hve[tot]].id;
	hve[tot + 1] = n + 1;
	bool flag = true;
	for(int i = 1; i <= tot; ++i)
	{
		for(int j = hve[i] + 1; j < hve[i + 1]; ++j)
		{
			if(pd(s[mate[i - 1]].l, s[mate[i - 1]].r, s[hve[i]].l, s[hve[i]].r))
			{
				hve[i] = j;
				if(!pd(s[hve[i - 1]].l, s[hve[i - 1]].r, s[j - 1].l, s[j - 1].r))
					mate[i] = j - 1;
			}
		}
		if(pd(s[mate[i - 1]].l, s[mate[i - 1]].r, s[hve[i]].l, s[hve[i]].r))
			flag = false;
		if(mate[i]) continue;
		for(int j = hve[i] + 1; j < hve[i + 1]; ++j)
		{
			if(!pd(s[hve[i - 1]].l, s[hve[i - 1]].r, s[j].l, s[j].r))
			{
				mate[i] = j;
				break;
			}
		}
	}
	for(int i = 1; i <= tot; ++i)
	{
		if(hve[i] <= hve[i - 1]) flag = false;
		if(mate[i] == 0)
			flag = false;
		if(pd(s[hve[i]].l, s[hve[i]].r, s[hve[i + 1]].l, s[hve[i + 1]].r)) flag = false;
		if(pd(s[mate[i]].l, s[mate[i]].r, s[hve[i - 1]].l, s[hve[i - 1]].r))
			flag = false;
		if(pd(s[mate[i]].l, s[mate[i]].r, s[hve[i + 1]].l, s[hve[i + 1]].r))
			flag = false;
		if(!pd(s[mate[i]].l, s[mate[i]].r, s[hve[i]].l, s[hve[i]].r))
			flag = false;
	}

	if(flag)
	{
		cout << tot << '\n';
		for(int i = 1; i <= tot; ++i)
			cout << s[hve[i]].id << " " << s[mate[i]].id << '\n';
		return 0;
	}

	cout << tot - 1 << '\n';
	for(int i = 1; i < tot; ++i)
		cout << ans[i][0] << " " << ans[i][1] << '\n';
	return 0;
}
/*
g++ P9925.cpp -o P9925 -std=c++14 -Wall -DLOCAL
./P9925
*/
```
