>一切文字不如你鲜明
>
>侥幸写下什么也不足长留你的神情
>
>你是所有漫反射的光线 而我简出你身影
>
>你与每一个夏日遥相呼应

看到题面第一反应欧拉回路，认为入边和出边配对。想到每个点的出边可以任意重排，所以猜想倾向选与入边边权相同的边。但是原来建的图是源点向所有边权和为奇数的点连边，然后发现死了。

我们只需改为由源点向所有度数为奇数的点连边。

首先观察到每个点一定与奇数条边权为 $1$ 的边相邻，然后我们可以讨论一下：

如果一个点有奇数条边权为 $2$ 的边，那么只有一个 $2$ 和一个 $1$ 配对，符合要求。

如果一个点有偶数条边权为 $2$ 的边，那么这些边会互相抵消，我们再从源点向它连一条边权为 $1$ 的边，这样这条边会和 $1$ 配对，边权差也为 $1$。

显然度数为奇数的点有偶数个，所以源点度数一定为偶数，跑欧拉回路即可。

注意有些连通块没有度数为奇数的点，要单独跑一遍。

```cpp
#include<bits/stdc++.h>
bool Mst;
#define pii pair<int,int>
#define fi first
#define se second
#define pb push_back
#define rep(x,qwq,qaq) for(int x=(qwq);x<=(qaq);++x)
using namespace std;
#define maxn 1000010
int n,m;
vector<pii>g[2][maxn];
int cur[2][maxn];
bitset<maxn*4> vis,ans;
bitset<maxn>ok;
void dfs(int u,int in) {
	ok[u]=1;
	auto f=[&](int op)->void {
		auto &G=g[op][u];auto &Cur=cur[op][u];
		for(int i=Cur,k=G.size(); i<k; i=Cur) {
			++Cur;
			int v=G[i].fi,j=G[i].se;
			if(vis[abs(j)])continue;
			vis[abs(j)]=1;
			dfs(v,op);
			if(j<0)ans[-j]=1;
		}
	};
	f(in);f(in^1);
}
int deg[maxn];
bool Med;
signed main() {
	cerr<<(&Mst-&Med)/1024.0/1024.0<<" MB\n";
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	cin>>n>>m;
	for(int i=1,u,v,w; i<=m; ++i) {
		cin>>u>>v>>w;
		--w;
		g[w][u].push_back({v,i});
		g[w][v].push_back({u,-i});
		++deg[u],++deg[v];
	}
	int S=n+1;
	rep(i,1,n)if(deg[i]&1)g[0][S].push_back({i,i+m}),g[0][i].push_back({S,i+m});
	dfs(S,0);
	rep(i,1,n)if(!ok[i])dfs(i,0);
	rep(i,1,m)cout<<ans[i];
	return 0;
}
```
