这题有个显然的结论：所有包含了某个区间的区间，其必然不可能成为答案。

此时我们会发现左右端点均单调不降，那么只需要找到第一个满足 $l \le l_n$ 的 $n$ 和最后一个 $r_m\le r$ 的 $m$ 即可。

此时答案就是 $\min\limits_{i=n}^m(r_i-l_i)$。

这个东西显然可以用线段树以及 `multiset` 维护。

code：

```cpp
#include<bits/stdc++.h>
using namespace std;
const int INF=1e9;
int n,q,x[600000],y[600000];
multiset<int>s[600000];
struct stree
{
	#define lsx (rt<<1)
	#define rsx (rt<<1|1)
	int mx[600000<<2],mn[600000<<2];
	inline void pushup(int rt)
	{
		mx[rt]=max(mx[lsx],mx[rsx]);
		mn[rt]=min(mn[lsx],mn[rsx]);
	}
	inline void build(int rt,int l,int r)
	{
		if(l==r)
		{
			if(!s[l].size())
			{
				mx[rt]=0,mn[rt]=INF;
			}
			else
			{
				mx[rt]=*--s[l].end();
				mn[rt]=l-mx[rt];
			}
			return ;
		}
		int mid=(l+r)>>1;
		build(lsx,l,mid);
		build(rsx,mid+1,r);
		pushup(rt);
	}
	inline void modify(int rt,int l,int r,int p)
	{
		if(l==r)
		{
			if(!s[l].size())
			{
				mx[rt]=0,mn[rt]=INF;
			}
			else
			{
				mx[rt]=*--s[l].end();
				mn[rt]=l-mx[rt];
			}
			return ;
		}
		int mid=(l+r)>>1;
		if(p<=mid)
		{
			modify(lsx,l,mid,p);
		}
		else
		{
			modify(rsx,mid+1,r,p);
		}
		pushup(rt);
	}
	inline int query(int rt,int l,int r,int l1,int r1)
	{
		if(l1<=l&&r<=r1)
		{
			return mn[rt];
		}
		int mid=(l+r)>>1,mn=INF;
		if(l1<=mid)
		{
			mn=min(mn,query(lsx,l,mid,l1,r1));
		}
		if(r1>mid)
		{
			mn=min(mn,query(rsx,mid+1,r,l1,r1));
		}
		return mn;
	}
	inline int find(int rt,int l,int r,int l1,int r1,int v)
	{
		if(r<l1||l>r1||mx[rt]<v)
		{
			return -1;
		}
		if(l==r)
		{
			return l;
		}
		int mid=(l+r)>>1,flag=find(lsx,l,mid,l1,r1,v);
		if(flag==-1)
		{
			flag=find(rsx,mid+1,r,l1,r1,v);
		}
		return flag;
	}
}tree;
int lastt;
int main()
{
	cin>>n>>q;
	for(int i=1;i<=n;i++)
	{
		cin>>x[i]>>y[i];
		s[x[i]].insert(y[i]);
	}
	tree.build(1,1,n);
	while(q--)
	{
		char op;
		cin>>op;
		if(op=='U')
		{
			int i,a,b;
			cin>>i>>a>>b;
			i^=lastt,a^=lastt,b^=lastt;
			s[x[i]].erase(s[x[i]].find(y[i]));
			tree.modify(1,1,n,x[i]);
			s[x[i]=a].insert(y[i]=b);
			tree.modify(1,1,n,x[i]);
		}
		else
		{
			int l,r;
			cin>>l>>r;
			l^=lastt,r^=lastt;
			int flag=tree.find(1,1,n,l,r,l);
			if(flag==-1)
			{
				lastt=0;
			}
			else
			{
				lastt=tree.query(1,1,n,flag,r);
			}
			cout<<lastt<<'\n';
		}
	}
}
```
