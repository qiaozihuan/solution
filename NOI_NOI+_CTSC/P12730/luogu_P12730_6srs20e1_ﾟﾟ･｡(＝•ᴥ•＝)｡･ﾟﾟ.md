脑子还是太笨了，这种题想了两天。这水平也没谁了。

我们设计一个状态 $dp_i$ 表示在 $i$ 的子树中选择覆盖范围不重叠的餐厅的最大权值。

如果不选择以 $i$ 为最高点的餐厅，此时我们记 $s_i=\sum_{u\in\operatorname{son}_i}dp_u$，则 $dp_i=s_i$。

如果选择了某个最高点为 $i$ 的餐厅 $k$，设 $R_k$ 为餐厅 $k$ 的覆盖范围。对于 $R_k$ 内部的结点 $x$，不能再以 $x$ 为根求解子问题了。但对于 $y\notin R_k,\operatorname{fa}_y\in R_k$ 的结点，可以获得 $dp_y$ 的收益。所以选择餐厅 $k$ 是 $dp_i=s_i+g_k+\sum_{u\in R_k\setminus\{u\}}(s_u-dp_u)$

综上
$$
dp_i=s_i+\max\left(0,\max_{k的d_k级祖先=i}\left(g_k+\sum_{u\in R_k\setminus\{u\}}\left(s_u-dp_u\right)\right)\right)
$$

然后我们发现 $\sum_{u\in R_k\setminus\{u\}}\left(s_u-dp_u\right)$ 并不好求。

我们现在的需求是两个操作：

1. 加入一个 $val_x=s_x-dp_x$
2. 查询以 $c_x$ 为中心，距离 $c_x$ 是 $d_x$ 以内的 $val$ 和。

为了维护这玩意，我们建立点分树，每个重心维护两个权值树状数组，分别求出当前分治区域内结点到该节点的距离前缀和，以及到该节点在点分树上的父亲的距离的前缀和。

代码：
```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
int n,m,N,rt,deep[100005],st[100005][25],sz[100005],vis[100005],cdfa[100005],maxn[2][100005],s[100005],dp[100005];
vector<int> e[100005],tree[2][100005];
vector<pair<int,int> > v[100005];
vector<tuple<int,int,int> > r[100005];
void upd(int x,int d,int k,int ty){
	x++;
	while (x < tree[ty][k].size()){
		tree[ty][k][x] += d;
		x += x & -x;
	}
}
int query(int x,int k,int ty){
	x++;
	int ans = 0;
	while (x > 0){
		ans += tree[ty][k][x];
		x -= x & -x;
	}
	return ans;
}
void dfs(int x,int fa){
	for (auto i : e[x]) if (i != fa){
		st[i][0] = x;
		deep[i] = deep[x] + 1;
		dfs(i,x);
	}
}
int lca(int x,int y){
    if (deep[x] < deep[y]) swap(x,y);
    int cnt = deep[x] - deep[y];
    for (int i = 20;i >= 0;i--) if (cnt >= (1 << i)){
        cnt -= (1 << i);
        x = st[x][i];
    }
    if (x == y) return x;
    for (int i = 20;i >= 0;i--){
        if (st[x][i] == st[y][i]) continue;
        x = st[x][i];
        y = st[y][i];
    }
	return st[x][0];
}
int dist(int u,int v){
	return deep[u] + deep[v] - deep[lca(u,v)] * 2;
}
int kthanc(int x,int k){
	for (int i = 20;i >= 0;i--) if (k >= (1 << i)){
		k -= (1 << i);
		x = st[x][i];
	}
	return x;
}
void getrt(int x,int fa){
	sz[x] = 1;
	int maxn = 0;
	for (auto i : e[x]) if (!vis[i] && i != fa){
		getrt(i,x);
		maxn = max(maxn,sz[i]);
		sz[x] += sz[i];
	}
	if (max(maxn,N - sz[x]) <= N / 2) rt = x;
}
void getsz(int x,int fa){
	N++;
	for (auto i : e[x]) if (!vis[i] && i != fa) getsz(i,x);
}
void getmaxdis(int x,int fa,int dis,int &maxdis){
	maxdis = max(maxdis,dis);
	for (auto i : e[x]) if (!vis[i] && i != fa) getmaxdis(i,x,dis + 1,maxdis);
}
void dfs2(int x){
	vis[x] = true;
	getmaxdis(x,-1,0,maxn[0][x]);
	tree[0][x].resize(maxn[0][x] + 5);
	if (cdfa[x]){
		maxn[1][x] = maxn[0][x] + dist(x,cdfa[x]);
		tree[1][x].resize(maxn[1][x] + 5);
	}
	for (auto i : e[x]) if (!vis[i]){
		N = 0;
		getsz(i,-1);
		getrt(i,-1);
		cdfa[rt] = x;
		dfs2(rt);
	}
}
void upd2(int x,int val){
	for (int i = 0;i < v[x].size();i++){
		upd(v[x][i].second,val,v[x][i].first,0);
		if (i != v[x].size() - 1) upd(v[x][i + 1].second,val,v[x][i].first,1);
	}
}
int query2(int x,int d){
	int ans = 0;
	for (int i = 0;i < v[x].size();i++) if (v[x][i].second <= d){
		ans += query(min(d - v[x][i].second,maxn[0][v[x][i].first]),v[x][i].first,0);
		if (i) ans -= query(min(d - v[x][i].second,maxn[1][v[x][i - 1].first]),v[x][i - 1].first,1);
	}
	return ans;
}
void dfs3(int x,int fa){
	for (auto i : e[x]) if (i != fa){
		dfs3(i,x);
		s[x] += dp[i];
	}
	int maxx = 0;
	for (auto i : r[x]) maxx = max(maxx,get<2>(i) + query2(get<0>(i),get<1>(i)));
	dp[x] = s[x] + maxx;
	upd2(x,-maxx);
}
main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	cin >> n >> m;
	N = n;
	for (int i = 1;i < n;i++){
		int u,v;
		cin >> u >> v;
		e[u].push_back(v);
		e[v].push_back(u);
	}
	st[1][0] = 1;
	dfs(1,-1);
	for (int j = 1;j <= 20;j++) for (int i = 1;i <= n;i++) st[i][j] = st[st[i][j - 1]][j - 1];
	getrt(1,-1);
	dfs2(rt);
	for (int i = 1;i <= n;i++){
		int tmp = i;
		while (tmp){
			v[i].push_back({tmp,dist(i,tmp)});
			tmp = cdfa[tmp];
		}
	}
	for (int i = 1;i <= m;i++){
		int c,d,g;
		cin >> c >> d >> g;
		r[kthanc(c,d)].push_back(make_tuple(c,d,g));
	}
	dfs3(1,-1);
	cout << dp[1];
	return 0;
}
```
写完已经似了。
