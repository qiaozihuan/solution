1.5h 场切了。感觉比 B 简单一万倍。dp 不会导致的。

**【sol】**

你考虑如何刻画好的序列。

取出序列中所有左下方没有点的点成为「入点」，右上方没有点的点成为「出点」，如果存在大于一条「入点」到「出点」的路径就说明是好的。

换而言之，不好的等价于所有「入点」到「出点」的路径都两两有交，观察 LIS graph 的结构，发现一定都过某个点，即存在一个点，所有点都在他左下或右上。称这样的点为关键点。

找出所有正权值的点，如果他们就是合法的当然是我们想看到的。取出这个子序列的关键点列，我们要消灭所有关键点。

考虑一个负权值的点加入后，显然会使得一个区间的关键点被消灭，我们需要支付 $-b_i$ 的代价。同时对于一个关键点，我们也可以以 $b_i$ 的代价不选他。

然后就变成了关键点列上的覆盖问题了，用你喜欢的方式做。我喜欢树状数组，复杂度单 $\log$。

**【code】**

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long

const int nr = 1e6 + 10;
const int inf = 9e18; 
int n, a[nr], b[nr], m, res, f[nr]; bool flag[nr];
pair<int, int> seq[nr]; vector<pair<int, int> > cov[nr];

struct fenwick
{
	int c[nr];
	void clear() { for (int i = 0; i <= m; i++) c[i] = inf; }
	int lowbit(int x) { return x & -x; }
	void ins(int x, int k) { while (x) c[x] = min(c[x], k), x -= lowbit(x); }
	int ask(int x) { if (x == 0) return 0; int res = inf; while (x <= m) res = min(res, c[x]), x += lowbit(x); return res; }
} bt;

void clear();
signed main()
{ 
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	int CASE, T; cin >> CASE >> T;
	while (T--)
	{
		cin >> n;
		clear();
		for (int i = 1; i <= n; i++) cin >> a[i];
		for (int i = 1; i <= n; i++) cin >> b[i], (b[i] >= 0 ? res += b[i] : 0);
		for (int i = 1, mx = 0; i <= n; i++)
			if (b[i] >= 0) flag[i] &= mx <= a[i], mx = max(mx, a[i]);
		for (int i = n, mn = n + 1; i >= 1; i--)
			if (b[i] >= 0) flag[i] &= mn >= a[i], mn = min(mn, a[i]);
		for (int i = 1; i <= n; i++) if (b[i] >= 0 && flag[i]) seq[++m] = make_pair(i, a[i]), cov[m].push_back(make_pair(m, b[i])); 
		seq[0] = make_pair(0, 0), seq[m + 1] = make_pair(n + 1, n + 1); 
		for (int i = 1; i <= n; i++) if (b[i] < 0)
		{
			int p = lower_bound(seq, seq + m + 2, make_pair(i, 0ll)) - seq;
			if (a[i] <= seq[p].second && a[i] >= seq[p - 1].second) continue;
			if (a[i] > seq[p].second)
			{
				int l = p, r = m, cur = p;
				while (l <= r)
				{
					int mid = l + r >> 1;
					if (a[i] > seq[mid].second) cur = mid, l = mid + 1;
					else r = mid - 1;
				}
				cov[cur].push_back(make_pair(p, -b[i]));
			}
			else
			{
				int l = 1, r = p - 1, cur = p - 1;
				while (l <= r)
				{
					int mid = l + r >> 1;
					if (a[i] < seq[mid].second) cur = mid, r = mid - 1;
					else l = mid + 1;
				}
				if (p > 1) cov[p - 1].push_back(make_pair(cur, -b[i]));
			}
		}
		bt.clear();
		for (int i = 1; i <= m; i++)
		{
			f[i] = inf;
			for (int j = 0; j < cov[i].size(); j++)
				f[i] = min(f[i], bt.ask(cov[i][j].first - 1) + cov[i][j].second);
			bt.ins(i, f[i]);
		}
		cout << max(0ll, res - f[m]) << '\n';
	}
	return 0;
}

void clear()
{
	for (int i = 1; i <= n; i++) flag[i] = true;
	for (int i = 0; i <= m; i++) cov[i].clear();
	m = res = 0;
}

```
