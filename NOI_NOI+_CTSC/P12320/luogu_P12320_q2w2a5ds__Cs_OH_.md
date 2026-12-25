可以和板子反射容斥（虽然没有）成双倍经验了。

你首先分析了题目生成了什么。显然有 $a_{i+1}\le a_i+1$ 和 $\forall i>1,a_i\ge 1$，以及 $a_1=0$。然后你惊奇地发现，其他没了！

你注意到有个显然的 DP：设 $f_{i,j}$ 代表前 $i$ 个，第 $i$ 个深度为 $j$ 的方案数。列出来转移长这样： $f_{i,j}=\sum\limits_{k=j-1}^n f_{i-1,j}$，也就是 $f_{i,j}=f_{i,j+1}+f_{i-1,j-1}$。

于是你发现似乎在什么地方见到过这种东西，发现是[这道](https://www.luogu.com.cn/problem/P3266)。

当然这题比那一题简单得多，就是没有上界的限制。你把这个 $j$ 反过来（我没反过来差点绕晕进去），发现就是裸的反射容斥。使用你炉火纯青的反射容斥技巧就轻松切掉了这题。

最后你突然意识到：你来做这题干嘛。

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const ll mod=1e9+7;
ll n,ans=1,a[1000005],lst,dis;
ll jc[1200005],jcni[1200005];
ll qpow(ll x,ll y)
{
	ll ret=1;
	while(y)
	{
		if(y&1) ret=ret*x%mod;
		x=x*x%mod;
		y>>=1;
	}
	return ret;
}
ll c(ll x,ll y)
{
	if(x<0||y<0||y>x) return 0ll;
	return jc[x]*jcni[y]%mod*jcni[x-y]%mod;
}
ll cac(ll len,ll st,ll ed)
{
	ed-=len;
	if(ed>st) return 0;
	return (c(len+st-ed,len)-c(len+st-ed,-ed)+mod)%mod;
}
int main()
{
	jc[0]=1,jcni[0]=1;
	for(ll i=1;i<=1200000;i++) jc[i]=jc[i-1]*i%mod;
	jcni[1200000]=qpow(jc[1200000],mod-2);
	for(ll i=1199999;i>=1;i--) jcni[i]=jcni[i+1]*(i+1)%mod;
	scanf("%lld",&n);
	a[0]=-1;
	for(int i=1;i<=n;i++)
	{
		scanf("%lld",&a[i]);
		if(i==1)
		{
			if(a[i]!=-1&&a[i]!=0){printf("0\n");return 0;}
			a[i]=0,lst=1,dis=0;
			continue;
		}
		dis++;
		if(a[i]!=-1)
		{
			ans=ans*cac(dis-1,a[lst]+1,a[i])%mod;
			lst=i,dis=0;
		}
	}
	dis++; 
	ans=ans*cac(dis-1,a[lst]+1,1)%mod;
	printf("%lld\n",ans);
	return 0;
}
```
