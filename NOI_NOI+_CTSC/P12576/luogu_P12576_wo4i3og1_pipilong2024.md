场上差点以为自己能场切，打了一个神秘搜索，结果最后一个 sub 挂了些点。
### Solution
对于前两个 sub，给定的图是一张 DAG，拓扑一下直接 DP。

对于第三个 sub 似乎一眼不存在什么容易的做法，考虑从 Subtask 4 入手。

为了方便表述，我们称瓦西里为 Alice，彼得里克为 Bob，~~打得顺手而已~~。

由于点权只存在 $1$ 或 $2$，那么显然当 Alice 所在节点点权为 $2$ 或是 Bob 所在节点点权为 $1$ 时，直接停止游戏必然最优。更进一步得，当 Alice 所在节点点权为 $1$，或 Bob 所在节点点权为 $2$ 时选择移动必然不劣，同时也一定会移动到与自身节点点权不同的点，否则此时对方一定会选择结束游戏必然最劣。

如此，不妨只对两端所连接的点，点权互不相同的边进行连边，先后手轮流操作，当走到一个没有后继结点的点时，当前状态下的先手输。

建出新图后考虑跑一个类拓扑：没有后继结点的点先手必败，依次向外转移。

容易发现这样做不一定能跑完所有的点，很容易遇到环，下面考虑当节点 $1$ 位于一个环中的情况。

由于边的两个点必然点权不同，故不存在奇环，而步数限制是偶数步，所以最后一步必然是 Bob 走到一个点权为 $1$ 的点。

当会点权为 $[1,2]$ 的情况后，考虑进行二分答案，验证最终点权能否 $\ge x$，所有点权小于 $x$ 的点赋上 $1$，不小于 $x$ 的点赋上 $2$。

然后就做完了，复杂度为 $O((N+M)\log V)$。
### Code
:::success[AC]
```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
const int maxn = 3e5 + 10, maxm = 5e5 + 10;
int n, m, a[maxn];
pair<int, int> e[maxm];
vector<int> invG[maxn];
int outd[maxn];
bool f[maxn], vis[maxn];
bool check(int k) {
	if (a[1] >= k) return 1;
	for (int i = 1; i <= n; i++) outd[i] = 0, f[i] = vis[i] = 0, invG[i].clear();
	for (int i = 1; i <= m; i++) {
		auto [u, v] = e[i];
		if ((a[u] >= k) != (a[v] >= k)) invG[v].push_back(u), outd[u]++;
	}
	queue<int> q;
	for (int i = 1; i <= n; i++) if (!outd[i]) q.push(i);
	while (!q.empty()) {
		int u = q.front();
		q.pop();
		for (auto v : invG[u]) {
			if (--outd[v] == 0 && !vis[v]) q.push(v), vis[v] = 1;
			if (f[u]) continue;
			f[v] = 1;
			if (!vis[v]) q.push(v), vis[v] = 1;
		}
	}
	return f[1];
}
signed main() {
	//freopen("game.in", "r", stdin);
	//freopen("game.out", "w", stdout);
	ios::sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	cin >> n >> m;
	for (int i = 1; i <= n; i++) cin >> a[i];
	for (int i = 1, x, y; i <= m; i++) cin >> x >> y, e[i] = {x, y};
	int L = a[1], R = 1e9, ans = a[1];
	while (L <= R) {
		int mid = (L + R) >> 1;
		if (check(mid)) L = mid + 1, ans = mid;
		else R = mid - 1;
	}
	cout << ans;
	return 0;
}
```
:::
