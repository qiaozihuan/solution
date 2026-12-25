MX 盖世计划青岛 C 班 Day 11 T3 原题。

这次难度比上次下了一个台阶，变成了黄绿蓝紫。

## Solution P9377

### Idea

显然原图直接最短路就炸了。

考虑加点辅助。设 $(u,i,j)$ 表示前 $i$ 位修改了 $j$ 个，当前状态是 $u$。

那么考虑加边（注：下文中单个 $u$ 表示 $u$ 的原点，而 $(u,i,j)$ 为辅助点：

- 对于每条输入的边 $(u,v)$，连 $u$ 和 $v$ 之间的双向边，边权为 $w$。我们称为一类边。
- 从 $(u,i,j)$ 连到 $(u,i+1,j)$，边权为 $0$。我们称为二类边。
- 从 $(u,i,j)$ 连到 $(u\oplus 2^i,i+1,j+1)$，边权为 $0$。我们称为三类边。
- 从 $(u,k,j)$ 连到 $u$，边权为 $a_j$。我们称为四类边。

这样复杂度就是 $\operatorname{O}(nk^3)$ 的了，但是还是过不了。

考虑优化。

不难发现，复杂度瓶颈在优先队列的 $\log n$（就是 $k$）上，而四类边只有区区 $nk$ 条，如果把所有边都扔进优先队列，实在是太浪费了。

所以我们对边分治：

- 对于一类边，优先队列维护正常跑 dijstkra。
- 对于二三类边，由于它们边权是 $0$，所以扔进优先队列之后一定会最先被处理。所以直接开一个普通队列扔这些边，在处理到 $u$ 时，先把这些普通边都处理完了，再去处理一四类边。
- 对于四类边，也是丢进优先队列。

具体到代码实现上，就是在每一次 dijstkra 时新建一个队列，然后从 $(u,0,0)$ 开始 bfs，每次加边直接扔进去。如果遇到了 $(v,k,j)$ 的情况且 $dis_v>dis_u+a_j$，就把 $v$ 丢进优先队列里。

### Code

```
#include<bits/stdc++.h>
using namespace std;
const int N=131073;
#define ll long long
int n,m,k,s;
ll dis[N],a[N];
bool g[N][18][18],vis[N];
struct node{
	int pos;
	ll dis;
	friend bool operator <(node _,node __){
		return _.dis>__.dis;
	}
};
struct rrat{
	int u,i,j;
};
priority_queue<node>pq;
node make_node(int pos,ll dis){
	node nn;
	nn.pos=pos;
	nn.dis=dis;
	return nn;
}
rrat rrat176(int u,int i,int j){
	rrat cmwx; 
	cmwx.u=u;
	cmwx.i=i;
	cmwx.j=j;
	return cmwx;
}
struct edge{
	int u,v,nxt;
	ll w;
}e[N<<3];
int head[N],cnt;
void add(int u,int v,ll w) {
	e[++cnt].u=u;
	e[cnt].v=v;
	e[cnt].w=w;
	e[cnt].nxt=head[u];
	head[u]=cnt;
}
int main(){
	scanf("%d%d%d",&k,&m,&s);;
	n=(1<<k);
	for(int i=1;i<=k;i++){
		scanf("%lld",&a[i]);
	} 
	ll w=0;
	for(int u,v;m;m--){
		scanf("%d%d%lld",&u,&v,&w);
		add(u,v,w);
		add(v,u,w);
	}
	memset(dis,0x3f,sizeof dis);
	dis[s]=0;
	pq.push(make_node(s,0));
	while(!pq.empty()){
		int u=pq.top().pos;
		pq.pop();
		if(vis[u])continue;
		vis[u]=1;
		for(int i=head[u],v;i;i=e[i].nxt){
			v=e[i].v;
			ll d=e[i].w;
			if(dis[v]>dis[u]+d){
				dis[v]=dis[u]+d;
				if(!vis[v]){
					pq.push(make_node(v,dis[v]));
				}
			}
		}
		
		queue<rrat>q;
		q.emplace(rrat176(u,0,0));
		g[u][0][0]=1;
		while(!q.empty()){
			int v=q.front().u,i=q.front().i,j=q.front().j;
			q.pop();
			if(i==k&&dis[v]>dis[u]+a[j]){
				dis[v]=dis[u]+a[j];
				pq.push(make_node(v,dis[v]));
			}
			if(i<k){
				if(!g[v][i+1][j]){
					g[v][i+1][j]=1;
					q.push(rrat176(v,i+1,j));
				}
				if(!g[v^(1<<i)][i+1][j+1]){
					g[v^(1<<i)][i+1][j+1]=1;
					q.push(rrat176(v^(1<<i),i+1,j+1));
				}
			}
		}
	}
	for(int i=0;i<n;i++)printf("%lld ",dis[i]);
}
```
