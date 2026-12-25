哦，这里有个傻福因为没有初始化交了半页才调出来。

线段树合并，不会请左转 P4556。

和板子的区别好像就只有 `push_up()` 了？

先并查集乱搞一下，把两个点所处连通块表示的线段树拿出来，然后合并，

线段树每个节点维护当前区间最大且存在的 $A_a$ 和 $B_b$，$A_a$ 很好维护，每个节点直接记了，主要是 $B_b$，但其实不难？空节点 $B_b$ 就是 $B$ 在该区间的 max，写个 ST 表就没了。

::::info[Code]
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=5e5+5,inf=2e8;
struct Segment_Tree
{
	int ls,rs,sum,a,b;
}tree[N*20];
int fa[N],n,type,f[N][20],tot,root[N],a[N];
int find(int x)
{
	if(fa[x]==x)return x;
	return fa[x]=find(fa[x]);
}
int RMQ(int l,int r)
{
	int len=__lg(r-l+1);
	return max(f[l][len],f[r-(1<<len)+1][len]);
}
void push_up(int id,int l,int r)
{
	int mid=l+r>>1,b;
	if(!tree[id].ls)
	{
		tree[id].b=max(tree[tree[id].rs].b,RMQ(l,mid));
		tree[id].a=tree[tree[id].rs].a;
		tree[id].sum=tree[tree[id].rs].sum;
	}
	else if(!tree[id].rs)
	{
		b=RMQ(mid+1,r);
		tree[id].b=max(tree[tree[id].ls].b,b);
		tree[id].a=tree[tree[id].ls].a;
		tree[id].sum=max(tree[tree[id].ls].sum,b+tree[tree[id].ls].a);
	}
	else
	{
		tree[id].b=max(tree[tree[id].ls].b,tree[tree[id].rs].b);
		tree[id].a=max(tree[tree[id].ls].a,tree[tree[id].rs].a);
		if(tree[tree[id].rs].b!=0)tree[id].sum=max({tree[tree[id].ls].sum,tree[tree[id].rs].sum,tree[tree[id].ls].a+tree[tree[id].rs].b});
		else tree[id].sum=-inf;
	}
}
void update(int &id,int l,int r,int p,int k)
{
	if(l>p||r<p)return;
	tree[id=++tot]={0,0,-inf,k,-inf};
	if(l==r)return;
	int mid=l+r>>1;
	update(tree[id].ls,l,mid,p,k);
	update(tree[id].rs,mid+1,r,p,k);
	push_up(id,l,r);
}
int merge(int rtA,int rtB,int l,int r)
{
	if(!rtA||!rtB||l==r)return rtA|rtB;
	int mid=l+r>>1;
	tree[rtA].ls=merge(tree[rtA].ls,tree[rtB].ls,l,mid);
	tree[rtA].rs=merge(tree[rtA].rs,tree[rtB].rs,mid+1,r);
	push_up(rtA,l,r);
	return rtA;
}
signed main()
{
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	cin>>n>>n>>type;
	for(int i=1;i<=n;i++)
	{
		cin>>a[i];
		fa[i]=i;
	}
	for(int i=1;i<=n;i++)
	{
		cin>>f[i][0];
	}
	for(int j=1;j<=__lg(n);j++)
	{
		for(int i=1;i<=n-(1<<j)+1;i++)
		{
			f[i][j]=max(f[i][j-1],f[i+(1<<(j-1))][j-1]);
		}
	}
	for(int i=1;i<=n;i++)
	{
		update(root[i],1,n,i,a[i]);
	}
	for(int i=1,x,y,last=0;i<n;i++)
	{
		cin>>x>>y;
		x=find(x^(last*type));
		y=find(y^(last*type));
		root[x]=merge(root[x],root[y],1,n);
		fa[y]=x;
		cout<<(last=max(tree[root[x]].sum,0))<<"\n";
	}
	return 0;
}
```
::::
