考场上碰到的题，一眼整体二分然后场切了，

用最短路算出来每个点到 $K$ 个关键点的最近距离 $dis_u$。

然后把边 $(u,v)$ 按照 $\min(dis_u,dis_v)$ 从小到大排序。

我们直接 $solve(l,r,L,R)$。

令 $mid=\frac{l+r}{2}$，然后每次把编号在 $[mid+1,r]$ 中的边加入并查集，检查每个询问的连通性，若连通那么递归到右区间，若不连通那递归到左区间。

实现一个**可撤销并查集**即可，注意不要路径压缩！要按秩合并！

复杂度 $\mathcal{O}(n\log n)$。

然后赛后讲的解法是 kruskal 重构树，怎么感觉写麻烦了...

kruskal 重构树的做法就是把 $\min(dis_u,dis_v)$ 作为边权建一棵最大生成树，然后对于一个询问就变成了查询树上 $S,T$ 之间的路径的最小值，这个可以倍增解决，是在线的。

附上整体二分的代码：

```c++
#include<bits/stdc++.h>
#define FL(i,a,b) for(int i=(a);i<=(b);i++)
#define FR(i,a,b) for(int i=(a);i>=(b);i--)
#define ll long long
#define PLI pair<ll,int>
#define PII pair<int,int>
using namespace std;
const int MAXN = 1e5 + 10;
const int MAXM = 2e5 + 10;
int n,m,K,Q,top=0;
int fa[MAXN],siz[MAXN];
PII his[MAXN];
struct edge{
	int u,v;
	ll w,mn;
}e[MAXM];
struct dat{
	int S,T,id;
}q[MAXN],c[MAXN];
ll dis[MAXN];
bool vis[MAXN];
ll ans[MAXN];
vector<PII>G[MAXN];
int find(int x){
	if(fa[x]==x) return x;
	return find(fa[x]);
}
void merge(int x,int y,int op){
	x=find(x),y=find(y);
	if(x==y) return ;
	if(siz[x]>siz[y]) swap(x,y);
	fa[x]=y,siz[y]+=siz[x];
	if(op) his[++top]={x,y};
}
void solve(int l,int r,int L,int R){
	if(l==r){
		if(!l) return ;
		FL(i,L,R) ans[q[i].id]=(e[l].mn?e[l].mn-1:0);
		merge(e[l].u,e[l].v,0);
		return ;
	}
	int mid=(l+r)>>1;
	FL(i,mid+1,r) merge(e[i].u,e[i].v,1);
	int Le=L-1,Ri=R+1;
	FL(i,L,R){
		if(find(q[i].S)!=find(q[i].T)) c[++Le]=q[i];
		else c[--Ri]=q[i];
	}
	while(top) fa[his[top].first]=his[top].first,siz[his[top].second]-=siz[his[top].first],top--;
	FL(i,L,R) q[i]=c[i];
	solve(mid+1,r,Ri,R);
	solve(l,mid,L,Le);
}
bool cmp(edge p,edge q){
	return p.mn<q.mn;
}
int main(){
	freopen("gold.in","r",stdin);
	freopen("gold.out","w",stdout);
	scanf("%d%d",&n,&m);
	FL(i,0,n) fa[i]=i,siz[i]=1;
	FL(i,1,m){
		scanf("%d%d%lld",&e[i].u,&e[i].v,&e[i].w);
		G[e[i].u].push_back({e[i].v,e[i].w});
		G[e[i].v].push_back({e[i].u,e[i].w});
	}
	priority_queue<PLI>pq;
	memset(dis,0x3f,sizeof(dis));
	scanf("%d",&K);
	FL(i,1,K){
		int x;
		scanf("%d",&x);
		dis[x]=0,pq.push({0,x});
	}
	while(!pq.empty()){
		int u=pq.top().second;
		pq.pop();
		if(vis[u]) continue;
		vis[u]=1;
		for(auto i:G[u]){
			int v=i.first,w=i.second;
			if(dis[v]>dis[u]+w){
				dis[v]=dis[u]+w;
				pq.push({-dis[v],v});
			}
		}
	}
	FL(i,1,m) e[i].mn=min(dis[e[i].u],dis[e[i].v]);
	sort(e+1,e+m+1,cmp);
	scanf("%d",&Q);
	FL(i,1,Q) scanf("%d%d",&q[i].S,&q[i].T),q[i].id=i;
	solve(0,m,1,Q);
	FL(i,1,Q) printf("%lld\n",ans[i]);
} 
```
