看题目名字以为是一道模拟题，打开看到毛巾就想到了网络流与线性规划 24 题中的 [餐巾计划问题](https://www.luogu.com.cn/problem/P1251)。
## 建图
首先，我们可以从 ~~P1251 的标签~~ 题面中 `公司经理希望费用最低` 等与 `费用` 一词相关的语句判断出这是一道最小费用最大流。

根据题面，我们的毛巾应该能被消毒或者重新购买，大概就是如下操作：

1. 耗费 $f_A$ 用 $A$ 种方式消毒毛巾，$a$ 天后取回；
2. 耗费 $f_B$ 用 $B$ 种方式消毒毛巾，$b$ 天后取回；
3. 耗费 $f$ 买新的消过毒的毛巾，马上送到 ~~（曹操快递，随叫随到）~~。

当然，一块脏毛巾并不是马上就需要消毒的，它可以延迟几天后再消毒，但员工必须用干净的毛巾。

我们可以想到，员工上班才会需要毛巾，下班后只会留下脏的毛巾。那么我们就可以把公司经理不要求加班的一天拆成三段：上班前，上班时和下班后。当然，我们只考虑上班前和下班后的时刻：上班前只有干净的毛巾，下班后只有脏的毛巾，分别处理相应时间段做的工作：

1. 耗费 $f_A$ 用 $A$ 种方式消毒毛巾属于下班后的操作，连向 $i+a$ 天的上班前（$i$ 表示第 $i$ 天）；
2. 耗费 $f_B$ 用 $B$ 种方式消毒毛巾属于下班后的操作，连向 $i+b$ 天的上班前；
3. 耗费 $0$ 延期消毒毛巾属于下班后的操作，连向 $i+1$ 的下班后；
4. 耗费 $f$ 买新的消过毒的毛巾属于上班前的操作，我们设置一个商店点 $s$，买毛巾都从 $s$ 连向 $i$ 的上班前。

以上操作流量均为 $inf$。然后呢？

我们不难发现，除了延期消毒以外，我们的每一次操作都连向了上班前，然后网络流又是在一个从源点流向汇点的图上跑的，为了使图连通，我们将商店 $s$ 当作源点，每天的下班时段连向源点，而每天上班前都连向一个汇点 $t$。

建完图后，跑一遍最小费用最大流即可。

## Code
```
#include<bits/stdc++.h>
#define INF 0x3f3f3f3f
#define ll long long
using namespace std;
ll n,m,tfast,mfast,tslow,mslow,s,t,maxflow,mincost,dis[5544],tot=1,now[5544],hd[5544],pre[5544],flow[5544],pp[5544]; 
bool vis[5544];
struct node
{
	ll to,nxt,val,cost;
}edge[114514];
void addedge(ll u,ll v,ll w,ll c)
{
	edge[++tot].to=v;
	edge[tot].val=w;
	edge[tot].cost=c;
	edge[tot].nxt=hd[u];
	hd[u]=tot;
	edge[++tot].to=u;
	edge[tot].val=0;
	edge[tot].cost=-c;
	edge[tot].nxt=hd[v];
	hd[v]=tot;
}
bool SPFA()
{
	for(int i=0;i<5141;i++)dis[i]=INF;
	for(int i=0;i<5141;i++)vis[i]=0;
	queue<ll>q;
	q.push(s);
	dis[s]=0;
	vis[s]=1;
	flow[s]=INF;
	while(q.size())
	{
		ll top=q.front();
		q.pop();
		vis[top]=0;
		for(ll i=hd[top];i;i=edge[i].nxt)
		{
			ll v=edge[i].to;
			if(edge[i].val&&dis[v]>dis[top]+edge[i].cost)
			{
				dis[v]=dis[top]+edge[i].cost;
				flow[v]=min(flow[top],edge[i].val);
				pre[v]=i;
				if(!vis[v])
                {
                    vis[v]=1;
                    q.push(v);
                }
			}
		}
	}
	return dis[t]!=INF;
}
int main()
{
	scanf("%lld",&n);scanf("%lld%lld%lld%lld%lld",&tfast,&tslow,&m,&mfast,&mslow);
	s=0,t=2*n+1;
	for(ll i=1;i<=n;++i)
	{
		scanf("%lld",&pp[i]);
		addedge(s,i,pp[i],0); 
		addedge(i+n,t,pp[i],0);
	}
	for(ll i=1;i<=n;++i)
	{
		if(i+1<=n)addedge(i,i+1,INF,0);
		if(i+tfast+1<=n)addedge(i,i+n+tfast+1,INF,mfast); 
		if(i+tslow+1<=n)addedge(i,i+n+tslow+1,INF,mslow);
		addedge(s,i+n,INF,m);
	}
	while(SPFA())
	{
		maxflow+=flow[t];
		mincost+=flow[t]*dis[t];
		for(int i=t;i!=s;i=edge[pre[i]^1].to)
		{
			edge[pre[i]].val-=flow[t];
			edge[pre[i]^1].val+=flow[t];
		}
	}
	printf("%lld",mincost);
	return 0;
}
```
