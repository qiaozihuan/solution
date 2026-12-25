模拟赛做到了，30min 秒了，写篇题解

首先，答案一定能取到最大值，即在树上选出最多的二元组 $(u,v)$，满足存在边 $(u,v)$, 且每个点只在一个二元组内。

下面是构造性证明：

先将树划分成若干二元组，和剩余单点，具体做法是从叶子开始，能和父亲组成二元组便组，否则分成单点，然后删除单点或二元组，以此类推，直到分完。

然后任选一个二元组内的点 $u$，找到另一个 $a_u$ 所在点 $v$, 交换 $v$ 和本来与 $u$ 匹配的点 $u'$，若 $v$ 也在二元组内，那么把 $v$ 看成 $u$，继续做下去。

否则 $v$ 为单点，那么找到另一个 $a_v$ 所在点 $v'$, 若 $v'$ 也是单点，那么无事发生，继续任选 $u$ 。

若 $v'$ 在二元组内，由于单点有偶数个，那么一定存在另一个点单点 $k$, 满足另一个 $a_k$ 所在点在二元组内，那么交换 $v'$ 和 $k$，把 $k$ 看作 $u$，继续做下去。

可以证明，这样一定能将二元组完全匹配

```
#include <iostream>
#include <vector>
#include <algorithm>
#include <cstring>
#include <queue>
#include <cassert>
using namespace std;
const int MAXN = 200005;
int n;
vector<int> G[MAXN];
int a[MAXN];
int match[MAXN];
bool in_pair[MAXN];
bool swapped[MAXN];
vector<pair<int, int>> operations;
void build_pairs() {
	for (int i = 1; i <= 2 * n; i++) {
		match[i] = 0;
		in_pair[i] = false;
		swapped[i] = false;
	}
	vector<int> degree(2 * n + 1);
	for (int i = 1; i <= 2 * n; i++) {
		degree[i] = G[i].size();
	}
	queue<int> q;
	for (int i = 1; i <= 2 * n; i++) {
		if (degree[i] == 1) {
			q.push(i);
		}
	}
	vector<bool> removed(2 * n + 1, false);
	while (!q.empty()) {
		int u = q.front();
		q.pop();
		if (removed[u]) continue;
		int father = -1;
		for (int v : G[u]) {
			if (!removed[v]) {
				father = v;
				break;
			}
		}
		if (father == -1) {
			removed[u] = true;
			continue;
		}
		match[u] = father;
		match[father] = u;
		in_pair[u] = in_pair[father] = true;
		removed[u] = removed[father] = true;
		for (int v : G[father]) {
			if (!removed[v]) {
				degree[v]--;
				if (degree[v] == 1) {
					q.push(v);
				}
			}
		}
	}
}
void adjust_colors() {
	operations.clear();
	vector<int> pos1(n + 1, 0), pos2(n + 1, 0);
	for (int i = 1; i <= 2 * n; i++) {
		if (pos1[a[i]] == 0) {
			pos1[a[i]] = i;
		} else {
			pos2[a[i]] = i;
		}
	}
	vector<int> singles;
	for (int i = 1; i <= 2 * n; i++) {
		if (!in_pair[i]) {
			singles.push_back(i);
		}
	}
	vector<bool> processed(2 * n + 1, false);
	for (int start_u = 1; start_u <= 2 * n; start_u++) {
		if (in_pair[start_u] && match[start_u] > start_u && !processed[start_u]) {
			int u = start_u;
			int u_prime = match[u];
			if (a[u] == a[u_prime]) {
				processed[u] = processed[u_prime] = true;
				continue;
			}
			while (true) {
				if (processed[u]) break;
				u_prime = match[u];
				if (a[u] == a[u_prime]) {
					processed[u] = processed[u_prime] = true;
					break;
				}
				int v = (pos1[a[u]] == u) ? pos2[a[u]] : pos1[a[u]];
				if (!swapped[v] && !swapped[u_prime]) {
					operations.push_back({v, u_prime});
					swapped[v] = swapped[u_prime] = true;
					swap(a[v], a[u_prime]);
					if (pos1[a[v]] == u_prime) pos1[a[v]] = v;
					else if (pos2[a[v]] == u_prime) pos2[a[v]] = v;
					if (pos1[a[u_prime]] == v) pos1[a[u_prime]] = u_prime;
					else if (pos2[a[u_prime]] == v) pos2[a[u_prime]] = u_prime;
					processed[u] = processed[u_prime] = true;
					if (in_pair[v]) {
						u = v;
						continue;
					} else {
						int v_prime = (pos1[a[v]] == v) ? pos2[a[v]] : pos1[a[v]];
						if (!in_pair[v_prime]) {
							break;
						} else {
							int k = -1;
							for (int s : singles) {
								if (swapped[s]) continue;
								int s_other = (pos1[a[s]] == s) ? pos2[a[s]] : pos1[a[s]];
								if (in_pair[s_other]) {
									k = s;
									break;
								}
							}
							if (!swapped[v_prime] && !swapped[k]) {
								operations.push_back({v_prime, k});
								swapped[v_prime] = swapped[k] = true;
								swap(a[v_prime], a[k]);
								if (pos1[a[v_prime]] == k) pos1[a[v_prime]] = v_prime;
								else if (pos2[a[v_prime]] == k) pos2[a[v_prime]] = v_prime;
								if (pos1[a[k]] == v_prime) pos1[a[k]] = k;
								else if (pos2[a[k]] == v_prime) pos2[a[k]] = k;
								u = v_prime;
								continue;
							} else {
								break;
							}
						}
					}
				} else {
					break;
				}
			}
		}
	}
}
void solve() {
	cin >> n;
	for (int i = 1; i <= 2 * n; i++) {
		G[i].clear();
	}
	vector<int> original_a(2 * n + 1);
	for (int i = 1; i <= 2 * n; i++) {
		cin >> a[i];
		original_a[i] = a[i];
	}
	vector<pair<int, int>> edges;
	for (int i = 1; i <= 2 * n - 1; i++) {
		int u, v;
		cin >> u >> v;
		G[u].push_back(v);
		G[v].push_back(u);
		edges.push_back({u, v});
	}
	build_pairs();
	int S = 0;
	for (int i = 1; i <= 2 * n; i++) {
		if (match[i] > i) {
			S++;
		}
	}
	adjust_colors();
	cout << S << " " << operations.size() << "\n";
	for (auto& op : operations) {
		cout << op.first << " " << op.second << "\n";
	}
}
int main() {
	ios::sync_with_stdio(false);
	cin.tie(nullptr);
//	freopen("tree7.in", "r", stdin);
//	freopen("tree.out", "w", stdout);
	int c, T;
	cin >> c >> T;
	while (T--) {
		solve();
	}
	return 0;
}
```
