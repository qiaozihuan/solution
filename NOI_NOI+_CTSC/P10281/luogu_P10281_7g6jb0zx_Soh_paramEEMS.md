## 题意
Bessie 正在数轴的正半轴上种一些草。她有 $n$ 个不同的栽培品种，并将把第 $i$ 个品种种植在区间 $[l_i,r_i]$ 内。

此外，品种 $i$ 会在存在另外某个品种 $j$，使得品种 $j$ 与品种 $i$ 重叠至少 $k_i$ 长度时生长得更好。Bessie 想要评估她所有的品种。对于每一个 $i$，计算 $j\neq i$ 的数量，使得 $j$ 与 $i$ 重叠至少 $k_i$ 长度。

$2\le n\le 2\times 10^5$，$0<l_i<r_i\le 10^9$，$0<k_i\le r_i-l_i$。
## 思路
条件形式化表达就是存在 $j$，$\min(r_i,r_j)-\max(l_i,l_j)\ge k_i$。

我们拆开 $\max$ 和 $\min$，然后移项，就是全部满足：
$$\left\{\begin{matrix}
r_j-l_j\ge k_i\\ 
r_j\ge l_i+k_i\\ 
l_j\le r_i-k_i
\end{matrix}\right.$$

这是一个三维偏序，我们整一个三元组 $(l,r,k)$，根据上面的不等式组，每个条件都可以整出两个三元组分别作为**条件和询问**（询问有多少满足不等式组的答案）。三元组的含义可以理解为合法左端点、合法右端点、合法长度。
$$\left\{\begin{matrix}
k_j\ge k_i\\ 
r_j\ge r_i\\ 
l_j\le l_i
\end{matrix}\right.$$

我们依然考虑左区间部分 $p$ 对右区间 $q$ 的贡献：我们对 $k$ 关键字排序搞定第一维，从大到小排序（$k_p\le k_q$）。然后按照剩下两个偏序关系，维护 $q$ 的贡献、维护树状数组、查询 $q$ 的总贡献就好了。对于 $r_p\le r_q$，看到第三维的条件，如果是“条件”我们才把 $l_p$ 扔上树状数组；否则计算 $q$ 的总贡献，查询小于等于 $l_q$ 的有多少满足前两维，是“查询”才添加对应下标的贡献。

因为“条件”本身肯定能满足对应的询问，所以最后记得把自己减掉。
## 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
const ll N=4e5+9;
ll n,LIM;
ll nn,aa[N];
ll ans[N];
struct node
{
	ll ti,l,r,k;//合法左端点 合法右端点 合法长度 
}a[N],b[N];
bool cmp0(node x,node y)
{
	if(x.k!=y.k)return x.k>y.k;
	return x.ti<y.ti;
}
struct BT
{
	ll T[N];
	ll lowbit(ll x)
	{
		return x&(-x);
	}
	void add(ll x,ll k)
	{
		for(int i=x;i<=nn;i+=lowbit(i))
		T[i]+=k;
	}
	ll query(ll x)
	{
		ll ret=0;
		for(int i=x;i>=1;i-=lowbit(i))
		ret+=T[i];
		return ret;
	}
}B;
void cdq(ll l,ll r)
{
	if(l>=r)return;
	ll mid=(l+r)>>1;
	cdq(l,mid);
	cdq(mid+1,r);
	ll i=l,p=l,q=mid+1;
	while(p<=mid&&q<=r)
	{
		if(a[p].r>=a[q].r)
		{
			if(!a[p].ti)B.add(a[p].l,1);
			b[i++]=a[p++];
		}
		else
		{
			if(a[q].ti)ans[a[q].ti]+=B.query(a[q].l);
			b[i++]=a[q++];
		}
	}
	while(p<=mid)
	{
		if(!a[p].ti)B.add(a[p].l,1);
		b[i++]=a[p++];
	}
	while(q<=r)
	{
		if(a[q].ti)ans[a[q].ti]+=B.query(a[q].l);
		b[i++]=a[q++];
	}
	for(int o=l;o<=mid;o++)
	if(!a[o].ti)B.add(a[o].l,-1);
	for(int o=l;o<=r;o++)
	a[o]=b[o];
}
int main()
{
	scanf("%lld",&n);
	ll tot=0;
	for(int i=1;i<=n;i++)
	{
		ll l,r,k;
		scanf("%lld%lld%lld",&l,&r,&k);
		a[i*2-1]=(node){0,l,r,r-l};
		a[i*2]=(node){i,r-k,l+k,k};
		aa[++tot]=l,aa[++tot]=r-k;		
	}
	sort(aa+1,aa+tot+1);
	nn=unique(aa+1,aa+tot+1)-aa-1;
	for(int i=1;i<=2*n;i++)
	a[i].l=lower_bound(aa+1,aa+nn+1,a[i].l)-aa;
	sort(a+1,a+n*2+1,cmp0);
	cdq(1,2*n);
	for(int i=1;i<=n;i++)
	printf("%lld\n",ans[i]-1);//减去自己 
	return 0;
}
```
