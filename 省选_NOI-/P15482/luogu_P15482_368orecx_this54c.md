板子题。

首先枚举哪个颜色不能选。

发现固定了横坐标的左右端点后，纵坐标能选的最大值为区间该颜色的纵坐标的最小值（当然这个最小值也不能选）。

经典套路，从枚举左右端点换为枚举最小值位置。而贪心的想，枚举了最小值位置肯定左右端点扩展的越远越好，于是直接预处理出左右第一个小于当前位置的值。

剩下的部分就是离线二维数点，直接树状数组扫描线即可。

```cpp
#include <bits/stdc++.h>
#define N 200010
#define M N << 6
using namespace std;
int n, k;
int x[N], y[N], c;
int lxh[N], cnt;
vector<int> p[N];
int rot[N];
int ls[M], rs[M], sum[M], ct;
void modify(int& nw, int fm, int l, int r, int p)
{
	sum[nw = ++ct] = sum[fm] + 1;
	if (l == r) return;
	int mid = (l + r) >> 1;
	if (p <= mid) rs[nw] = rs[fm], modify(ls[nw], ls[fm], l, mid, p);
	else ls[nw] = ls[fm], modify(rs[nw], rs[fm], mid + 1, r, p);
}
int query(int nw, int l, int r, int pl, int pr)
{
	if (pl > pr || r < pl || pr < l) return 0;
	if (pl <= l && r <= pr) return sum[nw];
	int mid = (l + r) >> 1, res = 0;
	if (pl <= mid) res += query(ls[nw], l, mid, pl, pr);
	if (mid < pr) res += query(rs[nw], mid + 1, r, pl, pr);
	return res;
}
vector<int> cz[N];
int ans;
namespace Cart
{
	int n;
	int v[N], pos[N];
	int ls[N], rs[N];
	int stk[N], tp;
	void dfs(int nw, int l, int r)
	{
		if (!nw) return;
		ans = max(ans, query(rot[v[nw] - 1], 1, 1e9, l + 1, r - 1));
		dfs(ls[nw], l, pos[nw]);
		dfs(rs[nw], pos[nw], r);
	}
	inline void sol()
	{
		for (int i = 1; i <= n; i++) ls[i] = rs[i] = 0;
		pos[0] = -1;
		pos[n + 1] = 1e9 + 1;
		for (int i = 0; i <= n; i++) ans = max(ans, query(rot[cnt], 1, 1e9, pos[i] + 1, pos[i + 1] - 1));
		tp = 0;
		rs[0] = 0;
		for (int i = 1; i <= n; i++)
		{
			while (v[stk[tp]] > v[i]) tp--;
			ls[i] = rs[stk[tp]]; rs[stk[tp]] = i;
			stk[++tp] = i;
		}
		dfs(rs[0], 1, 1e9);
	}
}
int main()
{
	cin >> n >> k;
	for (int i = 1; i <= n; i++) cin >> x[i] >> y[i] >> c, p[c].push_back(i), lxh[i] = y[i];
	sort(lxh + 1, lxh + 1 + n); cnt = unique(lxh + 1, lxh + 1 + n) - lxh - 1;
	for (int i = 1; i <= n; i++) y[i] = lower_bound(lxh + 1, lxh + 1 + cnt, y[i]) - lxh, cz[y[i]].push_back(x[i]);
	for (int i = 1; i <= cnt; i++)
	{
		rot[i] = rot[i - 1];
		for (int v : cz[i]) modify(rot[i], rot[i], 1, 1e9, v);
	}
	for (int i = 1; i <= k; i++)
	{
		sort(p[i].begin(), p[i].end(), [](int a, int b)->bool {return x[a] < x[b]; });
		Cart::n = p[i].size();
		for (int j = 0; j < p[i].size(); j++)
			Cart::v[j + 1] = y[p[i][j]], Cart::pos[j + 1] = x[p[i][j]];
		Cart::sol();
	}
	cout << ans;
	return 0;
}
```
