很典啊。

我们定义这个 $a$ 序列上的一个区间 $[l,r]$ 是合法的，当且仅当这个区间中上的逆序对个数在 $[c,d]$ 之间。

我们发现对于一个固定的右端点 $r$，满足 $[l,r]$ 是合法区间的左端点 $l$ 是一个连续区间。

我们可以双指针直接扫。

然后离线所有询问。

将所有询问区间按照右端点排序。

然后我们从 $1$ 到 $n$ 进行枚举，枚举到右端点 $i$ 时我们就将可以与右端点 $i$ 的可以构成合法区间的左端点区间在线段树上区间加一下。

对于询问区间 $[l,r]$，答案即为线段树上区间 $[l,r]$ 的和。

代码：


```cpp
#include <bits/stdc++.h>

using namespace std;
#define int long long
#define lson (i<<1)
#define rson (i<<1|1)
const int maxn=5e5+10;
int n,q,L,R;
int a[maxn];
int l[maxn],r[maxn];

vector<int> vec[maxn];
int ql[maxn],qr[maxn],ans[maxn];
struct BIT
{
	int c[maxn];
	int lowbit(int x)
	{
		return x&(-x);
	}
	int sum(int x)
	{
		int ans=0;
		while(x)
		{
			ans+=c[x];
			x-=lowbit(x);
		}
		return ans;
	}
	void change(int x,int d)
	{
		while(x<=5e5)
		{
			c[x]+=d;
			x+=lowbit(x);
		}
	}	
}T1,T2;

struct ST
{
	struct node
	{
		int l,r,len;
		int sum,lazy;
	}t[maxn*4];
	void build(int i,int l,int r)
	{
		t[i].l=l,t[i].r=r,t[i].len=r-l+1;
		t[i].sum=t[i].lazy=0;
		if(l==r) return ;
		int mid=(l+r)>>1;
		build(lson,l,mid);
		build(rson,mid+1,r);
	}
	void pushdown(int i)
	{
		if(t[i].lazy==0) return ;
		if(t[i].l==t[i].r)
		{
			t[i].lazy=0;
			return ;
		}
		t[lson].sum+=t[i].lazy*t[lson].len;
		t[rson].sum+=t[i].lazy*t[rson].len;
		t[lson].lazy+=t[i].lazy;
		t[rson].lazy+=t[i].lazy;
		t[i].lazy=0;
	}
	void change(int i,int l,int r,int d)
	{
		pushdown(i);
		if(l<=t[i].l&&t[i].r<=r)
		{
			t[i].sum+=t[i].len*d;
			t[i].lazy+=d;
			return ;
		}
		if(l<=t[lson].r) change(lson,l,r,d);
		if(r>=t[rson].l) change(rson,l,r,d);
		t[i].sum=t[lson].sum+t[rson].sum;
	}
	int query(int i,int l,int r)
	{
		pushdown(i);
		if(l<=t[i].l&&t[i].r<=r) return t[i].sum;
		int e=0;
		if(l<=t[lson].r) e+=query(lson,l,r);
		if(r>=t[rson].l) e+=query(rson,l,r);
		return e;
	}
}T;
void init()
{
	int s1=0,s2=0,p1=1,p2=1;
	for(int i=1;i<=n;i++)
	{
		int d=T1.sum(5e5)-T1.sum(a[i]);
		s1+=d;
		T1.change(a[i],1);
		d=T2.sum(5e5)-T2.sum(a[i]);
		s2+=d;
		T2.change(a[i],1);
		while(s1>R&&p1<=i)
		{
			s1-=T1.sum(a[p1]-1);
			T1.change(a[p1],-1);
			p1++;
		}
		while(s2>=L&&p2<=i)
		{
			s2-=T2.sum(a[p2]-1);
			T2.change(a[p2],-1);
			p2++;
		}
		l[i]=p1,r[i]=p2-1;
		if(s1<L||s2>=L) l[i]=1e9,r[i]=-1;
	}
}
signed main()
{
	ios::sync_with_stdio(false);
	cin>>n>>L>>R;
	for(int i=1;i<=n;i++) cin>>a[i];
	init();
	T.build(1,1,n);
	cin>>q;
	for(int i=1;i<=q;i++)
	{
		cin>>ql[i]>>qr[i];
		vec[qr[i]].push_back(i);
	}
	for(int i=1;i<=n;i++)
	{
		if(l[i]<=r[i]) T.change(1,l[i],r[i],1);
		for(int x:vec[i])
		{
			int t=ql[x];
			ans[x]=T.query(1,t,i);
		}
	}
	for(int i=1;i<=q;i++) cout<<ans[i]<<endl;
	return 0;
}
```
