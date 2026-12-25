## 题意描述
给定 $n$ 个点 $m$ 条边的无向图。$p$ 次操作，每次操作加一条边 $(u,v)$，然后回答 $u,v$ 是否属于同一个边双连通分量。如果属于，求这个边双连通分量的大小，否则输出 `No`。

$n,m,p\le2 \times 10^5$。

## 题解
手玩一下这个过程，就会发现如果新加入的一条边两端在没加之前已经在同一连通块内，就会出现环，就会把这个环也加入边双连通分量中。

考虑先把 $n+p$ 条边都加进来，建成一棵**加入时间最小的生成树**，并把树边打上标记，这样我们就能在之后的操作中快速维护这棵树上的祖先 $fa$ 和深度 $dep$ 信息。

接着重新初始化并查集，然后把树上的每个点都看作一个大小为 $1$ 的边双连通分量。此时的并查集要用于缩点，并查集中 $f$ 数组的值就表示该节点所在的边双连通分量中的 LCA。

当一条非树边加入时，会把一条链 $(u,v)$ 上所有点缩成一个点，并更新边双连通分量的大小。此时只需要取 $u,v$ 中深度较大的点一步步往上跳即可。

每个点在缩的时候只会被访问一次，时间复杂度 $O(n+m+p)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
void read(int &x){
	x=0;
	char ch=getchar();
	while(ch<'0'||ch>'9') ch=getchar();
	while(ch>='0'&&ch<='9') x=x*10+ch-'0',ch=getchar();
}
void write(int x){
	if(x>9) write(x/10);
	putchar(x%10+'0');
}
#define N 200010
#define M 400010
int n,m,p,u[M],v[M],f[N],siz[N],ans[M],fa[N],dep[N];
vector<int> e[N];
int find(int x){
	return x==f[x]?x:f[x]=find(f[x]);
}
int merge(int u,int v){
	u=find(u),v=find(v);
	while(u!=v){
		if(dep[u]<dep[v]) swap(u,v);
		int nxt=find(fa[u]);
		siz[nxt]+=siz[u],f[u]=nxt;
		u=nxt;
	}
	return u;
}
void dfs(int u){
	for(int v:e[u])
		if(v!=fa[u]){
			fa[v]=u,dep[v]=dep[u]+1;
			dfs(v);
		}
}
int main(){
	read(n),read(m),read(p);
	for(int i=1;i<=n;i++) f[i]=i;
	for(int i=1;i<=m+p;i++){
		read(u[i]),read(v[i]);
		int fu=find(u[i]),fv=find(v[i]);
		if(fu!=fv){
			ans[i]=1;
			f[fu]=fv;
			e[u[i]].push_back(v[i]);
			e[v[i]].push_back(u[i]);
		}
	}
	for(int i=1;i<=n;i++)
		if(!fa[i]) dfs(i);
	for(int i=1;i<=n;i++) f[i]=i,siz[i]=1;
	for(int i=1;i<=m;i++)
		if(!ans[i]) merge(u[i],v[i]);
	for(int i=m+1;i<=m+p;i++){
		if(ans[i]) puts("No");
		else{
			write(siz[merge(u[i],v[i])]);
			putchar('\n');
		}
	}
}
```
