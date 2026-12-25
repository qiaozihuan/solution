提供一种相对容易实现的乱搞做法。

看到 $k\le 25$ 就猜要 $2^k$ 枚举每个陷阱的状态。

容易发现陷阱 $(x, y)$ 相当于必须删除 $x$ 或 $y$，如果存在一种方案，对于每个陷阱都删除了 $x_i$ 或 $y_i$，之后还能从 $0\to p$，则 $p$ 将成为答案（一个可达的点）。

我们只需考虑每个陷阱 $x_i, y_i$ 以及起点 $0$，这一共 $51$ 个关键点。对每个关键点都跑一遍 bfs 得知 不走关键点还可达的其他关键点，以及不走关键点可达的所有非关键点集合 $rch$。那么如果 $0$ 可达某一关键点 $i$，那么 $0$ 可达 $rch_i$ 的所有点。

然后我们枚举 $2^k$ 每个陷阱是删除 $x_i$ 还是 $y_i$，然后 bfs 更新 $0$ 可达的关键点，最后再由这些关键点的 $rch$ 集合取并得到答案集合。

发现这样的复杂度是 $\mathcal O(2^k k^2)$ 的，会 TLE，[只有 48 分](https://www.luogu.com.cn/record/312473414)，那么我们充分发扬人类智慧，不按照 $0\sim 2^k - 1$ 的顺序钦定方案，而是将此排列 `random_shuffle` 打乱，再加上卡时，[获得 63 分](https://www.luogu.com.cn/record/312475067)，因为 MLE，所以我们每次随机一个 $[0, 2^k)$ 的状态，再卡时，[就过了](https://www.luogu.com.cn/record/312476823)。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define pb push_back
constexpr int N = 3e5 + 5;
queue<int> q;
vector<int> v[N], rch[55];
unordered_map<int, int> mp;
int n, m, k, l[N], r[N], ot;
int b[N << 1], tot, cnt, id[N << 1];
bool key[N], u[55][55], ban[55], go[55], vis[N], ans[N];
signed main() {
	ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
	cin >> n >> m >> k, tot = 2 * k + 1;
	for (int i = 1, x, y; i <= m; ++i)
		cin >> x >> y, v[x].pb(y);
	for (int i = 1; i <= k; ++i)
		cin >> l[i] >> r[i], b[i] = l[i], b[k + i] = r[i],
		key[l[i]] = key[r[i]] = 1;
	key[0] = 1, sort(b + 1, b + tot + 1);
	for (int i = 1; i <= tot; ++i)
		if (i == 1 or b[i] != b[i - 1])
			id[++cnt] = b[i], mp[b[i]] = cnt;
	for (int o = 1; o <= cnt; ++o) {
		for (int i = 0; i <= n; ++i) vis[i] = 0;
		q.push(id[o]), vis[id[o]] = 1;
		while (q.size()) {
			int x = q.front(); q.pop();
			if (key[x] and x != id[o])
				u[o][mp[x]] = 1;
			else {
				rch[o].pb(x);
				for (int y : v[x])
					if (!vis[y]) q.push(y), vis[y] = 1;
			}
		}
	}
	for (int o = 0; ; ++o) {
		if (!(o % (1 << 10)) and 1. * clock() / CLOCKS_PER_SEC > 1.40) break;
		int s = 1ll * rand() * rand() % (1 << k);
		for (int i = 0; i <= cnt; ++i) ban[i] = vis[i] = 0;
		for (int i = 1; i <= k; ++i)
			ban[mp[(s & (1 << i - 1)) ? l[i] : r[i]]] = 1;
		if (ban[1]) continue;
		q.push(1), vis[1] = 1;
		while (q.size()) {
			int x = q.front();
			q.pop(), go[x] = 1;
			for (int i = 1; i <= cnt; ++i)
				if (u[x][i] and !vis[i] and !ban[i])
					q.push(i), vis[i] = 1;
		}
	}
	for (int i = 1; i <= cnt; ++i)
		if (go[i])
			for (int x : rch[i])
				ans[x] = 1;
	for (int i = 1; i <= n; ++i) ot += ans[i];
	cout << ot << '\n';
	for (int i = 1; i <= n; ++i)
		if (ans[i]) cout << i << ' ';
	return 0;
}
```
