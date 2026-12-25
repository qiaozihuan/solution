> 给定 $n$ 个点 $m$ 条边的有向无环图，第 $i$ 个点有点权 $a_i$。
>
> 初始时所有入度为 $0$ 的点被染成黑色或者白色，你可以更改一些点的颜色，一个染色方案的代价计算方法如下：
>
> - 对于入度为 $0$ 的节点 $x$，如果它的初始染色和新染色不同，获得 $a_x$ 的代价。
> - 对于入度不为 $0$ 的节点 $y$，如果新染色中同时有黑色和白色的点能到达它，获得 $a_y$ 的代价。
>
> 求染色方案的最小代价。
>
> $2\le n\le 5000,1\le m\le 50000,1\le a_i\le 40$。

我们要为入度为 $0$ 选择黑色/白色，于是想**最小割**，相当于每个节点选择和 $S/T$ 在一个集合。

首先对于入度为 $0$ 的点 $x$，我的第一想法是和初始颜色集合连代价为 $a_x$ 的边，另一个颜色集合连代价为 $0$ 的边。

然后考虑怎么处理入度不为 $0$ 的 $y$，我们希望如果同时存在 $x_1,x_2$ 分别和 $S,T$ 在一个集合且均可以到达 $y$，那么需要花费 $a_y$ 的代价使两个集合不连通。

于是我们把 $y$ 拆成两个点 $y,y+n$，在它们之间连边权为 $a_y$ 的边，对于原图中的**有向边** $(x,y)$，我们连 $(x,y)$ 以及 $(y+n,x+n)$，边权均为 $+\infty$，这样的边显然是不能割的。

所以我们把入度为 $0$ 的点 $x$ 也拆成两个点 $x,x+n$，$S$ 连向 $x$，$x+n$ 连向 $T$，边权和上面推的一样，$x$ 和 $x+n$ 之间连边权为 $+\infty$ 的边。

显然 $(S,x)$ 和 $(x+n,T)$ 至少会被割掉一条，因为如果都不割 $S,T$ 将连通。 

然后这里注意我们要给 $(S,x)$ 和 $(x+n,T)$ 的边权加上一个大常数 $C$，因为我们希望恰好割掉其中一条，加上常数之后两条都割显然是不优的，不会被选择。

![](https://cdn.luogu.com.cn/upload/image_hosting/xtyunown.png)

```c++
#include<bits/stdc++.h>
#define FL(i,a,b) for(int i=(a);i<=(b);i++)
#define FR(i,a,b) for(int i=(a);i>=(b);i--)
#define ll long long
#define ull unsigned long long
#define ld long double
#define PII pair<int,int>
using namespace std;
const int MAXN = 1e4 + 10;
const int MAXM = 1e6 + 10;
const ll inf = 0x3f3f3f3f3f3f3f3f;
const int C = 1e5;

int n,m,num=0;
int S,T;
int typ[MAXN],a[MAXN];
int head[MAXN],now[MAXN],cnt=1;
ll dis[MAXN];
struct node{
	int v,nxt;
	ll w;
}e[MAXM<<1];
void Add_edge(int u,int v,ll w){
	e[++cnt].v=v;
	e[cnt].w=w;
	e[cnt].nxt=head[u];
	head[u]=cnt;
}

bool bfs(){
	FL(i,S,T) dis[i]=inf;
	queue<int>q;
	now[S]=head[S],dis[S]=0,q.push(S);
	while(!q.empty()){
		int u=q.front();
		q.pop();
		for(int i=head[u];i;i=e[i].nxt){
			int v=e[i].v;
			ll w=e[i].w;
			if(w&&dis[v]==inf){
				now[v]=head[v],dis[v]=dis[u]+1,q.push(v);
				if(v==T) return 1;
			}
		}
	}
	return 0;
}
ll dfs(int u,ll flow){
	if(u==T) return flow;
	if(!flow) return 0;
	ll res=0;
	for(int i=now[u];i;i=e[i].nxt){
		int v=e[i].v;
		ll w=e[i].w;
		now[u]=i;
		if(w&&(dis[v]==dis[u]+1)){
			ll tmp=dfs(v,min(flow,w));
			if(!tmp) dis[v]=inf;
			e[i].w-=tmp,e[i^1].w+=tmp;
			flow-=tmp,res+=tmp;
		}
		if(!flow) break;
	}
	return res;
}

ll dinic(){
	ll res=0;
	while(bfs()) res+=dfs(S,inf);
	return res;
}

int main(){
	scanf("%d%d",&n,&m),S=0,T=(n<<1)+1;
	FL(i,1,n) scanf("%d",&typ[i]),num+=(typ[i]!=-1);
	FL(i,1,n) scanf("%d",&a[i]);
	FL(i,1,n){
		if(typ[i]==-1) Add_edge(i,i+n,a[i]),Add_edge(i+n,i,0);
		if(typ[i]==0) 
			Add_edge(S,i,a[i]+C),Add_edge(i,S,0),
			Add_edge(i,i+n,inf),Add_edge(i+n,i,0),
			Add_edge(i+n,T,C),Add_edge(T,i+n,0);
		if(typ[i]==1)
			Add_edge(S,i,C),Add_edge(i,S,0),
			Add_edge(i,i+n,inf),Add_edge(i+n,i,0),
			Add_edge(i+n,T,a[i]+C),Add_edge(T,i+n,0);
	}
	FL(i,1,m){
		int u,v;
		scanf("%d%d",&u,&v);
		Add_edge(u,v,inf),Add_edge(v,u,0);
		Add_edge(v+n,u+n,inf),Add_edge(u+n,v+n,0);
	}
	printf("%lld\n",dinic()-1ll*C*num);
} 
```
