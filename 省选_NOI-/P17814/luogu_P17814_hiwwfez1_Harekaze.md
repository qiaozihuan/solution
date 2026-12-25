可以说没有什么难度吧，令 $v\to a$。

显然答案只会产生于 $u$ 的不同子树间，这个东西可以在合并子树的过程中统计。所以考虑 DSU on tree，发现对于固定一个 $u$ 和 $v_1$，可以产生贡献的 $v_2$ 满足 $dep_{v_2}\leq 2\times dep_u-dep_{v_1}+k\land a_{v_2}=2\times a_u-a_{v_1}$。

这个东西直接为每个 $a$ 开一个 pbds 维护这个 $dep$，查询的时候直接 order_of_key 统计即可。

::::success[代码]
```cpp
#include<bits/stdc++.h>
#include<ext/pb_ds/tree_policy.hpp>
#include<ext/pb_ds/assoc_container.hpp>
using namespace std;
using namespace __gnu_pbds;
const int N=1e5+5,INF=1e9;typedef long long ll;
typedef tree<pair<int,int>,null_type,less<pair<int,int>>,rb_tree_tag,tree_order_statistics_node_update>MAI;
ll ans;MAI s[N];struct edge{int u,v,nxt;}e[2*N];
int n,m,cnt,idx,a[N],h[N],id[N],dfn[N],dep[N],siz[N],son[N];
inline void add(int u,int v){e[++idx]={u,v,h[u]},h[u]=idx;}
void dfs(int u,int fa)
{
	siz[u]=1,dep[u]=dep[fa]+1;
	cnt=cnt+1,dfn[u]=cnt,id[cnt]=u;
	for(int i=h[u];i!=-1;i=e[i].nxt)
	{
		int v=e[i].v;
		if(v==fa)continue;
		dfs(v,u),siz[u]+=siz[v];
		if(!son[u]||siz[son[u]]<siz[v])son[u]=v;
	}
}
void solve(int u,int fa,int op)
{
	for(int i=h[u];i!=-1;i=e[i].nxt)
	{
		int v=e[i].v;
		if(v==fa||v==son[u])continue;
		solve(v,u,0);
	}
	if(son[u])solve(son[u],u,1);
	for(int i=h[u];i!=-1;i=e[i].nxt)
	{
		int v=e[i].v;
		if(v==fa||v==son[u])continue;
		for(int j=dfn[v];j<=dfn[v]+siz[v]-1;j++)
		{
			int k=id[j];
			if(2*a[u]<a[k]||2*a[u]>a[k]+n||s[2*a[u]-a[k]].empty())continue;
			ans+=2*s[2*a[u]-a[k]].order_of_key({2*dep[u]-dep[k]+m,INF});
		}
		for(int j=dfn[v];j<=dfn[v]+siz[v]-1;j++)s[a[id[j]]].insert({dep[id[j]],id[j]});
	}
	s[a[u]].insert({dep[u],u});
	if(!op)for(int i=dfn[u];i<=dfn[u]+siz[u]-1;i++)s[a[id[i]]].clear();
}
int main()
{
	scanf("%d%d",&n,&m);
	memset(h,-1,sizeof(h));
	for(int i=1;i<=n;i++)scanf("%d",&a[i]);
	for(int i=2;i<=n;i++)
	{
		int x;
		scanf("%d",&x);
		add(i,x),add(x,i);
	}
	dfs(1,0),solve(1,0,0);
	printf("%lld\n",ans);
	return 0;
}
```

::::
