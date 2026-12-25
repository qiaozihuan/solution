首先，因为每个人只能瞄准一个目标，则每个连通块内最多只有一个环。

然后，显而易见，因为度数为 $0$ 的点是不可能被杀死的，则最大死亡数就是非度数为 $0$ 的点的点。

由最大死亡数的思考方式，我们可以想到计算存活人数，那么对于最少死亡数，我们可以统计最大存活数。

因为度数为 $0$ 的点是不可能被杀死的，则其指向的点一定死亡，那么其他点处于死与不死的叠加态。无论如何，最后的最大存活的人数计算时，这些人一定为其总数的一半取下整，因为要隔一个杀一个。

最后就是代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
int n, du[1000005], to[1000005], minn, maxn;
bool mark[1000005], flag[1000005];
queue<int> q;
signed main() {
	ios_base::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	cin >> n;
	for (int i = 1; i <= n; i ++) {
		cin >> to[i];
		du[to[i]] ++;
	}
	for (int i = 1; i <= n; i ++) {
		if (!du[i]) {
			minn ++;
			maxn ++;
			q.push(i);
		}
	}
	while (!q.empty()) {
		int u = q.front();
		q.pop();
		if (mark[to[u]]) {
			continue;
		}
		mark[to[u]] = true;
		du[to[to[u]]] --;
		flag[to[to[u]]] = true;
		if (!du[to[to[u]]]) {
			maxn ++;
			q.push(to[to[u]]);
		}
	}
	for (int i = 1; i <= n; i ++) {
		int siz = 0;
		bool p = true;
		if (du[i] && !mark[i]) {
			for (int j = i; !mark[j]; j = to[j]) {
				siz ++;
				mark[j] = true;
				if (flag[j]) {
					p = false;
				}
			}
		}
		if (p && siz > 1) {
			minn ++;
		}
		maxn += siz / 2;
	}
	cout << n - maxn << " " << n - minn;
	return 0;
}
```
