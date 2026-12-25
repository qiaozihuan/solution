## 思路

树剖无敌！

对于这种求种类数、求 mex 的毒瘤题，一眼分块或莫队，但显然，离线的莫队解决不了它，~~再加上是 lxl 的题~~，于是考虑分块，当然可以树分块，但细节太多不想码，那有没有简单而几乎没有细节的方法呢？有的兄弟，有的，套上树剖！

具体而言，发现树剖完后一条链的 dfn 序是连续的，于是对于 dfn 分块，对于每一块维护一个 bitset，往上跳时再查询，由于 dfn 连续，所以可以保障正确性，最后把所有查询的结果或起来就没了。

对于 mex 我看题解区很多用手打 bitset，其实没必要，直接取反然后调用 `_Find_first` 即可。

设块长为 $B$，值域为 $V$ 那么时间复杂度为 $O(\frac{m V n\log n}{Bw})$，取 $B=\sqrt{n \log n}$ 可以做到 $O(\frac{m V \sqrt{n \log n}}{w})$，跑得飞快，每个点轻松 1s 以内。

## code

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1e5+7;
const int Z=30000;
const int M=2e3+7;
int n,m;
int B;
int arr[N],a[N];
int dep[N],son[N],siz[N],dfn[N],top[N],fa[N],id;
int val[N];
vector<int> edge[N];
int kl[M],kr[M],kid[N];
bitset<Z> kb[M];
inline void dfs1(int x)
{
	siz[x]=1;
	for(int v:edge[x])
	{
		if(dep[v]) continue;
		dep[v]=dep[x]+1;
		fa[v]=x;
		dfs1(v);
		siz[x]+=siz[v];
		if(siz[v]>siz[son[x]])
		{
			son[x]=v;
		}
	}
}
inline void dfs2(int x,int tp)
{
	dfn[x]=++id;
	val[id]=a[x];
	top[x]=tp;
	if(son[x]) dfs2(son[x],tp);
	for(int v:edge[x])
	{
		if(v==fa[x]||v==son[x]) continue;
		dfs2(v,v);
	}
}
inline bitset<Z> query(int l,int r)
{
	bitset<Z> res;
	if(kid[l]==kid[r])
	{
		for(int i=l;i<=r;i++)
			res[val[i]]=1;
		return res;
	}
	for(int i=kid[l]+1;i<=kid[r]-1;i++) res|=kb[i];
	for(int i=l;i<=kr[kid[l]];i++) res[val[i]]=1;
	for(int i=kl[kid[r]];i<=r;i++) res[val[i]]=1;
	return res;
}
int lstans,f;
int main()
{
	scanf("%d %d %d",&n,&m,&f);
	B=sqrt(n*20);
	for(int i=1;i<=n;i++)
	{
		scanf("%d",&a[i]);
	}
	for(int i=1;i<n;i++)
	{
		int x,y;
		scanf("%d %d",&x,&y);
		edge[x].push_back(y);
		edge[y].push_back(x);
	}
	dep[1]=1;
	dfs1(1);
	dfs2(1,1);
	for(int i=1;;i++)
	{
		kl[i]=kr[i-1]+1;
		kr[i]=kl[i]+B-1;
		if(kr[i]>=n)
		{
			kr[i]=n;
			for(int j=kl[i];j<=kr[i];j++) kid[j]=i,kb[i][val[j]]=1;
			break;
		}
		for(int j=kl[i];j<=kr[i];j++) kid[j]=i,kb[i][val[j]]=1;
	}
	while(m--)
	{
		int A;
		scanf("%d",&A);
		bitset<Z> ans;
		while(A--)
		{
			int x,y;
			scanf("%d %d",&x,&y);
			if(f) x^=lstans,y^=lstans;
			while(top[x]!=top[y])
			{
				if(dep[top[x]]<dep[top[y]]) swap(x,y);
				ans|=query(dfn[top[x]],dfn[x]);
				x=fa[top[x]];
			}
			ans|=query(min(dfn[x],dfn[y]),max(dfn[x],dfn[y]));
		}
		int ans1=ans.count();
		ans=~ans;
		int ans2=ans._Find_first();
		printf("%d %d\n",ans1,ans2);
		lstans=ans1+ans2;
	}
}
```
