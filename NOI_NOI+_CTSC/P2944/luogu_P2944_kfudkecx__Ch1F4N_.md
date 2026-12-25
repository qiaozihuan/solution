考虑建立最小割模型。

不能到达牛棚说明路径被割断了，对于这样的点 $x$ 建边 $(x,t,inf)$。

由于是牧场被毁，所以考虑拆点 $(in_{u},out_{u},1)$，这条边被割说明牧场被毁。

点与点之间连为 $inf$ 的边，因为路径不会被破坏，跑一遍最小割即可得到答案。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int maxn = 4e5+114;
const int inf = 1e9+13;
int head[maxn],tot=1;
int dis[maxn];
int In[maxn],Out[maxn],cnt;
int n,m,q;
int S,T;
struct Node{
	int v,nxt,w;
}e[maxn<<2];
void add(int u,int v,int w){
	e[++tot].v=v;
	e[tot].nxt=head[u];
	e[tot].w=w;
	head[u]=tot;
	e[++tot].v=u;
	e[tot].nxt=head[v];
	e[tot].w=0;
	head[v]=tot;
} 
bool bfs(int s){
	for(int i=0;i<=cnt;i++) dis[i]=inf;
	queue<int> q;
	q.push(s);
	dis[s]=1;
	while(q.size()>0){
		int u=q.front();
		q.pop();
		for(int i=head[u];i;i=e[i].nxt){
			if(e[i].w==0) continue;
			int v=e[i].v;
			if(dis[v]!=inf) continue;
			dis[v]=dis[u]+1;
			if(v==T) return true;
			q.push(v);
		}
	}
	return false;
}
int dinic(int s,int flow){
	if(s==T) return flow;
	int res=flow;
	for(int i=head[s];i;i=e[i].nxt){
		int v=e[i].v;
		if(e[i].w==0||dis[v]!=dis[s]+1) continue;
		int del=dinic(v,min(res,e[i].w));
		res-=del;
		e[i].w-=del;
		e[i^1].w+=del;
		if(res==0) break;
	}
	return flow-res;
}
void build(){
	for(int i=1;i<=n;i++) In[i]=++cnt,Out[i]=++cnt;
	S=++cnt,T=++cnt;
	add(In[1],Out[1],inf);
	for(int i=2;i<=n;i++) add(In[i],Out[i],1);
	for(int i=1;i<=m;i++){
		int u,v;
		cin>>u>>v;
		if(u==v) continue; 
		add(Out[u],In[v],inf);
		add(Out[v],In[u],inf);
	}
	for(int i=1;i<=q;i++){
		int x;
		cin>>x;
		add(Out[x],T,inf),add(In[x],Out[x],inf);
	}
	add(S,In[1],inf);
}
signed main(){
	//freopen("T3.in","r",stdin);
	//freopen("T3.out","w",stdout);
	cin>>n>>m>>q;
	build();
	int ans=0;
	while(bfs(S)==true) ans+=dinic(S,inf);
	cout<<ans; 
}
/*
5 5 2
1 2
2 3
3 5
2 4
4 5
4
5
*/
```
