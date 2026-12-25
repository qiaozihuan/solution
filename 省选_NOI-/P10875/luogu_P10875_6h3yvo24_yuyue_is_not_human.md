:::info[闲话]
没想到树剖，没想到启合，退役了退网了。  
写完发现可以优化到近似线性？？？   
:::

考虑终态图。若 $u,v$ 最终不连通，答案为 $-1$。否则，随着边加入，一些桥会形成环而消失。  
生成树上每条树边有“消失时间”——第一条将它变成非桥的边的编号。 
询问 $(u,v)$ 的答案就是生成树上 $u$ 到 $v$ 路径上所有树边消失时间的最大值 。若出现 $+\infty$，则答案为 $-1$。

用并查集正序加边，不连通的作为树边。对每条非树边，跳链覆盖路径上的树边消失时间，并用并查集跳过已覆盖的点。  
消失时间的值域为 $O(m)$，桶排后建 Kruskal 重构树：叶子为原图点，内部节点权值为时间。  
询问等价于求两点在重构树上的 LCA 权值，Tarjan 离线处理。不连通或权值为 $m+1$（即 $+\infty$）时输出 $-1$。  

复杂度 $O((n+m+q)\alpha(n))$ 。不过 $n,m,q$ 太小了实际上根本跑不过带 $\log$ 。


## 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=600010,inf=1e9;
int n,m,q;
struct edge{int u,v,id;}d[N];
struct node{int u,v;};vector<node> e[N];
struct DSU{
	int fa[N];
	void init(int n){for(int i=1;i<=n;i++) fa[i]=i;}
	int find(int x){return fa[x]==x?x:fa[x]=find(fa[x]);}
	void merge(int u,int v){fa[find(u)]=find(v);}
}f1,f2,t,k,dq;
int dep[N],fa[N],top[N],dfn[N];
void dfs(int u,int pre,int id){
	dep[u]=dep[fa[u]=pre]+1;top[u]=id;
	for(auto i:e[u]) if(i.u!=pre) dfs(i.u,u,i.v); 
}
void cover(int u,int lca,int t){
	u=f2.find(u);
	while(dep[u]>dep[lca]) dfn[top[u]]=t,f2.merge(u,fa[u]),u=f2.find(fa[u]);
}
vector<edge> g;//非树边 
vector<node> qr[N];
int lca[N],anc[N],vis[N];
void tarjan(int u){
	t.fa[u]=u;anc[u]=u;
	for(auto i:e[u]) if(i.u!=fa[u]) tarjan(i.u),t.merge(i.u,u),anc[t.find(u)]=u;
	vis[u]=1;
	for(auto i:qr[u]) if(vis[i.u]) lca[i.v]=anc[t.find(i.u)];
}
vector<edge> buc[N];int w[N]; 
vector<int> E[N];//重构树 
int tot;
void build(){
	tot=n;
	k.init(2*n);
	for(int i=1;i<=n;i++) if(fa[i]) {
		int val=dfn[top[i]];
		if(val>=inf) val=m+1;
		buc[val].push_back({i,fa[i],0});
	}
	for(int val=1;val<=m+1;val++){
		for(auto i:buc[val]){
			int fu=k.find(i.u),fv=k.find(i.v);
			if(fu!=fv){
				w[++tot]=val;  
				E[tot].push_back(fu);E[tot].push_back(fv);
				k.merge(fu,tot);k.merge(fv,tot);
			}
		}
	}
}
struct query{int v,id;};vector<query> qry[N];
int ans[N],qanc[N],vis2[N];
void qlca(int u){
	dq.fa[u]=u;qanc[u]=u;
	for(auto v:E[u]) qlca(v),dq.merge(v,u),qanc[dq.find(u)]=u;
	vis2[u]=1;
	for(auto i:qry[u]) if(vis2[i.v]) ans[i.id]=w[qanc[dq.find(i.v)]];
}
vector<edge> G(N);
signed main(){
	cin>>n>>m;
	for(int i=1;i<=m;i++) cin>>d[i].u>>d[i].v,d[i].id=i;
	f1.init(n);
	for(int i=1;i<=m;i++){
		int u=d[i].u,v=d[i].v;
		if(f1.find(u)!=f1.find(v)) f1.merge(u,v),e[u].push_back({v,d[i].id}),e[v].push_back({u,d[i].id});
        else g.push_back(d[i]);
	}
	memset(dfn,0x3f,sizeof(dfn));f2.init(n);
	for(int i=1;i<=n;i++) if(!dep[i]) dfs(i,0,0);
	
	for(auto x:g){
		qr[x.u].push_back({x.v,x.id});
		qr[x.v].push_back({x.u,x.id});
	}
	t.init(n);
	for(int i=1;i<=n;i++) if(!vis[i]) tarjan(i);
	for(auto x:g) G[x.id]=x;
	for(int i=1;i<=m;i++) if(G[i].id!=0) cover(G[i].u,lca[G[i].id],G[i].id),cover(G[i].v,lca[G[i].id],G[i].id);
	build();
	cin>>q;
	for(int i=1,u,v;i<=q;i++){
		cin>>u>>v;
		if(f1.find(u)!=f1.find(v)) ans[i]=-1; 
		else qry[u].push_back({v,i}), qry[v].push_back({u,i});
	}
	dq.init(tot);
	for(int i=1;i<=tot;i++) if(!E[i].empty()&&k.find(i)==i) qlca(i);
	for(int i=1;i<=q;i++) cout<<(ans[i]==-1||ans[i]==m+1?-1:ans[i])<<'\n';
	return 0;
}
```
