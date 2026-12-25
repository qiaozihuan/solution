[**题目传送门**](https://www.luogu.com.cn/problem/P5223)

多项式做法。

~~喜提最劣解！！！~~

## 题目分析

下文中所有题目中的下标都减 $1$。

考虑每一列的生成函数：

$$F_m(x)=\sum_{i=0}^{m}f_{m,i}x^i$$

考虑先从前一行转移过来。即令 $g_{i,j}=f_{i-1,j-1}+f_{i-1,j}$。此时有

$$G_m=F_{m-1}*(x+1)$$

再考虑从本行转移。此时有 $f_{i,j}=f_{i,j-1}+g_{i,j}$。相当于对 $G_m$ 做了一个前缀和。

令 $A_m(x)=\sum_{i=0}^{m-1}x^i$。则可得 $F_m=F_{m-1}*(x+1)*A_m \bmod x^m$

考虑如何计算。注意到当 $m>k$ 的时候我们事实上只需用到前 $k$ 项。于是此时的式子就可以写成 $F_m=F_{m-1}*(x+1)*A_k \bmod x^k$ 。这部分可以用多项式快速幂解决。

当 $m\le k$ 的时候，我们直接暴力计算，把所有 $(x+1)*A_m$ 卷起来即可。

前 $k$ 个多项式卷积时间复杂度 $O(k^2\log k)$，多项式快速幂由于蒟蒻比较懒所以写了 $O(k\log k\log n)$。总时间复杂度 $O(k^2 \log k + k \log k \log n)$

## AC Code

```cpp
#include<bits/stdc++.h>
//#include<bits/extc++.h>
using namespace std;
using ll=long long;
using ld=long double;
//#define int ll
using pii=pair<int,int>;
//bool Mst;
const int N=(1<<20)+5,mod=998244353;
inline int qpow(int a,int b,int mod){int res=1;while(b){if(b&1)res=1ll*res*a%mod;b>>=1,a=1ll*a*a%mod;}return res;}
const int B=3,iB=qpow(B,mod-2,mod);
int rev[N];
inline int rd(int x){return x>=mod?x-mod:x;}
inline int pr(int x){return x<0?x+mod:x;}
void ntt(int *a,int n,int op)
{
	for(int i=0;i<n;i++) if(i<rev[i]) swap(a[i],a[rev[i]]);
	for(int mid=1,len=2;mid<n;mid<<=1,len<<=1)
		for(int i=0,g=qpow(op>0?B:iB,(mod-1)/len,mod);i<n;i+=len)
			for(int j=0,x,y,o=1;j<mid;j++,o=1ll*o*g%mod)
				x=a[i+j],y=1ll*o*a[i+j+mid]%mod,a[i+j]=rd(x+y),a[i+j+mid]=pr(x-y);
	if(op<0)
	{
		int iv=qpow(n,mod-2,mod);
		for(int i=0;i<n;i++) a[i]=1ll*a[i]*iv%mod;
	}
}
ll n,k;int a[N],f[N],g[N],sz=1,l,ans;
void power(ll n)
{
	if(n==0){f[0]=1;return;}
	power(n>>1);
	ntt(f,sz,1);for(int i=0;i<sz;i++)f[i]=1ll*f[i]*f[i]%mod;
	ntt(f,sz,-1);for(int i=k;i<sz;i++)f[i]=0;
	if(n&1)
	{
		ntt(f,sz,1);for(int i=0;i<sz;i++)f[i]=1ll*f[i]*a[i]%mod;
		ntt(f,sz,-1);for(int i=k;i<sz;i++)f[i]=0;
	}
}
//bool Med;
signed main()
{
//	cerr<<"Memory Size: "<<abs((&Med)-(&Mst))/1024.0/1024<<" MB\n";
//	ios::sync_with_stdio(0);cin.tie(0),cout.tie(0);
	cin>>n>>k;
	while(sz<(k<<1)) sz<<=1,l++;
	for(int i=1;i<sz;i++) rev[i]=(rev[i>>1]>>1)|((i&1)<<(l-1));
	g[0]=1;a[0]=1;
	for(int i=1;i<=min(n,k);i++)
	{
		a[i]=2;
		ntt(a,sz,1),ntt(g,sz,1);for(int j=0;j<sz;j++)g[j]=1ll*g[j]*a[j]%mod;
		ntt(a,sz,-1),ntt(g,sz,-1);for(int j=i;j<sz;j++)g[j]=0; 
	}
	ntt(a,sz,1);
	power(max(n-k,0ll));
	ntt(f,sz,1),ntt(g,sz,1);
	for(int i=0;i<sz;i++)  f[i]=1ll*f[i]*g[i]%mod;
	ntt(f,sz,-1);
	for(int i=0;i<k;i++) ans=(ans+f[i])%mod;
	cout<<ans<<"\n";
	return 0;
}
```
