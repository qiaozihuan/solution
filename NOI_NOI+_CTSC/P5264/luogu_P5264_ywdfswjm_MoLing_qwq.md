令 $f(x)=\sin(a(x))$，$g(x)=\cos(a(x))$。记 $a_i$ 为 $a$ 的 $x^i$ 项的系数，其它同理。

求导：

- $f'(x)=\sin'(a(x))a'(x)=\cos(a(x))a'(x)=g(x)a'(x)$；
- $g'(x)=\cos'(a(x))a'(x)=-\sin(a(x))a'(x)=-f(x)a'(x)$。

提取 $n$ 次项系数，有：

- $(n+1)f_{n+1}=f'_n=\sum_{i+j=n}g_ia'_j=\sum_{i+j=n}g_i(j+1)a_{j+1}$；
- $(n+1)g_{n+1}=g'_n=-\sum_{i+j=n}f_ia'_j=-\sum_{i+j=n}f_i(j+1)a_{j+1}$。

需要初值 $f_0,g_0$。由 $a_0=0$，代入 $x=0$ 得：

- $f_0=f(0)=\sin(a(0))=\sin(a_0)=\sin(0)=0$；
- $g_0=g(0)=\cos(a(0))=\cos(a_0)=\cos(0)=1$。

DP 计算 $f_i,g_i$，时间复杂度 $O(n^2)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define N 100004
#define ll long long
#define mod 998244353
ll qpow(ll a,ll b,ll p){
    ll r=1;
    while(b)(b&1)&&(r=r*a%p),a=a*a%p,b>>=1;
    return r;
}
#define inv(x) (qpow(x,mod-2,mod))
int n,op;ll a[N],f[N],g[N];
ll fac[N],ifac[N],iv[N];
int main(){
    scanf("%d%d",&n,&op);
    fac[0]=1;
    for(int i=1;i<=n;++i)fac[i]=fac[i-1]*i%mod;
    ifac[n]=inv(fac[n]);
    for(int i=n;i>=1;--i)ifac[i-1]=ifac[i]*i%mod;
    for(int i=1;i<=n;++i)iv[i]=ifac[i]*fac[i-1]%mod;
    for(int i=0;i<n;++i)scanf("%lld",&a[i]);
    for(int i=0;i<n-1;++i)a[i]=a[i+1]*(i+1)%mod;
    f[0]=0,g[0]=1;
    for(int i=1;i<n;++i){
        for(int l=0,r=i-1;r>=0;++l,--r){
            f[i]=(f[i]+g[l]*a[r])%mod;
            g[i]=(g[i]-f[l]*a[r])%mod;
        }
        f[i]=f[i]*iv[i]%mod;
        g[i]=(g[i]+mod)*iv[i]%mod;
    }
    for(int i=0;i<n;++i)printf("%lld%c",op==0?f[i]:g[i],i==n-1?'\n':' ');
    return 0;
}
```

不足以通过，考虑优化 DP，分治 FFT 即可。时间复杂度 $O(n\log^2 n)$。

假设当前处理到区间 $[l,r]$。取中点 $m$，先计算 $[l,m]$；再计算 $f_{l\sim m},g_{l\sim m}$ 对 $f_{m+1\sim r},g_{m+1\sim r}$ 的贡献，这是一个卷积；最后计算 $[m+1,r]$。更详细的解释可以参见分治 FFT 的模板题的题解。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define N 800004
#define ll long long
#define mod 998244353
ll qpow(ll a,ll b,ll p){
    ll r=1;
    while(b)(b&1)&&(r=r*a%p),a=a*a%p,b>>=1;
    return r;
}
#define inv(x) (qpow(x,mod-2,mod))
const ll inv3=inv(3);
namespace polynomial{
    int rev[N];
	void fft(ll* x,int n,int type){
		for(int i=1;i<(1<<n);++i)rev[i]=(rev[i>>1]>>1)|((i&1)<<(n-1));
		for(int i=0;i<(1<<n);++i)if(i<rev[i])swap(x[i],x[rev[i]]);
		static ll wn,w0,a,b,w[N];
		for(int i=1;i<(1<<n);i<<=1){
			wn=qpow(type==1?3:inv3,(mod-1)/(i<<1),mod);
            w[0]=1;
            for(int k=1;k<i;++k)w[k]=w[k-1]*wn%mod;
			for(int j=0;j<(1<<n);j+=(i<<1)){
				for(int k=0;k<i;++k){
					a=x[j+k],b=w[k]*x[i+j+k]%mod;
					x[j+k]=a+b;
					if(x[j+k]>=mod)x[j+k]-=mod;
					x[i+j+k]=a-b+mod;
					if(x[i+j+k]>=mod)x[i+j+k]-=mod;
				}
			}
		}
		if(type==-1){
			static ll m;
			m=qpow(1<<n,mod-2,mod);
		    for(int i=0;i<(1<<n);++i)x[i]=x[i]*m%mod;
		}
	}
}
using polynomial::fft;
int n,op;ll a[N],f[N],g[N];
ll fac[N],ifac[N],iv[N];
void solve(int l,int r){
    if(l==r){
        if(l)f[l]=f[l]*iv[l]%mod,g[l]=g[l]*iv[l]%mod;
        return;
    }
    int mid=(l+r)>>1;
    solve(l,mid);
    static ll fp[N],gp[N],ap[N],lim,pw;
    lim=1,pw=0;
    while(lim<(mid-l+r-l+1))lim<<=1,++pw;
    for(int i=0;i<=mid-l;++i)fp[i]=f[i+l],gp[i]=g[i+l];
    for(int i=mid-l+1;i<lim;++i)fp[i]=gp[i]=0;
    for(int i=0;i<r-l;++i)ap[i]=a[i];
    for(int i=r-l;i<lim;++i)ap[i]=0;
    fft(fp,pw,1),fft(gp,pw,1),fft(ap,pw,1);
    for(int i=0;i<lim;++i)fp[i]=fp[i]*ap[i]%mod,gp[i]=gp[i]*ap[i]%mod;
    fft(fp,pw,-1),fft(gp,pw,-1);
    for(int i=mid+1;i<=r;++i){
        if((f[i]+=gp[i-l-1])>=mod)f[i]-=mod;
        if((g[i]-=fp[i-l-1])<0)g[i]+=mod;
    }
    solve(mid+1,r);
}
int main(){
    scanf("%d%d",&n,&op);
    fac[0]=1;
    for(int i=1;i<=n;++i)fac[i]=fac[i-1]*i%mod;
    ifac[n]=inv(fac[n]);
    for(int i=n;i>=1;--i)ifac[i-1]=ifac[i]*i%mod;
    for(int i=1;i<=n;++i)iv[i]=ifac[i]*fac[i-1]%mod;
    for(int i=0;i<n;++i)scanf("%lld",&a[i]);
    for(int i=0;i<n-1;++i)a[i]=a[i+1]*(i+1)%mod;
    f[0]=0,g[0]=1;
    solve(0,n-1);
    for(int i=0;i<n;++i)printf("%lld%c",op==0?f[i]:g[i],i==n-1?'\n':' ');
    return 0;
}
```

递推，对称而优雅。
