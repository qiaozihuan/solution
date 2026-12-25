每个右括号匹配到的左括号是固定的，在 DFS 的时候记录祖先中最近的未匹配的左括号即可求出。

从合法括号序列的构造方式思考：

对于第一种 $\text{(A)}$ 的形式，相当于一对**匹配的**括号。

对于第二种 $\text{AB}$，可以展开成 $\text{(A)(B)}$ 的形式，相当于两个相邻**已经匹配**且**类型不同**的括号。

由于要求的是最大连通块，不难想到进行图论建模。将上面两种括号对连边，在新建出来的同一个连通块内的点就是一个合法点集。

连通性可以使用并查集维护，但答案并不是最大的连通块的大小。

可以发现对于第一种连边，是没有考虑匹配的括号对中间的点的。

定义一个连通块内的权值为包含所有连通块内的点的极小连通块的点数，答案实际上是连通块的最大权值。

设点集按 dfs 序排序后分别为 $a_1,a_2,\dots,a_k$，则连通块的权值为：

$$
\newcommand{\t}{\operatorname}
\frac{\t{dis}(a_1,a_2)+\t{dis}(a_2,a_3)+\dots+\t{dis}(a_{n-1},a_n)+\t{dis}(a_n,a_1)}{2}+1
$$

分子相当于极小连通块上每条边遍历了两次，除以 $2$ 就是边数，再加 $1$ 就是点数。

代码实现的与式子略有不同，但原理是一样的，时间复杂度 $\mathcal O(n\log n)$。

```cpp
#include<bits/stdc++.h>
#define N 500005
#define getc getchar
using namespace std;
bitset<N>op,vis;
vector<int>a[N],s[N];
int n,m,idx,ans,v[N],fa[N],Fa[N];
int dep[N],dfn[N],siz[N],top[N],hson[N];
int zbb(int x){return Fa[x]?Fa[x]=zbb(Fa[x]):x;}
void merge(int x,int y){vis[x]=vis[y]=true;
x=zbb(x),y=zbb(y);if(x^y) Fa[x]=y;}
void dfs1(int x){
	dep[x]=dep[fa[x]]+1,dfn[x]=++idx,siz[x]=1;
	for(auto p:s[x]) if(p^fa[x]){
		fa[p]=x,dfs1(p),siz[x]+=siz[p];
		if(siz[p]>siz[hson[x]])	hson[x]=p;
	}
}
void dfs2(int x,int t){
	top[x]=t;
	if(hson[x]) dfs2(hson[x],t);
	for(auto p:s[x]) 
		if(p^fa[x]&&p^hson[x])
			dfs2(p,p);
}
int LCA(int x,int y){
	for(;top[x]^top[y];x=fa[top[x]])
		if(dep[top[x]]<dep[top[y]])
			swap(x,y);
	return dep[x]<dep[y]?x:y;
}
void dfs(int x){
	int t=v[x];if(v[x]&&op[x])
		merge(x,v[x]),t=v[v[x]];
	else if(!op[x]) t=x;
	for(auto p:s[x]) if(p^fa[x])
		v[p]=t,dfs(p);
}
int main(){
	scanf("%d",&n);
	for(int i=1;i<=n;i++){
		char c=getc();
		while(c^'('&&c^')') c=getc();
		op[i]=c==')';
	}
	for(int i=1,u,v;i<n;i++)
		scanf("%d%d",&u,&v),
		s[u].emplace_back(v),
		s[v].emplace_back(u);
	dfs1(1),dfs2(1,1),dfs(1);
	for(int i=2;i<=n;i++) vis[i]&&vis[fa[i]]
		&&op[i]^op[fa[i]]?merge(i,fa[i]):void();
	for(int i=1;i<=n;i++) a[zbb(i)].emplace_back(i);
	for(int i=1;i<=n;i++) if(a[i].size()>1){
		int cnt=1;sort(a[i].begin(),a[i].end(),[](int x,int y){return dfn[x]<dfn[y];});
		for(int j=1;j<a[i].size();j++) cnt+=dep[a[i][j]]-dep[LCA(a[i][j],a[i][j-1])];
		ans=max(ans,cnt);
	}printf("%d",ans);
	return 0;
}
```
