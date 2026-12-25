《不过是跟【数据删除】物语》《【数据删除】愚蠢至极》。赞美伟大鼎圣。

容易想到放 $1\times 2$ 的方格等价于匹配这两个格子，于是把空点之间连边建成二分图，那么题意即为给定一张存在完美匹配的二分图，问多少种删两个不同点的方法使得新图不存在完美匹配。设两侧点数为均为 $t$，答案上界为 $U$。

首先删的两个点在同一侧显然非法，方案数为 $t(t-1)$，由于答案向 $U$ 取 $\min$，所以当 $t > \sqrt{U}$ 时直接输出 $U$ 即可，于是只需要讨论 $1\leq t\leq 10^3$ 且删的二点异侧的情况。记这两个点为 $u,v$，删掉 $u,v$ 后仍存在完美匹配的充要条件是 $u,v$ 各自的匹配点 $u',v'$ 之间存在一条增广路，充分性显然，如果 $u',v'$ 之间不存在增广路，不管如何更改匹配方式也无法使得 $u',v'$ 新匹配上其他点，必要性也有了。由于 $(u,v)$ 和 $(u',v')$ 一一对应，于是我们枚举 $u'$，bfs 增广路找合法的 $v'$ 即可，时间复杂度 $O(t^2)$，结合 $t \leq \sqrt{U}$ 则时间复杂度 $O(U)$。

```cpp
#include <bits/stdc++.h>
#define uint unsigned int
#define ull unsigned long long
#define LL long long
using namespace std;
const int N = 2e3 + 10;
int n, m; char S[N][N]; int idx[N][N], cnt[2], tot;
int dx[4] = {0, 1, 0, -1}, dy[4] = {1, 0, -1, 0};
vector<int> vec[N]; int match[N];
bool vis[N], res[N];
bool DFS(int u) {
	if (vis[u]) return false;
	vis[u] = 1;
	for (int v : vec[u]) if (!match[v] || DFS(match[v])) {
		match[v] = u; return true;
	} return false;
}

int main() {
	freopen(".in", "r", stdin); freopen(".out", "w", stdout); 
	ios :: sync_with_stdio(0); cin.tie(0); cout.tie(0);
	cin >> n >> m; int Ans = 0;
	for (int i = 1; i <= n; i ++) for (int j = 1; j <= m; j ++) cin >> S[i][j];
	for (int i = 1; i <= n; i ++) for (int j = 1; j <= m; j ++) if (S[i][j] == '.')
		idx[i][j] = ++ cnt[(i + j) & 1];
	if (cnt[0] > 1e3) { cout << "1000000\n"; return 0; }
	tot = cnt[0]; Ans += tot * (tot - 1);
	for (int i = 1; i <= n; i ++) for (int j = 1; j <= m; j ++) 
		if (S[i][j] == '.' && (i + j) & 1) {
			for (int p = 0; p < 4; p ++) {
				int a = i + dx[p], b = j + dy[p];
				if (a >= 1 && a <= n && b >= 1 && b <= m && S[a][b] == '.')
					vec[idx[i][j]].push_back(idx[a][b]);
			}
		}
	for (int i = 1; i <= tot; i ++) {
		for (int j = 1; j <= tot; j ++) vis[j] = 0;
		assert(DFS(i));
	}
	for (int i = 1; i <= tot; i ++) {
		for (int j = 1; j <= tot; j ++) vis[j] = res[j] = 0;
		queue<int> q; q.push(i); vis[i] = 1;
		while (!q.empty()) {
			int u = q.front(); q.pop();
			for (int v : vec[u]) {
				res[v] = 1; if (!vis[match[v]]) q.push(match[v]), vis[match[v]] = 1;
			}
		}
		for (int j = 1; j <= tot; j ++) Ans += (!res[j]);
	} cout << min(Ans, 1000000) << "\n";
	return 0;
}
```
