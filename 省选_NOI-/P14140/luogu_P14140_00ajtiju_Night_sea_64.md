Div2D 最简单的一集。

首先把能打第 $j$ 个的条件翻译成人话：还没打够 $k$ 个并且 $l$ 到 $j-1$ 中比第 $j$ 个菜的都打了。

可以发现如果能打第 $j$ 个，那么 $l$ 在某个位置之后都是可以的，在它之前都是不行的。如何求出这个位置呢？按权值从小到大把位置加入某个数据结构，然后刚加入位置 $j$ 时二分就可以求出来了。线段树上二分可以做到单 $\log$，但我比较懒，于是就写了个树状数组暴力二分的双 $\log$。

现在求出了这个位置，我们记为 $minl_j$。现在如果询问 $[l,r]$，那么 $[l,r]$ 中 $minl$ 值 $\le l$ 的都可以被打到。于是问题变为了：多次询问区间内 $\le k$ 的值个数。

考虑离线扫描线，将询问按 $l$ 排序（$l$ 也是条件中 $minl$ 的上界），同时按 $minl$ 值从小到大再加入数据结构中求值即可。

小常数 $O(n\log^2 n)$，代码非常好写。

```cpp
#include<iostream>
#include<algorithm>
#define lowbit(x) (x&-x)
using namespace std;
int n,k,m;
const int nr=1e6+10;
int a[nr],pos[nr];
int tr[nr];
void add(int x,int k)
{
	while(x<=n)tr[x]+=k,x+=lowbit(x);
}
int query(int x)
{
	int ret=0;
	while(x)ret+=tr[x],x-=lowbit(x);
	return ret;
}
int minl[nr];
struct qry{int l,r,id;}q[nr];
bool operator<(const qry &x,const qry &y){
	return x.l<y.l;
}
struct node{int x,y;}c[nr];
bool operator<(const node &x,const node &y){
	return x.y<y.y;
}
int ans[nr];
int main()
{
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n>>k>>m;
	for(int i=1;i<=n;i++)
	{
		cin>>a[i];
		pos[a[i]]=i;
	}
	for(int i=1;i<=n;i++)
	{
		add(pos[i],1);
		int now=query(pos[i]);
		int l=1,r=pos[i];
		while(l<=r)
		{
			int mid=(l+r)/2;
			if(now-query(mid-1)<=k)r=mid-1,minl[pos[i]]=mid;
			else l=mid+1;
		}
	}
	for(int i=1;i<=n;i++)c[i]={i,minl[i]};
	sort(c+1,c+n+1);
	for(int i=1;i<=n;i++)tr[i]=0;
	for(int i=1;i<=m;i++)cin>>q[i].l>>q[i].r,q[i].id=i;
	sort(q+1,q+m+1);
	int cur=0;
	for(int i=1;i<=m;i++)
	{
		while(cur<n&&c[cur+1].y<=q[i].l)
		{
			add(c[++cur].x,1);
		}
		ans[q[i].id]=query(q[i].r)-query(q[i].l-1);
	}
	for(int i=1;i<=m;i++)cout<<ans[i]<<'\n';
	return 0;
}
```
