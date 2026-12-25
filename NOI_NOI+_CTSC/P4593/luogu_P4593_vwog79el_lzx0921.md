[题目](https://www.luogu.com.cn/problem/P4593)

~~阅读理解题~~。

首先题目是在 $\{x \mid 1\le x\le n\}\cap \{a_i\mid 1\le i\le n \}$ 这个集合进行操作，也就是每个 $a_i$ 都可以看成一个分界点。

接下来看，“需要杀死所有怪物所需的“亵渎”的张数 $k$”，通过手模样例可以发现 $k$ 指的是开始到结束一共使用的“亵渎”张数~~不会只有我没看出来吧~~。

而 $m$ 个 $a_i$ 分成了 $m+1$ 段，每段只要一张“亵渎”即可，所以有 $k=m+1$。

~~然后简单了~~考虑统计答案，先对 $a$ 排序（记 $a_0=0$）。

$i$ 从 $0$ 到 $m$，每个 $a_i$ 作为分界点释放一次“亵渎”，此时怪物血量在 $[i,n-a_i]$，减掉没有出现的血量即可。

$$
ans=\sum_{i=0}^{m}(\sum_{j=1}^{n-a_i}j^k-\sum_{j=i+1}^{m}(a_j-a_i)^k)
$$

这是 $O(NM\log V)$（$V$ 值域）的，显然会 TLE，对于 $\sum_{j=1}^{n-a_i}j^k$，可以拉格朗日插值优化一下，最后时间复杂度可以做到 $O(M^3\log V)$。

最后注意一下取模问题即可。

:::success[code]
```cpp
#include<bits/stdc++.h>
using namespace std;
using ll = long long;
using i128 = __int128; 
#define rep(i,l,r) for(int i=(l);i<=(r);++i)
#define per(i,r,l) for(int i=(r);i>=(l);--i)

const int N=55,mod=(int)1e9+7;
ll n,m;
ll pom(ll a,ll b){ll res=1;a%=mod;  for(;b;b>>=1,a=a*a%mod)if(b&1)res=res*a%mod;return res;}
ll a[N],y[N],suf[N],fac[N],inv[N];
void solve(){
	cin>>n>>m;
	rep(i,1,m)cin>>a[i];
	if(n==m)return cout<<0<<'\n',void();
	sort(a+1,a+1+m);
	a[0]=0;
	int k=m+1;
	ll ans=0;
	rep(i,1,k+2) y[i]=(y[i-1]+pom(i,k))%mod; 
	auto calc=[&k](ll s)->ll{
		if(s<=k+2)return y[s];
		ll res=0,pr=1;
		suf[k+3]=1,s%=mod;
		per(i,k+2,1) suf[i]=suf[i+1]*(s+mod-i)%mod;
		rep(i,1,k+2) res=(res+y[i]*pr%mod*suf[i+1]%mod*inv[i-1]%mod*inv[k+2-i]%mod*((k+2-i)&1?mod-1:1)%mod)%mod,pr=pr*(s+mod-i)%mod;
		return res;
	};
	rep(i,0,m){
		ans=(ans+calc(n-a[i]))%mod;
		rep(j,i+1,m) ans=(ans+mod-pom(a[j]-a[i],k))%mod;
	}
	cout<<ans<<'\n';
}
int main(){
	fac[0]=1;
	rep(i,1,N-1)fac[i]=fac[i-1]*i%mod;
	inv[N-1]=pom(fac[N-1],mod-2);
	per(i,N-2,0)inv[i]=inv[i+1]*(i+1)%mod;
	 
	cin.tie(0)->ios::sync_with_stdio(false);
	
	int T=1;cin>>T; 
	while(T--) solve();
}
```
:::
