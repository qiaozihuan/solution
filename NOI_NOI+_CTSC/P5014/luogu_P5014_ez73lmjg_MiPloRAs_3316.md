[可能更好的食用体验](/blog/560595/solution-p5014) $|$ 
[题目传送门](/problem/p5014)

---
$\large{\textbf{\textsf{\color{RoyalBlue}{Analysis 思路}}}}$

由于蒟蒻电脑的问题，看不到题面的图，所以只能结合众大佬的题解盲猜一波。~~（居然猜对了 awa）~~

原图比较难理解，所以我就把三角图向左推，变成了下面的样子。

![](https://cdn.luogu.com.cn/upload/image_hosting/88gfocjh.png)

对于每一个点，我们可以非常轻松地算出它的位置 $(n,m)$。

观察一下，就发现这张图和[**卡特兰数**](https://oi-wiki.org/math/combinatorics/catalan/)的经典问题很像，只是每个格子中间多了一条对角线。因此，我们不妨设走 $i$ 条对角线，也就是少走 $i$ 条横线和 $i$ 条竖线。

那么，实际上要只走横线、竖线到达 $(n-i,m-i)$。

设 $n_0=n-i$，$m_0=m-i$。

这显然是运用卡特兰数的推导，得到有 $\dbinom{n_0+m_0}{n_0}-\dbinom{n_0+m_0}{n_0-1}$ 种走法。

别忘了还有走对角线的情况，使用插板法，得到有 $\dbinom{n_0+m_0+i}{i}$ 种排列方式。

最后，由**乘法原理**得到：
$$ANS=\sum\limits_{i=0}^m\binom{n_0+m_0+i}{i}\cdot \left[ \binom{n_0+m_0}{n_0}-\binom{n_0+m_0}{i} \right]$$

PS：虽然组合数有多种求法，但在本题只能使用**逆元**。~~（于是蒟蒻被迫自学）~~

---
$\large{\textbf{\textsf{\color{RoyalBlue}{Code 代码}}}}$

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
const int MOD=998244353;
const int maxn=2e6+10;
ll T,x,tot,n,m;
ll fac[maxn],inv[maxn];
ll qpow(ll x,ll q)
{
	ll ans=1;
	while(q)
	{
		if(q&1) ans=ans*x%MOD;
		x=x*x%MOD,x%=MOD;
		q>>=1;
	}
	return ans;
}//快速幂
void init(ll len)
{
    fac[0]=1;
    for(int i=1; i<=len; i++)
    	fac[i]=fac[i-1]*i%MOD;
    inv[len]=qpow(fac[len],MOD-2);
    for(int i=len;i;i--){
      inv[i-1]=inv[i]*(i)%MOD;
    }
}//逆元
ll C(ll n,ll m)
{
	return fac[n]*inv[m]%MOD*inv[n-m]%MOD;
}//带入逆元求组合数
ll f(ll n, ll m)
{
	ll ans=C(n,m)%MOD-C(n,m+1)%MOD;
	ans+=MOD;
	ans%=MOD;
	return ans;
}//只是为了简化计算
int main()
{
	init(2e6);
	for(cin>>T;T;T--)
	{
		scanf("%lld",&x);
		long long tmp=sqrt(2*x);
		if(x<=tmp*(tmp+1)/2) n=tmp;
		else n=++tmp;
		m=x-tmp*(tmp-1)/2;
		n--,m--;//记得要分别 -1
		tot=0;
		for(int i=0; i<=m; i++)
		{
			ll n0=n-i,m0=m-i;
			ll tmp=f(n0+m0,n0)%MOD*C(m+n-i,i)%MOD;
			tot+=tmp%MOD;
			tot%=MOD;
		}
		printf("%lld\n",tot);
	}
	return 0;
}
```
