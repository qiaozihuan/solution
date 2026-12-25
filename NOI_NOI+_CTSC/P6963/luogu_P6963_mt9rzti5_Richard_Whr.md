超级无敌暴力做法。

直接按题意模拟，统计“无交”，“包含”，的对数，查看是否为 $m^2$。

先统计无交，无交 = 所有 - 有交。

有交可以使用连通块容斥技巧，添加时给路径点权 $+1$，边权 $-1$。查询时询问链的点权和和边权和。

因为连通块有性质 $V=E+1$，因此这样只要有交就会贡献 $1$。

包含就简单了，直接统计被包含数量然后 $\times 2$ 就是对数。

然后就是分直链和曲链讨论一下，二维数点即可。

注意到单点的情况比较复杂，不过可以直接使用和它有交的路径数量作为包含的数量。

然后做完了，一些细节需要特判。

复杂度 $O(n \log n)$

```
#include<bits/stdc++.h>
#define int long long
#define ls tr[u].l
#define rs tr[u].r
using namespace std;
typedef long long LL;
typedef pair<int,int> PII;
const int N=1e5+10;
vector<int> e[N];
int dfn[N],sz[N],fa[N],son[N],dep[N],top[N],ts;
int val[N],w[N];
int n,m;
struct Road
{
	int u,v,p;
}q[N];
int tot;
map<PII,int> Map;
bool flg;
vector<int> vec[N];
struct Tree
{
	int l,r;
	int sz;
}tr[N*30];
int root[N],idx;

void dfs1(int u,int p)
{
	fa[u]=p,dep[u]=dep[p]+1,sz[u]=1;
	for(auto v:e[u])
	{
		if(v==p) continue;
		dfs1(v,u);
		if(sz[v]>sz[son[u]]) son[u]=v;
		sz[u]+=sz[v];
	}
}

void dfs2(int u,int t)
{
	top[u]=t,dfn[u]=++ts;
	if(son[u]) dfs2(son[u],t);
	for(auto v:e[u])
	{
		if(v==fa[u] || v==son[u]) continue;
		dfs2(v,v);
	}
}

int lca(int u,int v)
{
	while(top[u]!=top[v])
	{
		if(dep[top[u]]<dep[top[v]]) swap(u,v);
		u=fa[top[u]];
	}
	if(dep[u]<dep[v]) swap(u,v);
	return v;
}

int find(int u,int v)
{
	while(top[u]!=top[v])
	{
		u=top[u];
		if(fa[u]==v) return u;
		u=fa[u];
	}
	return son[v];
}

void Dfs(int u)
{
	for(auto v:e[u])
	{
		if(v==fa[u]) continue;
		Dfs(v);
		val[u]+=val[v],w[u]+=w[v];
	}
}

void Dfs1(int u)
{
	for(auto v:e[u])
	{
		if(v==fa[u]) continue;
		val[v]+=val[u],w[v]+=w[u];
		Dfs1(v);
	}
}

int insert(int p,int l,int r,int x)
{
	int u=++idx;
	tr[u]=tr[p];
	tr[u].sz++;
	if(l==r) return u;
	int mid=l+r>>1;
	if(x<=mid) ls=insert(tr[p].l,l,mid,x);
	else rs=insert(tr[p].r,mid+1,r,x);
	return u;
}

int query(int L,int R,int l,int r,int ql,int qr)
{
	if(l>r || ql>qr) return 0;
	if(l>=ql && r<=qr) return tr[R].sz-tr[L].sz;
	else
	{
		int mid=l+r>>1,res=0;
		if(ql<=mid) res+=query(tr[L].l,tr[R].l,l,mid,ql,qr);
		if(qr>mid) res+=query(tr[L].r,tr[R].r,mid+1,r,ql,qr);
		return res;
	}
}

int calc(int l1,int r1,int l2,int r2)
{
	if(l1>l2) swap(l1,l2),swap(r1,r2);
	if(l1>r1 || l2>r2) return 0;
	return query(root[l1-1],root[r1],1,n,l2,r2);
}

signed main()
{
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	
	cin>>n>>m;
	for(int i=1,a,b;i<n;i++) cin>>a>>b,e[a].push_back(b),e[b].push_back(a);
	dfs1(1,0);
	dfs2(1,1);
	
	for(int i=1,u,v,p;i<=m;i++)
	{
		cin>>u>>v;p=lca(u,v);
		if(u>v) swap(u,v);
		if(Map[{u,v}]) continue;
		Map[{u,v}]++;
		val[u]++,val[v]++,val[p]--;
		if(fa[p]) val[fa[p]]--;
		w[u]--,w[v]--,w[p]+=2;
		if(dfn[u]>dfn[v]) swap(u,v);
		vec[dfn[u]].push_back(dfn[v]);
		q[++tot]={u,v,p};
	}
	
	Dfs(1); 
	Dfs1(1);
	
	for(int i=1;i<=n;i++)
	{
		root[i]=root[i-1];
		for(auto j:vec[i]) root[i]=insert(root[i],1,n,j);
	}
	
	LL res=0;
	for(int i=1;i<=tot;i++)
	{
		int u=q[i].u,v=q[i].v,p=q[i].p,have,cnt;
		have=val[u]+val[v]-val[p]-val[fa[p]]+w[u]+w[v]-2*w[p];
		cnt=tot-have+1;
		if(u==p)
		{
			int x,y;
			if(u==v) y=have;
			else
			{
				x=find(v,u);
				y=calc(dfn[v],dfn[v]+sz[v]-1,1,dfn[x]-1)+calc(dfn[v],dfn[v]+sz[v]-1,dfn[x]+sz[x],n);
			}
			cnt+=(y-1)*2;
		}
		else
		{
			int y=calc(dfn[v],dfn[v]+sz[v]-1,dfn[u],dfn[u]+sz[u]-1);
			cnt+=(y-1)*2;
		} 
		res=(LL)res+cnt;
	}
	
	if(res==(LL)tot*tot) cout<<"Yes\n";
	else cout<<"No\n";
	
	return 0;
}
```
