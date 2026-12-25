神秘题，代码写了一坨。

我们快速意识到如果这个图是一个树，并且最后要求走到 $1$ 那答案就是 $2 \sum w$。

然后我们意识到如果不要求走到 $1$ 并且图是一个树，只需要减去 $1$ 为起点的最长简单路径，只需要维护一个 $dep_u = dep_{fa_u} + w(fa_u, u)$ 然后从答案中减去最大的即可。

然后你发现如果搬到这个每条边都只在一个环的图上，其实比较类似的。

如果最终要回到 $1$，就是，所有树边要走两遍，但是环只需要走一遍。

即，答案为 $\sum_{e \in \text{cyc}} w_e + 2\sum_{e \notin \text{cyc}} w_2$。

然后你发现，如果你最终停在 $u$，最终有一条路径 $u \rightarrow v_1 \rightarrow \cdots \rightarrow v_k \rightarrow 1$ 没走，那么这些路径上的边在最优情况下，肯定是形如：

1. 如果这条边属于某个环，答案加上 $w$。
2. 如果这条边不属于某个环上，答案减去 $w$。

于是你发现这等价于将环边边权取反之后求 $1$ 为起点的最长简单路径。

转化成，非环边取反之后的最短简单路径。

然后我发现，这不就是本场比赛的 [H](https://www.luogu.com.cn/problem/P17639) 吗？这些环边就是所谓的双向边，缩掉这些环边之后就是一个树，而树上显然是定向的。

然而在此之前我思考 H 无果，但是队友 koukou 过了 H，于是我要来了队友的代码。
其实就是，我们对于环内部做 `dijkstra`，外部直接用树是一个拓扑图的性质做。

具体的，我们将缩点后的图（树）做一遍 dfs 并在遍历到每一个点的时候将 $u$ 代表的联通块内部做 `dijkstra`。

而一个阻挡了我做 H 的东西，就是我们 `dijkstra` 的时候，其实可以在初始的 `queue` 里面加入多个元素。

给出疑似最石山代码。

```cpp
/*
<DATETIME>
珍爱生命，远离 guessing
珍爱生命，远离 ad-hoc
珍爱生命，远离 greedy
珍爱生命，远离 string
珍爱生命，远离 flow
珍爱生命，远离 dynamic programming
珍爱生命，远离 interaction
珍爱生命，远离 constructive algorithms
珍爱生命，远离 probability
Computers Are Fast Now
*/
#include <bits/stdc++.h>
using namespace std;

#define ll long long
#define int long long
#define pii pair<int, int>
#define fi first
#define se second
const int N = 5e5 + 5, M = 1e6 + 5;
const int inf = 1e9, mod = 998244353;
const ll INF = 1e18, RMX = 2324814;
mt19937 rd(time(0));
uniform_int_distribution<int> dist(0, RMX);

int n, m, dis[N];
bool vis[N], cir[N];
int qwq[N], dep[N], cnt[N], p[N];
array<int, 3> edg[N];
vector <array<int, 3>> g[N], gg[N];
vector <int> ggg[N];

void dfs(int f, int u){
	dep[u] = dep[f] + 1;
	vis[u] = 1;
	for (auto [v, w, id] : g[u]){
		if (v != f){
			if (vis[v]){
				if (dep[v] < dep[u]){
					cnt[u] ++ ;
					cnt[v] -- ;
					cir[id] = 1;
				}
			}
			else{
				qwq[v] = id;
				dfs(u, v);
			}
		}
	}
}
void calc(int f, int u){
	for (auto [v, w, id] : g[u]){
		if (v != f && qwq[v] == id){
			calc(u, v);
			cnt[u] += cnt[v];
		}
	}
	if (cnt[u]){
		cir[qwq[u]] = 1;
	}
}

int find(int x){
	if (p[x] != x){
		p[x] = find(p[x]);
	}
	return p[x];
}
void merge(int x, int y){
	int px = find(x), py = find(y);
	if (px != py){
		p[px] = py;
	}
}

vector <int> nod[N];


void dijkstra(int bel){
	priority_queue <pii, vector <pii>, greater <pii>> q;
	for (auto i : nod[bel]){
		if (dis[i] < INF){
			q.push({dis[i], i});
		}
	}
	while (q.size()){
		auto [d, u] = q.top();
		q.pop();
		for (auto [v, w, id] : g[u]){
			if (find(v) == bel && dis[v] > dis[u] + w){
				dis[v] = dis[u] + w;
				q.push({dis[v], v});
			}
		}
	}
}

bool viS[N];
void Dfs(int f, int u){
	dijkstra(u);
	
	for (auto v : ggg[u]){
		if (v != f){
			viS[v] = 1;
		}
	}
	for (auto [uu, v, w] : gg[u]){
		if (viS[find(v)]){
			dis[v] = min(dis[v], dis[uu] + w);
		}
	}
	for (auto v : ggg[u]){
		if (v != f){
			viS[v] = 0;
		}
	}
	for (auto v : ggg[u]){
		if (v != f){
			Dfs(u, v);
		}
	}
}

signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    
    cin >> n >> m;
    for (int i = 1; i <= m; i ++ ){
		int u, v, w;
		cin >> u >> v >> w;
		g[u].push_back({v, w, i});
		g[v].push_back({u, w, i});
		edg[i] = {u, v, w};
	}

	dfs(0, 1);
	//for (int i = 1; i <= n; i ++ ){
		//dis[i] = -INF;
	//}
	//for (int i = 1; i <= n; i ++ ){
		//cout << qwq[i] << " ";
	//}
	//cout << "\n";
	//for (int i = 1; i <= n; i ++ ){
		//cout << cnt[i] << " ";
	//}
	//cout << "\n";
	calc(0, 1);
	
	int res = 0;
	for (int i = 1; i <= n; i ++ ){
		p[i] = i;
	}
	for (int i = 1; i <= m; i ++ ){
		//cout << cir[i] << " ";
		if (cir[i]){
			res += edg[i][2];
			merge(edg[i][0], edg[i][1]);
		}
		else{
			res += edg[i][2] * 2;
		}
	}
	//cout << "\n";
	//for (int i = 1; i <= n; i ++ ){
		//cout << cnt[i] << " ";
	//}
	//cout << "\n";
	
	for (int i = 1; i <= n; i ++ ){
		nod[find(i)].push_back(i);
	}
	for (int i = 1; i <= n; i ++ ){
		for (auto &[v, w, id] : g[i]){
			if (!cir[id]){
				w = -w;
			}
			
			gg[find(i)].push_back({i, v, w});
			if (find(i) != find(v)){
				ggg[find(i)].push_back(find(v));
			}
		}
	}
	
	for (int i = 1; i <= n; i ++ ){
		dis[i] = INF;
	}
	dis[1] = 0;
	Dfs(0, find(1));
	
	//int mx = 0;
	//for (int i = 1; i <= n; i ++ ){
		//mx = max(mx, dis[i]);
	//}
	//int mx = max(dis[1], *max_element(diss + 1, diss + n + 1));
	res += min(0ll, *min_element(dis + 1, dis + n + 1));
	cout << res << "\n";
}
```
