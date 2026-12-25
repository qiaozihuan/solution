[网络流与二分图详解](https://www.luogu.com.cn/article/kw6klidj)。

需要保证你会基础的网络流。

# 算法介绍

## 无源汇上下界可行流

对于一张网络，每条边的流量介于 $p(u,v)$ 与 $q(u,v)$ 之间，求使这张网络流量守恒的流函数是否存在。

首先聪明的大家都想着要去将 $q(u,v)-p(u,v)$ 跑最大流，这条边的流量就是跑出来的 $f(u,v)+p(u,v)$，但是这是错的。

$p(u,v)$ 可能不相等，所以这是错的。

为了调整，我们新建源点 $S'$ 和汇点 $T'$。

设一个点 $u$ 的 $inp(u)=\sum_{存在 (i,u) 这条边} p(i,u)$，$outp(u)=\sum_{存在 (u,i) 这条边} p(i,u)$，$d(u)=inp(u)-outp(u)$。

对于一个点 $u$，如果 $d(u) > 0$，$S'$ 向它连边，流量为 $d(u)$，如果 $d(u) < 0$，它向 $T'$ 连边，流量为 $-d(u)$。

接着从 $S'$ 到 $T'$ 跑最大流，如果满流，那么存在可行流，否则不存在。

## 有源汇上下界可行流

对于一张网络，每条边的流量介于 $p(u,v)$ 与 $q(u,v)$ 之间，求使这张网络除了 $S$ 和 $T$ 流量守恒的流函数是否存在。

可以将 $S$ 连到 $T$ 一条流量下界为 $0$，上界无限大的附加边，转化为无源汇上下界可行流。

若有解，则 $S$ 到 $T$ 的可行流流量等于 $T$ 到 $S$ 的附加边的流量。

## 有源汇上下界最大流

考虑在有源汇上下界可行流跑完的网络上调整。

于是在删去附加边的残量网络上再跑一次 $S$ 到 $T$ 的最大流（之前跑的是 $S'$ 和 $T'$ 的），将可行流加上最大流即是答案。

## 有源汇上下界最小流

考虑在有源汇上下界可行流跑完的网络上调整。

于是在删去附加边的残量网络上再跑一次 $T$ 到 $S$ 的最大流，将可行流减去最大流即是答案。

**注意：这里如果 $d(u)$ 全为 $0$ 那么最小流为 $0$，而不是上面算的**。

# 正确性证明

显然是正确的。

# 代码实现

```cpp
//Dinic 算法  
#include<bits/stdc++.h>
using namespace std;
#define int long long
int n,m,s,t,S,T;
int head[100010],to[100010],nxt[100010],val[100010],tot=1;
void add(int u,int v,int w){
	to[++tot]=v,val[tot]=w;
	nxt[tot]=head[u];
	head[u]=tot;
}
int maxflow,dis[100010],now[100010];
bool vis[100010];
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
int V[100010],_val[100010];
signed main() {
	cin>>n>>m>>S>>T;
	s=0,t=n+1;
	for(int i=1;i<=m;i++){
		int u,v,p,q;
		cin>>u>>v>>p>>q;
		add(u,v,q-p),add(v,u,0);
		V[u]-=p,V[v]+=p;
	}
	int sum=0;
	bool flag=0;
	for(int i=1;i<=n;i++) if(V[i]>0) add(s,i,V[i]),add(i,s,0),flag=1,sum+=V[i];else if(V[i]<0) add(i,t,-V[i]),add(t,i,0),flag=1;
	add(T,S,1e15),add(S,T,0);
	int flow=0;
	while(bfs()) while(flow=dinic(s,1e18)) maxflow+=flow;
	if(maxflow<sum) cout<<"N";
	else{
		for(int i=1;i<=tot;i++) _val[i]=val[i];
		s=T,t=S;
		int ans=val[tot];
		val[tot]=val[tot^1]=0;
		swap(s,t);
		for(int i=1;i<=tot;i++) val[i]=_val[i];
		val[tot]=val[tot^1]=0;
		maxflow=0;
		while(bfs()) while(flow=dinic(s,1e18)) maxflow+=flow;
		cout<<ans+maxflow;
	}
	return 0;
}
```
