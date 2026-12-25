考虑使用总收益（工作的收益总和）减去最小割。

如何建图呢？首先，从源点向 $n$ 个工作分别连一条边，边权为 $x_i$，表示如果割掉这条边（即不做这个工作）就会减少 $x_i$ 的收益。

接着从 $n$ 个工作向对应需要的机器连一条边权为租用费用 $b_{i,j}$ 的边，表示如果割掉这条边（即选择租用）就需要付 $b_{i,j}$ 的租用费。（当没有这个操作的时候，其实中间的边权值都是无穷大，表示割不掉这条边，即必须对于每种工作购买相应的机器）

最后从 $m$ 台机器分别向 $T$ 连一条边权为 $y_i$ 的边，表示如果割掉这条边（即选择购买）就需要付 $y_i$ 的购买费。

![](https://cdn.luogu.com.cn/upload/image_hosting/o851ifq4.png?x-oss-process=image/resize,m_lfit,h_9999,w_9999)

跑一遍 Dinic 就结束了。

```
#include <iostream>
#include <queue>
#include <cstring>

#define inf 2147483647

using namespace std;

int n, m, s, t, tot, ans, head[5005], dis[5005], now[5005];

struct node {
	int v, nxt, w;
}p[5000005];

void addedge(int u, int v, int w) {
	p[++tot] = {v, head[u], w}, head[u] = tot;
	p[++tot] = {u, head[v], 0}, head[v] = tot;
}

bool bfs() {
	for(int i = s; i <= t; i++) dis[i] = -1;
	queue <int> q;
	dis[s] = 0;
	now[s] = head[s];
	q.push(s);
	while(!q.empty()) {
		int x = q.front();
		q.pop();
		for(int i = head[x]; ~i; i = p[i].nxt) {
			int v = p[i].v;
			if(dis[v] == -1 && p[i].w) {
				dis[v] = dis[x] + 1;
				now[v] = head[v];
				q.push(v);
				if(v == t) return true;
			}
		}
	}
	return false;
}

int dfs(int x, int sum) {
	if(x == t) return sum;
	int ans = 0;
	for(int i = now[x]; ~i && sum; i = p[i].nxt) {
		now[x] = i;
		int v = p[i].v;
		if(dis[v] == dis[x] + 1 && p[i].w) {
			int d = dfs(v, min(sum, p[i].w));
			p[i].w -= d;
			p[i ^ 1].w += d;
			sum -= d;
			ans += d;
		}
	}
	return ans;
}

int main() {
	ios::sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	memset(head, -1, sizeof(head));
	tot = 1;
	cin >> n >> m;
	s = 0, t = n + m + 1; 
	for(int i = 1; i <= n; i++) {
		int vt, tt;
		cin >> vt >> tt;
		ans += vt;
		addedge(s, i, vt);
		for(int j = 1; j <= tt; j++) {
			int a, b;
			cin >> a >> b;
			addedge(i, n + a, b);
		}
	}
	for(int i = 1; i <= m; i++) {
		int x;
		cin >> x;
		addedge(i + n, n + m + 1, x);
	}
	while(bfs()) {
		ans -= dfs(s, inf);
	}
	cout << ans;
}
```
