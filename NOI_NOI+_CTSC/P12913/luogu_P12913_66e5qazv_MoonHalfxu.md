先建图，发现问题是只要一个正常人有朋友就不能是 $1$ 或 $n$。

于是我们令 Gburk 和 Wesołek 来当 $1$ 和 $n$。

顺序地去找人的编号。

然后发现有一半的朋友要在自己前面，所以如果前面已经有足够的朋友这个就只能成为下一个。

于是这个就是一个类似拓扑排序后的顺序的问题，因为要求是中间的人，所以每次度要减二。

记得最后再自己检查一遍是否合法。

:::success[code]
```cpp
#include<bits/stdc++.h>
using namespace std;
namespace xmx {
	const int N = 5e5+5;
	int n, m;
	vector<int>v[N];
	int du[N];
	int ans[N];
	signed main() {
		cin >> n >> m;
		for (int i = 1; i <= m; i++) {
			int lf, rg;
			cin >> lf >> rg;
			v[lf].push_back(rg), v[rg].push_back(lf);
			du[lf]++, du[rg]++;
		}
		queue<int>q;
		int tot = 0;
		du[1] = 0, ans[1] = 1;
		du[2] = -1, ans[2] = n;
		for (int i = 1; i <= n; i++)if (du[i] == 0)q.push(i);
		while (!q.empty()) {
			int tp = q.front();
			q.pop(), ans[tp] = ++tot;
			for (auto ax : v[tp]) {
				du[ax] -= 2;
				if (du[ax] == 0)q.push(ax);
			}
		}
		int ck = 0;
		for (int i = 1; i <= n; i++)if (ans[i] == 0)ck = 1;
		if (ck)cout << "NIE\n";
		else {
			for (int i = 3; i <= n; i++) {
				int gs = v[i].size() / 2;
				for (auto ax : v[i]) {
					if (ans[ax] < ans[i])gs--;
				}
				if (gs != 0) {
					cout << "NIE\n";
					return 0;
				}
			}
			cout << "TAK\n";
			for (int i = 1; i <= n; i++)cout << ans[i] << " \n"[i == n];
		}
		return 0;
	}
}
signed main() {
	ios::sync_with_stdio(false);
	cin.tie(nullptr), cout.tie(nullptr);
	freopen("zdj.in", "r", stdin);
	freopen("zdj.out", "w", stdout);
	xmx::main();
	return 0;
}
```

:::
