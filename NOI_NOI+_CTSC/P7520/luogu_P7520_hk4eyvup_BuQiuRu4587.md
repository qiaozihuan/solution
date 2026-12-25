显然先建出支配树，由于数据范围很小，我们可以使用 $O(n^2)$ 的算法完成。

具体来说，我们先计算每一个点的支配点集，可以通过暴力枚举一个点，然后删掉它，看看 $1$ 不能走到哪些点。

然后对于一个点的支配点集中，找到距离它最近的那一个，显然这个支配点就是这个点在树上的父亲。

建树完成后，考虑一次询问的答案。

显然 $x\to y$ 是必须走的，要不然就对支配树形态没有影响了，所以我们一定是先 $1\to x,x\to y$ 再由 $y$ 去其他点上。

对于原图上的边 $y\to z$，如果 $z$ 的父亲在 $1\to x$ 路径上，那么这一步的决策是没有意义的，我们依然会经过原本 $z$ 支配点集中的所有点才能到达 $z$。否则，我们必然改变 $z$ 的支配点集。

发现这个过程完全可以迭代，让 $z$ 再去找其他点就好了，所以我们只需要先把 $1\to x$ 这条“毛毛虫”打上标记，钦定这些点不可经过，然后再以 $y$ 为起点 bfs，所有可以走到的节点，都是答案。

复杂度为 $O(n^2+nq)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
int n,m,q;
vector<int> e[3005],E[3005];
bool vis[3005];
void dfs(int now,int del){
	if(now==del) return ;
	vis[now]=1;
	for(int u:e[now]){
		if(vis[u]) continue;
		dfs(u,del);
	}
}
int dis[3005];
void bfs(int s){
	fill(dis+1,dis+1+n,1e9);
	dis[s]=0;
	queue<int> q;q.push(s);
	while(!q.empty()){
		int now=q.front();q.pop();
		for(int u:E[now]){
			if(dis[u]>dis[now]+1){
				dis[u]=dis[now]+1;
				q.push(u);
			}
		}
	}
}
vector<int> vec[3005];
int fa[3005];
struct edge{
	int from,to;
}ee[3005];int head[3005],Stree;
void addedge(int x,int y){
	ee[++Stree].to=y;
	ee[Stree].from=head[x],head[x]=Stree;
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	cin>>n>>m>>q;
	while(m--){
		int x,y;cin>>x>>y;
		e[x].push_back(y),E[y].push_back(x);
	}
	for(int i=1;i<=n;i++){
		memset(vis,0,sizeof(vis));
		dfs(1,i);
		for(int j=1;j<=n;j++){
			if(!vis[j]&&i!=j) vec[j].push_back(i);
		}
	}
	for(int i=2;i<=n;i++){
		bfs(i);
		int minn=1e9,pos=0;
		for(int u:vec[i]){
			if(dis[u]<minn){
				minn=dis[u];
				pos=u;
			}
		}
		fa[i]=pos;
		addedge(pos,i);
	}
	while(q--){
		int x,y;cin>>x>>y;
		memset(vis,0,sizeof(vis));
		queue<int> q;
		while(1){
			for(int i=head[x];i;i=ee[i].from){
				int u=ee[i].to;
				vis[u]=1;
			}
			vis[x]=1;
			if(x==1) break; 
			x=fa[x];
		}
		if(vis[y]){
			cout<<0<<'\n';
			continue;
		}
		q.push(y);
		vis[y]=1;
		int ans=1;
		while(!q.empty()){
			int now=q.front();
			q.pop();
			for(int u:e[now]){
				if(vis[u]) continue;
				vis[u]=1;
				ans++;
				q.push(u);
			}
		}
		cout<<ans<<'\n';
	}
}
/*
*/
```
