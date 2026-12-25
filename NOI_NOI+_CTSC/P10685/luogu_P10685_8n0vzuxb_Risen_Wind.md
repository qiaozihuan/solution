本文将同步发表于[博客园](https://www.cnblogs.com/cwxcplh/p/22821379)。

[题面](https://www.luogu.com.cn/problem/P10685)

首先可以看出：这道题可以二分答案。于是我们将其转化为判定型问题。

已知一只兔子一开始可以跳 $p_i$ 那么远，那么如果 $p_i$ 比当前二分的答案 $mid$ 要大，那显然可以直接跳过。

考虑 $p_i\lt mid$ 的情况，首先我们先跳 $p_i$ 步肯定是不劣的。此时的位置就在 $x_i+p_i$，那第一次进食的范围就在 $[x_i,x_i+p_i]$ 之间，由此我们可以得到第 $j$ 次进食的范围在 $[x_i,x_i+p_i+j-1]$ 之间。

然后我们会发现这变成了一个匹配问题，可以套用二分图匹配的讨论进去。我们知道二分图匹配有一种贪心策略是对于每个左部点，找到它能匹配的最靠前的右部点进行匹配。换到这个上面就是：当我扫到 $x_i$ 时，我需要将 $x_i+p_i,x_i+p_i+1,\dots,x_i+mid-1$ 这些点放进右部点并与左部点连边。如果扫到一个胡萝卜，那么就将它放入左部点连边，然后将它与它能匹配的最靠前的右部点进行匹配。

关于连边，显然这个跟位置先后有关系，所以我们可以用扫描线，维护匹配则可以用线段树维护右部点的匹配情况。

代码：

```cpp
const int N=1e5+6;
struct seg_tree{
	struct Node{
		int sum,lt,ls,rs;
	}node[N<<7];
	int rt=0,cnt=0;
	void new_node(int &pos)
	{
		pos=++cnt;
		node[pos].sum=node[pos].lt=node[pos].ls=node[pos].rs=0;
	}
	void pushdown(int pos,int &ls,int &rs,int l,int r)
	{
		if(node[pos].lt)
		{
			int mid=l+r>>1;
			if(!ls)
			{
				new_node(ls);
			}
			if(!rs)
			{
				new_node(rs);
			}
			node[ls].sum+=(mid-l+1)*node[pos].lt,node[rs].sum+=(r-mid)*node[pos].lt;
			node[ls].lt+=node[pos].lt,node[rs].lt+=node[pos].lt;
			node[pos].lt=0;
		}
	}
	void pushup(int pos,int ls,int rs)
	{
		node[pos].sum=node[ls].sum+node[rs].sum;
	}
	void update(int &pos,int l,int r,int ql,int qr)
	{
		if(!pos)
		{
			new_node(pos);
		}
		if(l>=ql&&r<=qr)
		{
			node[pos].sum+=(r-l+1);
			node[pos].lt++;
			return;
		}
		pushdown(pos,node[pos].ls,node[pos].rs,l,r);
		int mid=l+r>>1;
		if(ql<=mid)
		{
			update(node[pos].ls,l,mid,ql,qr);
		}
		if(qr>mid)
		{
			update(node[pos].rs,mid+1,r,ql,qr);
		}
		pushup(pos,node[pos].ls,node[pos].rs);
	}
	void del(int pos,int l,int r,int x)
	{
		if(l==r)
		{
			node[pos].sum-=x;
			return;
		}
		pushdown(pos,node[pos].ls,node[pos].rs,l,r);
		int mid=l+r>>1;
		if(node[node[pos].ls].sum>x)
		{
			del(node[pos].ls,l,mid,x);
		}
		else
		{
			del(node[pos].rs,mid+1,r,x-node[node[pos].ls].sum);
			node[pos].ls=0;
		}
		pushup(pos,node[pos].ls,node[pos].rs);
	}
	int query(int pos,int l,int r)
	{
		if(l==r)
		{
			return l;
		}
		pushdown(pos,node[pos].ls,node[pos].rs,l,r);
		int mid=l+r>>1;
		if(node[node[pos].ls].sum)
		{
			return query(node[pos].ls,l,mid);
		}
		else
		{
			return query(node[pos].rs,mid+1,r);
		}
	}
}tr;
struct rac{
	int x,p;
}a[N],b[N];
int n,m,mx;
bool fl;
void insert(int it,int x)
{
	if(a[it].p>=x)
	{
		return;
	}
	tr.update(tr.rt,0,mx,a[it].x+a[it].p,a[it].x+x-1);
}
void erase(int it)
{
	fl&=(tr.query(tr.rt,0,mx)>=b[it].x);
	if(tr.node[tr.rt].sum<=b[it].p)
	{
		tr.rt=0;
	}
	else
	{
		tr.del(tr.rt,0,mx,b[it].p);
	}
}
bool check(int x)
{
	fl=true;
	tr.rt=tr.cnt=0;
	int it1=1,it2=1;
	while(it1<=n&&it2<=m)
	{
		if(a[it1].x<=b[it2].x)
		{
			insert(it1,x);
			it1++;
		}
		else
		{
			erase(it2);
			it2++;
		}
	}
	while(it1<=n)
	{
		insert(it1,x);
		it1++;
	}
	while(it2<=m)
	{
		erase(it2);
		it2++;
	}
	fl&=(tr.node[tr.rt].sum==0);
	return fl;
}
signed main()
{
	n=read(),m=read();
	for(int i=1;i<=n;i++)
	{
		a[i].x=read(),a[i].p=read();
	}
	for(int i=1;i<=m;i++)
	{
		b[i].x=read(),b[i].p=read();
	}
	sort(a+1,a+n+1,[&](rac x,rac y)
	{
		return x.x<y.x;
	});
	sort(b+1,b+m+1,[&](rac x,rac y)
	{
		return x.x<y.x;
	});
	int l=0,r=0,ans=0;
	for(int i=1;i<=n;i++)
	{
		r+=a[i].p;
	}
	for(int i=1;i<=m;i++)
	{
		r+=b[i].p;
	}
	r/=n;
	mx=r+(int)(1e9);
	while(l<=r)
	{
		int mid=l+r>>1;
		if(check(mid))
		{
			ans=mid;
			l=mid+1;
		}
		else
		{
			r=mid-1;
		}
	}
	write(ans);
	return 0;
}
```
