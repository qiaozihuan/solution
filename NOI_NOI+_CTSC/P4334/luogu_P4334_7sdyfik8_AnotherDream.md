## 题意简述
一个无向图，每次删掉一个点或边（没有后续影响），问你两个点的可达性。
## 思路
提供一个无脑但难写的想法，为了在校内 OJ 卡常优化到了 $O\left(n\log n + q\right)$。

首先要 Tarjan 求割点和桥，建出搜索树。

### 删边
不是桥是不造成影响的。如果是桥的话，因为桥一定在搜索树上，判断它是否在路径上就好。

:::info[如何快速判断路径是否包含这条边？]
设边 $\left(u,v\right)$ 中深度更大的为 $x$，如果 $A$ 和 $B$ 中的一个在 $x$ 的子树内，另一个不在，路径就一定包含这条边，反之亦然成立。
:::

### 删点
如果不是割点或者不在路径上也是没用的，这个可以通过 LCA 直接判出来。

如果是割点，我们尝试将离割点远的点 $A$ 和 $B$ 往割点上走。也就是找到在 $A$ 到 $B$ 的路径上，割点 $C$ 两侧的点 $x$ 和 $y$。因为是简单路径，很显然 $x\neq y$。 

:::info[如何求 $x$ 和 $y$？]
我们设 $\text{LCA}\left(A,B\right)=k$，割点为 $u$，如果说 $u$ 在 $k\rightarrow A$ 的路径上，那就是 $u$ 的某个儿子，也就是 $A$ 向上跳 $dep_k-dep_A-1$ 步。否则就是 $u$ 的父亲。
:::

我们再次考虑联通要判什么。  
因为搜索树没有横叉边，所以说断开之后，子树只能通过返祖边与父亲联通，如果 $x$ 和 $y$ 都与父亲联通的话，根据传递性，$A$ 和 $B$ 就联通。  
至于判联通，直接再用 Tarjan，只需要看 $low_x$ 是不是小于 $dfn_u$ 就行了。

## 代码
轻微压行。
:::success[Code]
``` cpp
#include <bits/stdc++.h>
using namespace std;
#define endl '\n'
#define fst ios::sync_with_stdio(false); cin.tie(0); cout.tie(0);
const int N = 1e5 + 10, M = 20;
int n,m,dfn[N],idx,id[N],low[N],vis[N],is[N],q,st[M][N],siz[N],dep[N],len[N],son[N],lg[N],fa[M][N],top[N];
//vis判的是割点 is代表与父亲的边是否是桥
vector<int> g[N],g1[N],up[N],down[N];
inline void tarjan(int u,int f) {
	low[u]=dfn[u]=++idx,siz[u]=1,dep[u]=dep[f]+1,len[u]=1,st[0][dfn[u]]=f,fa[0][u]=f;
	for(int k=1;dep[u]-(1<<k)>0;k++) fa[k][u]=fa[k-1][fa[k-1][u]];//预处理 2^k 祖先
	bool flg=0;
	int ch=0;
	for(int v:g[u]) {
		if(!dfn[v]) {
			ch++,g1[u].push_back(v),g1[v].push_back(u),tarjan(v,u),siz[u]+=siz[v],low[u]=min(low[u],low[v]);//建搜索树
			if(len[v]+1>len[u]) len[u]=len[v]+1,son[u]=v;//长链剖分
			if(low[v]>dfn[u]) is[v]=1;//桥
			if(f!=0&&low[v]>=dfn[u]) vis[u]=1;//割点
		}
		else if(v!=f||flg) low[u]=min(low[u],dfn[v]);
		else flg=1;
	}
	if(f==0&&ch>=2) vis[u]=1;//割点
}
inline int lca(int u,int v) {//dfn求lca
	if(u==v) return u;
	u=dfn[u],v=dfn[v];
	if(u>v) swap(u,v);
	u++;
	int k=lg[v-u+1];
	int x=st[k][u],y=st[k][v-(1<<k)+1];
	if(dfn[x]<dfn[y]) return x;
	return y;
}
inline void dfs(int u,int f) {//维护出top
	top[u]=f;
	if(son[u]) dfs(son[u],f);
	for(int v:g1[u]) if(v!=fa[0][u]&&v!=son[u]) dfs(v,v);
}
inline int ka(int u,int k) {//树上k级祖先模板
	if(k==0) return u;
	u=fa[lg[k]][u],k-=(1<<lg[k]);
	k-=dep[u]-dep[top[u]],u=top[u];
	if(k>0) return up[u][k];
	return down[u][-k];
}
signed main() {
	fst;
	lg[0]=-1;
	for(int i=1;i<=100000;i++) {//预处理log2
		if((i&(i-1))==0) lg[i]=lg[i-1]+1;
		else lg[i]=lg[i-1];
	}
	cin>>n>>m;
	for(int i=1,u,v;i<=m;i++) {
		cin>>u>>v;
		g[u].push_back(v),g[v].push_back(u);
	}
	tarjan(1,0),dfs(1,1);
	for(int k=1;(1<<k)<=n;k++) {//st表维护dfn求lca
		for(int i=1;i+(1<<k)-1<=n;i++) {
			int x=st[k-1][i],y=st[k-1][i+(1<<(k-1))];
			if(dfn[x]<dfn[y]) st[k][i]=x;
			else st[k][i]=y;
		}
	}
	for(int u=1;u<=n;u++) {//树上k级祖先，维护每个链顶端向上0-len步和向下0-len步
		if(top[u]!=u) continue;
		up[u].push_back(u),down[u].push_back(u);
		for(int i=1;i<len[u];i++) up[u].push_back(fa[0][up[u].back()]),down[u].push_back(son[down[u].back()]);
	}
	cin>>q;
	while(q--) {
		int op;
		cin>>op;
		if(op==1) {
			int u,v,x,y;
			cin>>u>>v>>x>>y;
			if(dep[x]>dep[y]) swap(x,y);
			if(is[y]&&fa[0][y]==x) {//桥
				int res=(dfn[y]<=dfn[u]&&dfn[u]<=dfn[y]+siz[y]-1)+(dfn[y]<=dfn[v]&&dfn[v]<=dfn[y]+siz[y]-1);//dfn判是否在子树里
				if(res==1) cout<<"no"<<endl;//只有一个在子树里
				else cout<<"yes"<<endl;
			}
			else cout<<"yes"<<endl;
		}
		else {
			int u,v,x;
			cin>>u>>v>>x;
			int k=lca(u,v);
			if(vis[x]) {//割点
				if(lca(x,k)==k&&(lca(x,u)==x||lca(x,v)==x)) {//在路径上
					int U,V;
					if(x==k) U=ka(u,dep[u]-dep[x]-1),V=ka(v,dep[v]-dep[x]-1);//这里就是分讨求割点两边的点
					else if(lca(x,u)==x) U=ka(u,dep[u]-dep[x]-1),V=fa[0][x];
					else U=fa[0][x],V=ka(v,dep[v]-dep[x]-1);
					int res=0;//如果说U或V与父亲联通的话res就加1
					if(U==fa[0][x]) res++;//父亲一定与自身联通
					else if(low[U]<dfn[x]) res++;//能往上走
					if(V==fa[0][x]) res++;//同理
					else if(low[V]<dfn[x]) res++;
					if(res==2) cout<<"yes"<<endl;//全联通
					else cout<<"no"<<endl;
				}
				else cout<<"yes"<<endl;
			}
			else cout<<"yes"<<endl;
		}
	}
	return 0;
}
```
:::
