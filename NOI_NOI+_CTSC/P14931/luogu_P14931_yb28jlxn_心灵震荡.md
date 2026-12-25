注意到关键性质：除了最后一段以外，每段的末尾都会是最大值。即除最后一段以外，相当于选择了 $(k-1)$ 个最大的值，将它们的平方相加。

先把序列按值降序排序。枚举 $i$，表示只考虑前 $i$ 个最大值的贡献，它只会对 $i$ 段或 $i+1$ 段的情况有贡献，把答案取 $\operatorname{max}$ 即可。

```cpp
#include <bits/stdc++.h>
using namespace std;

#define int long long
const int N = 5e5 + 5;

int n, q, a[N], k, suf[N], p[N], ans[N];

inline void cmax(int &x, int y)
{
	x = max(x, y);
}

inline bool cmp(int x, int y)
{
	return a[x] > a[y];
}

void solve()
{
	cin >> n >> q;
	for(int i = 1; i <= n; i++)
		cin >> a[i], p[i] = i, ans[i] = 0;
	suf[n + 1] = 0;
	for(int i = n; i >= 1; i--)
		suf[i] = max(suf[i + 1], a[i]);
	sort(p + 1, p + n + 1, cmp);
	int fi = 0, fa = 0, sum = 0;
	for(int i = 1; i <= n; i++)
	{
		sum += a[p[i]] * a[p[i]];
		if(p[i] > fi) fi = p[i], fa = a[p[i]];
		cmax(ans[i], sum - fa * fa + fa * a[n]);
		if(i < n) cmax(ans[i + 1], sum + suf[fi + 1] * a[n]);
	}
	while(q--) cin >> k, cout << ans[k] << ' ';
	cout << '\n';
	return;
}

signed main()
{
	ios :: sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	int t; cin >> t;
	while(t--) solve();
	return 0;
}
```
