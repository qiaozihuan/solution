你考虑差分一下，相当于有 $4$ 个为 $1$ 的点，有 $m$ 次操作，每次操作可以将 $a_x,a_y$ 取反，然后求最小代价。

你发现消除肯定是两两匹配进行消除的，因此你需要通过操作将两个 $1$ 的点放入到一个 $[x,y]$ 的操作上，然后进行消除，我们考虑刻画一下路径：$a\to p_1\to p_2\dots\to p_k\to b$，在 $p_k$ 时就能使用操作 $[p_k,b]$ 进行消除。

这个东西很像最短路啊！我们考虑将点两两分组，然后分别跑最短路即可。

正确性很显然，你的路径显然都是不相交的，因为相交的可以通过交换点对的方式减少操作。

:::info[代码]
```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
const int N = 5e6 + 5;
int a, b, c, d, e, n;
struct node {
	int x, d;
	friend bool operator < (node x, node y) {
		return x.d > y.d;
	}
};
vector <node> v[N];
int dis[N], vis[N];
priority_queue <node> q;
void dijkstra(int s) {
	memset(dis, 0x3f, sizeof dis);
	memset(vis, 0, sizeof vis);
	dis[s] = 0;
	q.push({s, 0});
	while(!q.empty()) {
		node x = q.top();
		q.pop();
		if(vis[x.x]) continue ;
		vis[x.x] = 1;
		for(int i = 0; i < v[x.x].size(); i++) {
			node y = v[x.x][i];
			if(dis[x.x] + y.d < dis[y.x]) {
				dis[y.x] = dis[x.x] + y.d;
				q.push({y.x, dis[y.x]});
			}
		}
	}
}
signed main() {
	cin >> a >> b >> c >> d >> e >> n;
	for(int i = 1, l, r; i <= n; i++) {
		cin >> l >> r;
		v[r + 1].push_back({l, r - l + 1});
		v[l].push_back({r + 1, r - l + 1});
	}
	dijkstra(a + 1);
	int ab = dis[a + b + 1], ac = dis[a + b + c + 1], ad = dis[a + b + c + d + 1];
	dijkstra(a + b + 1);
	int bc = dis[a + b + c + 1], bd = dis[a + b + c + d + 1];
	dijkstra(a + b + c + 1);
	int cd = dis[a + b + c + d + 1];
//	cout << ab << ' ' << ac << ' ' << ad << ' ' << bc << ' ' << bd << ' ' << cd << '\n';
	int ans = min(ac + bd, min(ab + cd, ad + bc));
	if(ans >= 1e18) cout << "-1\n";
	else cout << ans;
}
```
:::
