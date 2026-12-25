# 算法：dinic

### 题意简述

锁有 $d$ 个按钮 $0$ 到 $d-1$，按下保持按下，仅 RESET 可弹起所有按钮，初始均未按下。需找最短操作序列，使执行中所有 $n$ 个给定密码（$1$ 表对应按钮按下，含至少 $1$ 个 $1$）均出现过，输出最小操作数及序列。

### 思路

第一种：将每个密码视为一个状态，状态是一个 $d$ 位的二进制数，其中 $1$ 表示按钮需要被按下（下文用 $1$ 表示按钮需要被按下）。

我们可以通过按下按钮来从当前状态转移到另一个状态（当前状态与目标状态的并集）。若当前状态不是目标状态的子集，先 RESET 即可。

另一种（我用的）：将每个**密码状态**视作**点**，需要找一条路径（可以重复经过状态，但需要覆盖所有密码）且操作序列最短。

不难看出这是最小路径覆盖问题。参考[P2764 最小路径覆盖问题](https://www.luogu.com.cn/problem/P2764)用网络流或者二分图都可以。

~~然后就愉快地 WA 掉了 #14~~

原因：若有两条路径都只指向同一个点，则需要走终点状态需要按下更多按钮的路径。而网络流有一个性质——只要该路径满足流最大就不会改路径，所以我们只需要将拥有 $1$ 更多的状态在找后继结点时的优先级提高即可。

这就很简单了——我们不一次加入所有边，而是先按状态含 $1$ 的多少分组，再从大到小加入这些边，每加完一组就跑一遍 dinic 即可。

代码：

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
const int N = 1e6 + 10;
int n, m, s, t;
int dis[N];
int mincost;
string mima[N];
bool visit[N];
int mask[N];
bool vis[N];
int tot = 1, h[N], now[N];
struct Node {
	int v, c, next, w;
} e[N];
inline void addEdge (int u, int v, int c, int w) {
	tot += 1;
	e[tot].v = v; e[tot].c = c; e[tot].w = w;
	e[tot].next = h[u];
	h[u] = tot;
	swap (u, v); c = 0; w = -w;
	tot += 1;
	e[tot].v = v; e[tot].c = c; e[tot].w = w;
	e[tot].next = h[u];
	h[u] = tot;
}
	queue <int> q;
inline int bfs () {
	for (int i = 0; i <= max (n, t); i ++) dis[i] = 1e9, vis[i] = 0;
	while (!q.empty ()) q.pop ();
	memcpy (now, h, sizeof (now));
	q.push (s);
	dis[s] = 0;
	vis[s] = 1;
	while (!q.empty ()) {
		int u = q.front (); q.pop ();
		vis[u] = 0;
		for (int i = h[u]; i; i = e[i].next) {
			int v = e[i].v;
			if (e[i].c && dis[v] > dis[u] + e[i].w) {
				dis[v] = dis[u] + e[i].w;
				if (!vis[v]) q.push (v), vis[v] = 1;
			}
		}
	}
	return dis[t] != 1e9;
}
inline int dfs (int u, int flow) {
	if (u == t) return flow;
	vis[u] = 1;
	int last, ans = 0;
	for (int i = now[u]; i && flow; i = e[i].next) {
		now[u] = i;
		int v = e[i].v;
		if (vis[v] == 0 && e[i].c && (dis[v] == dis[u] + e[i].w)) {
			last = dfs (v, min (flow, e[i].c));
			if (last == 0) dis[v] = 1e9;
			e[i].c -= last;
			e[i ^ 1].c += last;
			ans += last;
			flow -= last;
			mincost += last * e[i].w;
		}
	}
	vis[u] = 0;
	return ans;
}
signed main () {
	ios::sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	int d; cin >> d >> n;
	vector <vector<int>> g (d + 1);
	for (int i = 0; i < n; i ++) {
		cin >> mima[i];
		for (int j = 0; j < d; j ++)
			if (mima[i][j] ^ 48) mask[i] |= (1 << j);
		g[__builtin_popcount (mask[i])].push_back (i);
	}
	s = n * 2;
	t = s + 1;
	for (int i = 0; i < n; i ++) addEdge (s, i, 1, 0), addEdge (i + n, t, 1, 0);
	for (int cnt = d; cnt; cnt --) {
		for (int i : g[cnt])
			for (int cnt2 = cnt + 1; cnt2 <= d; cnt2 ++)
				for (int j : g[cnt2])
					if ((mask[i] & mask[j]) == mask[i]) addEdge (i, j + n, 1, 0);
		int ans = 0;
		while (bfs ()) ans += dfs (s, 1e9);
	}
	vector <int> next (n, -1);
	for (int u = 0; u < n; u ++)
		for (int i = h[u]; i; i = e[i].next)
			if (e[i].v >= n && e[i].v < 2 * n && e[i].c == 0) {
				next[u] = e[i].v - n;
				break;
			}
	vector <int> seq;
	for (int cnt = 1; cnt <= d; cnt ++)
		for (int i : g[cnt]) {
			if (visit[i]) continue;
			seq.push_back (-1);
			int st = i;
            while (true) {
                bool found = false;
                for (int j = 0; j < n; j++) {
                    if (next[j] == st) {
                        st = j;
                        found = true;
                        break;
                    }
                }
                if (!found) break;
            }
			for (int cur = 0; cur < d; cur ++)
				if (mask[st] & (1 << cur)) seq.push_back (cur);
			for (int cur = st; cur != -1 && ! visit[cur]; cur = next[cur]) {
				visit[cur] = 1;
				if (next[cur] != -1)
					for (int j = 0; j < d; j ++)
						if ((mask[next[cur]] ^ mask[cur]) & (1 << j)) seq.push_back (j);
			}
		}
	if (!seq.empty () && seq[0] == -1) seq.erase (seq.begin ());
	cout << seq.size () << '\n';
	for (int i = 0; i < seq.size (); i ++)
        if (seq[i] == -1) cout << "R ";
        else cout << seq[i] << ' ';
	return 0;
}
```
