这紫吗。

## 分析

先求 $d_{x,y,0/1}$ 表示从 $x$ 走到 $y$ 的最短路、次短路。

把 $u - v$ 之间的边长度增加 $2$，有：

1. 存在一条最短路不经过这条边。最短路长度不变。
2. 所有最短路都经过这条边，且存在一条不经过这条边的次短路。最短路变为：$\min(d_{1,n,1},d_{1,n,0}+2)$。
3. 所有最短路都经过这条边，且所有次短路都经过这条边。因为第 $3$ 短路长度 $D$ 满足 $D \ge d_{1,n,0}+2$，所以可以不管。最短路变为 $d_{1,n,0}+2$。

那么我们只需要判断某条边是否在最短路图、次短路图，某条边是否一定被经过即可。维护最短路，次短路数量就行了。时间复杂度 $O(n\log n)$。

## 代码

```cpp

const int N=3e5+10,inf=1e18,p=1e9+7;
int n,m;
struct node{ int v,w,id; };
vector<node> e[N];
bool ans[N];
int dis[2][N][2],c[2][N][2],vis[N][2];

il void dij(int s,int op){
	for(re int i=1;i<=n;++i)
	for(re int j=0;j<=1;++j){
		vis[i][j]=0;
		dis [op][i][j]=inf;
		c[op][i][j]=0;
	}
	priority_queue<pii,vector<pii>,greater<pii>> q;
	q.push({0,{0,s}}),dis[op][s][0]=0,c[op][s][0]=1;
	while(!q.empty()){
		pii x=q.top();q.pop(); int u=x.y.y;//cout<<u<<"da\n";
		if(vis[u][x.y.x]) continue;
		vis[u][x.y.x]=1;
		for(auto [v,w,id]:e[u]){
			if(dis[op][v][0]>dis[op][u][x.y.x]+w){
				dis[op][v][1]=dis[op][v][0],
				c[op][v][1]=c[op][v][0];
				dis[op][v][0]=dis[op][u][x.y.x]+w;
				c[op][v][0]=c[op][u][x.y.x];
				q.push({dis[op][v][0],{0,v}});
				q.push({dis[op][v][1],{1,v}});
			}
			else if(dis[op][v][0]==dis[op][u][x.y.x]+w){
				c[op][v][0]=(c[op][v][0]+c[op][u][x.y.x])%p;
			}
			else if(dis[op][v][1]>dis[op][u][x.y.x]+w){
				dis[op][v][1]=dis[op][u][x.y.x]+w;
				c[op][v][1]=c[op][u][x.y.x];
				q.push({dis[op][v][1],{1,v}});
			}
			else if(dis[op][v][1]==dis[op][u][x.y.x]+w){
				c[op][v][1]=(c[op][v][1]+c[op][u][x.y.x])%p;
			}
		}
	}
	return ;
}

il void solve(){
	n=rd,m=rd;
	for(re int i=1;i<=max(n,m);++i){
		e[i].clear();
		ans[i]=0;
	}
	for(re int i=1;i<=m;++i){
		int u=rd,v=rd,w=rd;
		e[u].push_back({v,w,i}),
		e[v].push_back({u,w,i});
	}
	dij(1,0),dij(n,1);
	for(re int u=1;u<=n;++u)
	for(auto [v,w,id]:e[u]){
		if(dis[0][u][0]+w+dis[1][v][0]>dis[0][n][0]) continue;
		if(c[0][u][0]*c[1][v][0]%p!=c[0][n][0]) continue;
		int Dis=min(dis[0][u][0]+w+dis[1][v][1],dis[0][u][1]+w+dis[1][v][0]);
		int C=
			((dis[0][u][0]+w+dis[1][v][1]==Dis)*(c[0][u][0]*c[1][v][1]%p)+
			 (dis[0][u][1]+w+dis[1][v][0]==Dis)*(c[0][u][1]*c[1][v][0]%p))%p;
		if(Dis==dis[0][n][1]&&C==c[0][n][1]) continue;
		if(min(dis[0][n][1],dis[0][n][0]+2)!=dis[0][n][0]+1) continue;
		ans[id]=1;
	} int c=0;
	for(re int i=1;i<=m;++i) c+=ans[i];
	cout<<c<<"\n";
	for(re int i=1;i<=m;++i) if(ans[i]) cout<<i<<" ";cout<<"\n";
    return ;
}
```
