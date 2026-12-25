题意清晰，不再赘述。

## 分析

根据 $1$ 到每个点的最短路唯一，考虑建出最短路树（以 $1$ 为根）。

发现删掉某个点最短路上的最后一条边，就是在最短路树上删掉这个点和父亲的连边。那么想要到达这个点就必须从其子树内“爬”上来，因为不能走祖先节点下来。

具体的，对于点 $i$ 来说，其子树内点 $u$ 引出到**其他子树**的非树边 $(u,v)$，会有一条路径 $ 1 \rightarrow v \rightarrow u \rightarrow i $，画图理解更佳。那么考虑用可并堆维护，注意在非树边不能对其两端点的公共祖先做贡献。

## 代码


```cpp
#include <iostream>
#include <algorithm>
#include <unordered_map>
#include <cstring>
#include <vector>
#include <bitset>
#include <queue>
#include <cmath>
#include <map>
#include <set>
#define lb(x) (x&-x)
#define IT set<node>::iterator
using namespace std;
using ll=long long;
const int N=2e5+5; const ll inf=0x3f3f3f3f3f3f3f3f;
int n,m,cnt,head[N],p[N],rt[N],tot,tim,dfn[N],low[N];
ll dis[N],f[N]; priority_queue<pair<ll,int>>q;
struct node{ int u,v; ll f; };
struct tree{ node x;  int s[2],d; ll tg; }t[N<<2];
inline int create(int u,int v,int w){ t[++tot]={{u,v,dis[v]+w},{0,0},0,0}; return tot; }
inline int& rc(int x){
	return t[x].s[t[t[x].s[0]].d>t[t[x].s[1]].d];
}
void push_down(int x){
	ll &k=t[x].tg; if(!k||!x) return ;
	t[t[x].s[0]].x.f+=k,t[t[x].s[1]].x.f+=k,
	t[t[x].s[0]].tg+=k,t[t[x].s[1]].tg+=k,k=0;
}
int merge(int x,int y){
	push_down(x),push_down(y);
	if(!x||!y) return x|y;
	if(t[x].x.f>t[y].x.f) swap(x,y);
	rc(x)=merge(rc(x),y);
	return t[x].d=t[rc(x)].d+1,x;
}
struct Edge{ int to,next,val; }e[N<<1];
void add_edge(int u,int v,int w){ e[++cnt]={v,head[u],w},head[u]=cnt; }
void add(int u,int v,int w){ add_edge(u,v,w),add_edge(v,u,w); }
inline bool sub(int x,int y){ return dfn[x]<=dfn[y]&&dfn[y]<=low[x]; }
void dfs0(int u){
	dfn[u]=++tim;
	for(int i=head[u];i;i=e[i].next){
		int v=e[i].to,w=e[i].val;
		if(dis[v]==dis[u]+w) dfs0(v);
	} low[u]=tim;
}
void dfs1(int u){
	for(int i=head[u];i;i=e[i].next){
		int v=e[i].to,w=e[i].val;
		if(dis[v]==dis[u]+w) dfs1(v),
			t[rt[v]].tg+=w,t[rt[v]].x.f+=w,
			rt[u]=merge(rt[u],rt[v]);
		else if(dis[u]!=dis[v]+w)
			rt[u]=merge(rt[u],create(u,v,w));
	}
	while(rt[u]&&sub(u,t[rt[u]].x.u)&&sub(u,t[rt[u]].x.v))
		push_down(rt[u]),rt[u]=merge(t[rt[u]].s[0],t[rt[u]].s[1]);
	if(rt[u]) push_down(rt[u]),f[u]=t[rt[u]].x.f; else f[u]=inf;
}
int main(){
	freopen("path.in","r",stdin);
	freopen("path.out","w",stdout);
	scanf("%d%d",&n,&m);
	for(int i=1,u,v,w;i<=m;i++)
		scanf("%d%d%d",&u,&v,&w),add(u,v,w);
	memset(dis,0x3f,sizeof(dis)),q.push({dis[1]=0,1});
	while(q.size()){
		int u=q.top().second; q.pop();
		if(p[u]) continue; p[u]=1;
		for(int i=head[u];i;i=e[i].next){
			int v=e[i].to,w=e[i].val;
			if(dis[v]>dis[u]+w)
				q.push({-(dis[v]=dis[u]+w),v});
		}
	} dfs0(1),dfs1(1);
	for(int i=2;i<=n;i++)
		printf("%lld\n",f[i]==inf?-1ll:f[i]);
	return 0;
}
```
