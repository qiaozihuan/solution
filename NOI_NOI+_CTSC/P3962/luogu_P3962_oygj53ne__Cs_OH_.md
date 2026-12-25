看见这题，第一眼：你好 Markdown

---

**[TJOI2013] 数字根**

对于一个 $k+1$ 位数 $a$，设它从右往左第 $i+1$ 位是 $a_i$，研究一下它的数字根：

$a \equiv \sum_{i=0}^k 10^i\times a_i \equiv \sum_{i=0}^k a_i \mod 9$

而一个正整数的数字根不可能是 $0$，于是其数字根就是它对 $9$ 的余数，特别地，整除时是 $9$。

于是只需要维护一颗线段树，简单处理一下合并就完了。时间复杂度 $O(n\log n+q\log n)$，有个大约 $100$ 倍的常数。

代码：
```c++
#include<bits/stdc++.h>
using namespace std;
#define ll long long
ll n,q,a[100005],ql,qr;
ll cg(ll x)
{
	if(x>9) return x-9;
	return x;
}
struct nd
{
	ll sum,cnt[10],le[10],ri[10];
	nd()
	{
		sum=0;
		for(int i=0;i<10;i++) cnt[i]=0,le[i]=0,ri[i]=0;
	}
	nd operator+(const nd &y)const
	{
		nd res;
		res.sum=cg(sum+y.sum);
		for(int i=0;i<10;i++) res.cnt[i]=cnt[i]+y.cnt[i];
		for(int i=0;i<10;i++) res.le[i]+=le[i],res.le[cg(sum+i)]+=y.le[i];
		for(int i=0;i<10;i++) res.ri[i]+=y.ri[i],res.ri[cg(y.sum+i)]+=ri[i];
		for(int i=0;i<10;i++)
			for(int j=0;j<10;j++)
			{
				ll tt=cg(i+j);
				res.cnt[tt]+=ri[i]*y.le[j];
			}
		for(int i=0;i<10;i++)
		{
			res.cnt[i]=min(res.cnt[i],100ll);
			res.le[i]=min(res.le[i],100ll);
			res.ri[i]=min(res.ri[i],100ll);
		}
		return res;
	}
	void outp()
	{
		ll ss=0;
		for(int i=9;i>=0&&ss<5;i--)
			if(cnt[i]) printf("%d ",i),ss++;
		for(int j=ss+1;j<=5;j++) printf("-1 ");
		printf("\n");
	}
}ans,emp,s[400005];
void build(ll rt,ll l,ll r)
{
	if(l==r)
	{
		scanf("%lld",&a[l]);
		if(a[l]>0)
		{
			a[l]%=9;
			if(a[l]==0) a[l]=9;
		}
		s[rt].sum=a[l];
		s[rt].cnt[a[l]]++;
		s[rt].le[a[l]]++;
		s[rt].ri[a[l]]++;
		return;
	}
	ll mid=(l+r)/2;
	build(rt<<1,l,mid);
	build(rt<<1|1,mid+1,r);
	s[rt]=s[rt<<1]+s[rt<<1|1];
	//printf("[%lld,%lld]:\n",l,r);
	//s[rt].prt();
}
void qu(ll rt,ll l,ll r,ll le,ll ri)
{
	if(le<=l&&r<=ri){ans=ans+s[rt];return;}
	ll mid=(l+r)/2;
	if(le<=mid) qu(rt<<1,l,mid,le,ri);
	if(ri>mid) qu(rt<<1|1,mid+1,r,le,ri);
}
int main()
{
	scanf("%lld",&n); 
	build(1,1,n);
	//for(int i=1;i<=n;i++) printf("%lld ",a[i]);
	//printf("\n"); 
	scanf("%lld",&q);
	while(q--)
	{
		ans=emp;
		scanf("%lld%lld",&ql,&qr);
		qu(1,1,n,ql,qr);
		ans.outp();
	}
	return 0;
}
```
---
所以为什么不加个修改操作呢？
