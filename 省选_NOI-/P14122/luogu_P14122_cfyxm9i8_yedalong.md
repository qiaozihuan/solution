[![](https://img.shields.io/badge/Luogu-P14122-blue?style=for-the-badge&logo=luogu)](https://www.luogu.com.cn/problem/P14122)

## Solution

红温了，因为一个小问题调了两个多小时。

一个典型 trick：$d_i-a_i$ 可以看作那个点向汇点连两条边，一条流量为 $a_i$，费用为 $0$，另一条流量正无穷，费用为 $1$。

然后对于一条边 $(u,v)$ 可以选择要么指 $u$ 要么指 $v$，给他做一个二选一即可，费用都为 $0$。

:::success[code]
```cpp line-numbers
#include <bits/stdc++.h>
using namespace std;
const int N=605;
struct node{int u,v,w,c;};
int flag[N],dis[N],tot,ans,T,n,m,x,y,s,t=N-4;
bool vis[N];
queue<int> q;
vector<node> edges;
vector<int> e[N],TT;
void add(int u,int v,int w,int c){
	edges.push_back({u,v,w,c});
	edges.push_back({v,u,0,-c});
	e[u].push_back(edges.size()-2);
	e[v].push_back(edges.size()-1);
}
bool bfs(){
	memset(dis,0x3f,sizeof dis);
	dis[s]=0,q.push(s);
	while(!q.empty()){
		int u=q.front();q.pop();
		vis[u]=0;
		for(auto to:e[u]){
			int v=edges[to].v;
			if(dis[v]>dis[u]+edges[to].c&&edges[to].w){
				dis[v]=dis[u]+edges[to].c;
				if(!vis[v]) q.push(v),vis[v]=1;
			}
		}
	}
	return dis[t]<1e9;
}
int dfs(int u,int flow){
	if(u==t) return flow;
	int sum=0;
	vis[u]=1;
	for(int i = flag[u];i<e[u].size();i++){
		flag[u]=i;
		int v=edges[e[u][i]].v;
		if(!vis[v]&&dis[v]==dis[u]+edges[e[u][i]].c&&edges[e[u][i]].w){
			int tmp=dfs(v,min(flow,edges[e[u][i]].w));
			flow-=tmp,sum+=tmp,edges[e[u][i]].w-=tmp,edges[e[u][i]^1].w+=tmp,ans+=edges[e[u][i]].c*tmp;
			if(!flow) break;
		}
	}
	vis[u]=0;
	if(!sum) dis[u]=-1;
	return sum;
}
int dinic(){
	while(bfs()){
		memset(flag,0,sizeof flag);
		dfs(s,1e9); 
	}
	return ans;
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>T;
	while(T--){
		edges.clear(),TT.clear();
		for(int i = s;i<=t;i++) e[i].clear();
		cin>>n>>m;
		for(int i = 1;i<=n;i++)
			cin>>x,add(i+m,t,x,0),add(i+m,t,1e9,1);
		for(int i = 1;i<=m;i++)
			cin>>x>>y,add(s,i,1,0),
			add(i,y+m,1,0),TT.push_back(edges.size()-2),
			add(i,x+m,1,0),TT.push_back(edges.size()-2);
		cout<<dinic()<<'\n',ans=0; 
		for(int i = 0;i<TT.size();i+=2){
			if(!edges[TT[i]].w) cout<<0;
			else cout<<1;
		}
		cout<<'\n'; 
	}
	return 0;
}
