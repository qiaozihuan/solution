因为每条雪道必须被清理一次，并且可以被清理无限次，所以考虑上下界网络流。

首先，建立超级源点，向每个点连一条下界为 $0$，上界为无限大的边。

对于每个斜坡，可以连一条下界为 $1$，上界为无限大的边。

建立超级汇点，每个点向汇点连一条下界为 $0$，上界为无限大的边。

然后求上下界最小流即可。

```cpp
//Dinic 算法  
#include<bits/stdc++.h>
using namespace std;
#define int long long
int n,m,s,t,S,T;
int head[10010],to[20010],nxt[20010],val[20010],tot=1;
void add(int u,int v,int w){
	to[++tot]=v,val[tot]=w;
	nxt[tot]=head[u];
	head[u]=tot;
}
int maxflow,dis[10010],now[10010];
bool vis[10010];
bool bfs(){
	queue<int>q;
	memset(vis,0,sizeof vis);
	vis[s]=1,dis[s]=0,now[s]=head[s];
	q.push(s);
	while(!q.empty()){
		int u=q.front();
		q.pop();
		for(int i=head[u];i;i=nxt[i]){
			if(vis[to[i]] || !val[i]) continue;
			now[to[i]]=head[to[i]];
			dis[to[i]]=dis[u]+1,vis[to[i]]=1;
			q.push(to[i]);
			if(to[i]==t) return 1;
		}
	}
	return 0;
}
int dinic(int x,int flow){
	if(x==t) return flow;
	int rest=flow;
	for(int i=now[x];i && rest;i=nxt[i]){
		now[x]=i;
		if(dis[to[i]]!=dis[x]+1 || !val[i]) continue;
		int v=dinic(to[i],min(rest,val[i]));
		if(!v) dis[to[i]]=0;
		val[i]-=v,val[i^1]+=v;
		rest-=v;
	}
	return flow-rest;
}
int V[100010];
signed main() {
	cin>>n;
	S=0,T=n+1;
	s=n+2,t=n+3;
	for(int i=1;i<=n;i++){
		add(S,i,1e15),add(i,S,0);
		add(i,T,1e15),add(T,i,0);
		int k;
		cin>>k;
		for(int j=1;j<=k;j++){
			int x;
			cin>>x;
			add(i,x,1e15-1),add(x,i,0);
			V[i]--,V[x]++;
		}
	}
	int sum=0;
	for(int i=1;i<=n;i++) if(V[i]>0) add(s,i,V[i]),add(i,s,0),sum+=V[i];else if(V[i]<0) add(i,t,-V[i]),add(t,i,0);
	add(T,S,1e15),add(S,T,0);
	int flow=0;
	while(bfs()) while(flow=dinic(s,1e18)) maxflow+=flow;
	if(maxflow<sum) cout<<"No solution.";
	else{
		s=T,t=S;
		int ans=val[tot];
		val[tot]=val[tot^1]=0;
		maxflow=0;
		while(bfs()) while(flow=dinic(s,1e18)) maxflow+=flow;
		cout<<ans-maxflow;
	}
	return 0;
}
```
