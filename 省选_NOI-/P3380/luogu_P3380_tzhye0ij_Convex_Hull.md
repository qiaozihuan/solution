欸我去，我代码怎么写那么史！

在本文中，默认离散化后的值域 $V=n$，且 $n,m$ 同阶。

# 算法介绍
树套树是一种将两种树形数据结构嵌套使用的思想，它并不是一种特定的数据结构，而是一种灵活的组合方式。

例如线段树套平衡树，树状数组套线段树，线段树套线段树，[trie 树套平衡树](https://www.luogu.com.cn/problem/P7475)。

对于此题，大部分写法有两种，一是线段树套平衡树，二是树状数组套值域线段树。

## 线段树套平衡树

**前置芝士：[线段树](https://www.luogu.com.cn/problem/P3372)，[平衡树](https://www.luogu.com.cn/problem/P3369)。**

这种写法理解起来就很容易，直接给每个线段树内部塞一棵平衡树，接着把该线段树节点表示区间中的所有数字全部塞到平衡树中。

1. 求 $k$ 在区间 $[l,r]$ 中的排名：
 
- 外层线段树写法和正常线段树区间求和类似，只不过当某个节点被查询区间完全包含时，其返回值变成了该节点表示区间中小于 $k$ 的数数量。
- 由于我们求得是区间中小于 $k$ 的数数量，所以输出答案时应 +1。
- 时间复杂度：线段树树高 $\log n$ 层，内层平衡树树高 $\log n$ 层，最坏情况下线段树有 $\log n$ 个节点被完全包含在区间内，而平衡树求小于某个值的数数量时间复杂度为 $\log n$，所以时间复杂度应为 $O(\log^2n)$。
2. 查询区间 $[l,r]$ 内排名为 $k$ 的值：
- 我们没办法将这个区间中的所有平衡树合并到一起，然后求第 $k$ 大。
- 但是，容易发现区间内小于 $x$ 的数数量具有单调性，$x$ 越大，小于它的数越多，于是我们二分 $x$，因为一个数的排名为严格小于它的数数量 +1，所以找到 $x$ 在该区间中的排名，若 $x$ 的排名小于等于 $k$，则考虑更大的 $x$，否则考虑更小的 $x$。
- 最后输出二分得到的答案即可。
- 时间复杂度：二分答案一共 `check` $\log V$ 次，求区间内排名时间复杂度 $O(\log^2 n)$，所以总时间复杂度为 $O(\log^3n)$。
3. 将 $a_{pos}$ 改为 $x$，太简单了，不讲，就说下时间复杂度，线段树中一个单独的点会被 $\log n$ 个线段树节点包含，所以要修改 $\log n$ 棵平衡树，平衡树单点修改时间复杂度 $O(\log n)$，所以总时间复杂度为 $O(\log^2 n)$。
4. 求区间 $[l,r]$ 内 $k$ 的前驱：
- $k$ 的前驱指的是小于 $k$ 且最大的数。
- 外层线段树写法和正常线段树求区间最大值类似，只不过当节点被查询区间完全包含时，其返回值变为区间内小于 $k$ 的最大值。
- 时间复杂度：外层线段树一共 $\log n$ 层，最坏情况下一个区间会包含 $\log n$ 个线段树节点，每个节点内平衡树求一次前驱时间复杂度为 $O(\log n)$，总时间复杂度为 $O(\log^2n)$。
5. 求区间 $[l,r]$ 内 $k$ 的后继，和求前驱高度相似，同理，时间复杂度也是 $O(\log n)$。

::::success[AC Code]

因为我太懒了，所以没有离散化。

```cpp
#include<bits/stdc++.h>
#define il inline
#define re register
using namespace std;
il int read()
{
	re int x=0,f=1;
	char c;
	while(!isdigit(c=getchar()))
	{
		if(c=='-')f=-1;
	}
	while(isdigit(c))
	{
		x=(x<<1)+(x<<3)+(c^48);
		c=getchar();
	}
	return x*f;
}
il void writing(re int x)
{
	if(x<0)
	{
		putchar('-');
		x=-x;
	}
	if(x>9)writing(x/10);
	putchar(x%10+48);
}
il void write(re int x)
{
	writing(x);
	putchar('\n');
}
const int N=2e5+5,M=1e7,inf=2147483647;
int n,a[N];
struct FHQ_Treap
{
	struct Tree
	{
		int sz,l,r,fix,val;
	}tree[M];
	int bin[M],top,x,y,z,cnt;
	il void push_up(int x)
	{
		tree[x].sz=1+tree[tree[x].l].sz+tree[tree[x].r].sz;
	}
	il int new_node(int x)
	{
		int cur=top?bin[top--]:++cnt;
	    tree[cur].sz=1;
	    tree[cur].l=tree[cur].r=0;
	    tree[cur].val=x;
	    tree[cur].fix=rand();
	    return cur;
	}
	il void split(int now,int k,int &x,int &y)
	{
	    if(!now)x=y=0;
	    else
		{
	        if(tree[now].val<=k)
	        {
	        	x=now;
				split(tree[now].r,k,tree[x].r,y);
			}
	        else
	        {
	        	y=now;
				split(tree[now].l,k,x,tree[y].l);
			}
	        push_up(now); 
	    }
	}
	il int merge(int x,int y)
	{
	    if(!x||!y)return x+y;
	    if(tree[x].fix<tree[y].fix)
	    {
	    	tree[x].r=merge(tree[x].r,y);
	    	push_up(x);
	    	return x;
		}
		tree[y].l=merge(x,tree[y].l);
		push_up(y);
	    return y;
	}	
	il int kth(int now,int rank)
	{
	    if(tree[tree[now].l].sz+1==rank)return tree[now].val;
	    if(rank<=tree[tree[now].l].sz)return kth(tree[now].l,rank);
	    return kth(tree[now].r,rank-tree[tree[now].l].sz-1);
	}
	il void ins(int &root,int a)
	{
		split(root,a,x,y);
	    root=merge(merge(x,new_node(a)),y);
	}
	il void del(int &root,int a)
	{
        split(root,a,x,z);
		split(x,a-1,x,y);
        bin[++top]=y;
		y=merge(tree[y].l,tree[y].r);
        root=merge(x,merge(y,z));
	}
	il int rank(int &root,int a)
	{
		split(root,a-1,x,y);
		int ans=tree[x].sz+1;
	    root=merge(x,y);
	    return ans;
	}
	il int pre(int &root,int a)
	{
		split(root,a-1,x,y);
		int ans=tree[x].sz?kth(x,tree[x].sz):-inf;
	    root=merge(x,y);
	    return ans;
	}
	il int suc(int &root,int a)
	{
		split(root,a,x,y);
		int ans=tree[y].sz?kth(y,1):inf;
	    root=merge(x,y);
	    return ans;
	}
}FHQ;
struct Segment_Tree
{
	int root[N*4];
	il void build(int id,int l,int r)
	{
		for(int i=l;i<=r;i++)
		{
			FHQ.ins(root[id],a[i]);
		}
		if(l==r)return;
		int mid=l+r>>1;
		build(id*2,l,mid);
		build(id*2+1,mid+1,r); 
	}
	il int rank(int id,int ql,int qr,int l,int r,int val)
	{
		if(l>qr||r<ql)return 0;
		if(l>=ql&&r<=qr)return FHQ.rank(root[id],val)-1;
		int mid=l+r>>1;
		return rank(id*2,ql,qr,l,mid,val)+rank(id*2+1,ql,qr,mid+1,r,val);
	}
	il int kth(int l,int r,int val)
	{
		int L=0,R=1e8,res=-1,mid;
		while(L<=R)
		{
			mid=L+R>>1;
			if(rank(1,l,r,1,n,mid)+1<=val)
			{
				L=mid+1;
				res=mid;
			}
			else R=mid-1;
		}
		return res;
	}
	il int pre(int id,int ql,int qr,int l,int r,int val)
	{
		if(l>qr||r<ql)return -inf;
		if(l>=ql&&r<=qr)return FHQ.pre(root[id],val);
		int mid=l+r>>1;
		return max(pre(id*2,ql,qr,l,mid,val),pre(id*2+1,ql,qr,mid+1,r,val));
	}
	il int suc(int id,int ql,int qr,int l,int r,int val)
	{
		if(l>qr||r<ql)return inf;
		if(l>=ql&&r<=qr)return FHQ.suc(root[id],val);
		int mid=l+r>>1;
		return min(suc(id*2,ql,qr,l,mid,val),suc(id*2+1,ql,qr,mid+1,r,val));
	}
	il void update(int id,int p,int l,int r,int sum)
	{
		if(l>p||r<p)return;
		FHQ.del(root[id],a[p]);
		FHQ.ins(root[id],sum);
		if(l==r)return;
		int mid=l+r>>1;
		update(id*2,p,l,mid,sum);
		update(id*2+1,p,mid+1,r,sum);
	}
}SGT;
signed main()
{
	srand(time(0));
	n=read();
	int T=read();
	for(int i=1;i<=n;i++)
	{
		a[i]=read();
	}
	SGT.build(1,1,n);
	while(T--)
	{
		int op=read(),l,r,pos,k;
		if(op==3)
		{
			pos=read();
			k=read();
			SGT.update(1,pos,1,n,k);
			a[pos]=k;
		}
		else
		{
			l=read();
			r=read();
			k=read();
			if(op==1)write(SGT.rank(1,l,r,1,n,k)+1);
			if(op==2)write(SGT.kth(l,r,k));
			if(op==4)write(SGT.pre(1,l,r,1,n,k));
			if(op==5)write(SGT.suc(1,l,r,1,n,k));
		}
	}
    return 0;
}
```
::::

### 复杂度

- 时间复杂度：共 $n$ 次操作，$n$ 个节点，每次操作最坏 $O(\log^3n)$，总时间复杂度为 $O(n\log^3n)$。
- 空间复杂度：线段树一共 $\log n$ 层，每一层的平衡树总节点数量为 $n$，总空间复杂度为 $O(n\log n)$。

[点击查看提交记录](https://www.luogu.com.cn/record/275144553)。

~树状数组套值域线段树先鸽一会儿。~
