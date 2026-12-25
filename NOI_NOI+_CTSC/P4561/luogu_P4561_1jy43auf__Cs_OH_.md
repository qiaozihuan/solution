题目很良心地告诉你去计算每次成功的概率。

之后默认 $O(m)$ 预处理过阶乘及其逆元。

发现如果每一项都不同，概率就是 $\frac{1}{n!}$，而如果同一个数 $i$ 出现了 $cnt_i$ 次，那么合法的情况就乘上 $cnt_i!$，所以最终的概率就是 $\frac{\prod cnt_i!}{n!}$，答案是它的倒数。

接下来看如何分配，直觉告诉我应该使它们最后均匀分配。简单证明发现正确。所以方案就是每次寻找一个最小的出现次数，放一个进去。

这样复杂度太劣，考虑优化。二分最终出现次数的最小值，处理开始出现次数就比这个值多的答案和最小值贡献的答案，随便预处理一下，可以做到 $O(n+\log m)$，而改成二分元素，就可以 $O(n)$，可惜最后还是被快速幂加上 $\log m$。

差不多了，代码：
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
const ll mod=998244353;
ll t,n,m,l,r,tt,cnt[200005],amo[200005],f[200005],s[200005];
ll jc[11000005],jcni[11000005],le,ri;
ll qpow(ll x,ll y)
{
	ll res=1;
	while(y)
	{
		if(y&1) res=res*x%mod;
		x=x*x%mod;
		y>>=1;
	}
	return res;
}
void solve()
{
	unordered_map<ll,ll> ss;
	scanf("%lld%lld%lld%lld",&n,&m,&l,&r);
	for(int i=0;i<=n+3;i++) cnt[i]=0,f[i]=0,s[i]=0,amo[i]=0;
	cnt[0]=r-l+1;
	ll outres=1;
	for(int i=1;i<=n;i++)
	{
		scanf("%lld",&tt);
		if(tt<l||tt>r) outres=outres*jc[ss[tt]]%mod;
		else cnt[ss[tt]]--;
		ss[tt]++;
		if(tt<l||tt>r) outres=outres*jcni[ss[tt]]%mod;
		else cnt[ss[tt]]++;
	}
	amo[0]=cnt[0]; 
	for(ll i=1;i<=n;i++)
	{
		s[i]=s[i-1]+cnt[i]*i;
		amo[i]=cnt[i];
		cnt[i]+=cnt[i-1];
	}
	f[n+3]=1,f[n+2]=1,f[n+1]=1;
	for(int i=n;i>=0;i--) f[i]=f[i+1]*qpow(jcni[i],amo[i])%mod;
	le=0,ri=n;
	while(le<ri)
	{
		ll mid=(le+ri+1)/2;
		if(cnt[mid]*mid-s[mid]<=m) le=mid;
		else ri=mid-1;
	}
	ll rem=m-cnt[le]*le+s[le],k=cnt[le];
	le+=rem/k,rem%=k;
	ll ans=0;
	if(le<=n) ans=f[le+1]*qpow(jcni[le+1],rem)%mod*qpow(jcni[le],k-rem)%mod;
	else ans=qpow(jcni[le+1],rem)%mod*qpow(jcni[le],k-rem)%mod;
	printf("%lld\n",jc[n+m]*ans%mod*outres%mod);
}
int main()
{
	jc[0]=1,jcni[0]=1;
	for(ll i=1;i<=11000000;i++) jc[i]=jc[i-1]*i%mod;
	jcni[11000000]=qpow(jc[11000000],mod-2);
	for(ll i=10999999;i>=1;i--) jcni[i]=jcni[i+1]*(i+1)%mod;
	scanf("%lld",&t);
	while(t--) solve();
	return 0;
}
```
