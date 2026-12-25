不用 Lct 的做法。
# 思路：
首先发现要让两个点有至少两条不同路径，这两个点必须在一个边双内，题目转化为删边和判断两个点是否在一个边双内。发现删边难以处理，可以把操作离线下来，倒序做加边。考虑如何加边，容易想到可以用并查集 dsu 暴力合并，再用一个并查集维护边双。加边时，如果没有构成环，显然直接加进去，并把小的子树重构一下，维护深度和父亲，重构每个边双内深度最小的点，为等下跳链做准备。如果构成了环，显然环上的点就构成了一个边双，直接用并查集合并两个点的路径上的所有边双，过程就和 Lca 差不多，把最小深度大的边双向上合并，合并到两个边双合并在一起就行了。发现每个点最多被加入一次边双，所以复杂度是没问题的。查询没什么好说的，直接在并查集上查就行了。复杂度 $O(n \log n \alpha(n))$。赛时唐了还写了个倍增，其实有线性做法，但我太菜了不会。
# Code:

```cpp
#include<bits/stdc++.h>
using namespace std;
inline int read()
{
	int res=0,f=1;char c=getchar();
	while(c<'0'||c>'9'){if(c=='-')f=-1;c=getchar();}
	while(c>='0'&&c<='9'){res=(res<<1)+(res<<3)+(c^48);c=getchar();}
	return res*f;
}
void write(int x)
{
	if(x<0)putchar('-'),x=-x;
	if(x>9)write(x/10);
	putchar(x%10+'0');
}
struct node
{
	int nxt,to;
}e[1000005<<1];
int head[1000005],cnt_edge;
void add_edge(int u,int v)
{
	e[++cnt_edge].to=v;
	e[cnt_edge].nxt=head[u];
	head[u]=cnt_edge;
}
int n,m,q;
struct que
{
	int op,u,v;
}a[1000005<<1],tmp[1000005<<1];
int cnt;
int vis[1000005];
int ans[1000005<<1];
struct Nene
{
	int f[1000005],siz[1000005];
	int find(int x){return f[x]==x?x:f[x]=find(f[x]);}
}ft,fc;
int dep[1000005];
int f[1000005];
pair<int,int>mn[1000005];
void dfs(int u,int fa)
{
	f[u]=fa;
	dep[u]=dep[fa]+1;
	mn[fc.find(u)]={1e9,0};
	for(int i=head[u];i;i=e[i].nxt)
	{
		int v=e[i].to;
		if(v==fa) continue;
		dfs(v,u);
	}
	mn[fc.find(u)]=min(mn[fc.find(u)],{dep[u],u});
}
inline void mergec(int u,int v)
{
	int x=fc.find(u),y=fc.find(v);
	if(x==y) return;
	if(fc.siz[x]<fc.siz[y]) swap(x,y);
	fc.siz[x]+=fc.siz[y];fc.f[y]=x;
	mn[x]=min(mn[x],mn[y]);
}
inline void update(int x,int y)
{
	while(fc.find(x)!=fc.find(y))
	{
		if(mn[fc.find(x)].first<mn[fc.find(y)].first) swap(x,y);
		int nxt=f[mn[fc.find(x)].second];
		mergec(x,nxt);
	}
}
void merge(int x,int y)
{
	int fx=ft.find(x),fy=ft.find(y);
	if(fx==fy) 
	{
		update(x,y);
		return;
	}
	add_edge(x,y);add_edge(y,x);
	if(ft.siz[fx]<ft.siz[fy]) swap(fx,fy),swap(x,y);
	ft.f[fy]=fx;ft.siz[fx]+=ft.siz[fy];
	dfs(y,x);
}
map<int,int>id[114514];
int main()
{
	n=read(),m=read(),q=read();
	for(int i=1;i<=n;i++) ft.f[i]=fc.f[i]=i,ft.siz[i]=fc.siz[i]=dep[i]=1,mn[i]={1,i};
	for(int i=1;i<=m;i++) tmp[i].u=read(),tmp[i].v=read(),tmp[i].op=1,id[tmp[i].u][tmp[i].v]=id[tmp[i].v][tmp[i].u]=i;
	for(int i=1;i<=q;i++)
	{
		char c;
		cin>>c;
		tmp[i+m].op=(c=='Z'?1:2),tmp[i+m].u=read(),tmp[i+m].v=read();
		if(tmp[i+m].op==1) vis[id[tmp[i+m].u][tmp[i+m].v]]=1;
	}
	for(int i=1;i<=m;i++) if(!vis[i]) a[++cnt]=tmp[i]; 
	for(int i=q;i;i--) a[++cnt]=tmp[i+m];
	memset(ans,-1,sizeof ans);
	for(int i=1;i<=cnt;i++)
	{
		if(a[i].op==1) merge(a[i].u,a[i].v);
		else ans[i]=fc.find(a[i].u)==fc.find(a[i].v);
	}
	for(int i=cnt;i;i--)
		if(ans[i]!=-1) puts((ans[i]?"TAK":"NIE"));
	return 0;
}

```
