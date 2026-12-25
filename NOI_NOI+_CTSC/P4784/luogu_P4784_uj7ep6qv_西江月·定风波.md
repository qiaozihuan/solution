没想明白为什么这道题会在最小生成树题单里，好像主流是最短路？

这道题是一道不太板的模板题，是树形 dp、状压 dp、最短路的综合应用。

我们用 $f_{i,S}$ 表示以 $i$ 为根的子树，要达到 $S$ 的状态，所需的费用。

这里讲一下 $S$ 是什么。

因为 $k$ 很小，所以我们就用集合 $S$ 表示状态，$S$ 的第 $j$ 位表示是否取到第 $j$ 个主要城市。

那么我们可以求得状态转移方程。

$f_{i,S} = \min\{f_{i,S},f_{i,T}+f_{i,S-T}\}$。这里的 $T$ 是 $S$ 的子集。既然是子集，那么就可以用异或来表示。

接下来是一个大问题：怎么把当前节点的值传给其他节点？

其实不难发现，有这样一个方程：$f_{i,S}=\min\{f_{i,S},f_{j,S}+dis_{i,j}\}$。其中 $dis_{i,j}$ 表示 $i$ 到 $j$ 的距离。我们跑一遍最短路，就可以实现了。

最终答案当然是 $f_{i,U}$（$U$ 表示全集）的最小值。

如果上面的看懂了，应该就不需要代码的注释了。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int n, m, k;
int vis[114514];
int f[114514][32];
int ans = LLONG_MAX;
struct node{
	int v, w;
};
struct node2{
	int u, v;
	bool operator < (node2 b) const {
		return this->v > b.v;
	}
};
vector<node>G[114514];
priority_queue<node2>q;
void dijk(int s){//最短路，传给其余节点
	memset(vis, 0, sizeof vis);
	while (!q.empty()){
		node2 tmp = q.top();
		q.pop();
		int u = tmp.u;
		if (vis[u])
			continue;
		vis[u] = 1;
		for (node vv : G[u])
			if (f[vv.v][s] > f[u][s] + vv.w){
				f[vv.v][s] = f[u][s] + vv.w;
				q.push({vv.v, f[vv.v][s]});
			}
	}
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0);cout.tie(0);
	memset(f, 0x3f3f3f3f, sizeof f);
	cin >> n >> k >> m;
	for (int i = 1; i <= k; i++){
		int x;
		cin >> x;
		f[x][1 << i - 1] = 0;//单个节点当然不需要花费
	}
	for (int i = 1; i <= m; i++){
		int u, v, c;
		cin >> u >> v >> c;
		G[u].push_back({v, c});
		G[v].push_back({u, c});
	}
	for (int i = 1; i < (1 << k); i++){
		for (int k = 1; k <= n; k++){
		    for (int j = i & (i - 1); j ;j = i & (j - 1))
		    	f[k][i] = min(f[k][i], f[k][j] + f[k][i ^ j]);
		    if (f[k][i] < 0x3f3f3f3f3f3f3f3fll)
				q.push({k, f[k][i]});
		}//第一个状态转移方程
		dijk(i);
	}
	for (int i = 1; i <= n; i++)
		ans = min(ans, f[i][(1 << k) - 1]);
	cout << ans;
}
```

其实这就是【模板】最小斯坦纳树。
