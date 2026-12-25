对于这题，我有一个 $O(\frac{n^3}{64})$ 的 bitset 玄学做法。

第一步，首先对于 $f(i,j)=1$ 的特殊的连通块，先缩点为一个点，

第二步，再看看 $f(i,j)=2$ 的，将他们用并查集连边之后合并，构建树骨架,从而不会产生环。

第三步，先用 BFS 定序然后贪心染色。具体就是对于每一个节点 $v$ 以及其父节点 $p$，由于 BFS 序的性质，任意已染色节点 $u$ 到 $v$ 的路径必经过 $p$，即 $path(u,v)=path(u,p)∪{v}$。

**颜色限制推导**：
- 若 $f_{u,v} = f_{u,p}$：说明 $v$ 的颜色在 $path(u,p)$ 中出现过，将可用集合并上当前集。
- 若 $f_{u,v} = f_{u,p} + 1$：说明 $v$ 的颜色在 $path(u,p)$ 中未出现过，将可用集合并上当前补集。

操作优化：用 DFS 遍历已染色部分，利用 bitset 维护路径颜色集合。

然后取第一个可用颜色即可。最后每个点附上自己缩点的根节点的颜色，并和根节点连上。

Code：
```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const int N=3010;
int n,f[N][N],rt[N],c[N],fa[N],du[N];
vector<int>G[N];
vector<pair<int,int>>E;
int find(int x){return fa[x]==x?x:find(fa[x]);}
bool merge(int x,int y){
	return (x=find(x))^(y=find(y))?(fa[y]=x,1):0;
}
int main(){
	int Ca;scanf("%d%d",&Ca,&n);
	for(int i=1;i<=n;i++)
		for(int j=1;j<=n;j++)
			scanf("%d",&f[i][j]);
	for(int i=1;i<=n;i++){
		rt[i]=i;
		for(int j=1;j<=n;j++)if(f[i][j]==1){rt[i]=j;break;}
	}
	vector<int>vv;
	for(int i=1;i<=n;i++)if(rt[i]==i)vv.push_back(i);
	for(int i=1;i<=n;i++)fa[i]=i;
	for(int i=0;i<vv.size();i++)
		for(int j=i+1;j<vv.size();j++){
			int u=vv[i],v=vv[j];
			if(f[u][v]==2&&merge(u,v)){
				E.push_back({u,v});G[u].push_back(v);G[v].push_back(u);
			}
		}
	if(vv.size()){
		queue<int>q;
		c[vv[0]]=1;fa[vv[0]]=0;
		q.push(vv[0]);
		vector<int>topo;
		while(!q.empty()){
			int u=q.front();q.pop();
			topo.push_back(u);
			for(int v:G[u])if(!c[v])c[v]=-1,fa[v]=u,q.push(v);
		}
		for(int v:topo){
			if(c[v]>0)continue;
			int p=fa[v];
			bitset<N>ok,pc;
			ok.set();
			auto dfs=[&](auto &self,int u,int fa)->void{
				if(++du[c[u]]==1)pc.set(c[u]);
				if(f[u][v]==f[u][p])ok&=pc;
				else if(f[u][v]==f[u][p]+1)ok&=~pc;
				for(int v:G[u])if(v!=fa&&c[v]>0)self(self,v,u);
				if(--du[c[u]]==0)pc.reset(c[u]);
			};
			dfs(dfs,p,0);
			int x=1;while(!ok[x])++x;
			c[v]=x;
		}
	}
	for(int i=1;i<=n;i++)if(rt[i]!=i)c[i]=c[rt[i]],E.push_back({i,rt[i]});
	for(int i=1;i<=n;i++)printf("%d ",c[i]);
	puts("");
	for(auto _:E)printf("%d %d\n",_.first,_.second);
	return 0;
}
```
