审核题解，管理员辛苦了。

首先考虑考虑暴力，枚举背包大小 $O(n)$ 模拟。

复杂度 $n^2 V$，显然过不去。

我们考虑在这样做的之后会有很多重复的方案，但我们其实根本没有必要重新算重复的方案。

我们考虑将一个当前状态相同的体积的一个区间合并为一个点。

我们每次遇到 $a_i$ 就将一个 $0\sim r$区间拆成 $0\sim a_i-1$ 与 $0 \sim r-a_i$，我们发现这样做就可以做到 $nV$ 了（如果用 $map$ 实现还得加一个 $\log$）。

我们考虑怎么优化，我们觉得我们还是有很多块被浪费了，例如同一层我们会建出一堆 $0\sim a_i-1$，我们何不将同一层中重复的区间都合并出来呢，这样块数就是 $O(n)$ 级别的了，而这个东西肯定得上什么数据结构了。

也就是说，我们需要实现一个数据结构，支持区间平移，全局求和。

看到区间平移，我们立刻考虑平衡树，我们将不同区间的右端点扔到平衡树上，区间平移就是将 $r\ge a_i$ 的部分先分割出来之后打一个 $lazy$ 标记，之后合并时向下传递就行。

注意平移时会出现重叠，需要使用有交平衡树合并。

为了方便，我们可以直接每次新建一个 $a_i-1$ 节点，重的话就交给合并时处理就行。

答案就是更新之后的平衡树上节点权值之和。
```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
struct node
{
	int ls,rs,key,len,num,lazy,sz;
};
node tree[200005];
mt19937 rnd(time(0));
int tot;
void pushup(int p)
{
	node ls=tree[tree[p].ls],rs=tree[tree[p].rs];
	tree[p].sz=ls.sz+rs.sz+tree[p].num;
}
void pushdown(int p)
{
	int&lazy=tree[p].lazy;
	node&ls=tree[tree[p].ls];
	node&rs=tree[tree[p].rs];
	ls.lazy+=lazy;
	rs.lazy+=lazy;
	ls.len-=lazy;
	rs.len-=lazy;
	lazy=0;
}
int newnode(int r,int sz)
{
	tot++;
	tree[tot]={0,0,rnd(),r,sz,0,sz};
	return tot;
}
void split(int&l,int&r,int x,int p)
{
	if(!p)
	{
		l=r=0;
		return;
	}
	pushdown(p);
	if(tree[p].len<=x)
	{
		l=p;
		split(tree[p].rs,r,x,tree[p].rs);
	}
	else
	{
		r=p;
		split(l,tree[p].ls,x,tree[p].ls); 
	}
	pushup(p);
}
int onion(int l,int r)
{
	if(!l || !r)
		return l+r;
	pushdown(l);
	pushdown(r);
	if(tree[l].key<=tree[r].key)
	{
		int ll=0,rr=0,mid=0;
		split(ll,rr,tree[l].len,r);
		split(ll,mid,tree[l].len-1,ll);
		if(mid)
		{
			tree[l].num+=tree[mid].sz;
		}
		tree[l].ls=onion(tree[l].ls,ll);
		tree[l].rs=onion(tree[l].rs,rr);
		pushup(l);
		return l;
	}
	else
	{
		int ll=0,rr=0,mid=0;
		split(ll,rr,tree[r].len,l);
		split(ll,mid,tree[r].len-1,ll);
		if(mid)
		{
			tree[r].num+=tree[mid].num;
		}
		tree[r].ls=onion(tree[r].ls,ll);
		tree[r].rs=onion(tree[r].rs,rr);
		pushup(r);
		return r;
	}
}
int a[200005];
signed main()
{
	int n,c,rt=0,sum=0;
	cin>>c;
	cin>>n;
	for(int i=1;i<=n;i++)
		cin>>a[i],sum+=a[i];
	rt=newnode(sum,1);
	for(int i=1;i<=n;i++)
	{
		int l=0,r=0;
        split(l,r,a[i]-1,rt);
        newnode(a[i]-1,tree[r].sz);
		tree[r].lazy+=a[i];
		tree[r].len-=a[i];
        rt=onion(onion(l,tot),r);
	}
	cout<<tree[rt].sz;
}
```
