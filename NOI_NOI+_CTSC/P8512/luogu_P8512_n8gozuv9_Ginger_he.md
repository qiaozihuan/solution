扫描线，考虑将询问按照 $r$ 排序。

排完序后在考虑第 $j$ 个询问时，已经依次执行了 $1\sim r_j$ 这些操作。这时候序列一定是由若干个连续段组成，而且每个连续段都有一个最后操作编号，那么我们只需要求出所有最后操作编号 $\ge l_j$ 的连续段之和即可。

我们可以用 ODT 维护连续段（由于只有覆盖操作，所以复杂度是正确的），每个连续段为一个四元组 $(l,r,v,t)$，分别表示连续段的左右端点，连续段的值以及最后操作编号。

例如样例一，原序列为 $(1,5,0,0)$，考虑询问 `2 3`，完成了前 $3$ 个操作后序列变为 $(1,1,3,1)(2,3,1,2)(4,4,3,1)(5,5,2,3)$，这时候最后操作编号 $\ge 2$ 的是第二和第四个连续段，所以答案即为 $(3-2+1)\times1+(5-5+1)\times2=4$。

同时树状数组维护每个操作之后的和即可，时间复杂度 $O(n\log n)$。

代码实现难度不高，注意序列长度是 $m$ 而不是 $n$。

### Code

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define N 500005
struct node
{
	int l,r,v;
}a[N];
struct query
{
	int l,r,id;
	bool operator < (const query &x) const
	{
		return r<x.r;
	}
}b[N];
struct odt
{
	int l,r;
	mutable int v;
	int t;
	bool operator < (const odt &x) const
	{
		return l<x.l;
	}
};
int n,m,q;
ll c[N],ans[N];
set<odt> s;
inline void add(int x,ll y)
{
	if(!x) return;
	for(;x<=n;x+=x&-x)
		c[x]+=y;
}
inline ll query(int x)
{
	ll res=0;
	for(;x;x-=x&-x)
		res+=c[x];
	return res;
}
inline auto split(int x)
{
	if(x>m) return s.end();
	auto it=--s.upper_bound(odt{x,0,0,0});
	if(it->l==x) return it;
	int l=it->l,r=it->r,v=it->v,t=it->t;
	s.erase(it);
	s.insert(odt{l,x-1,v,t});
	return s.insert(odt{x,r,v,t}).first;
}
inline void assign(int l,int r,int v,int t)
{
	auto itr=split(r+1),itl=split(l);
	for(auto it=itl;it!=itr;it++)
		add(it->t,-1ll*(it->r-it->l+1)*it->v);
	s.erase(itl,itr);
	add(t,1ll*(r-l+1)*v);
	s.insert(odt{l,r,v,t});
}
int main()
{
	scanf("%d%d%d",&n,&m,&q);
	for(int i=1;i<=n;i++)
		scanf("%d%d%d",&a[i].l,&a[i].r,&a[i].v);
	for(int i=1;i<=q;i++)
		scanf("%d%d",&b[i].l,&b[i].r),b[i].id=i;
	sort(b+1,b+q+1);
	s.insert(odt{1,m,0,0});
	for(int i=1,j=0;i<=q;i++)
	{
		while(j<n&&j+1<=b[i].r) j++,assign(a[j].l,a[j].r,a[j].v,j);
		ans[b[i].id]=query(b[i].r)-query(b[i].l-1);
	}
	for(int i=1;i<=q;i++)
		printf("%lld\n",ans[i]);
	return 0;
}
```
