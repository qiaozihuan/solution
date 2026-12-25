转化一下的树剖模板题。
## 做法
注意到新增边的操作是建立在两点不连通的前提上的，所以图中不会出现环，是一个森林。

考虑从前往后跑，对于未实施操作 $(x,y)$。若 $(x,y)$ 此时未连通，输出 $-1$；并查集维护即可。若已经连通，看看所在树上两点之间路径上未染色边数，重剖即可。

对于每次实施操作。不连通则连边，就并查集合并；若连通则路径染色，维护树剖的线段树区间赋值即可。

复杂度 $O(Q\log^2 n)$。

## 代码
::::success[Accepted code]
```cpp
#include<bits/stdc++.h>
using namespace std;
//#define int long long
const int N=1e5+10;
int n,T;
struct ququ{
	int op,a,b;
}qu[N*3];
vector<int>G[N];

int tim,dfn[N],low[N],siz[N],son[N],top[N],fa[N],idx[N],dep[N],stok[N][25];
struct info{
	int sum,len;
	inline void clear()
	{
		sum=len=0;
	}
};
struct tag{
	bool vis;
	inline void clear()
	{
		vis=0;
	}
};
struct Seg{
	struct S{
		int l,r;
		info data;
		tag lazy;
	}tree[N*4];
	inline info merge(info x,info y)
	{
		info res;res.clear();
		res.len=x.len+y.len;
		res.sum=x.sum+y.sum;
		return res;
	}
	inline info change(info x,tag y)
	{
		if(y.vis)
		{
			x.sum=x.len;
		}
		return x;
	}
	inline tag accumu(tag x,tag y)
	{
		x.vis|=y.vis;
		return x;
	}
	inline void pushdown(int root)
	{
		tree[root*2].data=change(tree[root*2].data,tree[root].lazy);
		tree[root*2].lazy=accumu(tree[root*2].lazy,tree[root].lazy);
		tree[root*2+1].data=change(tree[root*2+1].data,tree[root].lazy);
		tree[root*2+1].lazy=accumu(tree[root*2+1].lazy,tree[root].lazy);
		tree[root].lazy.clear();
	}
	void build(int root,int l,int r)
	{
		tree[root].l=l,tree[root].r=r;
		tree[root].lazy.clear();
		if(l==r)
		{
			tree[root].data.sum=0;
			tree[root].data.len=1;
			return ;
		}
		int mid=(l+r)/2;
		build(root*2,l,mid);
		build(root*2+1,mid+1,r);
		tree[root].data=merge(tree[root*2].data,tree[root*2+1].data); 
	}
	void updata(int root,int l,int r,tag p)
	{
		if(tree[root].l>=l&&tree[root].r<=r)
		{
			tree[root].data=change(tree[root].data,p);
			tree[root].lazy=accumu(tree[root].lazy,p);
			return ;
		}
		pushdown(root);
		int mid=(tree[root].l+tree[root].r)/2;
		if(l<=mid)updata(root*2,l,r,p);
		if(r>mid)updata(root*2+1,l,r,p);
		tree[root].data=merge(tree[root*2].data,tree[root*2+1].data); 
	}
	info query(int root,int l,int r)
	{
		if(tree[root].l>=l&&tree[root].r<=r)
		{
			return tree[root].data;
		}
		pushdown(root);
		int mid=(tree[root].l+tree[root].r)/2;
		info res;res.clear();
		if(l<=mid)res=merge(res,query(root*2,l,r));
		if(r>mid)res=merge(res,query(root*2+1,l,r));
		return res;
	}
}A;

void dfs1(int u,int faa)
{
	fa[u]=faa;
	dep[u]=dep[faa]+1;
	siz[u]=1;
	for(auto v:G[u])
	{
		if(v==faa)continue;
		stok[v][0]=u;
		for(int i=1;i<=20;i++)stok[v][i]=stok[stok[v][i-1]][i-1];
		dfs1(v,u);
		siz[u]+=siz[v];
		if(siz[son[u]]<siz[v])son[u]=v;
	}
}

void dfs2(int u,int fa)
{
	dfn[u]=++tim;
	idx[tim]=u;
	if(son[u])
	{
		top[son[u]]=top[u];
		dfs2(son[u],u);
	}
	for(auto v:G[u])
	{
		if(v==fa||v==son[u])continue;
		top[v]=v;
		dfs2(v,u);
	}
	low[u]=tim;
}

inline int LCA(int x,int y)
{
	if(dep[x]<dep[y])swap(x,y);
	int cnt=dep[x]-dep[y];
	for(int i=20;i>=0;i--)
	{
		if((1<<i)<=cnt)
		{
			cnt-=(1<<i);
			x=stok[x][i];
		}
	}
	if(x==y)return y;
	for(int i=20;i>=0;i--)
	{
		if(stok[x][i]!=stok[y][i])
		{
			x=stok[x][i];
			y=stok[y][i];
		}
	}
	return stok[x][0];
}

int bel[N];
int find(int x)
{
	if(bel[x]==x)return x;
	return bel[x]=find(bel[x]);
}
signed main()
{
//	freopen("road.in","r",stdin);
////	freopen("05-05.in","r",stdin);
//	freopen("road.out","w",stdout);
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
	cin>>n>>T;
	for(int i=1;i<=n;i++)bel[i]=i;
	for(int i=1;i<=T;i++)
	{
		cin>>qu[i].op>>qu[i].a>>qu[i].b;
		if(qu[i].op==1)
		{
			if(find(qu[i].a)!=find(qu[i].b))
			{
				int fx=find(qu[i].a);
				int fy=find(qu[i].b);
				if(fy>fx)bel[fy]=fx;
				else bel[fx]=fy;
				G[qu[i].a].push_back(qu[i].b);
				G[qu[i].b].push_back(qu[i].a);
			}
		}
	}
	set<int>s;
	for(int i=1;i<=n;i++)s.insert(find(i));
	for(auto v:s)
	{
		if(v!=1)
		{
			G[1].push_back(v);
			G[v].push_back(1);
		}
	}
	dfs1(1,0);
	top[1]=1;
	dfs2(1,0);
	A.build(1,1,n);
	for(int i=1;i<=n;i++)bel[i]=i;
	for(int i=1;i<=T;i++)
	{
		if(qu[i].op==1)
		{
			if(find(qu[i].a)!=find(qu[i].b))
			{
				int fx=find(qu[i].a);
				int fy=find(qu[i].b);
				if(fy>fx)bel[fy]=fx;
				else bel[fx]=fy;
			}
			else
			{
				int x=qu[i].a;
				int y=qu[i].b;
				int lca=LCA(x,y);
				
				if(x!=lca)
				{
					int nw=x,cnt=dep[x]-dep[lca]-1;
					for(int i=20;i>=0;i--)
					{
						if((1<<i)<=cnt)
						{
							cnt-=(1<<i);
							nw=stok[nw][i];
						}
					}
					
					while(top[x]!=top[nw])
					{
						A.updata(1,dfn[top[x]],dfn[x],{1});
						x=fa[top[x]];
					}
					A.updata(1,dfn[nw],dfn[x],{1});
					
				}
				
				if(y!=lca)
				{
					int nw=y,cnt=dep[y]-dep[lca]-1;
					for(int i=20;i>=0;i--)
					{
						if((1<<i)<=cnt)
						{
							cnt-=(1<<i);
							nw=stok[nw][i];
						}
					}
					
					while(top[y]!=top[nw])
					{
						A.updata(1,dfn[top[y]],dfn[y],{1});
						y=fa[top[y]];
					}
					A.updata(1,dfn[nw],dfn[y],{1});
				}
			}
		}
		else
		{
			if(find(qu[i].a)!=find(qu[i].b))
			{
				cout<<"-1\n";
				continue;
			}
			else
			{
				int ans=0;
				int x=qu[i].a;
				int y=qu[i].b;
				int lca=LCA(x,y);
				
				if(x!=lca)
				{
					int nw=x,cnt=dep[x]-dep[lca]-1;
					for(int i=20;i>=0;i--)
					{
						if((1<<i)<=cnt)
						{
							cnt-=(1<<i);
							nw=stok[nw][i];
						}
					}
					
					while(top[x]!=top[nw])
					{
						info res=A.query(1,dfn[top[x]],dfn[x]);
						ans+=res.len-res.sum;
						x=fa[top[x]];
					}
					info res=A.query(1,dfn[nw],dfn[x]);
					ans+=res.len-res.sum;
				}
				
				if(y!=lca)
				{
					int nw=y,cnt=dep[y]-dep[lca]-1;
					for(int i=20;i>=0;i--)
					{
						if((1<<i)<=cnt)
						{
							cnt-=(1<<i);
							nw=stok[nw][i];
						}
					}
					
					while(top[y]!=top[nw])
					{
						info res=A.query(1,dfn[top[y]],dfn[y]);
						ans+=res.len-res.sum;
						y=fa[top[y]];
					}
					info res=A.query(1,dfn[nw],dfn[y]);
					ans+=res.len-res.sum;
				}
				cout<<ans<<"\n";
			}
		}
	}
    return 0;
}
```
::::
