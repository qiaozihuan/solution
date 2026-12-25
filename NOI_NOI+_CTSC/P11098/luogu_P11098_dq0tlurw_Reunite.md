感谢 le0n 的耐心指导。

观察一下，最终路径的并一定是一棵树，并且分叉的节点个数恰为 $n$，也就是说，整棵树有用的点边信息为 $O(n)$，我们希望高效地压缩这棵树。

先求出每个分叉的坐标，这个可以一个 bit 直接算出来。把询问离线，考虑按照层数从 $n$ 到 $0$ 扫描线，用数据结构维护当前层对应在树上的节点编号，那么我们只需要维护：合并两个点并修改编号，查询从左到右第 $x$ 个点的编号。这个可以线段树或 bit 上二分一下做。然后树上的连边就是所有合并后的新编号与原来两个编号的连边。

然后我们就把这棵树求出来了，上任意一种简单 LCA 算法就可以了。注意若两个询问点对应树上编号相等，则直接输出层数较浅的点。

时间复杂度 $O((n+q)\log n)$。

---

```cpp
#include <cstdio>
#include <cstring>
#include <algorithm>
#include <vector>
#include <set>
#define ll long long
#define mod 9191891
using namespace std;

int n,q,m,cnt;
int a[500005];
int b[500005];
int U[1000005];
int xx[500005];
int yy[500005];
int uu[1000005];
int vv[1000005];
int dep[1000005];
int fa[21][1000005];
vector <int> e[1000005];
vector <pair <int,int>> g[500005];

inline void in(int &n){
	n=0;
	char c=getchar();
	while(c<'0' || c>'9') c=getchar();
	while(c>='0'&&c<='9') n=n*10+c-'0',c=getchar();
	return ;
}

struct BIT{
	int t[500005];
	inline void add(int x,int k){while(x<=n) t[x]+=k,x+=x&-x;return ;}
	inline int ask(int x){int s=0;while(x) s+=t[x],x^=x&-x;return s;}
}t;

int pu[50];
int id[2000005];
int sz[2000005];

inline void build(int u,int l,int r){
	sz[u]=r-l+1;
	if(l==r){id[u]=l+1;return ;}
	int mid=(l+r)>>1;
	build(u<<1,l,mid);
	build(u<<1|1,mid+1,r);
	return ;
}

inline void qry(int u,int l,int r,int k){
	pu[++cnt]=u;
	if(l==r) return ;
	int mid=(l+r)>>1;
	if(sz[u<<1]>=k) qry(u<<1,l,mid,k);
	else qry(u<<1|1,mid+1,r,k-sz[u<<1]);
}

inline void dfs(int u,int f){
	fa[0][u]=f;
	dep[u]=dep[f]+1;
	for(int v:e[u]) dfs(v,u);
	return ;
}

inline int LCA(int u,int v){
	if(dep[u]<dep[v]) swap(u,v);
	int t=dep[u]-dep[v];
	for(int i=0;i<=18;i++)
		if(t&(1<<i)) u=fa[i][u];
	if(u==v) return u;
	for(int i=18;i>=0;i--)
		if(fa[i][u]!=fa[i][v]) u=fa[i][u],v=fa[i][v];
	return fa[0][u];
}

int main(){
	// freopen("qwq.in","r",stdin);
	in(n);
	for(int i=1;i<=n;i++) in(a[i]),b[a[i]-1]=a[i]-1-t.ask(a[i]),t.add(a[i],1);
	in(q);
	for(int i=1;i<=q;i++){
		int x,y;
		xx[i]=1e9;
		in(x),in(y);
		if(x<xx[i]) xx[i]=x,yy[i]=y;
		g[x].push_back({y,i});
		in(x),in(y);
		if(x<xx[i]) xx[i]=x,yy[i]=y;
		g[x].push_back({y,i+q});
	}
	for(int i=0;i<=n;i++){
		m++;
		uu[m]=n;
		vv[m]=i;
	}
	for(auto tmp:g[n]) U[tmp.second]=tmp.first+1;
	build(1,0,n);
	for(int i=n-1;i>=0;i--){
		m++;
		qry(1,0,n,b[i]+1);
		e[m].emplace_back(id[pu[cnt]]);
		id[pu[cnt]]=m;
		cnt=0;
		qry(1,0,n,b[i]+2);
		e[m].emplace_back(id[pu[cnt]]);
		while(cnt--) sz[pu[cnt+1]]--;
		uu[m]=i,vv[m]=b[i];
		for(auto tmp:g[i]) qry(1,0,n,tmp.first+1),U[tmp.second]=id[pu[cnt]],cnt=0;
	}
	dfs(m,0);
	for(int j=1;j<=18;j++)
		for(int i=1;i<=m;i++) fa[j][i]=fa[j-1][fa[j-1][i]];
	for(int i=1;i<=q;i++){
		int lca=LCA(U[i],U[i+q]);
		if(lca==U[i]||lca==U[i+q]) printf("%d %d\n",xx[i],yy[i]);
		else printf("%d %d\n",uu[lca],vv[lca]);
	}

	return 0;
}
```
