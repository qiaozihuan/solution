[题目传送门](https://www.luogu.com.cn/problem/P1251)

看完题目，可以发现对于 $1$ 个脏餐巾，我们有几种可能，不用了，去送和后置。

很好发现这是一个线性的结构，于是我们往网络流最小费用这个地方想。

然后你会发现，我们很难去同时维护每一天的脏餐巾和干净餐巾的数量。怎么办呢？

这个多写一点题就可以发现，它们两个其实是互不干扰的，那么我们就对于每一天，建两个点，一个表示干净的，一个表示脏的。

然后就是建边，注意到题目中要求每天要弄脏 $r_i$ 块餐巾，我们如何保证一定会弄脏这么多餐巾呢。

我们直接用一个非常好想的办法，将每一天的干净点往没一点的脏点去连一条流量 $r_i$ 边权为极小值的边，然后我们的答案在刚开始时去加上 $\sum_{i=1}^{n} r_i \times $ 极大值，就可以保证每天一定会弄脏 $r_i$ 块餐巾。

于是，写出代码。

```
#include<bits/stdc++.h>
#define rep(i,x,y) for(auto i(x);i<=(y);i++)
#define pre(i,x,y) for(auto i(x);i>=(y);i--)
#define int long long
using namespace std;
const int inf=1e9;
int n,m,s,t,h[100005],idx=1,p,f,N,S,cur[100005],dis[5005],flow,cost,vis[5005],book[5005],r[2005],QQQ;
struct aaa{
	int v,c,w,nxt;
}e[100005];
void add(int a,int b,int c,int d){
	e[++idx]={b,c,d,h[a]};
	h[a]=idx;
	e[++idx]={a,0,-d,h[b]};
	h[b]=idx;
}
bool spfa(){
	queue<int>q;
	rep(i,0,2*n+1)dis[i]=inf,book[i]=0;
	q.push(s);
	dis[s]=0;
	while(!q.empty()){
		int u=q.front();
		q.pop();
		book[u]=0;
		for(int i=h[u];i;i=e[i].nxt){
			int v=e[i].v;
			if(dis[v]>dis[u]+e[i].w&&e[i].c){
				dis[v]=dis[u]+e[i].w;
				if(!book[v])q.push(v),book[v]=1;
			}
		}
	}
	return dis[t]!=inf;
}
int dfs(int u,int fow){
	if(u==t||fow==0)return fow;
	vis[u]=1;
	int used=0;
	for(int i=cur[u];i;i=e[i].nxt){
		cur[u]=i;
		int v=e[i].v;
		if(!vis[v]&&dis[u]+e[i].w==dis[v]&&e[i].c){
			int mi=dfs(v,min(fow-used,e[i].c));
			if(mi){
				e[i].c-=mi;
				e[i^1].c+=mi;
				used+=mi;
				cost+=e[i].w*mi;
			}
		}
	}
	vis[u]=0;
	return used;
}
void dinic(){
	while(spfa()){
		int d;
		memset(vis,0,sizeof vis);
		rep(i,0,2*n+1)cur[i]=h[i];
		while((d=dfs(s,inf))!=0)flow+=d;
	}
}
signed main(){
//	ios::sync_with_stdio(false);
//	cin.tie(0);
//	cout.tie(0);
	cin>>n;s=0;t=2*n+1;
	rep(i,1,n){
		cin>>r[i];
		cost+=r[i]*inf;
		add(i,n+i,r[i],-inf);
	}
	cin>>p>>m>>f>>N>>S;
	rep(i,1,n){
		add(s,i,inf,p);
		if(i>m)add(n+i-m,i,inf,f);
		if(i>N)add(n+i-N,i,inf,S);
		if(i<n)add(n+i,n+i+1,inf,0);
		add(n+i,t,inf,0);
	}
	dinic();
	cout<<cost;
	return 0;
}
```

然后你会发现，连样例都过不了，为什么？

我们加上打印，会发现我们多跑了一条增广路，这使得我们的流量变大， $cost$ 也边大。

但是这道题其实并没有要求最大流量，那我们怎么解决呢？

很简单，因为我们有着边权为极小值的边，这样最短路跑出来一定 $dis_t  < 0$ ，如果不满足，那就证明没有这样的边了，那么我们如果继续跑的话，就会增加流量和花费了，
这题要求最小花费，我们只需要判断一下即可。

code:
```
#include<bits/stdc++.h>
#define rep(i,x,y) for(auto i(x);i<=(y);i++)
#define pre(i,x,y) for(auto i(x);i>=(y);i--)
#define int long long
using namespace std;
const int inf=1e12;
int n,m,s,t,h[100005],idx=1,p,f,N,S,cur[100005],dis[5005],flow,cost,vis[5005],book[5005],r[2005];
struct aaa{
	int v,c,w,nxt;
}e[100005];
void add(int a,int b,int c,int d){
	e[++idx]={b,c,d,h[a]};
	h[a]=idx;
	e[++idx]={a,0,-d,h[b]};
	h[b]=idx;
}
bool spfa(){
	queue<int>q;
	rep(i,0,t)dis[i]=inf*100,book[i]=0;
	q.push(s);
	dis[s]=0;
	while(!q.empty()){
		int u=q.front();
		q.pop();
		book[u]=0;
		for(int i=h[u];i;i=e[i].nxt){
			int v=e[i].v;
			if(dis[v]>dis[u]+e[i].w&&e[i].c){
				dis[v]=dis[u]+e[i].w;
				if(!book[v])q.push(v),book[v]=1;
			}
		}
	}
	return dis[t]!=inf*100;
}
int dfs(int u,int fow){
	if(u==t||fow==0)return fow;
	vis[u]=1;
	int used=0;
	for(int i=cur[u];i;i=e[i].nxt){
		cur[u]=i;
		int v=e[i].v;
		if(!vis[v]&&dis[u]+e[i].w==dis[v]&&e[i].c){
			int mi=dfs(v,min(fow-used,e[i].c));
			if(mi){
				e[i].c-=mi;
				e[i^1].c+=mi;
				used+=mi;
				cost+=e[i].w*mi;
			}
		}
		if(!fow)break;
	}
	vis[u]=0;
	return used;
}
void dinic(){
	while(spfa()){
		if(dis[t]>0)break;
		int d;
		rep(i,0,t)vis[i]=0;
		rep(i,0,t)cur[i]=h[i];
		while((d=dfs(s,inf))!=0)flow+=d;
	}
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	cin>>n;s=0;t=2*n+1;
	rep(i,1,n){
		cin>>r[i];
		cost+=r[i]*inf;
		add(i,n+i,r[i],-inf);
	}
	cin>>p>>m>>f>>N>>S;
	rep(i,1,n){
		add(s,i,inf,p);
		if(i>m)add(n+i-m,i,inf,f);
		if(i>N)add(n+i-N,i,inf,S);
		if(i<n)add(n+i,n+i+1,inf,0);
		add(n+i,t,inf,0);
	}
	dinic();
	cout<<cost;
	return 0;
}
```
