## 题意描述
优化下面代码：
```cpp
#include<bits/stdc++.h>
using namespace std;
int n,m,u,v,w,a[2010][2010],b[2010][2010],inf=0x3f3f3f3f,cnt;
int main(){
	scanf("%d%d",&n,&m);
	for(int i=1;i<=n;i++)
		for(int j=1;j<=n;j++)
			a[i][j]=(i==j?0:inf);
	while(m--){
		scanf("%d%d%d",&u,&v,&w);
		a[u][v]=w;
	}
	memcpy(b,a,sizeof(a));
	for(int x=1;x<=n;x++)
		for(int y=1;y<=n;y++)
			for(int z=1;z<=n;z++)
				a[y][z]=min(a[y][z],a[y][x]+a[x][z]);
	for(int y=1;y<=n;y++)
		for(int z=1;z<=n;z++)
			for(int x=1;x<=n;x++)
				b[y][z]=min(b[y][z],b[y][x]+b[x][z]);
	for(int i=1;i<=n;i++)
		for(int j=1;j<=n;j++)
			if(a[i][j]!=b[i][j])
				cnt++;
	printf("%d",cnt);
}
```
即给定 $n$ 个点 $m$ 条边的有向图，求一个错误的 Floyd 会算错几对点对的最短路长度。

$n\le2000,m\le3000$。

## 题解
显然，我们跑 $n$ 次 Dijkstra 求出全源最短路。然后考虑错误的 Floyd。

由于一对点 $(y,z)$ 只会在枚举到它们时被每个 $x$ 松弛一遍，以后就不再碰它，因此这对点被松弛时是否算对就决定了最后是否算对。

![](https://cdn.luogu.com.cn/upload/image_hosting/ak7uczb6.webp)

设 $ans_{y,z}$ 表示目前 $(y,z)$ 间最短路是否算对。$x$ 能成功松弛 $(y,z)$ 当且仅当 $(y,x)$ 和 $(x,z)$ 都算对了，且 $x$ 在 $y\sim z$ 间的最短路上。初始时 $ans_{y,z}$ 为真，当且仅当以下任何一项成立：
1. $y=z$。
2. 存在边 $(y,z)$ 且边权等于 $y\sim z$ 间真实的最短路。
3. $(y,z)$ 本来就无法到达，即真实的最短路为正无穷。

设 $f_{y,z,x}$ 表示 $y\sim z$ 间的最短路上是否可能经过 $x$。设 $dis_{z}$ 为从 $y$ 起的最短路，我们在反图上枚举 $z$ 的每个前驱 $pre$，边权为 $w$，若 $dis_{pre}+w=dis_z$，则转移 $f_{y,pre,x}\to f_{y,z,x}$。把 $f$ 开成 `bitset`，则转移为：
$$f_{y,z}=f_{y,z}\,\operatorname{or}\,f_{y,pre}$$
初始值 $f_{y,z,z}=1$。转移时懒得写拓扑排序的话可以直接记忆化搜索。

考虑转移 $ans$。根据刚才的分析，$ans_{y,z}$ 为真，当且仅当存在 $x$ 满足 $ans_{y,x}\,\operatorname{and}\,ans_{x,z}\,\operatorname{and}\,f_{y,z,x}$。尝试 `bitset` 优化，设 $s_{y,x}=ans_{y,x}$ 为以 $y$ 开头的答案，$t_{z,x}=ans_{x,z}$ 为以 $z$ 结尾的答案，这样就能写出转移：
$$ans_{y,z}=any(s_y\,\operatorname{and}\,t_z\,\operatorname{and}\,f_{y,z})$$
其中 $any$ 表示存在一位为真。

注意到 $f$ 是三维的，空间无法开下，因此我们压掉第一维，改为一行一行填。

时间复杂度 $O(\frac{n^2(n+m)}{\omega})$。

```cpp
#include<bits/stdc++.h>
using namespace std;
int n,m,u,v,w,dis[2010][2010],inf=0x3f3f3f3f,vis[2010],ans[2010][2010],cnt;
bitset<2010> f[2010],s[2010],t[2010];
vector<pair<int,int> > e[2010],inv[2010];
priority_queue<pair<int,int> > q;
void dij(int u,int *dis){
	for(int i=1;i<=n;i++) dis[i]=inf;
	dis[u]=0;
	memset(vis,0,sizeof(vis));
	q.push({0,u});
	while(!q.empty()){
		int u=q.top().second;
		q.pop();
		if(vis[u]) continue;
		vis[u]=1;
		for(auto it:e[u]){
			int v=it.first,w=it.second;
			if(dis[v]>dis[u]+w){
				dis[v]=dis[u]+w;
				q.push({-dis[v],v});
			}
		}
	}
}
void upd(int u,int v){
	ans[u][v]=1;
	s[u][v]=1;
	t[v][u]=1;
}
bitset<2010> dfs(int s,int u){
	if(vis[u]) return f[u];
	f[u].reset();
	f[u][u]=1;
	for(auto it:inv[u]){
		int v=it.first,w=it.second;
		if(dis[s][v]+w==dis[s][u]) f[u]|=dfs(s,v);
	}
	vis[u]=1;
	return f[u];
}
int main(){
	scanf("%d%d",&n,&m);
	while(m--){
		scanf("%d%d%d",&u,&v,&w);
		e[u].push_back({v,w});
		inv[v].push_back({u,w});
	}
	for(int u=1;u<=n;u++){
		dij(u,dis[u]);
		upd(u,u);
		for(auto it:e[u]){
			int v=it.first,w=it.second;
			if(dis[u][v]==w) upd(u,v);
		}
		for(int v=1;v<=n;v++)
			if(dis[u][v]==inf)
				upd(u,v);
	}
	for(int y=1;y<=n;y++){
		memset(vis,0,sizeof(vis));
		for(int z=1;z<=n;z++) dfs(y,z);
		for(int z=1;z<=n;z++)
			if((s[y]&t[z]&f[z]).any())
				upd(y,z);
	}
	for(int u=1;u<=n;u++)
		for(int v=1;v<=n;v++)
			if(!ans[u][v])
				cnt++;
	printf("%d",cnt);
}
```
