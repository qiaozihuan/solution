[题目传送门](https://www.luogu.com.cn/problem/P6061)
## 题意
- 给定一个无向图，在费用最小的情况下用环覆盖所有点。
- 不同的环之间不能有交点，但同一个环可以多次一点。

## 题解

我们考虑这样一幅图：

![](https://cdn.luogu.com.cn/upload/image_hosting/9hki29lf.png?x-oss-process=image/resize,m_lfit,h_170,w_225)

我们显然不能走 $1-2-3-1$ 和 $1-4-5-1$ 两个环，因为这两个环之间存在交点。但 $1-2-3-1-4-5-1$ 这种走法可行，因为一环可以多次经过过同一点。而这两种走法本质上是一致的。也就是说，**我们不需要考虑环之间有无交点，只要任意一点都在至少一个环中就可以了**。

如何判断一个点是否在环上？显然，**仅当所有点的出度和入度都大于等于 $1$ 时，所有点都会在环上**。我们考虑反证法：若一点出度为 $0$，则这一点不能走到任意一点；若一点入度为 $0$，则任何一点都无法到达这一点。这两种情况都不满足环的性质。

接下来就好做啦。将原图的每一点拆成两点，记为 $u_1$ 和 $u_2$，$u_1$ 代表出度，$u_2$ 代表入度。
- $s$ 向 $u_1$ 连一条流量为 $1$，费用为 $0$ 的边。
- $u_2$ 向 $t$ 连一条流量为 $1$，费用为 $0$ 的边。
- $u_1$ 向 $u_2$ 连一条流量为 $INF$, 费用为 $a_u$ 的边。
- $u_2$ 向 $u_1$ 连一条流量为 $INF$，费用为 $0$ 的边。
- 对于原图中的边 $u,v,w$，$u_1$ 向 $v_2$ 连一条流量为 $INF$，费用为 $w$ 的边。
- 跑费用流。

## Code:

```cpp
#include <bits/stdc++.h>

#define F(i, j, k) for(int i=(j), ENDD=(k); i<=ENDD; ++i)
#define R(i, j, k) for(int i=(j), ENDD=(k); i>=ENDD; --i)
#define int long long

using namespace std;

const int E=5e6, INF=1e18, N=600;

struct edge{
	int v, w, c, nxt;
}e[E];

int head[N<<1], pre[N<<1], cur[N<<1], dis[N<<1], flow[N<<1], cost, cnt=1, s, t;
bool vis[N<<1];

void init(int u, int v, int w, int c){
	e[++cnt]={v, w, c, head[u]}, head[u]=cnt;
	e[++cnt]={u, 0, -c, head[v]}, head[v]=cnt;
}

bool spfa(){
	memset(dis, 0x3f, sizeof dis), memset(flow, 0, sizeof flow), memcpy(cur, head, sizeof head);
	queue<int> q; q.push(s), flow[s]=INF, dis[s]=0;
	while(!q.empty()){
		int u=q.front(), v; q.pop(), vis[u]=0;
		for(int i=head[u]; i; i=e[i].nxt)
			if(dis[v=e[i].v]>dis[u]+e[i].c && e[i].w){
				dis[v]=dis[u]+e[i].c, flow[v]=min(e[i].w, flow[u]), pre[v]=i;
				if(!vis[v]) vis[v]=1, q.push(v);
			}
	}
	if(!flow[t]) return 0;
	cost+=flow[t]*dis[t];
	int u=t;
	while(u!=s){
		int id=pre[u];
		e[id].w-=flow[t], e[id^1].w+=flow[t];
		u=e[id^1].v;
	}
	return 1;
}

int n, m;

signed main()
{
	cin.tie(0)->sync_with_stdio(0), cin.tie(0);
	cin>>n>>m, t=n*2+10;
	F(i, 1, n){
		int a;
		cin>>a;
		init(i+n, i, INF, 0);
		init(i, i+n, INF, a);
		init(s, i, 1, 0), init(i+n, t, 1, 0);
	}
	F(i, 1, m){
		int u, v, w;
		cin>>u>>v>>w;
		init(u, v+n, INF, w);
	}
	while(spfa());
	cout<<cost;
 	return 0;
}
