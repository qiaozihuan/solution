我们考虑把出现次数最少的一个元素放在中间，其他的按出现次数从大到小的顺序依次放入合法的，元素更少的那端。

考虑为啥这是对的。

交点会与 $4$ 个点相邻，于是放一个出现次数少的可以最大化与交点冲突数的个数。尽可能平均的放是为了让上下都尽可能满足长度比 $2$ 大这个条件。

:::success[code]
```cpp
#include<bits/stdc++.h>
using namespace std;
namespace xmx {
	int mid = -1;
	struct node {
		int ax, by;
		inline bool operator < (const node &Ax)const {
			if ((mid != ax && mid != Ax.ax) || by != Ax.by)return by < Ax.by;
			else return Ax.ax == mid;
		}
		inline bool operator > (const node &Ax)const {
			if ((mid != ax && mid != Ax.ax) || by != Ax.by)return by > Ax.by;
			else return ax == mid;
		}
	};
	const int N = 2e5+5;
	int n, k, g;
	int mp[N];
	priority_queue<node>pq;
	signed main() {
		cin >> n >> k >> g;
		for (int i = 1; i <= n; i++) {
			int x;
			cin >> x;
			mp[x]++;
		}
		if (k == 1) {
			cout << -1 << "\n";
			return 0;
		}
		int ldc = n, wz = 0;
		for (int i = 1; i <= k; i++)if (mp[i] && mp[i] < ldc)ldc = mp[i], wz = i;
		mp[wz]--;
		for (int i = 1; i <= k; i++)if (mp[i])pq.push({i, mp[i]});
		mid = wz;
		int ul = mid, dl = mid;
		vector<int> uans;//上旋
		vector<int> dans;//下旋
		while (!pq.empty()) {
			node ax = pq.top();
			pq.pop();
			if (((ax.ax == ul && ax.ax == dl)) && pq.empty()) {
				cout << -1 << "\n";
				exit(0);
			} else if (ax.ax == ul && ax.ax == dl) {
				node by = pq.top();
				pq.pop(), pq.push(ax);
				uans.push_back(by.ax), ul = by.ax;
				if (by.by != 1)pq.push({by.ax, by.by - 1});
			} else if (ul == ax.ax) {
				dans.push_back(ax.ax), dl = ax.ax;
				if (ax.by != 1)pq.push({ax.ax, ax.by - 1});
			} else if (dl == ax.ax) {
				uans.push_back(ax.ax), ul = ax.ax;
				if (ax.by != 1)pq.push({ax.ax, ax.by - 1});
			} else if (uans.size() <= dans.size()) {
				uans.push_back(ax.ax), ul = ax.ax;
				if (ax.by != 1)pq.push({ax.ax, ax.by - 1});
			} else {
				dans.push_back(ax.ax), dl = ax.ax;
				if (ax.by != 1)pq.push({ax.ax, ax.by - 1});
			}
		}
		if (dl == mid || ul == mid) {
			cout << -1 << "\n";
			return 0;
		}
		if (uans.size() < 2 || dans.size() < 2) {
			cout << -1 << "\n";
			return 0;
		}
		cout << uans.size() << " " << dans.size() << "\n";
		for (auto ax : uans)cout << ax << " ";
		cout << "\n" << mid << "\n";
		for (auto ax : dans)cout << ax << " ";
		return 0;
	}
}
signed main() {
	ios::sync_with_stdio(false);
	cin.tie(nullptr), cout.tie(nullptr);
	xmx::main();
	return 0;
}
```
:::
