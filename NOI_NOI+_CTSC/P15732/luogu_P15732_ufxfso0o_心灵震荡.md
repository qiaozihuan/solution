好神奇。

考虑一个 DP，设 $f_{i, j}$ 表示考虑完 $i$ 子树，且 $B_i = j$ 的最小操作次数和。

记 $x, y$ 是左右儿子，那么
$$
f_{i, j} = \min_{a+b=j} \{f_{x, a} + f_{y, b}\} + |j - A_i|.
$$
式子很好理解。

考虑这个式子肯定是凸的。我们用 slope trick 维护斜率段，转移的第一部分是闵可夫斯基和，第二部分是将一个点两侧的斜率分别 $-1$、$+1$。显然只有第二部分有可能增加一个斜率段，因此每个点的状态中斜率段数量不超过儿子的最大深度。

我们给函数加上左右边界方便卷积。初始时只插入两个段：一个是 $[-\infty, a_i)$ 的斜率为 $-1$ 的斜率段，且 $f(-\infty) = a_i + \infty$；另一个是 $[a_i, +\infty]$ 的斜率为 $1$ 的斜率段。其中 $\infty$ 取一个比较大的值就行，这里取 $2 \times 10^9$。

```cpp
#include <bits/stdc++.h>
using namespace std;

#define int long long
const int N = 5e5 + 5, inf = 2e9;

int n, a[N], x, v, m;
pair<int, int> g[N];
vector<pair<int, int> > f[N];

void ins(int x, pair<int, int> p)
{
	if(f[x].empty()) f[x].push_back(p);
	else
	{
		if(p.first == f[x].back().first)
		{
			f[x][(int) f[x].size() - 1].second += p.second;
		}
		else f[x].push_back(p);
	}
	return;
}

void calc(int x)
{
	f[x].clear();
	if((x << 1) > m)
	{
		g[x] = {-inf, a[x] + inf}; // g[x]: (左边界, 左边界的值)
		f[x].push_back({-1, a[x] + inf}); // f[x]: {(斜率，斜率段长度)}
		f[x].push_back({1, inf - a[x]});
		return;
	}
	int lc = (x << 1), rc = (x << 1 | 1);
	
	// f[i][j] <-- min_{x+y=j} (f[lc][x] + f[rc][y])
	// 直接做 (min, +) 卷积
	g[x] = {g[lc].first + g[rc].first, g[lc].second + g[rc].second};
	g[x].second += abs(g[x].first - a[x]);
	int p = 0, q = 0;
	while(p < f[lc].size() || q < f[rc].size())
	{
		if(q == f[rc].size()) ins(x, f[lc][p++]);
		else if(p == f[lc].size()) ins(x, f[rc][q++]);
		else if(f[rc][q].first < f[lc][p].first) ins(x, f[rc][q++]);
		else ins(x, f[lc][p++]);
	}
	
	// f[i][j] <-- f[i][j] + abs(a[i] - j)
	int nw = g[x].first; // 当前这个连续段的左端点
	vector<pair<int, int> > tmp;
	for(auto p : f[x])
	{
		if(nw + p.second < a[x]) tmp.push_back({p.first - 1, p.second});
		else if(nw > a[x]) tmp.push_back({p.first + 1, p.second});
		else // nw <= a[x] <= nw + p.second
		{
			int l1 = a[x] - nw, l2 = nw + p.second - a[x];
			if(l1) tmp.push_back({p.first - 1, l1});
			if(l2) tmp.push_back({p.first + 1, l2});
		}
		nw += p.second;
	}
	f[x] = tmp;
	return;
}

int getans()
{
	int res = g[1].second;
	for(auto p : f[1])
		if(p.first < 0) res += p.first * p.second;
	return res;
}

signed main()
{
	ios :: sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	cin >> n;
	m = (1 << n) - 1;
	for(int i = 1; i <= m; i++) cin >> a[i];
	for(int i = m; i >= 1; i--) calc(i);
	int q; cin >> q;
	while(q--)
	{
		cin >> x >> v;
		a[x] = v;
		while(x) calc(x), x >>= 1;
		cout << getans() << '\n';
	}
	return 0;
}
```
