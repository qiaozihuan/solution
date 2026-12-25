模拟赛做到了就写个题解。

首先如果 $y$ 不在 $x$ 的子树 $S_x$ 内，相当于两个操作：子树加 $i\in S_x,a_i\gets a_i+c$，子树加自己深度 $i\in S_x,a_i\gets a_i+dep_i$。因为题目中的操作可以拆成 $a_i\gets a_i+dep_i+dep_y-2dep_x$。

考虑 $y\in S_x$ 怎么办。可以发现，与 $dep_i+dep_y-2dep_x$ 相比，$\operatorname{dist}(i,y)$ 就是少走了 $2(dep_{\operatorname{lca}(i,y)}-dep_x)$。我们直接将 $y$ 到 $x$ 的链上所有点 $j$（不包括 $x$）做子树加 $-2w_j$，即可消去贡献。

修改时在子树根上打 tag，以实现所有对子树的操作。

修改完了考虑查询，需要统计所有 tag 对子树 $x$ 的影响。以子树加为例，对于打在子树内点 $i$ 的 tag，贡献都是 $tag_i\times siz_i$。而对于所有 $x$ 的根链上点 $j$ 的 tag，贡献为 $tag_j\times siz_x$。因为前者只对子树的一部分有影响，后者罩着整个子树，对应的 $siz$ 是不一样的。这两部分要分开维护。另外两个 $dep$ 和 $w$ 也一样，一共维护六个线段树即可。具体实现可以看代码。

感觉代码还是相对好写的，因为只要实现一次线段树，剩下的就是大力操作。

```cpp
#include <bits/stdc++.h>
#define fr(x)\
	freopen(#x".in","r",stdin);\
	freopen(#x".out","w",stdout);

using std::cin;
typedef long long ll;
constexpr int N=6e5;
int n,q;
int FA[N];
std::vector<int> e[N];
ll w[N];
int dfn[N],top[N],dfncnt,son[N],nfd[N],lvl[N];
ll dep[N],sum[N],siz[N],ws[N];
void dfs1(int u=1) // 普通的树剖
{
	siz[u]=1;
	sum[u]=dep[u]=dep[FA[u]]+w[u];
	lvl[u]=lvl[FA[u]]+1;
	for(int v:e[u])
	{
		dfs1(v);
		siz[u]+=siz[v];
		sum[u]+=sum[v];
		if(siz[son[u]]<siz[v])son[u]=v;
	}
	ws[u]=w[u]*siz[u];
}
void dfs2(int u=1,int t=1)
{
	top[u]=t;
	nfd[dfn[u]=++dfncnt]=u;
	if(son[u])dfs2(son[u],t);
	for(int v:e[u])if(v!=son[u])
	{
		dfs2(v,v);
	}
}
ll I[N];

struct sgt // 区间加线段树
{
	ll *val,pre[N];
	struct node{ll tag,sum;};
	node t[N*4];
	void build()
	{ // 每一颗线段树的权值是不同的，见 main 中的初始化
		for(int i=1;i<=n;i++)
		{
			pre[i]=pre[i-1]+val[nfd[i]];
		}
	}
	void mktag(int u,int l,int r,ll mv)
	{
		if(u>=N*4)return;
		t[u].tag+=mv;
		t[u].sum+=mv*(pre[r]-pre[l-1]); // 这里处理稍有不同
	}
	void pdtag(int u,int l,int r)
	{
		if(u>=N*4||!t[u].tag)return;
		mktag(u<<1,l,l+r>>1,t[u].tag);
		mktag(u<<1|1,l+r+2>>1,r,t[u].tag);
		t[u].tag=0;
	}
	void modify(int ml,int mr,ll mv,int u=1,int l=1,int r=n)
	{
		if(ml<=l&&r<=mr)return mktag(u,l,r,mv);
		pdtag(u,l,r);
		if(ml<=l+r>>1)modify(ml,mr,mv,u<<1,l,l+r>>1);
		if(l+r>>1<mr)modify(ml,mr,mv,u<<1|1,l+r+2>>1,r);
		t[u].sum=t[u<<1].sum+t[u<<1|1].sum;
	}
	ll query(int ql,int qr,int u=1,int l=1,int r=n)
	{
		if(ql<=l&&r<=qr)return t[u].sum;
		pdtag(u,l,r);
		if(qr<=l+r>>1)return query(ql,qr,u<<1,l,l+r>>1);
		if(l+r>>1<ql)return query(ql,qr,u<<1|1,l+r+2>>1,r);
		return query(ql,qr,u<<1,l,l+r>>1)\
					+query(ql,qr,u<<1|1,l+r+2>>1,r);
	}
}ts,tss,td,tds,tw,tws;
// 分别是 子树加，子树加的值乘siz，子树加dep的系数，子树内dep和，子树加w的系数，子树加w的系数乘siz

// 单点加（子树加的tag）

void Modify(sgt& t,int u,ll mv)
{
	t.modify(dfn[u],dfn[u],mv);
}

// 竖链加（子树加的tag）

void Modify(sgt& t,int low,int high,ll mv)
{
	while(top[low]!=top[high])
	{
		t.modify(dfn[top[low]],dfn[low],mv);
		low=FA[top[low]];
	}
	if(dfn[high]<dfn[low])t.modify(dfn[high]+1,dfn[low],mv);
}

// 查询子树内权值和（带权）

ll Query(sgt& t,int u)
{
	return t.query(dfn[u],dfn[u]+siz[u]-1);
}

// 查询根链权值和（不带权，最后乘权）

ll Query_(sgt& t,int u)
{
	if(u==1)return 0;
	u=FA[u];
	ll ans=0;
	while(top[u]!=1)
	{
		ans+=t.query(dfn[top[u]],dfn[u]);
		u=FA[top[u]];
	}
	return ans+t.query(1,dfn[u]);
}

bool is_dec(int low,int high) // 判断祖先后代
{
  return dfn[high]<=dfn[low]&&dfn[low]<dfn[high]+siz[high];
}
int LCA(int u, int v)
{
	while(top[u]!=top[v])
	{
		if(lvl[top[u]]>lvl[top[v]])u=FA[top[u]];
		else v=FA[top[v]];
	}
	return lvl[u]<lvl[v]?u:v;
}

int main()
{
	// fr(9)
	fr(concert)
	cin.tie(nullptr)->sync_with_stdio(false);
	cin>>n>>q;
	std::fill(I+1,I+n+1,1);
	for(int i=2;i<=n;i++)
	{
		cin>>FA[i]>>w[i];
		e[FA[i]].push_back(i);
	}
	dfs1(),dfs2();
	// 初始化线段树的权值，I 是全 1 数组
	ts.val=I;
	td.val=I;
	tss.val=siz;
	tds.val=sum;
	tw.val=w;
	tws.val=ws;
	ts.build();
	td.build();
	tss.build();
	tds.build();
	tw.build();
	tws.build();
	for(int i=1,o,x,y;i<=q;i++)
	{
		cin>>o>>x;
		if(o==2) // Q
		{
			ll ans=0;
			ans+=Query(tss,x);
			ans+=Query_(ts,x)*siz[x];
			ans+=Query(tds,x);
			ans+=Query_(td,x)*sum[x];
			ans+=Query(tws,x);
			ans+=Query_(tw,x)*siz[x];
			printf("%lld\n",ans);
		}
		else // M
		{
			cin>>y;
			ll c=dep[y]-2LL*dep[LCA(x,y)];
			Modify(ts,x,c);
			Modify(tss,x,c);
			Modify(td,x,1);
			Modify(tds,x,1);
			if(is_dec(y,x)&&x!=y)
			{
				Modify(tw,y,x,-2);
				Modify(tws,y,x,-2);
			}
		}
	}
	return 0;
}
```
