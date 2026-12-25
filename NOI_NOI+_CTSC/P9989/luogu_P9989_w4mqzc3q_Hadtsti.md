### 题意简述

给定长为 $n(1\le n\le 2\times 10^5)$ 的序列，进行 $m(1\le m\le5\times 10^5)$ 次操作，操作是一下两种之一：

- 区间对一个数取 $\gcd$。

- 区间求和。

### 题目分析

看到题目的操作，感觉比较像 [CF438D（区间取模）](https://www.luogu.com.cn/problem/CF438D) 和 [P4145（区间开根）](https://www.luogu.com.cn/problem/P4145)。而一个数 $x$ 对 $y$ 取 $\gcd$ 后还是自己的因数，因此 $x$ 变化的次数不会超过 $x$ 的因数个数，即 $\log x$ 级别。

那么类似于那两个题的方法，由于每个数改动的次数较小，如果我们能快速判断出区间不需要进行操作就没必要递归了。具体地，当 $x=\gcd(x,y)$ 时就不需要继续操作了，因此我们实际要判断一个区间内的数是否都能整除某个数，这只需要维护一下区间最小公倍数并判断最小公倍数能否整除该数，而最小公倍数可以简单地使用线段树维护。注意到最小公倍数的数值可能会很大，因此我们需要特判一下它大于 $10^{18}$ 的情况。

由于每个数至多被改 $\log x$ 次（$x$ 是值域），再加上线段树本身的修改复杂度 $\log n$ 以及 $\gcd$ 的时间复杂度 $\log x$，总修改复杂度为 $m\log n\log^2x$。查询复杂度为 $m\log n$，预处理复杂度为 $n\log x$，可以通过本题。

### 代码实现

```cpp
#include<bits/stdc++.h>
using namespace std;
const long long mod=1ll<<32;
int n,q,op,l,r;
long long x,a[200010];
struct node
{
	int l,r;
	long long sum,lcm;
}tr[800010];
long long lcm(long long a,long long b)//最小公倍数 
{
	long long c=__gcd(a,b);
	__int128 res=(__int128)a*b/c;
	if(res>1e18) //特判 
		return 0x3f3f3f3f3f3f3f3fll;
	return (long long)res;
}
void pushup(int p)
{
	tr[p].lcm=lcm(tr[p<<1].lcm,tr[p<<1|1].lcm);
	tr[p].sum=(tr[p<<1].sum+tr[p<<1|1].sum)%mod;
}
void build(int p,int l,int r)
{
	tr[p].l=l,tr[p].r=r;
	if(l==r)
	{
		tr[p].sum=tr[p].lcm=a[l];
		return;
	}
	int mid=l+r>>1;
	build(p<<1,l,mid);
	build(p<<1|1,mid+1,r);
	pushup(p);
}
void change(int p,int l,int r,long long v)
{
	if(v%tr[p].lcm==0)//如果区间内的数都是 v 的因数，就不需要递归了 
		return;
	if(tr[p].l==tr[p].r)
	{
		tr[p].lcm=__gcd(tr[p].lcm,v);
		tr[p].sum=tr[p].lcm%mod;
		return;
	}
	int mid=tr[p].l+tr[p].r>>1;
	if(mid>=l)
		change(p<<1,l,r,v);
	if(mid<r)
		change(p<<1|1,l,r,v);
	pushup(p);
}
long long query(int p,int l,int r)
{
	if(tr[p].l>=l&&tr[p].r<=r)
		return tr[p].sum;
	int mid=tr[p].l+tr[p].r>>1;
	long long res=0;
	if(mid>=l)
		res=query(p<<1,l,r);
	if(mid<r)
		(res+=query(p<<1|1,l,r))%=mod;
	return res;
}
int main()
{
	scanf("%d%d",&n,&q);
	for(int i=1;i<=n;i++)
		scanf("%lld",&a[i]);
	build(1,1,n);
	while(q--)
	{
		scanf("%d%d%d",&op,&l,&r);
		if(op==1)
		{
			scanf("%lld",&x);
			change(1,l,r,x);
		}
		else
			printf("%lld\n",query(1,l,r));
	}
	return 0;
}
```
