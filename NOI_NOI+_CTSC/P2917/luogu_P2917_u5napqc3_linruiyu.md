## 题目介绍
有 $n$ 天，每天需要 $T_i$ 个物品，每个物品可以进行购买，通过第一个操作花 $C1$ 元使其在 $N1$ 天后可以重新使用，或通过第二个操作花 $C2$ 元使其在 $N2$ 天后可以重新使用，求过 $n$ 天所需要的最小花费。
## 解题思路
这样的题目与网络流的餐巾计划问题很像，所以可以来考虑网络流，来建图。那对于每天的点，可以分为两个点，为晚上的情况与早上情况，以早上情况为当前可用的物品数量，晚上为待消毒物品的数量。

可以发现晚上待消毒的数量一定为本日需要用的物品数量，则这样，考虑把源点与每日的晚上节点相连，容量为 $T_i$，费用为 $0$，表示每日用完的物品。

而每日用完的物品都可以消毒，考虑通过第一个操作消毒，即从本日的晚上节点连向 $N1$ 日后的早上节点，容量为 $\infty$，费用为 $C1$，表示通过第一种操作来消毒，让 $i$ 的晚上的不可用物品变为 $i+N1+1$ 日时的早上的可用物品，第二个操作同样如此。

再把每日的早上节点连向汇点，容量为 $T_i$，费用为 $0$，表示每日所需要的物品。再把源点向每个早上节点连边，容量为 $\infty$，费用为 $Tc$，即每日可以买的物品。

考虑完后，就好了，但是这道题会有点卡常，可能需要一些比较另类的完成方式，比如分段的去跑 dinic，但是我这里写的 dinic 的时间复杂度我不太会证，恳请大佬解答。
## 代码
```cpp
#include<bits/stdc++.h>
using namespace std;
constexpr int N=200000+10,M=20000000+10,inf=0x3f3f3f3f;
int n,m,s,t,flow,cost,p,c,k,d,l,dis[N];
bool vis[N];
int to[M],val[M],cst[M],nxt[M],head[N],cur[N],tot=1;
inline void add(int x,int y,int w,int ct){to[++tot]=y,val[tot]=w,cst[tot]=ct,nxt[tot]=head[x],head[x]=tot;}
inline bool spfa(){
	memset(dis,0x3f,sizeof dis);
	queue<int> q;
	q.push(s); vis[s]=1;
	dis[s]=0;
	while(!q.empty()){
		int x=q.front(); q.pop();
		vis[x]=0;
		for(int i=head[x];i;i=nxt[i]){
			int y=to[i];
			if(dis[y]>dis[x]+cst[i]&&val[i]){
				dis[y]=dis[x]+cst[i];
				if(!vis[y]) q.push(y),vis[y]=1;
			}
		}
	}
	return dis[t]!=inf;
}
inline int dfs(int x,int mf){
	if(x==t) return mf;
	vis[x]=1;
	for(int i=cur[x];i;i=nxt[i]){
		cur[x]=i;
		int y=to[i];
		if(dis[y]==dis[x]+cst[i]&&!vis[y]&&val[i]){
			int f=dfs(y,min(mf,val[i]));
			if(f>0){
				val[i]-=f;
				val[i^1]+=f;
				cost+=f*cst[i];
				vis[x]=0;
				return f;
			}
		}
	}
	vis[x]=0;
	return 0;
}
inline void dinic(){
	while(spfa()){
		memcpy(cur,head,sizeof head);
		int f=dfs(s,inf);
		while(f>0){
			flow+=f;
			f=dfs(s,inf);
		}
	}
}
signed main(){
	cin>>n>>c>>d>>k>>l>>p;
	s=0; t=2*n+1;
	for(int i=1;i<=n;i++){
		add(s,i+n,inf,p),add(i+n,s,0,-p);
		if(i+c<=n) add(i,i+n+c,inf,k),add(i+n+c,i,0,-k);
		if(i+d<=n) add(i,i+n+d,inf,l),add(i+n+d,i,0,-l);
		if(i+1<=n) add(i,i+1,inf,0),add(i+1,i,0,0);
	}
	dinic();
	for(int i=1,x;i<=n;i++){
		cin>>x;
		add(s,i,x,0),add(i,s,0,0);
		add(i+n,t,x,0),add(t,i+n,0,0);
	}
	dinic();
	cout<<cost<<"\n";
	return 0;
}
```
