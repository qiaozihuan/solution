## 题目分析

看眼特殊性质。$k=0$ 时，存在 $x \in S$ 满足 $x$ 为完全平方数，那么 $\displaystyle \prod_{i\in S} i$ 存在一个质因子的次数大于 $2$，因此 $\displaystyle \mu \left( \prod_{i\in S} i \right) = 0$，答案为 $0$。

这启示我们只有 $\displaystyle \prod_{i\in S} i$ 每个质因子出现次数小于 $2$ 时才会对答案有贡献。记小于 $n$ 的质数个数为 $c$，只有 $2^c-1$ 种情况时会产生贡献的。考虑枚举 $s = \displaystyle \prod_{i\in S} i$，由于 $\mu$ 和 $\varphi$ 都是积性函数，那么贡献就是 $\displaystyle \mu(s) \varphi(s) C(s) = C(s) \prod_{i\in S} \mu(i) \varphi(i)$，其中 $C(s)$ 表示 $s$ 的出现次数。

考虑如何求出 $C(s)$。显然它只与 $s$ 的质因子个数 $w$ 有关。发现它正好等于将 $s$ 的质因子划分成几个集合且不考虑顺序的方案数。由基本的组合知识，可知 $C(s)=B(w)$，其中 $B(x)$ 表示 [贝尔数](https://oi-wiki.org/math/combinatorics/bell/)。可以利用多项式 $\operatorname{exp}$ 在 $O(n\log n)$ 下计算。

考虑计算 $\displaystyle \prod_{i\in S} \mu(i) \varphi(i)$，且我们需使其与 $w$ 有关。不难想到可以跑一个完全背包，若选 $p$ 那么个数加 $1$，权值乘 $-\varphi(p)$；若不选那么均不变。

从生成函数的角度考虑。设 $F_p(x)=1-(p-1)x$，那么背包完的结果就是 $\prod F_p(x)$。可以分治 NTT 解决。因此答案就是 $\sum B(n) [x^n] \prod F_p(x)$。

对于 $k=1$ 的情况，当 $n<2$ 时显然答案为 $0$，否则对于任意的不含质因子 $2$ 的 $s$，都有 $\mu(s)\varphi(s) + \mu(2s)\varphi(2s) = \mu(s)\varphi(s)(1+\mu(2)\varphi(2))=0$，因此只需考虑质因子 $2$ 的贡献，答案为 $-1$。

求贝尔数部分，时间复杂度 $O(n\log n)$。分治 NTT 部分，一次多项式个数为 $O(\frac{n}{\log n})$，时间复杂度也为 $O(n\log n)$。

## AC Code

```cpp
#include<bits/stdc++.h>
using namespace std;
using ll=long long;
//#define int ll
const int N=(1<<20)+5,mod=998244353;
inline ll pr(ll x,ll M=mod){return x+(x<0)*M;}
inline ll rd(ll x,ll M=mod){return x-(x>=M)*M;}
inline ll qpow(ll a,ll b=mod-2,ll M=mod){ll res=1;for(;b;b>>=1,a=a*a%M)if(b&1)res=res*a%M;return res;}
const int B=3,iB=qpow(B);
int p[N],pcnt;
bitset<N> to;
void sieve(int n=1e6)
{
	for(int i=2;i<=n;i++)
	{
		if(!to[i]) p[++pcnt]=i;
		for(int j=1;j<=pcnt&&i*p[j]<=n;j++)
		{
			to[i*p[j]]=1;
			if(!(i%p[j])) break;
		}
	}
}
int rev[N];
void ntt(int *a,int n,int op)
{
	for(int i=1;i<n;i++) if(i<rev[i]) swap(a[i],a[rev[i]]);
	for(int mid=1,len=2;mid<n;mid<<=1,len<<=1)
		for(int i=0,g=qpow(op>0?B:iB,(mod-1)/len);i<n;i+=len)
			for(int j=0,o=1,x,y;j<mid;j++,o=1ll*o*g%mod)
				x=a[i|j],y=1ll*o*a[i|j|mid]%mod,a[i|j]=rd(x+y),a[i|j|mid]=pr(x-y);
	if(op<0)
	{
		int iv=qpow(n);
		for(int i=0;i<n;i++) a[i]=1ll*a[i]*iv%mod;
	}
}
void polydiff(int *a,int *b,int n)
{
	for(int i=1;i<n;i++) b[i-1]=1ll*i*a[i]%mod;
	b[n-1]=0;
}
void polyinte(int *a,int *b,int n)
{
	for(int i=1;i<n;i++) b[i]=1ll*a[i-1]*qpow(i)%mod;
	b[0]=0;
}
void polyinv(int *a,int *b,int n)
{
	static int c[N];
	if(n==1) return b[0]=qpow(a[0]),void();
	polyinv(a,b,(n+1)>>1);
	int sz=1,l=0;
	while(sz<(n<<1)) sz<<=1,l++;
	for(int i=1;i<sz;i++) rev[i]=(rev[i>>1]>>1)|((i&1)<<(l-1));
	for(int i=0;i<n;i++) c[i]=a[i];
	for(int i=n;i<sz;i++) c[i]=0;
	ntt(c,sz,1),ntt(b,sz,1);
	for(int i=0;i<sz;i++) b[i]=1ll*b[i]*(2-1ll*b[i]*c[i]%mod+mod)%mod;
	ntt(b,sz,-1);
	for(int i=n;i<sz;i++) b[i]=0;
	for(int i=0;i<sz;i++) c[i]=0;
}
void polyln(int *a,int *b,int n)
{
	static int c[N],d[N];
	polydiff(a,c,n),polyinv(a,d,n);
	int sz=1,l=0;
	while(sz<(n<<1)) sz<<=1,l++;
	for(int i=1;i<sz;i++) rev[i]=(rev[i>>1]>>1)|((i&1)<<(l-1));
	ntt(c,sz,1),ntt(d,sz,1);
	for(int i=0;i<sz;i++) c[i]=1ll*c[i]*d[i]%mod;
	ntt(c,sz,-1);
	polyinte(c,b,n);
	for(int i=0;i<sz;i++) c[i]=d[i]=0;
}
void polyexp(int *a,int *b,int n)
{
	static int c[N],d[N];
	if(n==1) return b[0]=1,void();
	polyexp(a,b,(n+1)>>1);
	polyln(b,c,n);
	int sz=1,l=0;
	while(sz<(n<<1)) sz<<=1,l++;
	for(int i=1;i<sz;i++) rev[i]=(rev[i>>1]>>1)|((i&1)<<(l-1));
	for(int i=0;i<n;i++) d[i]=a[i];
	for(int i=n;i<sz;i++) d[i]=0;
	ntt(d,sz,1),ntt(b,sz,1),ntt(c,sz,1);
	for(int i=0;i<sz;i++) b[i]=1ll*b[i]*(1+d[i]-c[i]+mod)%mod;
	ntt(b,sz,-1);
	for(int i=0;i<sz;i++) c[i]=d[i]=0;
	for(int i=n;i<sz;i++) b[i]=0;
}
int A[N],F[N],fac[N],ifac[N],inv[N];
void init(int n=1e5)
{
	inv[0]=inv[1]=fac[0]=fac[1]=ifac[0]=ifac[1]=1;
	for(int i=2;i<=n;i++) inv[i]=1ll*(mod-mod/i)*inv[mod%i]%mod,fac[i]=1ll*fac[i-1]*i%mod,ifac[i]=1ll*ifac[i-1]*inv[i]%mod;
	for(int i=1;i<=n;i++) A[i]=ifac[i];
	polyexp(A,F,n+1);
	for(int i=1;i<=n;i++) F[i]=1ll*F[i]*fac[i]%mod;
}
vector<int> f[N];
vector<int> solve(int nl,int nr,const int lim=32)
{
	if(nl==nr) return f[nl];
	int m=(nl+nr)>>1,n=nr-nl+2,sz=1,l=0;
	vector<int> le=solve(nl,m),ri=solve(m+1,nr),res(n);
	static int a[N],b[N],c[N];
	while(sz<n) sz<<=1,l++;
	for(int i=0;i<sz;i++) rev[i]=(rev[i>>1]>>1)|((i&1)<<(l-1));
	for(int i=0;i<=m-nl+1;i++) a[i]=le[i];
	for(int i=m-nl+2;i<sz;i++) a[i]=0;
	for(int i=0;i<=nr-m;i++) b[i]=ri[i];
	for(int i=nr-m+1;i<sz;i++) b[i]=0;
	if(nr-nl<=lim)
	{
		for(int i=0;i<sz;i++) c[i]=0;
		for(int i=0;i<=(m-nl+1);i++)
			for(int j=0;j<=(nr-m);j++)
				c[i+j]=(c[i+j]+1ll*a[i]*b[j])%mod;
		for(int i=0;i<n;i++) res[i]=c[i];
		return res;
	}
	ntt(a,sz,1),ntt(b,sz,1);
	for(int i=0;i<sz;i++) a[i]=1ll*a[i]*b[i]%mod;
	ntt(a,sz,-1);
	for(int i=0;i<n;i++) res[i]=a[i];
	return res;
}
int main()
{
	int n,k,ans=0;
	cin>>n>>k;
	if(k==0) return cout<<0<<"\n",0;
	else if(k==1)
	{
		if(n<2) return cout<<0<<"\n",0;
		return cout<<mod-1<<"\n",0;
	}
	init(),sieve(n);
	for(int i=1;i<=pcnt;i++) f[i].resize(2),f[i][0]=1,f[i][1]=pr(1-p[i]);
	vector<int> res=solve(1,pcnt);
	for(int i=1;i<=pcnt;i++) ans=(ans+1ll*res[i]*F[i])%mod;
	cout<<ans<<"\n";
	return 0;
}
```
