本文将同步发表于[博客园](https://www.cnblogs.com/cwxcplh/p/22821379)。

[题面](https://www.luogu.com.cn/problem/P15952)

神仙题，做法过于巧妙以至于我想不到。

首先显然我们要对整棵树进行二分图染色，相同颜色的朝同一个方向旋转。

考虑如何维护一个点所在的最大连通块，一种想法是将询问离线下来然后用线段树分治做，据说有这种做法。

我们考虑除了 DSU 之外还有没有别的办法维护一个连通块。一个很简单粗暴的想法是枚举两个点 $x,y$，然后尝试判断这两个点是否在同一个连通块。

如果 $x,y$ 是祖先和后代关系，那么我们只要保证 $x,y$ 的路径上没有被删除的点就行了。如果不是，那么我们可以将问题转化为 $x,y$ 和 $\operatorname{LCA}(x,y)$ 是否连通，这个可以用第一种情况的方法做。

所以总而言之：我们需要知道 $x$ 和它的一个祖先 $y$ 之间是否有被删除点。这个显然可以用标记的方式，将被删除点做个标记，然后就相当于算树上两点间路径权值的和。

那为了找到和 $x$ 连通的所有点，我们可以反过来：找到 $x$ 的所有祖先中与 $x$ 连通且深度最浅的点，那在这个点以上的所有点和 $x$ 必然都不连通，那么我们只需要看这个点的子树内有多少点和这个点连通即可。

因此我们可以先树剖，然后把树通过树剖压成一个 dfn 序。因为要求当前节点到祖先节点之间的路径的权值和，所以我们可以维护一个前缀和 $s$，如果当前节点的前缀和与我们要求的祖先节点的前缀和相同，那么说明这个路径的权值和就是 $0$。那如果权值和为 $0$，我们就可以更新角度。

但是我们怎么知道一段区间里是否有和要求的点连通的点？这个我们可以观察到结论：若区间 $\operatorname{LCA}$ 不与要求的点连通，那么这段区间必然不存在和要求的点连通的点。这是显然的。

所以我们可以维护每段区间的 $\operatorname{LCA}$，然后进行判断。相应的，如果我要加点或删点，那么我也只需要在这个点的子树内对前缀和进行修改就行了。

这个东西的理论复杂度是 $O(n\log^2n)$ 的，可以过，但是还有更优秀的方法。

你会发现我们并不关注 $\operatorname{LCA}$ 是谁，我们只关注 $\operatorname{LCA}$ 的前缀和是多少。因此我们维护每段区间的 $\operatorname{LCA}$ 的前缀和，然后你可以观察到子树内的点集的 $\operatorname{LCA}$ 必然还在子树内，所以我们只需要多用一个 lazy_tag 进行区间修改就行了。

当然，你也可以选择在线段树上对维护的前缀和做个差分，那么每次修改就不需要标记 lazy_tag。

代码：

```cpp
const int N=1e5+6,mod=360;
int n,cnt,fa[N],son[N],siz[N],top[N],dfn[N],id[N],col[N];
set<int>s[N];
vector<int>v[N];
struct seg_tree{
	struct Node{
		int l,r,c,lt,cnt;
	}node[N<<2];
	void build(int l,int r,int pos)
	{
		node[pos].l=l,node[pos].r=r,node[pos].c=node[pos].lt=0,node[pos].cnt=r-l+1;
		if(l==r)
		{
			return;
		}
		int mid=l+r>>1;
		build(l,mid,pos<<1);
		build(mid+1,r,pos<<1|1);
	}
	void pushdown(int pos,int ls,int rs)
	{
		if(node[pos].lt)
		{
			if(!node[ls].c)
			{
				node[ls].lt=(node[ls].lt+node[pos].lt)%mod;
			}
			if(!node[rs].c)
			{
				node[rs].lt=(node[rs].lt+node[pos].lt)%mod;
			}
			node[pos].lt=0;
		}
	}
	void pushup(int pos,int ls,int rs)
	{
		node[pos].cnt=0;
		if(!node[ls].c)
		{
			node[pos].cnt+=node[ls].cnt;
		}
		if(!node[rs].c)
		{
			node[pos].cnt+=node[rs].cnt;
		}
	}
	void update(int pos,int l,int r,int s)
	{
		if(node[pos].l>=l&&node[pos].r<=r)
		{
			node[pos].c+=s;
			return;
		}
		pushdown(pos,pos<<1,pos<<1|1);
		int mid=node[pos].l+node[pos].r>>1;
		if(l<=mid)
		{
			update(pos<<1,l,r,s);
		}
		if(r>mid)
		{
			update(pos<<1|1,l,r,s);
		}
		pushup(pos,pos<<1,pos<<1|1);
	}
	int updatea(int pos,int l,int r,int x,int y)
	{
		if(x<0)
		{
			return 0;
		}
		if(node[pos].l>=l&&node[pos].r<=r)
		{
			if(x-node[pos].c)
			{
				return 0;
			}
			node[pos].lt=(node[pos].lt+y)%mod;
			return node[pos].cnt;
		}
		pushdown(pos,pos<<1,pos<<1|1);
		int mid=node[pos].l+node[pos].r>>1,ans=0;
		if(l<=mid)
		{
			ans+=updatea(pos<<1,l,r,x-node[pos].c,y);
		}
		if(r>mid)
		{
			ans+=updatea(pos<<1|1,l,r,x-node[pos].c,y);
		}
		return ans;
	}
	int query(int pos,int x)
	{
		if(node[pos].l==node[pos].r)
		{
			return node[pos].c;
		}
		pushdown(pos,pos<<1,pos<<1|1);
		int mid=node[pos].l+node[pos].r>>1;
		if(x<=mid)
		{
			return query(pos<<1,x)+node[pos].c;
		}
		else
		{
			return query(pos<<1|1,x)+node[pos].c;
		}
	}
	int querya(int pos)
	{
		if(node[pos].l==node[pos].r)
		{
			return (node[pos].lt*col[id[node[pos].l]]%mod+mod)%mod;
		}
		pushdown(pos,pos<<1,pos<<1|1);
		return querya(pos<<1)+querya(pos<<1|1);
	}
}tr;
void dfs1(int x,int f)
{
	fa[x]=f;
	son[x]=0;
	siz[x]=1;
	for(auto i:v[x])
	{
		if(i==f)
		{
			continue;
		}
		col[i]=-col[x];
		dfs1(i,x);
		siz[x]+=siz[i];
		if(siz[i]>siz[son[x]])
		{
			son[x]=i;
		}
	}
}
void dfs2(int x,int t)
{
	top[x]=t;
	dfn[x]=++cnt; 
	id[cnt]=x;
	if(son[x])
	{
		dfs2(son[x],t);
	}
	for(auto i:v[x])
	{
		if(i==fa[x]||i==son[x])
		{
			continue;
		}
		dfs2(i,i);
	}
}
int find(int x)
{
	int la=0;
	while(x&&(s[top[x]].empty()||(*s[top[x]].begin())>dfn[x]))
	{
		la=top[x];
		x=fa[top[x]];
	}
	if(!x)
	{
		return 1;
	}
	auto it=prev(s[top[x]].upper_bound(dfn[x]));
	if(dfn[x]==(*it))
	{
		return la;
	}
	else
	{
		return id[(*it)+1];
	}
}
signed main()
{
	n=read();
	for(int i=1,x,y;i<n;i++)
	{
		x=read(),y=read();
		v[x].push_back(y);
		v[y].push_back(x);
	}
	col[1]=1;
	dfs1(1,0);
	dfs2(1,1);
	tr.build(1,cnt,1);
	int q=read();
	while(q--)
	{
		int op=read();
		if(op==1)
		{
			int x=read();
			s[top[x]].insert(dfn[x]);
			tr.update(1,dfn[x],dfn[x]+siz[x]-1,1);
		}
		else if(op==2)
		{
			int x=read();
			s[top[x]].erase(dfn[x]);
			tr.update(1,dfn[x],dfn[x]+siz[x]-1,-1);
		}
		else
		{
			int x=read(),y=read();
			int up=find(x);
			write(tr.updatea(1,dfn[up],dfn[up]+siz[up]-1,tr.query(1,dfn[up]),(y*col[x]%mod+mod)%mod)*y);
			putchar('\n');
		}
	}
	write(tr.querya(1));
	return 0;
}
```
