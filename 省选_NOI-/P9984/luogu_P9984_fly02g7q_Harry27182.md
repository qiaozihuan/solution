有趣的小清新数据结构题。

首先考虑这个合并每次找到最小的边的过程很类似于 Kruskal 最小生成树的合并过程，只不过每次是钦定了合并一个大联通块和一个点。由于需要从不同的起点开始考虑，也就是需要多次处理这个类似 Kruskal 的过程，自然想到 Kruskal 重构树。我们考虑建出 Kruskal 重构树，下面考虑如何在这个过程中维护出从每个点开始出发，合并到目前的答案。

考虑一次合并两个联通块的过程，我们合并两个联通块，相当于从这两个联通块中伸出来边权最小的边就是当前这条边了，也就是说，以这两个联通块内部的任何一个点为起点，合并完子树之后下一条合并的边自然就是这条边，再接下来合并的边就是另一个子树内以这条边的另一个端点为起点需要合并的边。发现这种操作对于整一个子树内需要进行的处理是相同的，所以可以想到线段树来维护区间操作。我们每次取出从这条边两个节点出发这个子树内部的答案，然后把这些操作和当前这条边的贡献挂到另一棵子树上。下面来考虑如何用一个支持快速合并的 tag 来维护这种操作。

考虑维护一个 pair $(mul,add)$ 表示如果初始值为 $x$，经过这个 tag 之后的值是 $mul*x+add$。那么两个 tag 的合并是容易的，具体来说设两个 tag 分别为 $(mul1,add1)(mul2,add2)$，那么新的 tag 就是 $(mul1*mul2,add1*mul2+add2)$，所以就解决了上述信息的快速维护，然后直接用线段树维护这个 tag 就做完了。

写代码的时候注意区分原图中的点和建出 kruskal 重构树上的点编号和编号的 dfs 序，不要写混了。

```cpp
#include<bits/stdc++.h>
using namespace std;
struct node{int mul,add;}tr[2000005];
struct edge{int v,nxt;}E[2000005];
struct edge2{int u,v,w;}e[2000005],g[2000005];
int cnt,h[1000005],fa[1000005],ls[1000005],rs[1000005],n,m,tot;
bool cmp(edge2 x,edge2 y){return x.w<y.w;}
const int mod=1000000007;
void add(int u,int v){E[++cnt]={v,h[u]};h[u]=cnt;}
int find(int x){return (x==fa[x]?x:fa[x]=find(fa[x]));}
node operator *(node x,node y){return {1ll*x.mul*y.mul%mod,(1ll*x.add*y.mul%mod+y.add)%mod};}
void dfs(int u)
{
	if(u<=n){ls[u]=rs[u]=++tot;return;}
	ls[u]=0x3f3f3f3f;rs[u]=0;
	for(int i=h[u];i;i=E[i].nxt)
	{
		int v=E[i].v;dfs(v);
		ls[u]=min(ls[u],ls[v]);rs[u]=max(rs[u],rs[v]);
	}
}
void update(int k,node x){tr[k]=tr[k]*x;}
void pushdown(int k)
{
	update(k<<1,tr[k]);update(k<<1|1,tr[k]);
	tr[k]={1,0}; 
}
void build(int k,int l,int r)
{
	tr[k]={1,0};
	if(l==r)return;
	int mid=(l+r)>>1;
	build(k<<1,l,mid);build(k<<1|1,mid+1,r);
}
void change(int k,int l,int r,int x,int y,node v)
{
	if(x<=l&&r<=y){update(k,v);return;}
	int mid=(l+r)>>1;pushdown(k);
	if(x<=mid)change(k<<1,l,mid,x,y,v);
	if(y>mid)change(k<<1|1,mid+1,r,x,y,v);
}
node query(int k,int l,int r,int x)
{
	if(l==r)return tr[k];
	int mid=(l+r)>>1;pushdown(k);
	if(x<=mid)return query(k<<1,l,mid,x);
	else return query(k<<1|1,mid+1,r,x);
}
int main()
{
    cin.tie(0)->sync_with_stdio(0);
    cin>>n>>m;
    for(int i=1;i<=m;i++)cin>>e[i].u>>e[i].v,e[i].w=i;
    sort(e+1,e+m+1,cmp);
    for(int i=1;i<=n+n;i++)fa[i]=i;
    for(int i=1;i<=m;i++)
    {
    	int u=find(e[i].u),v=find(e[i].v);
    	if(u==v)continue;
    	g[++tot]=e[i];fa[u]=fa[v]=tot+n;add(tot+n,u);add(tot+n,v);
	}
	tot=0;dfs(2*n-1);build(1,1,n);
	for(int i=1;i<=n+n;i++)fa[i]=i;
	for(int i=1;i<n;i++)
	{
		int u=find(g[i].u),v=find(g[i].v);
		node wu=query(1,1,n,ls[g[i].u]),wv=query(1,1,n,ls[g[i].v]);
		fa[u]=fa[v]=i+n;
		wu=node{10,g[i].w}*wu;wv=node{10,g[i].w}*wv;
		change(1,1,n,ls[v],rs[v],wu);
		change(1,1,n,ls[u],rs[u],wv);
	}
	for(int i=1;i<=n;i++)
	{
		node now=query(1,1,n,ls[i]);
		cout<<now.add<<'\n';
	}
	return 0;
}

```
