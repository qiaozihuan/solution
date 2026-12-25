# 题意简述
共 $D$ 天，每天须用 $T_i$ 个物品，这种物品的价格为 $T_c$。同时这 $T_i$ 个物品被使用后消毒能再使用。现有两种消毒方式：
- 收费 $C_1$，需要 $N_1$ 个晚上。
- 收费 $C_2$，需要 $N_2$ 个晚上。

问最小花费。
# 思路 网络流 费用流 dinic 
先说建模。

首先，因为这道题有早晚之分，所以须拆点。这里我们令 $i$ 为第 $i$ 天早上，而 $i+n$ 为第 $i$ 天晚上。

其次：
- 购买物品的行为，即从源点 $S$ 到 $i$ 有一条边权为 $T_c$ 且有极大容量的边。
- 使用物品的行为，即 $i$ 到汇点 $T$ 有一条边权为 $0$ 且容量为 $T_i$ 的边。
- 消毒的行为，即从 $i+n$ 到 $i+N_1$ 有一条边权为 $C_1$ 且有极大容量的边以及从 $i+n$ 到 $i+N_2$ 有一条边权为 $C_2$ 且有极大容量的边。
- 而每天早上没有被用的物品，会留到第二天早上，所以 $i$ 到 $i+1$ 应有一条边权为 $0$ 且有极大容量的边。

这里说一些可能的重点。首先，要维护建边时点的边界，因为 $i+N_1,i+N_2,i+1$ 都是有可能超过它逻辑上的范围的。其次，这里的费用流应使用 dinic()，否则可能会 TLE。
```cpp
#include<iostream>
#include<string.h>
#include<queue>
using namespace std;
const int N=400005,inf=0x3f3f3f3f;
int n,m,tot=1,vis[N],cur[N],dis[N],head[N],a,b,F,Fa,Fb,s=400001,t=400002;
long long ans;
int vv[N<<3],cc[N<<3],nxt[N<<3],ww[N<<3];
inline void add(int u,int v,int c,int w){
	vv[++tot]=v;cc[tot]=c;nxt[tot]=head[u];ww[tot]=w;head[u]=tot;
	vv[++tot]=u;cc[tot]=0;nxt[tot]=head[v];ww[tot]=-w;head[v]=tot;
}
inline bool spfa(){
	for(int i=1;i<=n+n;i++){
		dis[i]=inf;
		vis[i]=0;
	}
	dis[t]=inf;
	vis[t]=0;
	queue<int>q;
	q.push(s);
	dis[s]=0;
	vis[s]=1;
	while(!q.empty()){
		int u=q.front();
		q.pop();
		vis[u]=0;
		for(int i=head[u];i;i=nxt[i]){
			int v=vv[i];vis[v]=0;
			if(cc[i]&&dis[v]>dis[u]+ww[i]){
				dis[v]=dis[u]+ww[i];
				if(!vis[v]){
					vis[v]=1;
					q.push(v);
				}
			}
		}
	}
	return (dis[t]!=inf);
}
inline int dfs(int u,int now){
	if(u==t)return now;
	int st=now;
	vis[u]=1;
	for(int i=cur[u];i;i=nxt[i]){
		int v=vv[i];cur[u]=i;
		if(dis[v]==dis[u]+ww[i]&&!vis[v]&&cc[i]){
			int f=dfs(v,min(now,cc[i]));
			cc[i]-=f;
			cc[i^1]+=f;
			now-=f;
			ans+=(long long)f*ww[i];
			if(now==0)break;
		}
	}
	vis[u]=0;
	return st-now;
}
inline void dinic(){
	while(spfa()){
		for(int i=1;i<=n+n;i++)cur[i]=head[i];
		cur[s]=head[s];cur[t]=head[t];
		dfs(s,inf);
	}
}
int main(){
    scanf("%d%d%d%d%d%d",&n,&a,&b,&Fa,&Fb,&F);
    for(int i=1,ned;i<=n;i++){
    	scanf("%d",&ned);
    	add(s,i,inf,F);
    	add(i,t,ned,0);
    	add(s,i+n,ned,0);
    	if(i+1<=n)
    		add(i,i+1,inf,0);
    	if(a+i<=n)
    		add(i+n,i+a,inf,Fa);
    	if(b+i<=n)
    		add(i+n,i+b,inf,Fb);
    }
	dinic();
	printf("%lld",ans);
}
```
