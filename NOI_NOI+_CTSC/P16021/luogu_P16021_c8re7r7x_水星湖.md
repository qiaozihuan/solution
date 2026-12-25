如果确定了每个人放在哪，那么先把这些点合并然后跑最小生成树即可。这说明只有最小生成树上的边是有用的。

只考虑最小生成树，一条边的代价可以省下来当且仅当在合并这条边的时候，合并的两个集合至少有一个不存在选定的点。在 kruskal 重构树上考虑，就是这条边对应的 kruskal 重构书上的节点的左右子树至少有一个不存在选定的点。

注意到判定是否有解就是二分图最大匹配，考虑费用流。

「左右子树至少有一个不存在选定的点」这个限制不好通过建图满足，可以容斥成「左子树不存在」+「右子树不存在」-「当前子树不存在」，这样设 kruskal 重构树上一个点 $u$ 的子树内不存在选定的点，那么就对答案贡献 $val_u=w_{fa_u}-w_u\ge 0$。不存在这个限制也不好处理，可以把所有 $val_u$ 加起来，如果一个子树存在就减去 $val_u$。

由于所有 $val$ 都是正的，要减去就都是负的，$u$ 向 $fa_u$ 连 $(1,-val_u),(+\infty,0)$ 两条边。叶子下面再建一个二分图最大匹配的图。跑一遍最小费用最大流即可。

```cpp
#include <bits/stdc++.h>
using namespace std;

namespace z {

#define int long long
const int N = 5000 + 5;
struct MCMF {
	int n, m, s, t;
	struct Edge {
		int v, c, c0, w;
	} edge[300000];
	vector<int> p[N];
	void init(int n, int s, int t) {
		this->n = n;
		this->s = s;
		this->t = t;
		m = 0;
		for (int i = 1; i <= n; i++) p[i].clear();
	}
	void add(int u, int v, int c, int w) {
		p[u].push_back(m);
		edge[m++] = {v, c, c, w};
		p[v].push_back(m);
		edge[m++] = {u, 0, 0, -w};
	}
	int dis[N], cur[N], inq[N];
	bool spfa() {
		memset(dis, 0x3f, sizeof(dis));
		memset(inq, 0, sizeof(inq));
		dis[s] = 0;
		queue<int> q; q.push(s); inq[s] = 1;
		while(!q.empty()) {
			int u = q.front(); q.pop();
			inq[u] = 0;
			for(int id : p[u]) {
				auto &e = edge[id];
				if(e.c && dis[u] + e.w < dis[e.v]) {
					dis[e.v] = dis[u] + e.w;
					if(!inq[e.v]) q.push(e.v), inq[e.v] = 1;
				}
			}
		}
		return dis[t] < 1e9;
	}
	int delta = 0;
	int maxflow = 0, mincost = 0;
	int vis[N];
	bool dfs(int u, int flow) {
		vis[u] = 1;
		if(u == t) {
			delta = flow;
			maxflow += delta;
			return 1;
		}
		for(int i = cur[u]; i < p[u].size(); i++) {
            cur[u] = i;
			auto &e = edge[p[u][i]], &e1 = edge[p[u][i] ^ 1];
			if(e.c && dis[e.v] == dis[u] + e.w && !vis[e.v]) {
			    if(dfs(e.v, min(flow, e.c))) {
			    	e.c -= delta;
			    	e1.c += delta;
					mincost += delta * e.w;
                    vis[u] = 0;
			    	return 1;
			    }
			}
		}
		vis[u] = 0;
		return 0;
	}
	void mcmf() {
		while(spfa()) {
			memset(cur, 0, sizeof(cur));
			while(dfs(s, 1e18)) memset(vis, 0, sizeof(vis));
		}
	}
} f;
int W[N], fa[N], par[N], o[N];
int find(int x) {
    return fa[x] == x ? x : fa[x] = find(fa[x]);
} 
void main() {

	ios::sync_with_stdio(false);
	cin.tie(nullptr);cout.tie(nullptr);
	int n, m, k; cin >> n >> m >> k;
    vector<array<int, 3>> e;
	for(int i = 1; i <= m; i++) {
		int u, v, w; cin >> u >> v >> w;
        e.push_back({u, v, w});
	}
    for(int i = 1; i <= n; i++) 
        for(int j = i + 1; j <= n; j++) 
            e.push_back({i, j, (int)1e9});
    sort(e.begin(), e.end(), [&](auto a, auto b) {
        return a[2] < b[2];
    });
    int cnt = n, sum = 0;
    for(int i = 1; i <= n; i++) fa[i] = i;
    for(auto [u, v, w] : e) {
        if((u = find(u)) == (v = find(v))) continue;
        fa[u] = fa[v] = ++cnt;
        fa[cnt] = cnt;
        W[cnt] -= w;
        W[u] += w; W[v] += w;
        par[u] = par[v] = cnt;
    }
    int t = cnt; int s = cnt + k + 1 + n; 
    f.init(s, s, t);
    for(int i = 1; i < cnt; i++) {
        sum += W[i];
        f.add(i, par[i], 1, -W[i]);
        f.add(i, par[i], 1e9, 0);
    }
    for(int i = 1; i <= n; i++) o[i] = ++cnt, f.add(o[i], i, 1, 0);
    for(int i = 1; i <= k; i++) {
        ++cnt; int x; cin >> x;
        f.add(s, cnt, 1, 0);
        for(int j = 1; j <= x; j++) {
            int p; cin >> p;
            f.add(cnt, o[p], 1, 0);
        }
    }
	f.mcmf();
    int ans = sum + f.mincost;
    cerr << sum << ' ' << f.mincost << " " << ans << '\n';;
    if(ans < 1e7 && f.maxflow == k) cout << ans << '\n';
    else cout << -1 << '\n';
}

#undef int

}


int main()
{
	z::main();
	return 0;
}
```
