# P4237 荒芜的海洋 题解

[原题传送门](https://www.luogu.com.cn/problem/P4237)

[更好的阅读体验](https://www.luogu.com.cn/article/1lz7inxe)

## 题目大意

给你一张 $n$ 个点，$m$ 条边的图，还有 $a$ 个人和 $b$ 个宝藏，每个点和每条边都有花费，雇佣每个人也有花费（每个人只能雇佣一次）。每个宝藏都有奖励。如果能拿到所有宝藏那么输出奖励减去花费，如果拿不到就输出能拿到的宝藏个数。

## 解题思路

题目要求保证拿到宝藏最多的前提下，使费用最小。可以看出这是一道费用流的题目。

将源点向每人的位置连边，边权为 $1$，费用为 $q_i$；然后拆点，将每个点拆成入点和出点，入点向出点连边，边权为 $\infty$，费用为该点的猛兽数量；然后把原图中有的边建出来，边权为 $\infty$，费用为 $w_i$；最后将宝藏向汇点连边，边权为 $1$，费用为 $0$。

从这张图上跑最小费用最大流，按题意要求输出即可。

## 参考代码

```cpp
#include<iostream>
#include<cstring>
#include<queue>
using namespace std;
const int N=2e3+5,M=1e5+5,inf=0x3f3f3f3f;
int n,m,a,b,s,t,ct,tot=1,x,y,z;
int head[N],cur[N],dis[N];
bool vis[N];
queue<int> q;
struct Edge{
	int nxt,to,w,c;
}edge[M];
void add(int x,int y,int w,int c){
	edge[++tot]={head[x],y,w,c};
	head[x]=tot;
	edge[++tot]={head[y],x,0,-c};
	head[y]=tot;
}
bool spfa(){
	memset(dis,0x3f,sizeof(dis));
	dis[s]=1;
	q.push(s);
	while(!q.empty()){
		int x=q.front();
		q.pop();
		vis[x]=0;
		for(int i=head[x];i;i=edge[i].nxt){
			int xx=edge[i].to;
			if(edge[i].w&&dis[xx]>dis[x]+edge[i].c){
				dis[xx]=dis[x]+edge[i].c;
				if(!vis[xx]){
					vis[xx]=1;
					q.push(xx);
				}
			}
		}
	}
	return dis[t]!=inf;
}
int dfs(int x,int fl){
	if(x==t) return fl;
	int nw=0;
	vis[x]=1;
	for(int &i=cur[x];i;i=edge[i].nxt){
		int xx=edge[i].to,w=edge[i].w,c=edge[i].c;
		if(w&&dis[xx]==dis[x]+c&&!vis[xx]){
			int nf=dfs(xx,min(fl-nw,w));
			if(nf){
				ct-=c*nf,nw+=nf,edge[i].w-=nf,edge[i^1].w+=nf;
				if(nw>=fl) break;
			}
		}
	}
	vis[x]=0;
	return nw; 
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cin>>n>>m>>a>>b;
	s=0,t=2*n+1;
	for(int i=1;i<=n;i++){
		cin>>x;
		add(i,i+n,inf,x);
	}
	for(int i=1;i<=m;i++){
		cin>>x>>y>>z;
		if(x==y) continue;
		add(x+n,y,inf,z);
		add(y+n,x,inf,z);
	}
	for(int i=1;i<=a;i++){
		cin>>x>>y;
		add(s,y,1,x);
	}
	for(int i=1;i<=b;i++){
		cin>>x>>y;
		ct+=x;
		add(y+n,t,1,0);
	}
	int ans=0;
	while(spfa()){
		memcpy(cur,head,sizeof(head));
		ans+=dfs(s,inf);
	}
	if(ans==b) cout<<"Yes\n"<<ct;
	else cout<<"No\n"<<ans;
	return 0;
}
```

[AC 记录](https://www.luogu.com.cn/record/220807909)
