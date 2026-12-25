# 题解

## [题目传送门](https://www.luogu.com.cn/problem/P2944)

## 题目大意

给你 $p$ 个点，$c$ 条边，其中有 $n$ 个点是固定的，问最少去掉多少个点可以让 $1$ 和这 $n$ 个点不连通。

## 题目思路

这题一看到“**最少**去掉”和“不连通”，一眼最小割，但是这和普通的最小割不太一样，普通的是割边，本题是割点，所以我们要进行拆点，把一个点拆成入点和出点，拆入点连向出点的边。

## 具体建模

首先我们先将第 $i$ 个点拆成 $i$ 和 $i+p$ 两个点，如果它不是固定的点，也就是说它可以割，就将它的入点和出点一连，边权为 $1$，因为扔一个点会对答案产生 $1$ 的贡献；如果它是固定的点，不可以割，就把边权设为无穷大，因为是最小割，所以设为无穷大可以有效保证这个点不会被割掉，只会割那些边权为 $1$ 的点。

再根据点的连接情况，正反建边，边权设为无穷大，因为这个边只是用于表示点的联通情况，不能被割掉。

我们都知道，最小割**等于**最大流，所以再从超级源点向 $1$ 点连一条边权为无穷大的边，所有固定的点分别向超级汇点连一条边权为无穷大的边，这是最大流（最小割）的基本操作。

再跑一遍最大流的板子，**答案**就是从超源到超汇的最大流（最小割）。

还有个细节要注意，$1$ 点的边权也要设为无穷大，它不能被扔掉！

## AC 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N=1e5+10;
const int inf=1451674940337521ll;
struct n1{
	int to,next;
	int flow;//残量 
}e[N<<2];
int head[N],tot=1;
void add(int from,int to,int flow){
	e[++tot].to=to;
	e[tot].flow=flow;
	e[tot].next=head[from];
	head[from]=tot;
	
	e[++tot].to=from;
	e[tot].flow=0;
	e[tot].next=head[to];
	head[to]=tot;
}
int n,m,s,t;
int sum;
int dep[N];
int cur[N];
int bfs(int s,int t){
	memset(dep,0,sizeof(dep));
	queue<int >que;
	dep[s]=1;que.push(s);
	while(que.size()){
		int x=que.front();que.pop();
		for(int i=head[x];i;i=e[i].next){
			int y=e[i].to;
			if(dep[y]==0&&e[i].flow>0){
				dep[y]=dep[x]+1;
				que.push(y);
				if(y==t) return 1;
			}
		}
	}
	return 0;
}
int dfs(int x,int flow){//x点可以流出多少水 
	if(x==t) return flow;
	int rest=flow;//有多少水还没有流出 
	for(int i=cur[x];i&&rest;i=e[i].next){
		cur[x]=i;
		int y=e[i].to;
		if(dep[y]==dep[x]+1&&e[i].flow>0){
			int k=dfs(y,min(rest,e[i].flow));
			if(k==0) dep[y]=0;//如果流出水为0，则没有贡献
			e[i].flow-=k;
			e[i^1].flow+=k;
			rest-=k;
		}
	}
	return flow-rest;//最后向汇点流了多少水 
}
int dinic(int s,int t){
	int maxflow=0;
	while(bfs(s,t)){
		memcpy(cur,head,sizeof(head));
		maxflow+=dfs(s,1145141919810ll);
	}
	return maxflow;
}
int p[N];
signed main()
{
	int pp;
	cin>>n>>m;
	cin>>pp;
	s=n*2+1;t=s+1;
	for(int i=1;i<=m;i++){
		int a,b;
		cin>>a>>b;
		add(a+n,b,inf);
		add(b+n,a,inf);
	}
	int cnt=1;
	for(int i=1;i<=pp;i++) cin>>p[i];
	sort(p+1,p+pp+1);
	add(1,1+n,inf);
	add(s,1,inf);
	for(int i=2;i<=n;i++){
		if(p[cnt]==i) add(i,i+n,inf),++cnt,add(i+n,t,inf);
		else add(i,i+n,1);
	}
	cout<<dinic(s,t);
	return 0;
}
```
