考前写题解，rp++。

## 前置知识

线段树。

## 思路

1. 看出这个二叉树就是线段树，转化操作。

   操作 $3$（查询）相当于是编号在 $l,r$ 之间的叶子，查根链和。操作 $1$ 是单点加，操作 $2$ 对 dfs 序在 $l,r$ 之间的点单点加。(注意叶子编号和 dfs 序编号的区别)
   
3. 分析查询操作，发现在查询时对每个点算根链时间复杂度爆炸且不好优化。所以我们考虑对每个叶子直接维护 $f_i$ 。那么，操作 $3$ 就是简单的区间和，操作 $1$ 从单点加变为区间加。但是操作二变得更复杂了，貌似只能枚举每一个点做区间加。

   
5. 枚举每个点的复杂度是不可接受的，考虑将一些点一起考虑。

   $dfs$ 序有一个最关键的性质是子树内点的编号是一个区间。如果我们修改的是子树内的所有点，对答案的贡献是可以快速计算出来的。

   怎么计算呢？假设对 $u$ 子树内的所有点加 $z$  ,对叶子 $v$ 的影响是 $f_v+=(dep_v-dep_u+1)\times z$ 。拆开就是 $(dep_v-1)\times z$ 和 $dep_u\times z$，第一部分直接区间加即可。第二部分再记一个 $tag_2$ 表示区间内每个点的 $dep$ 对 $f$ 的贡献次数，之后也是一个区间加。

   
7. 会处理完整子树后，我们就会想操作二，将完整子树一块修改，剩下的单点改。这样总操作次数可以感性理解是 $O(n\log n) $ 的。考虑证明，有一个简单的事实，每个深度单点加和完整子树都最多只会出现一个。从根开始思考，第二层一定是满足条件的，如果是子树加就不再递归，单点加继续递归，只考虑单点加的子树就是一个子问题。因为线段树的深度是 $O(\log)$ 的，所以会做 $O(\log)$ 子树加和区间加。总时间复杂度 $O(n\log^2 n)$ 。

## 代码

```cpp
#include <bits/stdc++.h>
using namespace std;
#define ll long long
const int N=4e5+10,mod=998244353;
struct node
{
	ll sum,sumd,tag1,tag2,len,mx,id,dep;
}sh[N<<2];
int n,m,cnt,fa[2*N];
void pushdown(int x)
{
	if(!sh[x].tag1&&!sh[x].tag2)return ;
	int ls=x<<1,rs=x<<1|1;
	sh[ls].sum=((sh[ls].sum+sh[ls].sumd*sh[x].tag1%mod)%mod+sh[ls].len*sh[x].tag2%mod)%mod;
	sh[rs].sum=((sh[rs].sum+sh[rs].sumd*sh[x].tag1%mod)%mod+sh[rs].len*sh[x].tag2%mod)%mod;
	sh[ls].tag1=(sh[ls].tag1+sh[x].tag1)%mod;sh[ls].tag2=(sh[ls].tag2+sh[x].tag2)%mod;
	sh[rs].tag1=(sh[rs].tag1+sh[x].tag1)%mod;sh[rs].tag2=(sh[rs].tag2+sh[x].tag2)%mod;
	sh[x].tag1=sh[x].tag2=0;
}
void pushup(int x){sh[x].sum=(sh[x<<1].sum+sh[x<<1|1].sum)%mod;}
void build(int x,int l,int r,int dep)
{
	sh[x].id=++cnt;sh[x].dep=dep;sh[x].len=r-l+1;
	if(l==r)
	{
		sh[x].sumd=dep;
		sh[x].mx=sh[x].id;
		return;
	}
	int mid=(l+r)>>1;
	build(x<<1,l,mid,dep+1);build(x<<1|1,mid+1,r,dep+1);
	sh[x].sumd=(sh[x<<1].sumd+sh[x<<1|1].sumd)%mod; 
	sh[x].mx=max(sh[x<<1].mx,sh[x<<1|1].mx);
	return;
}
void modi(int x,int l,int r,int lt,int rt,int v)
{
	if(sh[x].mx<=rt&&sh[x].id>=lt)
	{
		ll tag1=v,tag2=mod-(sh[x].dep-1)*v%mod;
		sh[x].sum=((sh[x].sum+sh[x].sumd*tag1%mod)%mod+(r-l+1)*tag2%mod)%mod;
		sh[x].tag1=(sh[x].tag1+tag1)%mod;sh[x].tag2=(sh[x].tag2+tag2)%mod;
		return;
	}
	if(sh[x].id>=lt&&sh[x].id<=rt)
	{
		ll tag2=v;
		sh[x].sum=(sh[x].sum+(r-l+1)*tag2%mod)%mod;
		sh[x].tag2=(sh[x].tag2+tag2)%mod;
	}
	if(l==r)return;
	pushdown(x);
	int mid=(l+r)>>1;
	if(sh[x<<1].mx>=lt&&sh[x<<1].id<=rt)modi(x<<1,l,mid,lt,rt,v);
	if(sh[x<<1|1].mx>=lt&&sh[x<<1|1].id<=rt)modi(x<<1|1,mid+1,r,lt,rt,v);
	pushup(x);
	return;
}
void modi2(int x,int l,int r,int lt,int rt,ll v)
{
	if(lt<=sh[x].id&&rt>=sh[x].id)
	{
		sh[x].sum=(sh[x].sum+(r-l+1)*v%mod)%mod;
		sh[x].tag2=(sh[x].tag2+v)%mod;
		return ;
	}
	if(l==r)return ;
	pushdown(x);
	int mid=(l+r)>>1,res=0; 
	if(sh[x<<1].mx>=lt&&sh[x<<1].id<=rt)modi2(x<<1,l,mid,lt,rt,v);
	if(sh[x<<1|1].mx>=lt&&sh[x<<1|1].id<=rt)modi2(x<<1|1,mid+1,r,lt,rt,v);
	pushup(x);
	return ;
} 
int query(int x,int l,int r,int lt,int rt)
{
	if(lt<=l&&rt>=r)return sh[x].sum;
	pushdown(x);
	int mid=(l+r)>>1,res=0; 
	if(lt<=mid)res=(res+query(x<<1,l,mid,lt,rt))%mod;
	if(rt>mid)res=(res+query(x<<1|1,mid+1,r,lt,rt))%mod;
	return res;
} 
signed main()
{
	//freopen("tree.in","r",stdin);
	//freopen("tree.out","w",stdout);	
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	cin>>n;
	for(int i=1;i<=2*n-2;i++)cin>>fa[i];
	build(1,1,n,1); 
	cin>>m;
	for(int i=1;i<=m;i++)
	{
		int l,r,op;ll v;
		cin>>op;
		if(op==1)
		{
			cin>>l>>r>>v;
			modi(1,1,n,l,r,v);
		} 
		if(op==2)
		{
			cin>>l>>r>>v;
			modi2(1,1,n,l,r,v);
		}
		if(op==3)
		{
			cin>>l>>r;
			cout<<query(1,1,n,l,r)<<'\n';
		}
	}
	return 0;
}
```
