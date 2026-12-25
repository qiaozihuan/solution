## 题意描述
维护一棵树。
- 操作 $0$：以 $u$ 为根的子树中的每个节点长出了 $delta$ 个果子。
- 操作 $1$：给定 $k$ 条树枝，求这些路径并集上的果子总数，结果模 $2^{31}$。
## 解题思路
树链剖分：将树转化为序列，便于处理子树修改和路径查询。\
第一次 dfs：计算子树大小 $siz$、深度 $dep$、父节点 $fa$ 和重儿子 $hson$。\
第二次 dfs：进行重链剖分，得到 dfs 序 $dfn$ 和重链顶端 $top$。

子树修改：子树在 dfs 序上对应连续区间，直接区间修改。\
路径查询：对于每个操作 $1$，将 $k$ 条路径拆分成区间并存储。按左端点排序，合并重叠区间。对每个合并后的区间进行查询并累加，结果模 $2^{31}$。
## 代码
```cpp
#include"bits/stdc++.h"
#define ll long long
#define int ll
using namespace std;

const int N=2e5+10;
const int mod=pow(2,31);
int n,q;
vector<int> e[N];

void add(int u,int v)
{
	e[u].push_back(v);
	e[v].push_back(u);
}

int dep[N],siz[N],fa[N],hson[N],top[N],dfn[N],rv[N];

void dfs1(int u,int f)
{
	dep[u]=dep[f]+1;
	siz[u]=1;
	fa[u]=f;
	for(auto v:e[u])
	{
		if(v==f) continue;
		dfs1(v,u);
		siz[u]+=siz[v];
		hson[u]=(siz[hson[u]]<siz[v])?v:hson[u];
	}
}

void dfs2(int u,int tp)
{
	static int tim=0;
	top[u]=tp;
	rv[dfn[u]=++tim]=u;
	if(!hson[u]) return;
	dfs2(hson[u],tp);
	for(auto v:e[u])
	{
		if(v==fa[u]||v==hson[u]) continue;
		dfs2(v,v);
	}
}

int seg[N<<2],tag[N<<2];

void pushdown(int x,int l,int r)
{
	if(!tag[x]) return;
	tag[x<<1]+=tag[x];
	tag[x<<1|1]+=tag[x];
	int mid=(l+r)>>1;
	seg[x<<1]+=tag[x]*(mid-l+1);
	seg[x<<1|1]+=tag[x]*(r-mid);
	tag[x]=0;
}

void modify(int x,int l,int r,int ql,int qr,int k)
{
	if(ql<=l&&r<=qr) return seg[x]+=k*(r-l+1),tag[x]+=k,void();
	pushdown(x,l,r);
	int mid=(l+r)>>1;
	if(ql<=mid) modify(x<<1,l,mid,ql,qr,k);
	if(qr>mid) modify(x<<1|1,mid+1,r,ql,qr,k);
	seg[x]=seg[x<<1]+seg[x<<1|1];
}

int query(int x,int l,int r,int ql,int qr)
{
	if(ql<=l&&r<=qr) return seg[x];
	pushdown(x,l,r);
	int mid=(l+r)>>1,ans=0;
	if(ql<=mid) ans+=query(x<<1,l,mid,ql,qr);
	if(qr>mid) ans+=query(x<<1|1,mid+1,r,ql,qr);
	return ans;
}

void modify_tree(int u,int k) {modify(1,1,n,dfn[u],dfn[u]+siz[u]-1,k);}

struct Edge
{
	int l,r;
	Edge(int _l=0,int _r=0): l(_l),r(_r){}
};

vector<Edge> edge;

void query_chain(int u,int v)
{
	while(top[u]!=top[v])
	{
		if(dep[top[u]]<dep[top[v]]) swap(u,v);
		edge.push_back(Edge(dfn[top[u]],dfn[u]));
		u=fa[top[u]];
	}
	if(dep[u]>dep[v]) swap(u,v);
	edge.push_back(Edge(dfn[u],dfn[v]));
}

void init()
{
	int ans=0;
	sort(edge.begin(),edge.end(),[](const Edge&a,const Edge&b)
	{
		if(a.l==b.l) return a.r<b.r;
		return a.l<b.l;
	});
	int L,R;
	for(int i=0;i<edge.size();i++) 
	{
		if(i==0) L=edge[i].l,R=edge[i].r;
		else
		{
			if(edge[i].l<=R) R=max(R,edge[i].r);
			else 
			{
				ans+=query(1,1,n,L,R);
				L=edge[i].l;
				R=edge[i].r;
			}
		}
	}
	cout<<(ans+query(1,1,n,L,R))%mod<<'\n';
}

signed main()
{
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n;
	for(int i=1,u,v;i<n;i++)
	{
		cin>>u>>v;
		add(u,v);
	}
	dfs1(1,1);
	dfs2(1,1);
	cin>>q;
	for(int i=1,op;i<=q;i++)
	{
		cin>>op;
		if(op==0)
		{
			int x,y;
			cin>>x>>y;
			modify_tree(x,y);
		}
		if(op==1)
		{
			int k;
			cin>>k;
			edge.clear();
			for(int j=1,a,b;j<=k;j++)
			{
				cin>>a>>b;
				query_chain(a,b);
			}
			init();
		}
	}
	return 0;
}
```
