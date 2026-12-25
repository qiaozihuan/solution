[题目传送门](https://www.luogu.com.cn/problem/P3587)

似乎没什么人用线段树，来一篇。

容易发现，我们要求这样的点对 $(l,r)$ 个数：

设颜色 $x$ 在序列中出现的最右端为 $ma_x$，最左端为 $mi_x$。

点对需满足 $\forall l\leq i\leq r,ma_{col_i}\leq r,mi_{col_i}\geq l$

可以考虑枚举右端点，然后确定左端点数量。

根据 $ma_{col_i}\leq r$ 可得，左端点能取到的最大范围为最右边的满足 $ma_{col_x}>r$ 的 $x$，可以用一个栈来实现，不断地入前面的 $i$。

接下来需要求 $[x,i]$ 区间内所有合法的左端点数量，显然，如果一个点 $x$ 的 $ma$ 小于 $i$，那么左端点不能落在 $[mi_x,ma_x]$ 里面，这可以用线段树区间修改解决。

到目前为止，这道题是一个双倍经验，[P4065](https://www.luogu.com.cn/problem/P4065)。

第二问则需要求出一个合法的左端点使得 $abs((n-(r-l+1))-(r-l+1))$ 最大，可以二分实现，注意当 $r-l+1>\frac{n}{2}$ 时，需要区间长度尽量小，否则尽量大，分类讨论即可。

code:

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int n,a[1000010],t[4000010],add[4000010],ma[1000010],mi[1000010],ans,miq,bj[1000010];
typedef pair<int,int> pii;
stack<int>s;
void push_up(int p)
{
	t[p]=t[p*2]+t[p*2+1];
}
void push_down(int p,int l,int r)
{
	if(add[p])
	{
		int mid=(r+l)/2;
		t[p*2]=add[p]*(mid-l+1);
		t[p*2+1]=add[p]*(r-mid); 
		add[p*2]=add[p];
		add[p*2+1]=add[p];
//		t[p*2]=l/2;
//		t[p*2+1]=l-l/2;
//		t[p*2]=(r-l+1)/2;
//		t[p*2+1]=(r-l+1)-(r-l+1)/2;
//		add[p*2]=1;
//		add[p*2+1]=1;
		add[p]=0;
	}
}
void change(int p,int l,int r,int x,int y,int k)
{
//	if(x>y)return;
	if(l>y||r<x)return;
	if(l>=x&&r<=y)
	{
		t[p]=(r-l+1)*k;
		add[p]=k;
		return;
	}
	push_down(p,l,r);
	int mid=(l+r)/2;
	change(p*2,l,mid,x,y,k);
	change(p*2+1,mid+1,r,x,y,k);
	push_up(p);
}
int query(int p,int l,int r,int x,int y)
{
//	if(x>y)return 0;
	if(l>y||r<x)return 0;
	if(l>=x&&r<=y)return t[p];
	push_down(p,l,r);
	int mid=(l+r)/2,ans=0;
	ans+=query(p*2,l,mid,x,y);
	ans+=query(p*2+1,mid+1,r,x,y);
	return ans;
}
int find(int p,int l,int r,int x,int y,int jb)
{
	if(t[p]==r-l+1)return -1;
	if(l==r)return l;
	push_down(p,l,r);
	int mid=(l+r)/2;
	if(mid>=y)return find(p*2,l,mid,x,y,jb);
	if(mid+1<=x)return find(p*2+1,mid+1,r,x,y,jb);
	if(mid+1<=jb)
	{
		if(find(p*2+1,mid+1,r,x,y,jb)!=-1)return find(p*2+1,mid+1,r,x,y,jb);
		else return find(p*2,l,mid,x,y,jb);
	}
	else
	{
		if(find(p*2,l,mid,x,y,jb)!=-1)return find(p*2,l,mid,x,y,jb);
		else return find(p*2+1,mid+1,r,x,y,jb);
	}
}
//first=col second=pos
signed main()
{
//	ios::sync_with_stdio(false);cin.tie(0),cout.tie(0);
	int T;
	T=1;
	while(T--)
	{
		int k;
		scanf("%lld %lld",bitand n,bitand k);
		for(int i=1;i<=n;i++)scanf("%lld",bitand a[i]);
		ans=0;
		miq=1e18;
		while(!s.empty())s.pop();
		//s.push({0,0});
		for(int i=1;i<=n;i++)ma[a[i]]=i;
		for(int i=n;i>=1;i--)mi[a[i]]=i;
		s.push(0);
		for(int i=1;i<n;i++)
		{
			if(ma[a[i]]==i)
			{
				bj[a[i]]=1;
				if(mi[a[i]]<ma[a[i]])change(1,1,n,mi[a[i]]+1,ma[a[i]],1);
			}
			s.push(i); 
			while(bj[a[s.top()]])s.pop();
			int lp=s.top()+1;
			if(lp>i)continue;
			ans+=(i-lp+1-query(1,1,n,lp,i));
			int jc=max(i-n/2,1ll);
//			if(i==n)continue;
			int qb=find(1,1,n,lp,i,jc);
			if(qb==-1)continue;
			miq=min(miq,abs((i-qb+1)-(n-(i-qb+1))));
		}
		printf("%lld %lld",ans,miq);
	}
	return 0;
}
//うっせぇうっせぇうっせぇわ
//うっせぇうっせぇうっせぇわ
```
