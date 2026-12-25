宝宝题。

先考虑 Subtask 4，即点权 01 时的问题。首先 $a_1=1$ 是平凡的，答案等于 $1$。否则一定是先手从 $0$ 移动到 $1$，后手从 $1$ 移动到 $0$，直到一方不能移动到点权异或 $1$ 的点，此时该方失败。所以我们只考虑所有 $a_u \ne a_v$ 的边 $(u,v)$，建出新图的反图。然后直接用拓扑排序的方式求出从每个点开始是否先手必胜，首先入度为 $0$ 的点必败，必败点走一步到的点必胜，依次剥去零入度的点，用必败点更新必胜点状态即可，直到所有点都被剥去或者没有入度为 $0$ 的点。如果遇到后者并且点 $1$ 的状态依然未被更新成先手必胜，此时先手必败，因为一定会走到一个环内不停转圈，而 $10^{100}$ 是个偶数于是最后一次操作是后手肯定选择取当前点权 $0$ 作为答案。注意这里拓扑排序需要魔改，原因是如果碰到一个环，但是环上面有一个点已经被确定为先手必胜，那么该点同样可以删去因为已经不会有点更新其答案了。然后做完了。复杂度 $O(n+m)$。

一般情况直接二分答案做上述 01 问题即可。复杂度 $O((n+m)\log V)$，$V$ 是值域。

```cpp
#include <bits/stdc++.h>
#define LL long long
#define ull unsigned long long
#define uint unsigned int
using namespace std;
const int N = 5e5 + 10;
int n, m, A[N]; pair<int, int> e[N];
vector<int> G[N]; int in[N]; bool Ans[N], vis[N];
bool check(int k) {
	if (A[1] >= k) return true;
	for (int i = 1; i <= m; i ++) {
		auto [u, v] = e[i];
		if ((A[u] >= k) != (A[v] >= k)) G[v].push_back(u), in[u] ++;
	}
	queue<int> q;
	for (int i = 1; i <= n; i ++) if (!in[i]) q.push(i);
	while (!q.empty()) {
		int u = q.front(); q.pop();
		for (int v : G[u]) {
			in[v] --; if (!in[v] && !vis[v]) q.push(v), vis[v] = true;
			if (!Ans[u]) {
				Ans[v] = true;
				if (!vis[v]) vis[v] = true, q.push(v);
			}
		}
	}
	bool t = Ans[1];
	for (int i = 1; i <= n; i ++) in[i] = 0, Ans[i] = vis[i] = false, G[i].clear();
	return t;
}

int main() {
	freopen(".in", "r", stdin); freopen(".out", "w", stdout);
	ios::sync_with_stdio(false); cin.tie(0), cout.tie(0);
	cin >> n >> m;
	for (int i = 1; i <= n; i ++) cin >> A[i];
	for (int i = 1, x, y; i <= m; i ++) cin >> x >> y, e[i] = {x, y};
	int L = 1, R = 1e9;
	while (L + 1 < R) {
		int mid = (L + R) >> 1;
		if (check(mid)) L = mid;
		else R = mid;
	} cout << (check(R) ? R : L) << "\n";
	return 0;
}
```
