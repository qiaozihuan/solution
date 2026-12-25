容易发现需要求全源汇最小割（最大流）。首先跑 $O(n^2)$ 次网络流的做法显然会超时，因为时间复杂度 $O(n^4m)=4.437053125\times10^{15}$。

于是就需要请出我们的大杀器：最小割树了。

最小割树的原理其实非常好理解，大致基于如下分析：

假如有一个大小为 $f$ 的割可以割开 $u$ 和 $v$，那么它也可以割开割集两边的任意点。因此，我们可以想到一种建树方法：

对于每一个计算出来的最小割，我们可以用树上的一条边来抽象这个割，这条边的两边分别为割集的两边所代表的节点，边权为这个割的大小，接着继续分治建树。

可以画一些图来帮助理解（边默认为双向边）：

下面是初始状态：

![](https://cdn.luogu.com.cn/upload/image_hosting/lxjhlve8.png)

假设第一次我们计算 $1\to 2$ 的割，容易得到最小割为 $6$，更新最小割树：

![](https://cdn.luogu.com.cn/upload/image_hosting/1w6yh5mx.png)

再次计算 $1\to 3$ 最小割可以得到 $7$ 的最小割值，更新最小割树如下：

![](https://cdn.luogu.com.cn/upload/image_hosting/wvchfj0a.png)

最后再计算 $3\to 4$ 最小割，得到最终的最小割树：

![](https://cdn.luogu.com.cn/upload/image_hosting/fw9ags3l.png)

容易发现现在每个点对之间的最小边权就是两两之间最小割。接下来我们分析一下复杂度：

显然需要跑 $n-1$ 次网络流，时间复杂度 $O(n^3m)=5.2200625\times10^{12}$，这个数字看起来很大，但是 dinic 跑不满，直接写即可。我的最小割树写法最大点只有 $600$ 多毫秒。

::::success[code]
```cpp
#include <bits/stdc++.h>
#define fi first
#define se second
#define endl '\n' 
using namespace std;
const int N = 850 + 10;
const int M = 8500 + 10;
const int INF = 0x3f3f3f3f;
int n, m;
struct edge {
	int to, w, nex;
	void init(int _t, int _w, int _n) { to = _t; w = _w; nex = _n; }
} e[M * 2];
int tot, head[N];
struct e2 {
	int u, v, w;
	void init(int _u, int _v, int _w) { u = _u; v = _v; w = _w; }
} ebuf[M];
void rebuild() {
	tot = -1;
	memset(head, -1, sizeof head);
	for(int i = 1; i <= m; i++) {
		int u = ebuf[i].u, v = ebuf[i].v, w = ebuf[i].w;
		e[++ tot].init(v, w, head[u]);
		head[u] = tot;
		e[++ tot].init(u, w, head[v]);
		head[v] = tot;
	}
}
int S, T, cur[N], dis[N];
queue<int> q;
bool bfs() {
	memset(dis, 0, sizeof dis);
	q.push(S);
	dis[S] = 1;
	while(!q.empty()) {
		int u = q.front();
		q.pop();
		for(int i = head[u]; i != -1; i = e[i].nex) {
			int v = e[i].to;
			if(!dis[v] && e[i].w) {
				dis[v] = dis[u] + 1;
				q.push(v);
			}
		}
	}
	return dis[T] != 0;
}
int dfs(int u, int flow) {
	if(u == T) return flow;
	int delta = flow;
	for(int &i = cur[u]; i != -1; i = e[i].nex) {
		int v = e[i].to;
		if(dis[v] == dis[u] + 1 && e[i].w) {
			int f = dfs(v, min(delta, e[i].w));
			delta -= f;
			e[i].w -= f;
			e[i ^ 1].w += f;
			if(delta == 0) break;
		}
	}
	return flow - delta;
}
int dinic() {
	int mflow = 0;
	while(bfs()) {
		memcpy(cur, head, sizeof cur);
		mflow += dfs(S, INF);
	}
	return mflow;
}
vector<pair<int, int> > vt[N];
int v[N], lv[N], rv[N];
void build(int l, int r) {
	if(l >= r) return;
	rebuild();
	S = v[l]; T = v[l + 1];
	int mf = dinic();
	vt[S].push_back(make_pair(T, mf));
	vt[T].push_back(make_pair(S, mf));
	int ltot = 0, rtot = 0;
	for(int i = l; i <= r; i++) {
		if(dis[v[i]]) lv[++ ltot] = v[i];
		else rv[++ rtot] = v[i];
	}
	for(int i = 1; i <= ltot; i++) v[l + i - 1] = lv[i];
	for(int i = 1; i <= rtot; i++) v[l + ltot + i - 1] = rv[i];
	build(l, l + ltot - 1);
	build(l + ltot, r);
}
int cut[N][N];
bool vis[N];
void dfs2(int s, int u) {
	vis[u] = true;
	if(u == s) cut[u][u] = INF;
	for(int i = 0; i < vt[u].size(); i++) {
		int v = vt[u][i].fi, w = vt[u][i].se;
		if(!vis[v]) {
			cut[s][v] = min(cut[s][u], w);
			dfs2(s, v);
		}
	}
}
unordered_map<int, bool> buc;
int main() {
	ios :: sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	cin >> n >> m;
	for(int i = 1; i <= m; i++) {
		int u, v, w;
		cin >> u >> v >> w;
		ebuf[i].init(u, v, w);
	}
	for(int i = 1; i <= n; i++) v[i] = i;
	build(1, n);
	for(int i = 1; i <= n; i++) {
		memset(vis, false, sizeof vis);
		dfs2(i, i);
	}
	int ans = 0;
	for(int i = 1; i <= n; i++)
		for(int j = i + 1; j <= n; j++)
			if(!buc[cut[i][j]]) {
				ans ++;
				buc[cut[i][j]] = true;
			}
	cout << ans << endl;
	return 0;
}
```
::::
