组合意义天地灭。

假如对于一个点，其恰好有 $i$ 个儿子是黑的方案数是 $g_i$，那么点是黑的方案数是 $\sum_{i>0} g_i\times i$。

组合意义一下，发现那个乘 $i$ 的系数等价于从已经有 $i$ 个黑儿子里面再选一个儿子，把他染成灰色的方案数。

那么令 $f_u$ 为点 $u$ 为黑色的方案数，枚举 $u$ 的哪个儿子是灰色的，可以得到 $f_u=\sum_{v\in \mathrm{son}(u)}f_v\times \prod_{v'\in\mathrm{son}(v)\cap v'\not=v} s_{v'}$，其中 $s_x$ 代表 $x$ 子树内不管 $x$ 是黑还是白的方案数，这个是容易的，就是把 $x$ 子树内每个非叶点的儿子数乘起来。

再考虑每个点选一个灰儿子其实是一个类似于链剖分的过程，因此必然有一个染黑的叶子，通过从根结点开始，不断跳这个当前点选择的灰儿子，能够跳到这个叶子上。

考虑把贡献拆到每个这样的叶子上，那就是钦定这个点到根全部被染成灰色，这个系数是把到根的链扣出来后，每个点除去链上下一个点以外的所有儿子的 $s$ 乘起来。

因此每个点贡献独立且系数固定，线段树维护即可。

```cpp
// #include "circuit.h"
#include <vector>
#include<bits/stdc++.h>
using namespace std;
const int mod=1000002022;
inline int add(int x,int y)
{
	return x+y>=mod?x+y-mod:x+y;
}
vector<int> G[200005];
int s[200005],h[200005];
int n,m;
void dfs(int x)
{
	if(x>=n)
	{
		s[x]=1;
		return ;
	}
	s[x]=G[x].size();
	for(auto g:G[x])
	{
		dfs(g);
		s[x]=1ll*s[x]*s[g]%mod;
	}
}
void dfs1(int x)
{
	if(x>=n) return ;
	vector<int> pre(G[x].size()),suc(G[x].size());
	for(int i=0;i<G[x].size();i++)
	{
		pre[i]=suc[i]=s[G[x][i]];
	}
	for(int i=1;i<G[x].size();i++)
	{
		pre[i]=1ll*pre[i]*pre[i-1]%mod;
	}
	for(int i=(int)G[x].size()-2;i>=0;i--)
	{
		suc[i]=1ll*suc[i]*suc[i+1]%mod;
	}
	for(int i=0;i<G[x].size();i++)
	{
		int p=1;
		if(i!=0) p=1ll*p*pre[i-1]%mod;
		if(i+1!=G[x].size()) p=1ll*p*suc[i+1]%mod;
		int g=G[x][i];
		h[g]=1ll*h[x]*p%mod;
		dfs1(g);
	}
}
struct segtree{
	struct node{
		int s1,s2;
	}tree[400005];
	int tag[400005];
	#define lc(x) (x<<1)
	#define rc(x) (x<<1|1)
	#define M(l,r) ((l+r)>>1)
	void pushup(int p)
	{
		tree[p].s1=add(tree[lc(p)].s1,tree[rc(p)].s1);
		tree[p].s2=add(tree[lc(p)].s2,tree[rc(p)].s2);
	}
	void build(int p,int l,int r,vector<int> &a)
	{
		if(l==r)
		{
			if(a[l-n]) tree[p]={h[l],0};
			else tree[p]={0,h[l]};
			return ;
		}
		int mid=M(l,r);
		build(lc(p),l,mid,a);
		build(rc(p),mid+1,r,a);
		pushup(p);
	}
	void maketag(int p)
	{
		swap(tree[p].s1,tree[p].s2);
		tag[p]^=1;
	}
	void pushdown(int p)
	{
		if(!tag[p]) return ;
		maketag(lc(p));
		maketag(rc(p));
		tag[p]=0;
	}
	void modify(int p,int l,int r,int L,int R)
	{
		if(L<=l&&r<=R)
		{
			maketag(p);
			return ;
		}
		pushdown(p);
		int mid=M(l,r);
		if(L<=mid) modify(lc(p),l,mid,L,R);
		if(mid<R) modify(rc(p),mid+1,r,L,R);
		pushup(p);
	}
}T;
void init(int N, int M, std::vector<int> P, std::vector<int> A) {
	n=N,m=M;
	for(int i=1;i<n+m;i++) G[P[i]].emplace_back(i);
	dfs(0);
	h[0]=1;
	dfs1(0);
	T.build(1,n,n+m-1,A);
}

int count_ways(int L, int R) {
	T.modify(1,n,n+m-1,L,R);
	return T.tree[1].s1;
}

```
