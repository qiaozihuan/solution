这也太难写了。

首先可以发现，一个显然的性质是，如果不删最短路上的边，最短路不会变大。

看起来好像是一句废话，但是实际上是有用的。这启示了先把最短路拎出来做。

拎出来显然是跑一个 dij 就可以解决的。现在剩下的问题是，如果删边，新的最短路会怎么样。

一个简单的想法是，令 $f_i$ 表示删去最短路上第 $i$ 条边，剩余的最短路长度。

那这个怎么做呢。可以发现新最短路是形如，$s\rightarrow u \Rightarrow v \rightarrow t$，其中 $\rightarrow$ 表示原最短路上的路径，$\Rightarrow$ 表示不在原最短路（$s$ 到 $t$）上的路径。

然后可以发现一个很好的性质，对于一条边 $u \Rightarrow v$，这条边所在的最优路径一定是 $s$ 走最短路走到 $u$（注意这里是 $s$ 到 $u$ 的最短路而非 $s$ 到 $t$ 的最短路），走这条边到 $v$，再走到 $t$。

那么，这条边可能对删哪些边有贡献呢？根据前面的性质，假设这条边在 $s \rightarrow u' \Rightarrow v' \rightarrow t$，那么 $u' \rightarrow v'$ 的边删去是不影响的。所以会对这部分有贡献。

怎么维护这部分呢？很容易就可以想到线段树。维护一下 $s \rightarrow t$ 上所有边的顺序。如果觉得不方便完全可以基于点，从 $1$ 开始，每条边对应到一个点上。

由于查询只有最后这一次，实际上可以不打懒标记，但是我习惯了，就打了（

当然需要特判的是，如果最后取到的新最短路和原最短路长度相等，删任意一条边都不影响，此时需要输出 $m$。

还需要特判的是，如果 $n=1$，线段树维护的边是 $0$ 条，有可能会寄掉，需要特判。

代码是有的，但是我想应该不会有人愿意看。不过删掉大量调试信息之后稍微能看了一点。

```cpp
#include<bits/stdc++.h>
using namespace std;
int n, m, dis[100005], ddis[100005], ppre[100005], L[100005], R[100005], dfn[100005], tim, res[100005];
int pre[100005];
bool vis[100005], bel[1000005], ins[100005], inn[100005];
unordered_set<int> S;
vector< pair<int, int> > G[100005];
struct ed{
	int v, id, val;
};
vector<ed> G2[100005];
vector<int> tr[100005], trr[100005];
vector<int> lis;
//map<pair<int, int>, bool> bel;
map<pair<int, int>, int> val;
priority_queue< pair<int, int> > Q;
void dijkstra(int s){
	for (int i = 1; i <= n; i++)
		dis[i] = 0x3f3f3f3f, vis[i] = 0;
	dis[s] = 0;
	Q.push({0, s});
	while (!Q.empty()){
		int u = Q.top().second;
		Q.pop();
		vis[u] = 1;
		for (auto tmp : G[u]){
			int v = tmp.first, c = tmp.second;
			if (vis[v])
				continue;
			if (dis[v] > dis[u] + c){
				dis[v] = dis[u] + c;
				pre[v] = u;
				Q.push({-dis[v] * 2 - inn[v], v});
			}
		}
	}
}
void glis(int u){
	dfn[u] = ++tim;
	lis.emplace_back(u);
	ins[u] = 1;
	for (auto tmp : G2[u]){
		int v = tmp.v;
		if (ppre[v] == u && inn[v] && !ins[v] && ddis[u] + tmp.val + dis[v] == dis[1]){
			bel[tmp.id] = 1;
			glis(v);
			break;
		}
	}
	if (lis[lis.size() - 1] != n){
		lis.emplace_back(n);
		dfn[n] = ++tim;
	}
}
void dfs(int u, int fa){
	L[u] = fa;
	for (auto v : tr[u]){
		if (S.find(v) != S.end())
			continue;
		dfs(v, fa);
	}
}
void ddfs(int u, int fa){
	R[u] = fa;
	for (auto v : trr[u]){
		if (S.find(v) != S.end())
			continue;
		ddfs(v, fa);
	}
}
struct sgt{
	int tr[400005], lzy[400005];
	void pup(int u){
		tr[u] = min(tr[u << 1], tr[u << 1 | 1]);
	}
	void build(int u, int l, int r){
		lzy[u] = 0x3f3f3f3f;
		if (l == r){
			tr[u] = 0x3f3f3f3f;
			return;
		}
		int mid = (l + r) >> 1;
		build(u << 1, l, mid);
		build(u << 1 | 1, mid + 1, r);
		pup(u);
	}
	void pdn(int u){
		tr[u << 1] = min(tr[u << 1], lzy[u]);
		tr[u << 1 | 1] = min(tr[u << 1 | 1], lzy[u]);
		lzy[u << 1] = min(lzy[u << 1], lzy[u]);
		lzy[u << 1 | 1] = min(lzy[u << 1 | 1], lzy[u]);
		lzy[u] = 0x3f3f3f3f;
	}
	void upd(int u, int l, int r, int L, int R, int x){
		if (l > R || r < L)
			return;
		if (L <= l && r <= R){
			tr[u] = min(tr[u], x);
			lzy[u] = min(lzy[u], x);
			return;
		}
		int mid = (l + r) >> 1;
		pdn(u);
		upd(u << 1, l, mid, L, R, x);
		upd(u << 1 | 1, mid + 1, r, L, R, x);
		pup(u);
	}
	int qry(int u, int l, int r, int L, int R){
		if (l > R || r < L)
			return 0x3f3f3f3f;
		if (L <= l && r <= R){
			return tr[u];
		}
		int mid = (l + r) >> 1;
		pdn(u);
		return min(qry(u << 1, l, mid, L, R), qry(u << 1 | 1, mid + 1, r, L, R));
	}
	void pans(int u, int l, int r){
		if (l == r){
			res[l] = tr[u];
			return;
		}
		int mid = (l + r) >> 1;
		pdn(u);
		pans(u << 1, l, mid);
		pans(u << 1 | 1, mid + 1, r);
	}
}Sgt;
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0);cout.tie(0);
	cin >> n >> m;
	for (int i = 1; i <= m; i++){
		int u, v, c;
		cin >> u >> v >> c;
		G[u].emplace_back(make_pair(v, c));
		G[v].emplace_back(make_pair(u, c));
		G2[u].emplace_back((ed){v, i, c});
		G2[v].emplace_back((ed){u, i, c});
	}
	dijkstra(1);
	for (int i = 1; i <= n; i++)
		ddis[i] = dis[i];
	for (int u = 1; u <= n; u++)
		if (pre[u])
			tr[pre[u]].emplace_back(u);
	int awa = n;
	while (awa){
		inn[awa] = 1;
		awa = pre[awa];
		if (pre[awa] == awa && awa){
			exit(200);
		}
	}
	for (int u = 1; u <= n; u++){
		ppre[u] = pre[u];
		pre[u] = 0;
	}
	dijkstra(n);
	for (int u = 1; u <= n; u++)
		if (pre[u])
			trr[pre[u]].emplace_back(u);
	glis(1);
	for (auto u : lis)
		S.insert(u);
	for (auto u : lis)
		dfs(u, u);
	reverse(lis.begin(), lis.end());
	for (auto u : lis)
		ddfs(u, u);
	reverse(lis.begin(), lis.end());
	Sgt.build(1, 1, tim);
	for (int u = 1; u <= n; u++){
		for (auto tmp : G2[u]){
			int v = tmp.v, c = tmp.val;
			if (!bel[tmp.id]){
				if (L[u] && dfn[R[v]] != 1 && dfn[L[u]] <= dfn[R[v]] - 1){
					Sgt.upd(1, 1, tim, dfn[L[u]], dfn[R[v]] - 1, ddis[u] + c + dis[v]);
				}
			}
		}
	}
	Sgt.pans(1, 1, tim);
	sort(res + 1, res + tim);
	reverse(res + 1, res + tim);
	if (tim == 1){
		cout << "0 1";
		exit(0);
	}
	if (res[1] == dis[1]){
		cout << res[1] << " " << m;
		return 0;
	}
	int tot = 0;
	for (int i = 1; i < tim; i++)
		if (res[i] == res[1])
			tot++;
	cout << res[1] << " " << tot;
	return 0;
}
```
