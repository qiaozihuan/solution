我们先考虑没有点权的情况，这时求的是仙人掌的最大独立集。

和没有上司的舞台一样，我们考虑类似 Tarjan 的 dfs 方式。

由于仙人掌图的特性，由 $u$ 遍历到一个遍历过的点 $v$ 就说明两点在一个环上，且两点之间的所有点恰好构成了这个环。

不需要真的像 Tarjan 那样缩点找出点双，直接在遇到一个环的时候，强制钦定当前点 $u$，选或不选（不选不用钦定），从环底 $v$ 开始重新 DP 就好。

每个环被访问一次，最多有约 $2n$ 次访问，时间复杂度为 $O(n)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
struct edge{int u,v,nxt;}E[2000005];
int head[1000005],tote=0,n,m,fa[1000005],dfn[1000005],low[1000005],tdfn=0,f[1000005][2],g[1000005][2];
void ae(int u,int v){E[++tote]=(edge){u,v,head[u]};head[u]=tote;}
bool vis[1000005];
int solve(int top,int bot){
	int u=fa[bot];
	int lst=bot;
	while(lst!=top){
		g[u][0]=f[u][0]-max(f[lst][0],f[lst][1]);
		g[u][1]=f[u][1]-f[lst][0];
		lst=u,u=fa[u];
	}
	g[bot][0]=f[bot][0];
	g[bot][1]=-1000005;
	lst=bot,u=fa[bot];
	while(lst!=top){
		g[u][0]+=max(g[lst][0],g[lst][1]);
		g[u][1]+=g[lst][0];
		lst=u,u=fa[u];
	}
	return g[top][1];
}
void Tarjan(int u,int Fa){
	fa[u]=Fa;
	dfn[u]=low[u]=++tdfn;
	vis[u]=1;
	f[u][0]=0,f[u][1]=1;
	for(int e=head[u],v;e;e=E[e].nxt){
		v=E[e].v;if(v==Fa)continue;
		if(!vis[v]){
			Tarjan(v,u);
			low[u]=min(low[u],low[v]);
			f[u][0]+=max(f[v][0],f[v][1]);
			f[u][1]+=f[v][0];
		}else{
			low[u]=min(low[u],dfn[v]);
			if(dfn[v]>dfn[u])f[u][1]=solve(u,v);
		}
	}
}
int main(){
	cin>>n>>m;
	for(int i=1,u,v;i<=m;i++){
		cin>>u>>v;
		ae(u,v);ae(v,u);
	}
	Tarjan(1,0);
	cout<<max(f[1][0],f[1][1]);
	return 0;
}
```

加上点权，就是把第 29 行的 
```cpp 
f[u][1]=1;
```
改为
```cpp 
f[u][1]=a[i];
```
就行了。

完整的 code：

```cpp
#include<bits/stdc++.h>
using namespace std;
struct edge{int u,v,nxt;}E[2000005];
int head[1000005],tote=0,n,m,fa[1000005],dfn[1000005],low[1000005],tdfn=0,f[1000005][2],g[1000005][2],a[1000005];
void ae(int u,int v){E[++tote]=(edge){u,v,head[u]};head[u]=tote;}
bool vis[1000005];
int solve(int top,int bot){
	int u=fa[bot];
	int lst=bot;
	while(lst!=top){
		g[u][0]=f[u][0]-max(f[lst][0],f[lst][1]);
		g[u][1]=f[u][1]-f[lst][0];
		lst=u,u=fa[u];
	}
	g[bot][0]=f[bot][0];
	g[bot][1]=-1000005;
	lst=bot,u=fa[bot];
	while(lst!=top){
		g[u][0]+=max(g[lst][0],g[lst][1]);
		g[u][1]+=g[lst][0];
		lst=u,u=fa[u];
	}
	return g[top][1];
}
void Tarjan(int u,int Fa){
	fa[u]=Fa;
	dfn[u]=low[u]=++tdfn;
	vis[u]=1;
	f[u][0]=0,f[u][1]=a[u];
	for(int e=head[u],v;e;e=E[e].nxt){
		v=E[e].v;if(v==Fa)continue;
		if(!vis[v]){
			Tarjan(v,u);
			low[u]=min(low[u],low[v]);
			f[u][0]+=max(f[v][0],f[v][1]);
			f[u][1]+=f[v][0];
		}else{
			low[u]=min(low[u],dfn[v]);
			if(dfn[v]>dfn[u])f[u][1]=solve(u,v);
		}
	}
}
int main(){
	cin>>n>>m;
	for(int i=1,u,v;i<=m;i++){
		cin>>u>>v;
		ae(u,v);ae(v,u);
	}
	for(int i=1;i<=n;i++)cin>>a[i];
	Tarjan(1,0);
	cout<<max(f[1][0],f[1][1]);
	return 0;
}
```
