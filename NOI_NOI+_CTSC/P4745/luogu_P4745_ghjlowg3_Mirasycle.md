设 $f_u$ 表示 $u$ 到终点所需要的最少抽票数。

在某点抽票之后有两种策略，一种是直接走，还有一种是重新抽。于是根据两种策略可以列出一下转移方程，

$$f_u=1+\sum\limits_{(u,v)\in E}\dfrac{\min(f_u,f_v)}{d_u}$$

可以发现这个取 $\min$ 非常影响推导，我们可以按照 Dijkstra 的顺序来转移就能消除 $\min$ 了。

可是我们不可能一次性就遍历某点的所有出边，所以在某些 $v$ 没有更新 $u$ 的时候，$\min(f_u,f_v)$ 就取 $f_u$。这也保证了当 $f_u$ 被当作最小值取出的时候，它的值是正确的，因为当 $f_u$ 为最小值的时候，$\min(f_u,f_v)=f_u$。

时间复杂度 $O((n+m)\log m)$。


```cpp
#include<bits/stdc++.h>
#define pb emplace_back
#define fi first
#define se second
#define mp make_pair
using namespace std;
typedef long long ll;
const int maxn=3e5+10;
void cmax(int &x,int y){ x=x>y?x:y; }
void cmin(int &x,int y){ x=x<y?x:y; }
vector<int> G[maxn]; int c[maxn];
double f[maxn],s[maxn];
int n,m,vis[maxn],deg[maxn];
priority_queue<pair<double,int> > q;
void Dijkstra(){
	f[n]=0; q.push(mp(0,n));
	while(!q.empty()){
		int u=q.top().se; q.pop();
		if(vis[u]) continue; vis[u]=1;
		for(auto v:G[u]){
			if(vis[v]) continue;
			c[v]++; s[v]+=f[u];
			f[v]=(deg[v]+s[v])/c[v];
			q.push(mp(-f[v],v));
		}
	}
}
int main(){
	cin>>n>>m;
	for(int i=1;i<=m;i++){
		int u,v; cin>>u>>v;
		G[u].pb(v); G[v].pb(u);
		deg[u]++; deg[v]++;
	}
	Dijkstra(); printf("%.7lf",f[1]);
	return 0;
}
```
