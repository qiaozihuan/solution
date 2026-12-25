网络流模板题，主要就是建图的问题。

我们钦定源点为 $s$，汇点为 $t$，每个英雄编号 $1\sim n$，怪兽的编号为 $n+1\sim n+m$。如果没有药水的存在，我们直接从源点向每个英雄连边，容量为 $1$，表示每个英雄最多只能杀一个怪兽。然后和怪兽之间为二分图的关系，直接建图。最后怪兽向汇点连一条容量为 $1$ 的边，表示一个怪兽只能被杀 $1$ 次，跑一边 Dinic 即可。

考虑加入药水，我们只需要从源点连一个容量为 $k$ 的变边，表示有 $k$ 瓶药水，然后和英雄连边，容量为 $1$，表示每个勇士只能多杀一个怪，跑一遍 Dinic 即可。

:::info[code]
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=3010,M=5e5+6;
int n,m,k,s,t;
struct Edge{int v,nxt,flow,cap;}e[M<<1];
int h[N],cur[N],idx;
const int inf=0x3f3f3f3f;
int dep[N];
void add(int u,int v,int w){
	e[idx].v=v,e[idx].cap=w,e[idx].nxt=h[u],h[u]=idx++;
	swap(u,v);
	e[idx].v=v,e[idx].cap=0,e[idx].nxt=h[u],h[u]=idx++;
};
bool BFS(){
	queue<int>q;
	memset(dep,0,sizeof dep);
	dep[s]=1;q.push(s);
	while(!q.empty()){
		int u=q.front();q.pop();
		for(int i=h[u];i!=-1;i=e[i].nxt){
			int v=e[i].v;
			if((!dep[v])&&(e[i].cap>e[i].flow)){
				dep[v]=dep[u]+1;
				q.push(v);
			}
		}
	}
	return dep[t];
}
int DFS(int u,int flow){
	if((u==t)||(!flow))return flow;
	int ret=0;
	for(int&i=cur[u];i!=-1;i=e[i].nxt){
		int v=e[i].v,d;
		if((dep[v]==dep[u]+1)&&
		   (d=DFS(v,min(flow-ret,e[i].cap-e[i].flow)))){
			ret+=d;
			e[i].flow+=d;
			e[i^1].flow-=d;
			if(ret==flow)return ret;
		}
	}
	return ret;
}
int Dinic(){
	int Maxflow=0;
	while(BFS()){
		memcpy(cur,h,sizeof(cur));
		Maxflow+=DFS(s,inf);
	}
	return Maxflow;
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	memset(h,-1,sizeof h);
	cin>>n>>m>>k;
	for(int i=1,t,x;i<=n;i++){
		cin>>t;
		while(t--){cin>>x;add(i,n+x,1);}
	}
	s=0,t=n+m+1;int tmp=n+m+2;
	for(int i=1;i<=n;i++)add(s,i,1);
	add(s,tmp,k);
	for(int i=1;i<=n;i++)add(tmp,i,1);
	for(int i=1;i<=m;i++)add(n+i,t,1);
	cout<<Dinic()<<endl;
    return 0;
}
`````
:::
