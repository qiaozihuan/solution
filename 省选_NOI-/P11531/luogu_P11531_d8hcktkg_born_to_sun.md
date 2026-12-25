和别的题解不同的建模方法。

在尝试了各种图论中的算法都无法解决问题后，你想到了网络流。

进一步想，那应该就是最小割了。

考虑对每个检查站拆点为入点和出点，分别记为 $I_i,O_i$。

连边如下：

+ $I_i\rightarrow O_i$ 容量为 $1$
+ $p_i\rightarrow I_i$ 容量为 $+\infty$
+ $O_i\rightarrow p_i$ 容量为 $+\infty$

对于给定的 $m$ 条边，如果检查站在 $u$，连边 $O_i\rightarrow v$，否则连边 $u\rightarrow I_i$，自环不连边。

代码：
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=4e5+5;
const int S=2e6+5;
const int inf=1e9;
int n,m,k;
int head[N],len=1;
struct E{
	int to,next,w;
}e[S];
void add(int u,int v,int w){
	e[++len]=E{v,head[u],w};head[u]=len;
	e[++len]=E{u,head[v],0};head[v]=len;
}
int a[N];
int s,t;
int cur[N],dis[N];
int bfs(){
	for(int i=1;i<=t;i++) cur[i]=head[i],dis[i]=inf;
	dis[s]=0;
	queue<int> q;q.push(s);
	while(q.size()){
		int u=q.front();q.pop();
		for(int i=head[u];i;i=e[i].next){
			int v=e[i].to,w=e[i].w;
			if(w&&dis[v]>dis[u]+1){
				dis[v]=dis[u]+1;
				q.push(v);
				if(v==t) return 1;
			}
		}
	}return 0;
}
int dfs(int u,int rs){
	if(u==t) return rs;
	int ans=0;
	for(int i=cur[u];i;i=cur[u]=e[i].next){
		int v=e[i].to,w=e[i].w;
		if(w&&dis[v]==dis[u]+1){
			int d=dfs(v,min(rs,w));
			rs-=d;ans+=d;
			e[i].w-=d;
			e[i^1].w+=d;
			if(!rs) return ans;
		}
	}return ans;
}
int flow(){
	int ans=0;
	while(1){
		if(!bfs()) return ans;
		ans+=dfs(s,inf);
	}
}
signed main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin>>n>>m>>k;
	int c=max(n,k);
	s=c*3+1;t=s+1;
	add(s,c*2+1,inf);
	add(c*2+n,t,inf);
	for(int i=1;i<=k;i++){
		cin>>a[i];
		add(i,i+c,1);
		add(a[i]+c*2,i,inf);
		add(i+c,a[i]+c*2,inf);
	}
	for(int i=1;i<=m;i++){
		int u,v,id;cin>>u>>v>>id;
		if(u==v) continue;
		if(a[id]==u) add(id+c,v+2*c,inf);
		else add(u+2*c,id,inf);
	}
	cout<<flow();
	return 0;
}
```
