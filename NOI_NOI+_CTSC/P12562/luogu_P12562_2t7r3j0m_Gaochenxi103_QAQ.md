比较经典的复杂树剖题，~~之前见过还是没场切~~。
## 做法
将当前连接两个树的叶子称为可选点，查询两点看做在一颗树内。每次查询 $X\to Y$ 的答案就为 $dis(X,Y)+2\times D_{\min}$。$D_{\min}$ 表示可选点中到 $X,Y$ 路径上的最短路最小值。

考虑计算 $D_{\min}$。将最优可选点分为 $4$ 种。

直接到 $X,Y$；到 $path(X,Y)$ 但不是到 $X,Y,lca$；直接到 $lca$；到 $lca$ 父链再到 $lca$。

1. 第一种，就是直接在 $X,Y$ 子树内找深度最小的可选点，dfn 序压成序列做带修 RMQ 即可。
2. 第二种，到非 $X,Y,lca$ 的路径点，也是在它们的子树内找最小深度可选点。但注意要排除也在路径上的儿子的子树。记 $f_x$ 表示**子树 $x$ 内除去也在路径上儿子的子树后距离 $x$ 最近的可选点距离**。
3. 第三种，到 $lca$ 且在 $lca$ 子树内的可选点。令 $son1,son2$ 表示 $lca$ 包含 $X,Y$ 的儿子。也是除去 $son1,son2$ 这两个子树后找最小深度可选点即可。
4. 第四种，先到 $lca$ 父链再到 $lca$ 的可选点。考虑可选点 $y$ 到父链上点 $x$ 后再到 $lca$，那么距离为 $2dep_x-dep_{lca}-dep_y$。相当于最小化 $2dep_x-dep_y$，记作 $g_x$。

第一种和第三种都是朴素的。二三种相当于是查询已经路径上最小的 $f_x,g_x$，考虑重剖。

$f_x$ 与哪个儿子也在路径上有关，$g_x$ 与跳父链的 $lca$ 具体是谁有关。

>钦定 $f_x$ 表示，子树 $x$ 内不考虑 $x$ 的重儿子子树的所有可选点与 $x$ 的最小距离。相当于是 $dep_{v_{\min}}-dep_x$。$v_{\min}$ 是最小深度的可选点。

>钦定 $g_x$ 表示，子树 $x$ 内不考虑 $x$ 的重儿子子树的所有可选点与 $x$ 的最小距离减 $x$ 的深度。即为 $dep_{v_{\min}}-2dep_x$。$v_{\min}$ 是最小深度的可选点。

$g_x$ 不是在不考虑 $lca$ 子树的情况下才对 $lca$ 可用吗？这里 $g_x$ 不考虑的子树是 $lca$ 子树的超集。不会出现漏最优值的情况？

显然是会的，但不影响答案。令 $son_x=t$，除去的 $lca$ 子树超集就是 $t$ 子树。在属于 $t$ 子树但不属于 $lca$ 子树中找一个可选点 $y$，确实可能更新 $\min dep_y$ 从而更新 $g_x$。但既然 $t$ 子树是 $lca$ 的超集，那么 $t$ 也是 $lca$ 的父链上的点，那么 $g_t$ 也会被统计。而从下图中不难发现这个会使 $g_x$ 可能更优的 $y$，在 $g_t$ 中的值更优。

::::info[Picture]{open}
![](https://cdn.luogu.com.cn/upload/image_hosting/1k6sxhpd.webp)
::::

路径上 $f_x$ 不可用时，说明 $X$ 或 $Y$ 不来自其重儿子子树。这里单独计算即可，因为换链点数不超过 $O(\log n)$ 个。$g_x$ 同理只用 $lca$ 不在其重儿子子树时才不能用，单独计算即可。

---

整理一下，现在对于每个点要维护三个值。$dep_{v_{min}},f_x,g_x$。注意 $f_x,g_x$ 是不考虑重儿子子树内点的，而 $dep_{v_{\min}}$ 是要考虑重儿子子树的（子树内深度最小可选点深度）。

$dep_{v_{\min}}$ 用来计跨链点 $f_x,g_x$ 和 $X,Y,lca$ 对答案的贡献，$f_x,g_x$ 是同一个链上区间查询最优值快速统计答案用。

考虑翻转一个叶子 $u$ 的状态。若是变为可选点，那么 $dep_{v_{\min}}=dep_u$；否则 $dep_{v_{\min}}=\inf$。

只有 $u$ 不来自其重儿子方向的点的 $f_x$ 和 $g_x$ 需要修改（$f_x,g_x$ 只考虑不来自其重儿子子树的点）。共 $O(\log n)$ 点，一个一个重算即可。

最后注意一个子树 $x$ 除去一个儿子子树 $y$ 时的细节即可。例如应该从 $[dfn_x+1,low_x]$ 上去除 $[dfn_y,low_y]$，因为 $dfn_x$ 这个点在线段树上存储了整个子树的值。

## 代码
::::success[Accepted code【带注释】]
```cpp
#include<bits/stdc++.h>
using namespace std;
//#define int long long
const int N=2e5+10;

int n,T,dfn[N],idx[N],low[N],dep[N],siz[N],son[N],top[N],fa[N],tim=0;
int ddep[N];
vector<int>G[N];

void dfs1(int u,int faa)
{
	fa[u]=faa;
	dep[u]=dep[faa]+1;
	siz[u]=1;
	for(auto v:G[u])
	{
		if(v==faa)continue;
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
		ddep[son[u]]=ddep[u];
		dfs2(son[u],u);
	}
	for(auto v:G[u])
	{
		if(v==fa||v==son[u])continue;
		ddep[v]=ddep[u]+1;
		top[v]=v;
		dfs2(v,u);
	}
	low[u]=tim;
}
const int inf=1e9;
struct info{
	int A,AB,A2B;//dep_{v_min} f_x g_x
	inline void clear()
	{
		A=AB=A2B=inf;
	}
};
inline info merge(info x,info y)
{
	x.A=min(x.A,y.A);
	x.AB=min(x.AB,y.AB);
	x.A2B=min(x.A2B,y.A2B);
	return x; 
}
struct Seg{
	struct S{
		int l,r;
		info data;
	}tree[N*4];
	void build(int root,int l,int r)
	{
		tree[root].l=l,tree[root].r=r;
		tree[root].data.clear();
		if(l==r)return ;
		int mid=(l+r)/2;
		build(root*2,l,mid);
		build(root*2+1,mid+1,r);
	} 
	void updata(int root,int p,info x)
	{
		if(tree[root].l==tree[root].r)
		{
			tree[root].data=x;
			return ;
		}
		int mid=(tree[root].l+tree[root].r)/2;
		if(p<=mid)updata(root*2,p,x);
		else updata(root*2+1,p,x);
		tree[root].data=merge(tree[root*2].data,tree[root*2+1].data);
	}
	info query(int root,int l,int r)
	{
		if(r<l)
		{
			info res;res.clear();
			return res;
		}
		if(tree[root].l>=l&&tree[root].r<=r)
		{
			return tree[root].data;
		}
		int mid=(tree[root].l+tree[root].r)/2;
		info res;res.clear();
		if(l<=mid)res=merge(res,query(root*2,l,r));
		if(r>mid)res=merge(res,query(root*2+1,l,r));
		return res;
	}
}A;
inline int LCA(int x,int y)
{
    while(top[x]!=top[y])
    {
        if(dep[top[x]]<dep[top[y]]) swap(x,y);
        x=fa[top[x]];
    }
	if(dep[x]<dep[y])return x;
	return y;
}
bool vis[N];
void solve()
{
	int op;cin>>op;
	if(op==1)
	{
		int x;cin>>x;
		if(vis[x])//变成非可选点
		{
			vis[x]=0;
			A.updata(1,dfn[x],{inf,inf,inf});
		}
		else//变成可选点
		{
			vis[x]=1;
			A.updata(1,dfn[x],{dep[x],0,-dep[x]});
		}
		while(x)//暴力重算影响点的 f_x g_x
		{
			if(top[x]==x)
			{
				if(fa[x]==0)break;
				int mi=inf;//除去重儿子后，最小深度可选点
				if(dfn[fa[x]]+1<dfn[son[fa[x]]])mi=min(mi,A.query(1,dfn[fa[x]]+1,dfn[son[fa[x]]]-1).A);
				if(low[son[fa[x]]]<low[fa[x]])mi=min(mi,A.query(1,low[son[fa[x]]]+1,low[fa[x]]).A);
				A.updata(1,dfn[fa[x]],{mi,mi-dep[fa[x]],mi-2*dep[fa[x]]});//更新 {dep_{v_min},f_x,g_x}
				x=fa[x];
			}
			else x=top[x];
		}
	}
	else//查询
	{
		int x,y;cin>>x>>y;
		int lca=LCA(x,y);
		int ans=dep[x]+dep[y]-2*dep[lca];
		int D=min(A.query(1,dfn[x],low[x]).A-dep[x],A.query(1,dfn[y],low[y]).A-dep[y]);//dis(X,Y)+2D中的dis(X,Y)
		int son1,son2;//X,Y 在 lca 的子树 son1,son2
		
		while(top[x]!=top[lca])//第二种，X->lca
		{
			if(fa[x]==lca)break;
			if(x==top[x])
			{
				int cnt=inf;
				if(dfn[fa[x]]+1<dfn[x])cnt=min(cnt,A.query(1,dfn[fa[x]]+1,dfn[x]-1).A);//跨链暴力算
				if(low[fa[x]]>low[x])cnt=min(cnt,A.query(1,low[x]+1,low[fa[x]]).A);
				if(cnt<inf)D=min(D,cnt-dep[fa[x]]);
				x=fa[x];
			}
			else
			{
				D=min(D,A.query(1,dfn[top[x]],dfn[fa[x]]).AB);//同一条重链查 f_x
				x=top[x];
			}
		}
		if(x==lca)son1=0;//LCA(X,Y)=X
		else if(fa[x]!=lca)
		{
			D=min(D,A.query(1,dfn[lca]+1,dfn[fa[x]]).AB);
			son1=idx[dfn[lca]+1];
		}
		else son1=x;
		
		while(top[y]!=top[lca])//第二种，Y->lca
		{
			if(fa[y]==lca)break;
			if(y==top[y])
			{
				int cnt=inf;
				if(dfn[fa[y]]+1<dfn[y])cnt=min(cnt,A.query(1,dfn[fa[y]]+1,dfn[y]-1).A);
				if(low[fa[y]]>low[y])cnt=min(cnt,A.query(1,low[y]+1,low[fa[y]]).A);
				if(cnt<inf)D=min(D,cnt-dep[fa[y]]);
				y=fa[y];
			}
			else
			{
				D=min(D,A.query(1,dfn[top[y]],dfn[fa[y]]).AB);
				y=top[y];
			}
		}
		if(y==lca)son2=0;
		else if(fa[y]!=lca)
		{
			D=min(D,A.query(1,dfn[lca]+1,dfn[fa[y]]).AB);
			son2=idx[dfn[lca]+1];
		}
		else son2=y;
		
		if(son1&&son2)//计算 LCA 贡献（第三种），按 son1,son2 的存在情况分类
		{
		    if(dfn[son1]>dfn[son2])swap(son1,son2);
		    if(dfn[lca]+1<=dfn[son1]-1)D=min(D,A.query(1,dfn[lca]+1,dfn[son1]-1).A-dep[lca]);
		    if(low[son1]+1<dfn[son2])D=min(D,A.query(1,low[son1]+1,dfn[son2]-1).A-dep[lca]);
		    if(low[son2]<low[lca])D=min(D,A.query(1,low[son2]+1,low[lca]).A-dep[lca]);
		}
		else if(son1)
		{
		    if(dfn[lca]+1<=dfn[son1]-1)D=min(D,A.query(1,dfn[lca]+1,dfn[son1]-1).A-dep[lca]);
		    if(low[son1]<low[lca])D=min(D,A.query(1,low[son1]+1,low[lca]).A-dep[lca]);
		}
		else if(son2)
		{
		    if(dfn[lca]+1<=dfn[son2]-1)D=min(D,A.query(1,dfn[lca]+1,dfn[son2]-1).A-dep[lca]);
		    if(low[son2]<low[lca])D=min(D,A.query(1,low[son2]+1,low[lca]).A-dep[lca]);
		}
		
		
		int nw=lca;
		
		while(nw!=1)//第四种，父链上的贡献
		{
			if(nw==top[nw])
			{
				int cnt=inf;
				if(dfn[fa[nw]]+1<dfn[nw])cnt=min(cnt,A.query(1,dfn[fa[nw]]+1,dfn[nw]-1).A);//跨链暴力算
				if(low[nw]<low[fa[nw]])cnt=min(cnt,A.query(1,low[nw]+1,low[fa[nw]]).A);
				
				if(cnt<inf)D=min(D,dep[lca]+cnt-2*dep[fa[nw]]);
				
				nw=fa[nw];
			}
			else
			{
				D=min(D,dep[lca]+A.query(1,dfn[top[nw]],dfn[fa[nw]]).A2B);//区间查 g_x
				nw=top[nw];
			}
		}
		
		if(D>=inf/2)
		{
			cout<<"-1\n";
		}
		else cout<<ans+2*D<<"\n";
	}
}
signed main()
{
//	freopen("bridge.in","r",stdin);
//	freopen("bridge.out","w",stdout);
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
	cin>>n>>T;
	for(int i=1;i<n;i++)
	{
		int u,v;cin>>u>>v;
		G[u].push_back(v);
		G[v].push_back(u);
	}
	dfs1(1,0);
	top[1]=1;
	dfs2(1,0);
	A.build(1,1,n);
	while(T--)solve();
    return 0;
}
```
::::
