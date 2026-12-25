不难发现一个结论：如果两条非树边的边它们路径之间有交集，则可以计入答案。

那么问题变成了计数问题。

考虑在一条链上怎么做：

有左右端点 $l,r$，对于每一个 $l$ 找其他 $l_1$ 使得 $l\leq l_1 \leq r$。

那么前缀和一下即可 。

现在再考虑一下树上怎么做。

我们可以把 $x\to y$ 拆成 $x\to LCA(x,y)\to y$。

于是转化为两条链的情况。

![](https://cdn.luogu.com.cn/upload/image_hosting/632ycheb.png)

如上图

我们发现实际答案是 $3$，但是如果不去重我们发现实际答案是 $18$，这是为什么呢？

我们发现左边三个点每个的贡献都是 $3$，所以左边三个点的贡献和是 $9$。

为什么？

应为它们的 $l$ 是相同的，所以互相都算了一次。

所以第一种去重是对于 $l$ 相同的链，设 $x$ 为 $l$ 相同的链的个数，答案要减去 $\frac{x\times (x+1)}{2}$。

那么我们按照这种去重方式，发现答案从 $18$ 变成了 $6$ ($18-\frac{3\times4}{2}-\frac{3\times4}{2}$，即为左边右边都减去了 $l$ 相同的情况)。

但是还是不对，因为它们是包含关系左右算的是同样的情况，所以对这种情况也要去重。

如果直接在 $LCA$ 记录非树边的$LCA$的数量是错的，因为 $LCA$ 可能有多个子树，但两个不同子树的非树边不会对答案产生贡献。

所以直接记录有多少条非树边的 $topx,topy$ (即为上图的 $x$ 和 $y$ )是相等的，那么答案就要减去 $\frac{sum_{topx,topy}\times (sum_{topx,topy})}{2}$。

```c++
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const int N=4e5+5;
int head[N],nex[N],to[N],tot;
int fa[N][20],deep[N];
int xxx[N],yyy[N],n,m;
ll sum[N],ans;
map<pair<int,int>,int>s;
void add(int x,int y)
{
	tot++;
	nex[tot]=head[x];
	head[x]=tot;
	to[tot]=y;
}
int LCA(int x,int y)
{
	if(deep[x]<deep[y])swap(x,y);
	for(int i=18;i>=0;i--)
		if(deep[fa[x][i]]>=deep[y])
			x=fa[x][i];
	if(x==y)return x;
	for(int i=18;i>=0;i--)
	{
		if(fa[x][i]!=fa[y][i])
		{
			x=fa[x][i];
			y=fa[y][i];
		}
	}
	return fa[x][0];
}
int top(int x,int y)
{
	if(x==y)return 0;
	for(int i=18;i>=0;i--)
		if(deep[fa[x][i]]>deep[y])
			x=fa[x][i];
	sum[x]++;
	return x;
}
void dfs(int x)
{
	for(int i=head[x];i;i=nex[i])
	{
		int y=to[i];
		if(y!=fa[x][0])
		{
			fa[y][0]=x;
			deep[y]=deep[x]+1;
			dfs(y);
		}
	}
}
void dfs1(int x)
{
	for(int i=head[x];i;i=nex[i])
	{
		int y=to[i];
		if(y!=fa[x][0])
		{
			sum[y]+=sum[x];
			dfs1(y);
		}
	}
}
int main()
{
	freopen("exercise.in","r",stdin);
	freopen("exercise.out","w",stdout);
	scanf("%d%d",&n,&m);
	for(int i=1;i<=m;i++)
	{
		scanf("%d%d",&xxx[i],&yyy[i]);
		if(i<n)
		{
			add(xxx[i],yyy[i]);
			add(yyy[i],xxx[i]);
		}
	}
	deep[1]=1;
	dfs(1);
	for(int i=1;i<=19;i++)
		for(int j=1;j<=n;j++)
			fa[j][i]=fa[fa[j][i-1]][i-1];
	for(int i=n;i<=m;i++)
	{
		int x=xxx[i],y=yyy[i];
		int lca=LCA(x,y);
		int topx=top(x,lca),topy=top(y,lca);
		if(topx>topy)swap(topx,topy);
		if(topx&&topy)
		{
			ll noww=s[make_pair(topx,topy)];
			s[make_pair(topx,topy)]++;
			ans=ans+noww*(noww-1)/2-noww*(noww+1)/2;
		}
	}
	for(int i=1;i<=n;i++)ans=ans-sum[i]*(sum[i]+1)/2;
	dfs1(1);
	for(int i=n;i<=m;i++)
	{
		int lca=LCA(xxx[i],yyy[i]);
		ans=ans+sum[xxx[i]]+sum[yyy[i]]-2*sum[lca];
	}
	printf("%lld",ans);
}
```
