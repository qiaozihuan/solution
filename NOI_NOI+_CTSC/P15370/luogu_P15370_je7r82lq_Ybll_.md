这里是出题人题解，还有就是兔兔很可爱。

为了方便讲解，下文中我会用**合法点**表示**编号在区间 $[l,r]$ 内的点**，用 $fa_x$ 表示**点 $x$ 的父节点**。

显然地，对于任意一点 $i$ 到根节点的路径 $i\to root$，有：

- $i\to root$ 上的点对于路径 $i\to root$ 的相对位置依次递增；
- 若点 $x$ 不在 $i\to root$ 上，$T(i,root,x)=T(i,root,fa_x)$，即 $f(i,root,x)=f(i,root,fa_x)$。

![](https://cdn.luogu.com.cn/upload/image_hosting/dzt7f1gw.png)

所以对于一个路径 $u\to v$，若我们将 $v$ 视作树的根，那么对于该路径上的任意一点 $x$，都有 $x$ 的子树内任意点 $i$ 的相对位置 $f(u,v,i)$ 小于等于 $x$ 的相对位置 $f(u,v,x)$。

现在我们加上区间限制，将 “任意点 $i$”替换为 “任意合法点 $i$”，以上结论依然成立。

Q：统计这东西有什么用？

A：容易发现这个东西具有单调性，深度越浅子树内合法点数量越多，我们可以用二分求出第 $k$ 大的相对位置。

但是，每次查询的路径 $u\to v$ 可能不一样，每次查询就会多一个换根操作，有这个换根操作就很不好处理。

所以我们最开始可以以任意一个点为根节点，并将每次查询的路径 $u\to v$ 分成三段：

1. $u\to \text{LCA}(u,v)$（不含 $\text{LCA}(u,v)$），相对位置小于等于该路径上点 $x$ 相对位置的合法点数量为 $x$ 子树内的合法点数量；
2. $\text{LCA}(u,v)\to v$（不含 $v$），设 $son$ 为该路径上一点 $x$ 在该路径上的儿子，那么相对位置小于等于点 $x$ 相对位置的合法点数量为合法点总数减去 $son$ 的子树内合法点数量；
3. $v$，相对位置小于等于点 $v$ 相对位置的合法点数量为合法点总数。

接下来问题变成了如何统计子树内合法点的数量，按照**自身编号**将整棵树摊成序列，将每个点的 **DFS 序**视为自己的权值（当然也可以反过来，按 DFS 序摊成序列并以自身编号作为权值），此时**子树查询**就变成了**区间查询**，问题又变成了统计一段区间 $[l,r]$ 内有多少点的权值在 $[L,R]$ 内。

方法有很多，这里用的可持久化线段树，版本 $i$ 记录前 $i$ 个点的权值，查询时用版本 $r$ 在 $[L,R]$ 上的和减去版本 $l-1$ 在 $[L,R]$ 上的和即可。

空间复杂度 $O(n\log n)$，时间复杂度 $O(n\log n+Q\log^2 n)$。

::::info[Code]
```cpp
#include<bits/stdc++.h>
using namespace std;
int read()
{
	int x=0;
	char c;
	while(!isdigit(c=getchar()));
	while(isdigit(c))
	{
		x=(x<<1)+(x<<3)+(c^48);
		c=getchar();
	}
	return x;
}
void write(int x)
{
	if(x>9)write(x/10);
	putchar(x%10+48);
}
const int N=2e5+5;
struct Segment_Tree
{
	int ls,rs,sum;
}tree[N*20];
struct Edge
{
	int to,next;
}g[N*2];
struct node
{
	int in,out,dep;
}a[N];
int n=read(),Q=read(),tim,last,tot,cnt,root[N],fa[N][20],head[N];
void update(int &id,int p,int l,int r)
{
	tree[++tot]=tree[id];
	id=tot;
	tree[id].sum++;
	if(l==r)return;
	int mid=l+r>>1;
	if(p<=mid)update(tree[id].ls,p,l,mid);
	else update(tree[id].rs,p,mid+1,r);
}
int query(int idx,int idy,int l,int r,int ql,int qr)
{
	if(ql<=l&&r<=qr)return tree[idy].sum-tree[idx].sum;
	int mid=l+r>>1,res=0;
	if(ql<=mid)res+=query(tree[idx].ls,tree[idy].ls,l,mid,ql,qr);
	if(mid<qr)res+=query(tree[idx].rs,tree[idy].rs,mid+1,r,ql,qr);
	return res;
}
void add(int u,int v)
{
	g[++cnt]={v,head[u]};
	head[u]=cnt;
}
void dfs(int id,int father)
{
	a[id].in=++tim;
	a[id].dep=a[fa[id][0]=father].dep+1;
	for(int i=head[id];i;i=g[i].next)
	{
		if(g[i].to!=father)dfs(g[i].to,id);
	}
	a[id].out=tim;
}
int jump(int x,int k)
{
	int count=0;
	while(k)
	{
		if(k&1)x=fa[x][count];
		++count;
		k>>=1;
	}
	return x;
}
int LCA(int x,int y)
{
	if(a[x].dep>a[y].dep)swap(x,y);
    for(int i=19;i>=0;--i)
    {
        if(a[fa[y][i]].dep>=a[x].dep)y=fa[y][i];
	}
    if(x==y)return x;
    for(int i=19;i>=0;--i)
    {
        if(fa[x][i]!=fa[y][i])
		{
            x=fa[x][i];
            y=fa[y][i];
        }
	}
    return fa[x][0];
}
int solve()
{
	int l=read()^last,r=read()^last,u=read()^last,v=read()^last,k=read()^last,lca,mid,res,left=1,right;
	lca=LCA(u,v);
	mid=a[u].dep-a[lca].dep;
	right=mid+a[v].dep-a[lca].dep;
	res=right+1;
	while(left<=right)
	{
		int middle=left+right>>1;
		if(middle<=mid)
		{
			int x=jump(u,middle-1);
			if(query(root[l-1],root[r],1,n,a[x].in,a[x].out)<k)left=middle+1;
			else
			{
				res=middle;
				right=middle-1;
			}
		}
		else
		{
			int x=jump(v,a[v].dep-a[lca].dep-middle+mid);
			if(r-l+1-query(root[l-1],root[r],1,n,a[x].in,a[x].out)<k)left=middle+1;
			else
			{
				res=middle;
				right=middle-1;
			}
		}
	}
	if(res<=mid)return jump(u,res-1);
	return jump(v,a[v].dep-a[lca].dep-res+mid+1);
}
signed main()
{
	for(int i=1,u,v;i<n;++i)
	{
		add(u=read(),v=read());
		add(v,u);
	}
	dfs(1,0);
	for(int lg=1;lg<20;++lg)
	{
		for(int i=1;i<=n;++i)
		{
			fa[i][lg]=fa[fa[i][lg-1]][lg-1];
		}
	}
	for(int i=1;i<=n;++i)
	{
		update(root[i]=root[i-1],a[i].in,1,n);
	}
	while(Q--)
	{
		write(last=solve());
		putchar('\n');
	}
	return 0;
}
```
::::
