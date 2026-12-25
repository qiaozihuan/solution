+ [原题链接](https://www.luogu.com.cn/problem/P2402)

## 题目大意

有 $n$ 块田地，第 $i$ 块田地上有 $s_{i}$ 头牛和能容纳 $p_{i}$ 头牛的牛棚，田地和田地之间有 $m$ 条无向边连接，经过每条边都需要一定的时间，求出全部牛都进入牛棚的最少时间。

## 建模

我们先想一个简单的问题，给你一个定值 $k$，让你判断在 $k$ 时间内能否让所有的牛都进入牛棚。

首先每个田地之间的最短路都可以求出来，毕竟 $n \le 200$。

下面建立最小割模型，将源点与每块田地建边，流量为田地上的牛的数量，每个田地上的牛棚向汇点连边，流量为牛棚的容量。若一个田地到另一个田地的距离小于 $k$，则一块的田地与另一块的牛棚建边，流量为无穷大（注意自己也要和自己建边）。最后跑最大流，也就是最小割，最小割割掉的边就是牛经过的边，若最小割等于牛的总数，则可行，否则不行。

举个例子：

![栗子](https://gitcode.net/mjsdnz/picture/-/raw/master/%E9%A2%98%E8%A7%A3/graph.png)

通过上面的简化问题我们可以很快发现，我们只要将 $k$ 二分即可找到全部牛都进入牛棚的最少时间。

## 代码:

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
const int N=2e3+10;
const int M=2e5+10;
const int inf=5e18;
const int MX=2e17;
int head[N];
int now[N];
int dep[N];
int cnt=1;
struct edge{
	int u, v, c, nxt;
	edge(int u=0,int v=0,int c=0,int nxt=0):u(u),v(v),c(c),nxt(nxt){}
}e[M];
void ADD(int u,int v,int c){
	cnt++;
	e[cnt]=edge(u,v,c,head[u]);
	head[u]=cnt;
}
void add_edge(int u,int v,int c){
	ADD(u,v,c);
	ADD(v,u,0);
}
int n,m;
int s,t;
vector<pair<int,int>>g[205];
int dis[205][205];
struct Node{
	int num,dis;
	Node(int num,int dis):num(num),dis(dis){}
	bool operator<(const Node &a)const{
		return dis>a.dis;
	}
}; 
void dj(int x){
	for(int i=1;i<=n;i++) dis[x][i]=inf;
	dis[x][x]=0;
	priority_queue<Node>q;
	q.push(Node(x,dis[x][x]));
	while(q.size()){
		int u=q.top().num;
		q.pop();
		for(auto e:g[u]){
			int v=e.first;
			int val=e.second;
			if(dis[x][v]>dis[x][u]+val){
				dis[x][v]=dis[x][u]+val;
				q.push(Node(v,dis[x][v]));
			}
		}
	}
}
int a[N],b[N];
void init(){
	memset(head,0,sizeof head);
	cnt=1;
	for(int i=1;i<=n;i++) {
		add_edge(s,i,a[i]);
		add_edge(i+n,t,b[i]);
	}
}
bool bfs(){
	memset(dep,0,sizeof dep);
	memcpy(now,head,sizeof head);
	queue<int>q;
	dep[s]=1;
	q.push(s);
	while(!q.empty()){
		int u=q.front();
		q.pop();
		for(int i=head[u];i;i=e[i].nxt){
			int v=e[i].v;
			int c=e[i].c;
			if(dep[v]||!c) continue;
			dep[v]=dep[u]+1;
			q.push(v);
		}
	}
	return dep[t]!=0;
}
int dfs(int u,int t,int flow){
	if(u==t) return flow;
	int nowflow=0;
	for(int i=now[u];i&&nowflow<flow;i=e[i].nxt){
		int v=e[i].v;
		int c=e[i].c;
		now[u]=i;
		if(dep[v]!=dep[u]+1||!c)continue;
		int ff=dfs(v,t,min(c,flow-nowflow));
		if(ff) e[i].c-=ff,e[i^1].c+=ff,nowflow+=ff;
		else dep[v]=0;
	}
	return nowflow;
}
int maxflow(){
	int ans=0;
	while(bfs()){
		int nowflow;
		while((nowflow=dfs(s,t,inf))) ans+=nowflow;
	}
	return ans;
}
signed main(){
	int sum=0;
	cin>>n>>m;
	s=n*2+1,t=n*2+2;
	for(int i=1;i<=n;i++){
		cin>>a[i]>>b[i];
		sum+=a[i];
	}
	for(int i=1;i<=m;i++){
		int uu,vv,val;
		cin>>uu>>vv>>val;
		g[uu].push_back({vv,val});
		g[vv].push_back({uu,val});
	}
	for(int i=1;i<=n;i++) dj(i);
	int l=0,r=MX;
	int ans=-1;
	while(l<r){
		int mid=(l+r)>>1;
		init();
		for(int i=1;i<=n;i++){
			for(int j=1;j<=n;j++){
				if(dis[i][j]<=mid){
					add_edge(i,j+n,inf);
				}
			}
		}
		int f=maxflow();
		if(f==sum){
			ans=mid;
			r=mid;
		}
		else l=mid+1;
	}
	cout<<ans;
}
```
