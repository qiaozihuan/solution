# 题目链接

[[COCI2008-2009#3] NAJKRACI ](https://www.luogu.com.cn/problem/P6413)。

# 分析

## 题目大意

给出 $n$ 个点，$m$ 条有向边的图，求出每条边被**任意**两点间**所有**最短路经过了多少次。

## 题目分析

### Part 1——常规思路

对于每一条边，两个端点分别为 $x,y$，权值为 $z$。枚举任意两个点 $u$ 与 $v$，如果 $dis_{u,v}=dis_{u,x}+z+dis_{y,v}$（其中 $dis_{i,j}$ 表示 $i\sim j$ 的最短距离），则代表这条边在 $x\sim y$ 的这条最短路上，然后统计次数即可。

### Part 2——分析

单从时间复杂度上来说，用 `dijkstra` 预处理任意两个点之间的最短距离有 $O(n\times(n+m)\log_n)$，然后枚举边与任意两点有 $O(m\times n^2)$，很容易发现，后面一个会超时。

再从算法正确性角度来说，虽可以判断这条边是否在最短路上，但对于两点间有多条最短路的情况来说，就会少算，如图所示：

![](https://cdn.luogu.com.cn/upload/image_hosting/250afp3f.png)

比如说 $1-2$ 的这条边，当点对枚举到 $1,5$ 时，发现 $1\sim5$ 的两条最短路都包含了它，但是却只算了一遍。

综上，这只是对本题的初步了解。

### Part 3——正解

对于一条边 $u-v$，如图所示：

![](https://cdn.luogu.com.cn/upload/image_hosting/ani0vg9e.png)

我们可以从任意一点跑一遍 `dijkstra`，图中为从 $x$ 点出发的所有最短路（虚线及实线）。我们可以在跑 `dijkstra` 的过程中，算出 $x$ 到每个点有几条最短路。如图中 $x\sim u$ 的虚线部分，假如说 $x\sim u$ 有 $cnt_u$ 条最短路，那我们只需求出最短路上 $v$ 点以后（含 $v$ 点）有多少个点，假如说有 $sum_{v}$ 个，那么这条边在以 $x$ 点出发的所有最短路中，被经过了 $cnt_u\times sum_v$ 次。

可以通过一个例子更直观地理解：

![](https://cdn.luogu.com.cn/upload/image_hosting/onzn155p.png)

如图，是以 $1$ 为起点的最短路的图，以 $4-5$ 的这条边为例，$1\sim 4$ 有两条最短路，$cnt_4=2$，$5$ 以后（含 $5$）共有 $3$ 个点，$sum_5=3$，所以 $4-5$ 这条边被经过了 $cnt_4\times sum_5=2\times 3=6$ 次，（$1-5:2;1-7:2;1-6:2$）。

### Part 4——分析及实现

首先时间复杂度，以每个点跑最短路 $O(n\times(n+m)\log_n)$，不会超时。

再看如何实现。

- 求 $cnt_u$。求以点 $x$ 为起点，到 $u$ 的最短路的数量可以参考 [P1144 最短路计数 ](https://www.luogu.com.cn/problem/P1144)。具体为，`dijkstra` 过程中，如发现 $dis_v>dis_u+z$，则将 $cnt_v$ 设为 $cnt_u$，如发现 $dis_v=dis_u+z$，则将 $cnt_v$ 加上 $cnt_u$。初始为 $cnt_x=1$。

- 求 $sum_v$ 及求和。因为已经通过 `dijkstra` 求出每个点到 $x$ 的最短距离，那我们就可以验证一条边是否在最短路中。可以通过 `dfs`，看一个点 $u$ 的所有临边 $u-v$，如果 $dis_u+z=dis_v$，则代表此边在最短路中，那么算最短路中 $v$ 及 $v$ 以后的点数，即可再次 `dfs(v)`，求出 $sum_v$，然后 $sum_u=sum_u+sum_v$。然后只需在枚举完临边后，给目前该点 $u$，$sum_u=sum_u+1$（自己）。至于求和，只需在 `dfs` 过程中，如果发现 $u-v$ 在最短路中，那么假如说这条边编号为 $i$，那么 $ans_i=ans_i+cnt_u\times sum_v$。

最后按照顺序，输出 $ans_i$ 即可，别忘了对 $10^9+7$ 取模。

## $AC\,CODE$
```
#include<bits/stdc++.h>
using namespace std;
#define ll long long
struct node{
   	ll y,z,next,id;
}e[5010];
ll cnt,elast[1510];//链式前向星
void add(ll x,ll y,ll z){
   	e[++cnt].y=y;
   	e[cnt].z=z;
   	e[cnt].next=elast[x];
   	e[cnt].id=cnt;
   	elast[x]=cnt;
}//建边
struct PQnode{
   	ll u,dis;
};
bool operator<(PQnode a,PQnode b){
   	return a.dis>b.dis;
}
priority_queue<PQnode>pq;
ll Ct[1510],Tc[1510],CT[5010];//Ct[i]即cnt[i]，Tc[i]即sum[i]，CT[i]即ans[i]
ll dis[1510],x[5010],y[5010],z[5010],mod=1e9+7;
bool vis[1510];
void dfs(ll u){
   	if(Tc[u])return;//判断这个点是否已经遍历过，否则可能会多算
   	for(ll i=elast[u];i;i=e[i].next){
    	ll v=e[i].y;
    	if(dis[v]==dis[u]+e[i].z){
    		dfs(v);
    		CT[e[i].id]+=Ct[u]*Tc[v]%mod;//实现2
    		CT[e[i].id]=CT[e[i].id]>=mod?CT[e[i].id]-mod:CT[e[i].id];//取模
    		Tc[u]+=Tc[v];//实现2
    	}
   	}
    Tc[u]++;//实现2
}
int main(){
   	ll n,m;
   	scanf("%lld%lld",&n,&m);
   	for(ll i=1;i<=m;i++){
   		scanf("%lld%lld%lld",&x[i],&y[i],&z[i]);
   		add(x[i],y[i],z[i]);
   	}
   	for(ll a=1;a<=n;a++){//对每个点跑 dijkstra
    	for(ll i=1;i<=n;i++)dis[i]=1e18,vis[i]=false,Ct[i]=0;//初始化
    	dis[a]=0;
    	Ct[a]=1;
    	pq.push({a,0});
    	while(!pq.empty()){
    		ll u=pq.top().u;
    		pq.pop();
    		if(vis[u])continue;
   			vis[u]=true;
    		for(ll i=elast[u];i;i=e[i].next){
    			ll v=e[i].y;
    			if(dis[v]>dis[u]+e[i].z){
    				Ct[v]=Ct[u];//实现1
    				dis[v]=dis[u]+e[i].z;
    				pq.push({v,dis[v]});
   				}
   				else if(dis[v]==dis[u]+e[i].z){
   					Ct[v]+=Ct[u];//实现1
   				}
   			}
   		}//标准 dijkstra
   		for(ll i=1;i<=n;i++)Tc[i]=0;//清零
   		dfs(a);
   	}
   	for(ll i=1;i<=m;i++){
   		printf("%lld\n",CT[i]);//输出答案
    }
    return 0;
}
```
