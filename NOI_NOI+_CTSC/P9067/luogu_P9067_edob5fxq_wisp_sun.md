## 题意：
将内部颜色全部相同的一个树上极大连通块视为极大同色连通块，每次修改一个块的颜色，多次询问某个点所在同色块的大小。
## 题解：
我们可知两个块合并后并不会再分裂，每次修改只会使这个块在树上相邻的块，那么我们便需要一个数据结构维护相邻块。

两个块合并后的取相邻点集是可合并的，我们需要支持合并的动态结构，例如线段树或 0-1 Trie。

为了使每次找到的数都是要修改的从而保证时间复杂度，我们在值域上存储颜色，每个值在对应点中存点集，里面可用链表等，可快速合并。

至于统计答案在合并的同时套上并查集即可。

便可以做到 $n\log V$ 的时间复杂度。

这里用的 0-1 Trie 跑得挺快的，目前最优解。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define N 1000055
namespace lzz//一个数只会作为相邻的节点在一个里面 
{
	int a[N];
	int n,m;
	int high;
	int cnt=0;
	int fa[N];
	int size[N];
	int root[N];
	int up[N];//树中的父亲是谁 
	namespace List
	{
		int new_point;
		struct list
		{
			int v,suf;
		}point[N<<1];
		int New_point(int v)
		{
			int k=++new_point;
			point[k].v=v;
			return k;
		}
	}using namespace List;
	void init()
	{
		for(int i=1;i<=n;i++)fa[i]=i,size[i]=1;
	}
	int belong(int x)
	{
		if(x!=fa[x])
		{
			return fa[x]=belong(fa[x]);
		}
		return fa[x];
	}
	struct node
	{
		int to,next;
	}ed[N];
	int head[N],tot;
	void add(int x,int y)
	{
		tot++;
		ed[tot].to=y;
		ed[tot].next=head[x];
		head[x]=tot;
	}
	struct Trie
	{
		int son[2];
		int st,end;//链头,链尾 
	}tree[29*N+1500004];
	void insert(int u,int x,int lim,int num)//颜色与编号 
	{
		if(lim==-1)
		{
			if(num)
			{
				if(!tree[u].st)tree[u].st=tree[u].end=New_point(num);
				else
				{
					int pos=New_point(num);
					point[tree[u].end].suf=pos;
					tree[u].end=pos;
				}
			}
			return ;
		}
		int y=(x>>lim)&1;
		if(!tree[u].son[y])
		{
			tree[u].son[y]=++cnt;
		}
		insert(tree[u].son[y],x,lim-1,num);
	}
	int merge(int u,int v,int lim)//Trie合并
	{
		if(!u||!v)return u|v;
		if(lim==-1)
		{
			if(tree[v].st)
			{
				if(tree[u].st)
				{
					point[tree[u].end].suf=tree[v].st;
					tree[u].end=tree[v].end;
				}
				else
				{
					tree[u].st=tree[v].st;
					tree[u].end=tree[v].end;
				}
			}
			return u; 
		}
		tree[u].son[0]=merge(tree[u].son[0],tree[v].son[0],lim-1);
		tree[u].son[1]=merge(tree[u].son[1],tree[v].son[1],lim-1);
		return u;
	}
	int l;
	void find(int u,int x,int lim)
	{
		if(lim==-1)
		{
			l=tree[u].st;
			tree[u].st=tree[u].end=0;
			return ;
		}
		int y=(x>>lim)&1;
		find(tree[u].son[y],x,lim-1);
	}
	void hb(int u,int v)
	{
		int fa_u=belong(u),fa_v=belong(v);
		if(fa_u==fa_v)return ;
		fa[fa_v]=fa_u;
		size[fa_u]+=size[fa_v];
		root[fa_u]=merge(root[fa_u],root[fa_v],high);
	}
	void dfs(int u)
	{
		for(int i=head[u];i;i=ed[i].next)
		{
			int v=ed[i].to;
			if(v==up[u])continue;
			dfs(v);
			if(a[u]==a[v])hb(u,v);
			else insert(root[u],a[v],high,v);
		}
	}
	void modify(int x,int y)
	{
		x=belong(x);
		a[root[x]]=y;
		l=0;
		find(root[x],y,high);//找到可合并的色块
		for(int i=l;i;i=point[i].suf)
		{
			int z=belong(point[i].v);
			if(z!=x&&a[root[z]]==y)hb(x,z);
		}
		int z=up[x];
		if(z)
		{
			z=belong(z);
			if(a[root[z]]==y)hb(z,x);
			else insert(root[z],y,high,x);
		}
	}
	int maxx;
	int main()
	{
		
		cin>>n>>m;
		for(int i=2;i<=n;i++)
		{
			cin>>up[i];
			add(up[i],i);
		}
		init();
		for(int i=1;i<=n;i++)root[i]=++cnt;
		for(int i=1;i<=n;i++)cin>>a[i],maxx=max(maxx,a[i]);
		high=log2(maxx);
		high=min(16,high);
		dfs(1);
		for(int i=1;i<=m;i++)
		{
			int op;
			cin>>op;
			if(op==1)
			{
				int x,y;
				cin>>x>>y;
				modify(x,y);
			}
			else
			{
				int x;
				cin>>x;
				cout<<size[belong(x)]<<'\n';
			}	
		}
		return 0;
	}
}
int main()
{
	return lzz::main();
}
```
可能需要卡下空间。
