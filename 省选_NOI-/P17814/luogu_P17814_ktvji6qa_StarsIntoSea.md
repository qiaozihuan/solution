考虑在 LCA 上统计答案，不难想到 dsu on tree。

从这个想法考虑，发现需要维护这么一个数据结构：

- 插入点 $y$，需要记录深度 $dep$ 和权值 $val$。
- 对于一个点 $x$，需要数有多少 $y$ 满足 $dep_x + dep_y - 2 \times dep_{lca} \le k$ 且 $val_x + val_y = 2 \times val_{lca}$。

发现我们需要的 $y$ 的权值是固定的，也就是 $2 \times val_{lca} - val_x$。

考虑 $n$ 个线段树，每个线段树记录插入点中权值为 $i$ 的点的深度信息。查询时相当于在第 $2\times val_{lca} - val_x$ 个线段树统计 $[1, k + 2 \times dep_{lca}-dep_{x}]$ 的区间和。

具体实现需要动态开点。

时间复杂度 $O(n \log^2 n)$。

```cpp
#include <bits/stdc++.h>
using namespace std;
const int N=1e5+5;
int n,k;
int val[N],dep[N];
int fa[N],rt[N*2],lc[N*30],rc[N*30],t[N*30],idx=0;
int son[N],sz[N],vis[N];
vector<int> g[N],cl;
void dfs(int x){
	dep[x]=dep[fa[x]]+1;
	sz[x]=1;
	int mxs=-1;
	for(int y:g[x]){
		dfs(y);
		sz[x]+=sz[y];
		if(sz[y]>mxs) mxs=sz[y],son[x]=y;
	}
}
#define mid (l+r>>1)
void upd(int &u,int l,int r,int x){
	if(!u) u=++idx;
	t[u]++;
	if(l==r) return ;
	if(x<=mid) upd(lc[u],l,mid,x);
	else upd(rc[u],mid+1,r,x);
}
int query(int u,int l,int r,int x,int y){
	if(!u||x>y) return 0;
	if(x<=l && r<=y) return t[u];
	int ans=0;
	if(x<=mid) ans=query(lc[u],l,mid,x,y);
	if(y>mid) ans+=query(rc[u],mid+1,r,x,y);
	return ans;
}
int cnt=0;
void init(){
	for(int i=1;i<=idx;++i) t[i]=lc[i]=rc[i]=0;
	for(int i:cl) rt[i]=0;
	cl.clear(); idx=0;
}
#define ll long long
ll res=0;
void ask(int x,int lca){
	if(2*val[lca]-val[x]>=0) res+=query(rt[2*val[lca]-val[x]],1,n,1,k+2*dep[lca]-dep[x]);
	for(int y:g[x]) ask(y,lca);
}
void add(int x,int lca){
	if(!rt[val[x]]) cl.push_back(val[x]);
	upd(rt[val[x]],1,n,dep[x]);
	for(int y:g[x]) add(y,lca);
}
void solve(int x,int opt){
	for(int y:g[x]) if(y^son[x])
		solve(y,0);
	if(son[x]) solve(son[x],1);
	for(int y:g[x]) if(y^son[x])
		ask(y,x),add(y,x);
	if(!rt[val[x]]) cl.push_back(val[x]);
	upd(rt[val[x]],1,n,dep[x]);
	if(!opt) init();
}
int main(){
	scanf("%d%d",&n,&k);
	for(int i=1;i<=n;++i) scanf("%d",&val[i]);
	for(int i=2;i<=n;++i){
		scanf("%d",&fa[i]);
		g[fa[i]].push_back(i);
	}
	dfs(1);
	solve(1,0);
	printf("%lld\n",res<<1);
}
```
