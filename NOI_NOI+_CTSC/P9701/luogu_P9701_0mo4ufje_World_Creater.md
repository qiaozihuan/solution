Prim 算法怎么你了。

称新加的 $m$ 条边为特殊边，原来的边为普通边。

若一个点为某条特殊边的端点，则称其为特殊点，否则其为普通点。

首先如果一个区间 $[l,r]$ 内均为普通点，则可以将区间 $[l,r]$ 缩成一个连通块，连通块内部用一条链串起来，这样不会影响答案，证明就考虑 kruskal 一下，一定存在一种方案使得我们加上去的边出现在最小生成树中。

然后缩完点之后图只剩下 $O(m)$ 个连通块了，我们按每个连通块在原图上的顺序重标号，下面的标号都是新图上的标号。

有一个比较显然的事情是每个普通点缩起来的连通块只有开头和结尾会和别的点连边。

再考虑对于一条普通边 $(u,v)$，如果存在一个普通点 $p$，满足 $u<p<v$，则 $(u,v)$ 这条边可以删除，原因是同时连上 $(u,p)$ 和 $(p,v)$ 就可以替代这条边。

对于新图，记 $lst_i$ 为 $i$ 前面第一个普通点，$nxt_i$ 为 $i$ 后面第一个普通点，则 $i$ 可以向 $[lst_i,nxt_i]$ 中的每一个点 $x$ 连出一条边权为 $|i-x|$ 的普通边，现在新图有了与原图类似的不错性质。

考虑 Prim，我们需要维护一个数据结构，支持找最小值去删除，用图上的边去更新最小值。

考虑现在找出了一个最小值点 $x$，考虑将 $x$ 的特殊出边按到达点的下标排序，设排好序的后取出来的结果为 $(x,v_1,w_1),(x,v_2,w_2),\ldots,(x,v_k,w_k)$ 则某个 $v_i$ 可以用特殊边更新，而某个 $[v_i+1,v_{i+1}-1]$ 可以用普通边更新（注意要和 $[lst_x,nxt_x]$ 取交），某个点用普通边更新是容易维护的，而某个区间被特殊边更新，就等价于是用一条斜率为 $1$ 或者 $-1$ 的直线覆盖这个区间。可以使用李超树维护，复杂度 $O(m\log^2m)$，但其实在线段树的每个节点上维护出每个斜率对应的截距最小的线段就够了，斜率种类不多，所以可以暴力维护，这样时间复杂度是 $O(m\log m)$ 了。

常数很大，跑的很慢。

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
int t,n,m;
struct edge{
	int u,v,w;
}a[200005];
map<int,int> mpp;
set<int> st;
struct node{
	int l,r,pt;
}b[500005];
int idx;
ll ans;
int lst[500005],nxt[500005];
vector<pair<int,int> > G[500005];
struct line{
	int k,b;
	bool operator <(const line &y) const
	{
		return b<y.b;
	}
	int get(int x)
	{
		return k*x+b;
	}
};
const int inf=1e9+7;
struct segtree{
	struct node{
		line val0,val1,val2;
		pair<int,int> mn;
		int lp,rp;
	}tree[2000005];
	#define lc(x) (x<<1)
	#define rc(x) (x<<1|1)
	#define M(l,r) ((l+r)>>1)
	void pushup(int p)
	{
		tree[p].mn=min(tree[lc(p)].mn,tree[rc(p)].mn);
		tree[p].lp=min(tree[lc(p)].lp,tree[rc(p)].lp);
		tree[p].rp=max(tree[lc(p)].rp,tree[rc(p)].rp);
		if(tree[p].lp<=tree[p].rp)
		{
			tree[p].mn=min({tree[p].mn,{tree[p].val0.get(tree[p].lp),tree[p].lp},{tree[p].val0.get(tree[p].rp),tree[p].rp}});
			tree[p].mn=min({tree[p].mn,{tree[p].val1.get(tree[p].lp),tree[p].lp},{tree[p].val1.get(tree[p].rp),tree[p].rp}});
			tree[p].mn=min({tree[p].mn,{tree[p].val2.get(tree[p].lp),tree[p].lp},{tree[p].val2.get(tree[p].rp),tree[p].rp}});
		}
	}
	void build(int p,int l,int r)
	{
		tree[p].val0={0,inf};
		tree[p].val1={-1,2*inf};
		tree[p].val2={1,inf};
		if(l==r)
		{
			tree[p].lp=tree[p].rp=l;
			tree[p].mn={inf,l};
			return ;
		}
		int mid=M(l,r);
		build(lc(p),l,mid);
		build(rc(p),mid+1,r);
		pushup(p);
	}
	void modify(int p,int l,int r,int L,int R,line k)
	{
		if(L<=l&&r<=R)
		{
			if(k.k==0) tree[p].val0=min(tree[p].val0,k);
			if(k.k==-1) tree[p].val1=min(tree[p].val1,k);
			if(k.k==1) tree[p].val2=min(tree[p].val2,k); 
			if(tree[p].lp<=tree[p].rp)
			{
				tree[p].mn=min({tree[p].mn,{tree[p].val0.get(tree[p].lp),tree[p].lp},{tree[p].val0.get(tree[p].rp),tree[p].rp}});
				tree[p].mn=min({tree[p].mn,{tree[p].val1.get(tree[p].lp),tree[p].lp},{tree[p].val1.get(tree[p].rp),tree[p].rp}});
				tree[p].mn=min({tree[p].mn,{tree[p].val2.get(tree[p].lp),tree[p].lp},{tree[p].val2.get(tree[p].rp),tree[p].rp}});
			}
			return ;
		}
		int mid=M(l,r);
		if(L<=mid) modify(lc(p),l,mid,L,R,k);
		if(mid<R) modify(rc(p),mid+1,r,L,R,k);
		pushup(p);
	}
	void erase(int p,int l,int r,int x)
	{
		if(l==r)
		{
			tree[p].lp=inf;
			tree[p].rp=-inf;
			tree[p].mn={inf,l};
			return ;
		}
		int mid=M(l,r);
		if(x<=mid) erase(lc(p),l,mid,x);
		else erase(rc(p),mid+1,r,x);
		pushup(p);
	}
}T;
int main()
{
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	cin>>t;
	while(t--)
	{
		cin>>n>>m;
		st.clear();
		mpp.clear();
		idx=0;
		for(int i=1;i<=m;i++)
		{
			cin>>a[i].u>>a[i].v>>a[i].w;
			st.insert(a[i].u);
			st.insert(a[i].v);
		}
		st.insert(0);
		st.insert(n+1);
		for(auto it=st.begin();next(it)!=st.end();it++)
		{
			int p1=*it,p2=*next(it);
			if(p1!=0) b[++idx]={p1,p1,1},mpp[p1]=idx;
			if(p1+1<p2)
			{
				b[++idx]={p1+1,p2-1,0};
				ans+=p2-p1-2;
			}
		}//先缩点
		n=idx;
		lst[1]=1;
		for(int i=2;i<=n;i++)
		{
			if(b[i-1].pt==0) lst[i]=i-1;
			else lst[i]=lst[i-1];
		}
		nxt[n]=n;
		for(int i=n-1;i>=1;i--)
		{
			if(b[i+1].pt==0) nxt[i]=i+1;
			else nxt[i]=nxt[i+1];
		}//维护出 nxt lst
		for(int i=1;i<=m;i++)
		{
			auto [u,v,w]=a[i];
			G[mpp[u]].emplace_back(mpp[v],w);
			G[mpp[v]].emplace_back(mpp[u],w);
		}
		for(int i=1;i<=n;i++)
		{
			G[i].emplace_back(0,0);
			G[i].emplace_back(n+1,0);
			sort(G[i].begin(),G[i].end());
		}
		T.build(1,1,n);
		T.modify(1,1,n,1,1,{0,0});
		for(int i=1;i<=n;i++)
		{
			auto [mn,x]=T.tree[1].mn;
			T.erase(1,1,n,x);
			ans+=mn;
			for(int j=0;j+1<G[x].size();j++)
			{
				auto [p,w]=G[x][j];
				if(p!=0) T.modify(1,1,n,p,p,{0,w});
				int p1=G[x][j+1].first;
				p=max(p+1,lst[x]);
				p1=min(p1-1,nxt[x]);
				if(p<=p1)
				{
					if(p1<=x) T.modify(1,1,n,p,p1,{-1,x});
					else if(p<=x) T.modify(1,1,n,p,x,{-1,x}),T.modify(1,1,n,x,p1,{1,-x});
					else T.modify(1,1,n,p,p1,{1,-x});
				}
			}
		}
		cout<<ans<<"\n";
		ans=0;
		for(int i=1;i<=n;i++) G[i].clear();
		idx=0;
	}
}
```
