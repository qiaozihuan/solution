一个经典的结论是，两点之间必须经过的点的个数就是两点在圆方树上路径上圆点的个数。

然后预处理一下，设从 $u$ 到根的路径上有 $a_u$ 个圆点，那么从 $u$ 到 $v$ 的圆点个数就是 $a_u+a_v-2\times a_{lca(u,v)}+[lca(u,v)\le n]$，因为如果 $lca(u,v)$ 是圆点，那么答案还需要加上 $1$。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int n,m,u,v,cnt,cntt,tp,st[1000005],low[1000005],dfn[1000005],q;
int top[1000005],son[1000005],dep[1000005],sz[1000005],fa[1000005],depp[1000005];
vector<int> ve[1000005],ve2[1000005];
void tarjan(int u){
	low[u]=dfn[u]=++cnt,st[++tp]=u;
	for(int v:ve[u]){
		if(!dfn[v]){
			tarjan(v);
			low[u]=min(low[u],low[v]);
			if(low[v]==dfn[u]){
				cntt++;
				do{
					ve2[cntt].emplace_back(st[tp]);
					ve2[st[tp]].emplace_back(cntt);
				}while(st[tp--]!=v);
				ve2[cntt].emplace_back(u),ve2[u].emplace_back(cntt);
			}
		}
		else low[u]=min(low[u],dfn[v]);
	}
}
void dfs1(int u,int fat,int de){
	fa[u]=fat,dep[u]=de,sz[u]=1,depp[u]=depp[fat]+(u<=n);
	for(int v:ve2[u]){
		if(v==fa[u])continue;
		dfs1(v,u,de+1);
		sz[u]+=sz[v];
		if(sz[v]>sz[son[u]])son[u]=v;
	}
}
void dfs2(int u,int tp){
	top[u]=tp;
	if(!son[u])return;
	dfs2(son[u],tp);
	for(int v:ve2[u]){
		if(v==fa[u]||v==son[u])continue;
		dfs2(v,v);
	}
}
int lca(int u,int v){
	while(top[u]!=top[v]){
		if(dep[top[u]]<dep[top[v]])swap(u,v);
		u=fa[top[u]];
	}
	if(dep[u]<dep[v])swap(u,v);
	return v;
}
signed main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin>>n>>m,cntt=n; 
	for(int i=1;i<=m;i++)cin>>u>>v,ve[u].emplace_back(v),ve[v].emplace_back(u);
	for(int i=1;i<=n;i++)if(!dfn[i])tarjan(i);
	dfs1(1,-1,1),dfs2(1,1);
	cin>>q;
	while(q--){
		cin>>u>>v;
		cout<<depp[u]+depp[v]-2*depp[lca(u,v)]+(lca(u,v)<=n)<<"\n";
	}
	return 0;
}
```
