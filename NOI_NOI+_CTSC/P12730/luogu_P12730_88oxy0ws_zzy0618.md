同学的搬题比赛过的，写一篇题解。

考虑选了一个餐厅剩余的位置如何计算，如果直接挂在 $c_i$ 上会不可避免地要获取祖先节点的信息。不好做也不符合 DP 的要求。而如果将其挂在 $c_i$ 的 $d_i$ 级祖先 $f$ 上（如果没有就挂到 $1$ 上），只考虑 $f$ 子树内的答案的话刚好可以对 $f$ 子树内挖掉一个连通块形成的一个森林进行查询，且相对祖先关系不变。

$dp_u$ 表示 $u$ 子树的答案。一种挂在 $u$ 子树上的餐厅一个都不选，那就是 $\sum_{v}dp_v$，如果选了某个餐厅 $(c_i,d_i)$，我们就要查询所有 $\sum_wdp_w[dis(w,c_i)=d_i+1]$。这个用点分树维护是简单的，甚至都不用像模板题那样上线段树，直接用 `map` 记录一下即可。

复杂度 $O(n\log^2n)$，由于 `map` 部分实现得很不精细，如果实现得好可以做到一只 $\log$。

```cpp
#include<bits/stdc++.h>
#define ll long long
#define pii pair<int,int>
#define eb emplace_back
using namespace std;
const int N=1e5+5,F=2e9;
int n,m,dep[N],f[N][17];
bool vis[N];
int fa[N],siz[N],maxn[N],rt,cnt;
map<int,ll> mp[N],pm[N];ll ans[N];
vector<int> e[N];
vector<array<int,3>> v[N];
void dfs(int u){
    for(int i=1;i<17;++i)
        f[u][i]=f[f[u][i-1]][i-1];
    for(int v:e[u]){
        if(v==f[u][0])continue;
        dep[v]=dep[u]+1;
        f[v][0]=u,dfs(v);
    }
}int lca(int u,int v){
	if(dep[u]<dep[v])swap(u,v);
	for(int i=16;i>=0;--i)
		if(dep[f[u][i]]>=dep[v])
			u=f[u][i];
	if(u==v)return u;
	for(int i=16;i>=0;--i)
		if(f[u][i]!=f[v][i])
			u=f[u][i],v=f[v][i];
	return f[u][0];
}int dis(int u,int v){
	return dep[u]+dep[v]-dep[lca(u,v)]*2;
}void find(int u,int fa){
	siz[u]=1,maxn[u]=0;
	for(int v:e[u]){
		if(v==fa||vis[v])continue;
		find(v,u),siz[u]+=siz[v];
		maxn[u]=max(maxn[u],siz[v]);
	}maxn[u]=max(maxn[u],cnt-siz[u]);
	if(maxn[u]<maxn[rt])rt=u;
}void bd(int u){
	vis[u]=1;
	for(int v:e[u]){
		if(vis[v])continue;
		cnt=siz[v],maxn[rt=0]=F;
		find(v,0),fa[rt]=u,bd(rt);
	}
}void upd(int x,ll z){
    for(int y=x;y;y=fa[y]){
        mp[y][dis(y,x)]+=z;
        if(fa[y])pm[y][dis(fa[y],x)]+=z;
    }
}ll ask(int x,int k){
    ll res=0;
	for(int y=x;y;y=fa[y]){
        if(mp[y].count(k-dis(y,x)))
            res+=mp[y][k-dis(y,x)];
		if(fa[y]&&pm[y].count(k-dis(fa[y],x)))
            res-=pm[y][k-dis(fa[y],x)];
	}return res;
}void dfs1(int u){
    for(int v:e[u])
        if(v!=f[u][0])dfs1(v),ans[u]+=ans[v];
    for(auto x:v[u])
        ans[u]=max(ans[u],ask(x[0],x[1]+1)+x[2]);
    upd(u,ans[u]);
}signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    cin>>n>>m;
    for(int i=1,u,v;i<n;++i)
        cin>>u>>v,e[u].eb(v),e[v].eb(u);
    dfs(dep[1]=1);
    maxn[rt=0]=F,cnt=n;
    find(1,0);bd(rt);
    for(int i=1,j,x,y,d,z;i<=m;++i){
        cin>>x>>d>>z;
        for(y=x,j=0;j<17;++j)
            if((d>>j)&1)y=f[y][j];
        v[max(1,y)].eb(array<int,3>{x,d,z});
    }dfs1(1),cout<<ans[1]<<'\n';
    return 0;
}
```
