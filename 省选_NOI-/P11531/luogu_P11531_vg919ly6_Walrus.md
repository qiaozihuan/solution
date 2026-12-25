## 前言

先手膜拜此题赛时 first blood 大佬 @paper_。

赛时跟着 @paper_ 队伍后面写了若干分钟网络流，中途去吃饭想了若干做法未果后又转回网络流。

---

发现 $N,M\leq 5\times 10^4$，感觉 Dinic 不太好过。

由于是从 $1\to N$ 的所有路径上都必须有检查站故考虑将源汇点直接弄成这两个，又因为管理某一条边的点的办公室一定在某一个端点上，于是第一眼是考虑将一条边连成 $S-V-T$ 的形式，其中 $S,T$ 是两个端点，$V$ 是检查站编号，但是发现这样连的话要怎么割边才能满足题意？割掉一条的话相当于只是覆盖了 $S\to T$ 这条边，如果其他边想用这个检查站怎么办？

于是这里有一个经典的 trick 就是拆点，将每个检查站拆成入点和出点（假设为 $S',T'$），我们如果割掉这两个点之间的边相当于就是通知这个检查站，并且所有经过这条边（也即这个检查站出入点之间的边）会全部被覆盖，满足题意。我们为了防止其它非上述性质的边被割掉于是我们就将 $S\to S'$ 流量设为 $inf$，另一边同理。

然后跑一遍 Dinic 求出最小割即可。

总结连边方式：

- 对于每一个检查站 $P$，拆成入点和出点两个点且两个点间连容量为 $1$ 的边，表示割掉这条边后相当于通知了这个检查站。

- 对于每条边 $S\to T$，$S$ 向管理其的检查站的入点容量为 $inf$ 的边，其出点向 $T$ 连容量为 $inf$ 的边。

时间复杂度就是 Dinic 的复杂度。

code

```cpp
#include <bits/stdc++.h>
#define FASTIO ios::sync_with_stdio(0), cin.tie(nullptr), cout.tie(nullptr);
#define rep(i, j, k) for(int i = j; i <= k; ++i)
#define pre(i, j, k) for(int i = j; i >= k; --i)
#define pb push_back
#define PII pair<int, int>
#define fi first
#define se second
#define int long long
#define inf 0x3fffffff
#define repx(i, x) for(int i = head[x]; i; i = nxt[i])

using namespace std;
const int N = 4e5 + 5;

namespace ADD_EDGE {
	int nxt[N], head[N], val[N], to[N], tot = 1;

	void add(int u, int v, int w) {
		to[++tot] = v, val[tot] = w, nxt[tot] = head[u], head[u] = tot;
		to[++tot] = u, val[tot] = 0, nxt[tot] = head[v], head[v] = tot;
	}
}

using namespace ADD_EDGE;

int dis[N], vis[N], now[N], p[N], b[N];
int n, m, k, s, t, u, v, w, res;

bool bfs() {
	rep(i, 0, N - 1) dis[i] = inf;
	queue<int> q; q.push(s);
	dis[s] = 0, now[s] = head[s];
	while(q.size()) {
		int u = q.front(); q.pop();
		repx(i, u) {
			int v = to[i];
			if(val[i] > 0 && dis[v] == inf) {
				q.push(v);
				now[v] = head[v]; dis[v] = dis[u] + 1;
				if(v == t) return true;
			}
		}
	}
	return false;
} 

int dfs(int x, int sum) {
	if(x == t) return sum;
	int k = 0, res = 0;
	repx(i, x) {
		if(!sum) break;
		now[x] = i; int y = to[i];
		if(val[i] > 0 && dis[y] == dis[x] + 1) {
			k = dfs(y, min(sum, val[i]));
			if(k == 0) dis[y] = inf;
			val[i] -= k, val[i ^ 1] += k;
			res += k, sum -= k;
		}
	}
	return res;
}

void Dinic() {
	while(bfs()) res += dfs(s, inf);
}

signed main() {
	FASTIO
	
	cin >> n >> m >> k;
	s = 1, t = n;
	rep(i, 1, k) cin >> p[i], add(i + n, i + n + k, 1);
	rep(i, 1, m) 
		cin >> u >> v >> w, add(u, w + n, inf), add(w + n + k, v, inf);
	Dinic();
	cout << res;
	return 0; 
}
```
