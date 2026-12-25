唐氏题，不到半个小时就切出来了。

# Solution

对于前三个操作显然都可以归约为最后一个，所以这里只考虑最后一个操作。

先考虑暴力应该怎么做，考虑最大流，一开始先把源点向 $1$ 连一条容量为 $s$ 的边，$k$ 向汇点连一条容量为 $s$ 的边。接下来考虑每种操作怎么做，这里由于限制了使用次数上限 $l$，这个东西显然要放到边的容量上，所以对于一个操作新建两个点 $a$ 和 $b$，将区间 $[a1,a2]$ 内的点都向 $a$ 连边，容量都为 $+\infty$，再将 $b$ 都向区间 $[b1,b2]$ 内的点连边，容量同样也都为 $+\infty$，最后再将 $a$ 向 $b$ 连边，容量为 $l$，最后跑一遍最大流就能得到答案。

直接这样做边数显然会爆炸，由于连边都是一个区间中的所有点都和一个点连边，所以直接上线段树优化建图即可，点数为 $O(m+k)$，边数为 $O(k+m\log k)$，由于最大流跑不满，所以能过。
# Code
```
//when you use vector or deque,pay attention to the size of it.
//by OldDirverTree
#include<bits/stdc++.h>
//#include<atcoder/all>
#define P pair<int,int>
#define int long long
#define mid (l+r>>1)
#define in first
#define out second
#define v to[i]
#define f val[i]
using namespace std;
//using namespace atcoder;
const int N=1e5+1,V=5e5,E=1e7;
int n,m,s,cnt,S,T,dep[V],cur[V];
int tot,head[V],nxt[E],to[E],val[E];
P ODT[V];

int read() {
	int x=0; char c=0; while (!isdigit(c) ) c=getchar();
	while (isdigit(c) ) x=(x<<3)+(x<<1)+(c&15),c=getchar();
	return x;
}
void add(int x,int y,int z) {
	to[tot]=y,val[tot]=z,nxt[tot]=head[x],head[x]=tot++;
	to[tot]=x,val[tot]=0,nxt[tot]=head[y],head[y]=tot++;
}
bool bfs()
{
	memset(dep,0,sizeof dep);
	queue<int> q; q.push(S);
	dep[S]=1,cur[S]=head[S];
	while (!q.empty() ) {
		int u=q.front(); q.pop(); for (int i=head[u];~i;i=nxt[i]) if (f&&!dep[v])
		{ dep[v]=dep[u]+1,cur[v]=head[v],q.push(v); if (v==T) return true; }
	}
	return false;
}
int dfs(int u,int limit)
{
	if (u==T) return limit; int flow=0;
	for (int i=cur[u];~i&&flow<limit;i=nxt[i])
	{
		cur[u]=i;
		if (f&&dep[u]+1==dep[v]) {
			int t=dfs(v,min(limit-flow,f) );
			val[i]-=t,val[i^1]+=t,flow+=t;
			if (!t) dep[v]=0;
		}
	}
	return flow;
}
void build(int rt,int l,int r) {
	if (l==r) return ODT[rt].in=ODT[rt].out=l,void();
	ODT[rt].in=++cnt,ODT[rt].out=++cnt,build(rt<<1,l,mid),build(rt<<1|1,mid+1,r);
	add(ODT[rt].in,ODT[rt<<1].in,INT_MAX),add(ODT[rt].in,ODT[rt<<1|1].in,INT_MAX);
	add(ODT[rt<<1].out,ODT[rt].out,INT_MAX),add(ODT[rt<<1|1].out,ODT[rt].out,INT_MAX);
}
void change(int rt,int l,int r,int s,int t,int x) {
	if (s<=l&&r<=t) return add(x,ODT[rt].in,INT_MAX);
	if (s<=mid) change(rt<<1,l,mid,s,t,x);
	if (mid<t) change(rt<<1|1,mid+1,r,s,t,x);
}
void Change(int rt,int l,int r,int s,int t,int x) {
	if (s<=l&&r<=t) return add(ODT[rt].out,x,INT_MAX);
	if (s<=mid) Change(rt<<1,l,mid,s,t,x);
	if (mid<t) Change(rt<<1|1,mid+1,r,s,t,x);
}
main()
{
	s=read(),m=read(),n=cnt=read();
	memset(head,-1,sizeof head),build(1,1,n);
	S=++cnt,T=++cnt,add(S,1,s),add(n,T,s);
	while (m--) {
		int o=read(),w=read(),x,y,l,r,a,b;
		if (o==1) x=y=read(),l=r=read();
		else if (o==2) x=read(),y=read(),l=r=read();
		else if (o==3) x=y=read(),l=read(),r=read();
		else if (o==4) x=read(),y=read(),l=read(),r=read();
		Change(1,1,n,x,y,a=++cnt),change(1,1,n,l,r,b=++cnt),add(a,b,w);
	}
	int flow=0;
	while (bfs() ) flow+=dfs(S,INT_MAX);
	return !printf("%lld",flow);
}
```
