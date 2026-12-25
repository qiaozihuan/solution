发现题解中没有用 vector 写的，~~赶紧来水一发~~。

[题目传送门](https://www.luogu.com.cn/problem/P4553)

# 思路
- 明显此题是费用流，先看一下费用流模版。

```cpp
inline bool Spfa(){
	f(i,S,T) dis[i]=LLONG_MAX,vis[i]=cur[i]=0;
	queue<int> q; q.push(S); dis[S]=0; vis[S]=1;
	while(!q.empty()){
		int p=q.front(); q.pop(); vis[p]=0;
		for(auto y:vec[p]) if(y.val&&dis[y.to]>dis[p]+y.cost){
			dis[y.to]=dis[p]+y.cost;
			if(!vis[y.to]) q.push(y.to),vis[y.to]=1;
		}
	}
	return dis[T]!=LLONG_MAX;
}
inline int dfs(int x,int inc){
	if(x==T) return inc;
	int delta=inc;	vis[x]=1;
	f(i,cur[x],(int)vec[x].size()-1){
		cur[x]=i;
		if(dis[vec[x][i].to]==dis[x]+vec[x][i].cost&&vec[x][i].val&&!vis[vec[x][i].to]){
			int d=dfs(vec[x][i].to,min(delta,vec[x][i].val));
			vec[x][i].val-=d; vec[vec[x][i].to][vec[x][i].id].val+=d;
			delta-=d; if(!d) dis[vec[x][i].to]=LLONG_MAX;
			if(!delta) break;
		}
	} vis[x]=0;
	return inc-delta;
}
inline void Dinic(){
	while(Spfa()) ans+=dfs(S,LLONG_MAX)*dis[T];
	write(ans);
}
```
- 总所周知，网络流的模版很简单，关键是建图，可以想到将几个国家拆点，然后源点连出边（流量为到该国的最大人数，费用为零），入边连汇点（流量为到该国的最大人数，费用为零），一个出边连另一个入边（流量为正无穷，费用为机票费），新建一个 $M$ 节点由入边连一条边（流量为正无穷，费用为零），再从源点连 $M$（流量为 $m$，费用为零）。建边代码如下。
```cpp
inline void add(int u,int v,int w,int c){Uto=vec[u].size(),Vto=vec[v].size(),vec[u].push_back({v,w,c,Vto}),vec[v].push_back({u,0,-c,Uto});}
```
这样此题就结束了。

# Code

```cpp
#include<bits/stdc++.h>
#define int long long
#define endl "\n"
#define f(i,j,k) for(int i=j;i<=k;i++)
#define F(i,j,k) for(int i=j;i>=k;i--)
using namespace std;
const int maxn=3e3+10;
inline int read(){
	int x=0,f=1;char ch=getchar();
	while (ch<'0'||ch>'9'){if (ch=='-') f=-1;ch=getchar();}
	while (ch>='0'&&ch<='9'){x=x*10+ch-48;ch=getchar();}
	return x*f;
}
inline void write(int x){
	if(x<0) {x=~(x-1); putchar('-');}
	if(x>9) write(x/10);
	putchar(x%10+'0');
}
int n=read(),m=read(),cost,Uto,Vto,cur[maxn],dis[maxn],S=0,T=n*2+2,M=n*2+1,vis[maxn],ans;
struct node{int to,val,cost,id;}; vector<node> vec[maxn];
inline void add(int u,int v,int w,int c){Uto=vec[u].size(),Vto=vec[v].size(),vec[u].push_back({v,w,c,Vto}),vec[v].push_back({u,0,-c,Uto});}
inline bool Spfa(){
	f(i,S,T) dis[i]=LLONG_MAX,vis[i]=cur[i]=0;
	queue<int> q; q.push(S); dis[S]=0; vis[S]=1;
	while(!q.empty()){
		int p=q.front(); q.pop(); vis[p]=0;
		for(auto y:vec[p]) if(y.val&&dis[y.to]>dis[p]+y.cost){
			dis[y.to]=dis[p]+y.cost;
			if(!vis[y.to]) q.push(y.to),vis[y.to]=1;
		}
	}
	return dis[T]!=LLONG_MAX;
}
inline int dfs(int x,int inc){
	if(x==T) return inc;
	int delta=inc;	vis[x]=1;
	f(i,cur[x],(int)vec[x].size()-1){
		cur[x]=i;
		if(dis[vec[x][i].to]==dis[x]+vec[x][i].cost&&vec[x][i].val&&!vis[vec[x][i].to]){
			int d=dfs(vec[x][i].to,min(delta,vec[x][i].val));
			vec[x][i].val-=d; vec[vec[x][i].to][vec[x][i].id].val+=d;
			delta-=d; if(!d) dis[vec[x][i].to]=LLONG_MAX;
			if(!delta) break;
		}
	} vis[x]=0;
	return inc-delta;
}
inline void Dinic(){
	while(Spfa()) ans+=dfs(S,LLONG_MAX)*dis[T];
	write(ans);
}
inline void work(){
	f(i,1,n) cost=read(),add(S,i,cost,0),add(i+n,T,cost,0),add(M,i+n,LLONG_MAX,0);
	add(S,M,m,0);
	f(i,1,n-1) f(j,i+1,n){
		cost=read(); if(cost==-1) continue;
		add(i,j+n,LLONG_MAX,cost);
	}
	Dinic();
}
signed main(){work();return 1^1;}
```
