期望 DP。

令 $p=\dfrac{a}{b}$ 为每回合撤场概率。设 $dp_i$ 表示当前在场店铺已品尝 $i$ 个时，达到目标的期望回合数。根据 $dp_i$ 的定义，考虑经历一个时刻，有：

$$
dp_i=\frac{i}{n}(\sum_{j=0}^i (1-p)^jp^{i-j}\binom{i}{j}dp_j)+(1-\frac{i}{n})(\sum_{j=0}^{i+1} (1-p)^jp^{i+1-j}\binom{i+1}{j}dp_j)+1
$$

为什么是这样？当已品尝 $i$ 个店铺时，下一个时刻品尝到已品尝店铺的概率是 $\dfrac{i}{n}$。此时已品尝店铺数仍为 $i$，考虑枚举撤场店铺数 $i-j$。每个店铺独立地以 $p$ 的概率撤场，选择撤场的店铺组合有 $\binom{i}{j}$ 种，每个将撤场店铺确实撤场的概率为 $p$，将不撤场店铺确实不撤场的概率为 $1-p$，故总概率为 $(1-p)^jp^{i-j}\binom{i}{j}$，这时接下来的期望步数为 $dp_j$。

下一个时刻品尝到未品尝店铺，可以同理计算。由期望的线性性，只需求出每种情况的概率乘以接下来的期望步数，求和，再加上当前的 $1$ 个回合，就是 $dp_i$ 所计算的期望。

这个式子对 $i=0,1,\dots,n-2$ 适用。对于 $i=n-1$：

> 阿绫知道**所有撤场事件会在相邻两个时刻间发生**。

此时，若品尝到唯一的未品尝店铺，那么已经达到目标，所以对于 $dp_{n-1}$，后一个求和式 $(\sum_{j=0}^{i+1} (1-p)^jp^{i+1-j}\binom{i+1}{j}dp_j)$ 应当换成 $dp_n$。

对于 $i=n$，由定义 $dp_n=0$。

这样我们写出了关于 $dp_i$ 的 $n$ 个式子，第 $i$ 个式子与 $dp_0\sim dp_i$ 有关。整理即可得到 $dp_i$ 关于 $dp_0\sim dp_{i-1}$ 的递推式，于是可以从 $dp_0$ 开始一路递推到 $dp_n$ 了，时间复杂度 $O(n^2)$。

然而现在我们知道 $dp_n=0$，要求 $dp_0$。

**解方程**。设 $dp_0=x$，如上递推可以将所有 $dp_i$ 用关于 $x$ 的一次函数表示，最后知道 $dp_n=0$，解一元一次方程即可。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define N 3004
#define mod 998244353
#define ll long long
ll qpow(ll a,ll b){
    ll r=1;
    while(b)(b&1)&&(r=r*a%mod),a=a*a%mod,b>>=1;
    return r;
}
#define inv(x) qpow(x,mod-2)
int n;ll a,b,p,f[N],g[N],C[N][N],x[N],y[N];
int main(){
    scanf("%d%lld%lld",&n,&a,&b);p=a*inv(b)%mod;
    C[0][0]=1;
    for(int i=1;i<=n;++i){
        C[i][0]=C[i][i]=1;
        for(int j=1;j<i;++j)if((C[i][j]=C[i-1][j-1]+C[i-1][j])>=mod)C[i][j]-=mod;
    }
    x[0]=y[0]=1;
    for(int i=1;i<=n;++i)x[i]=x[i-1]*p%mod,y[i]=y[i-1]*(1-p+mod)%mod;
    f[0]=1,g[0]=0;
    for(int i=1;i<=n;++i){
        f[i]=f[i-1],g[i]=g[i-1];
		ll t=(i-1)*inv(n)%mod;
		if(i<n){
			for(int j=0;j<i;++j){
				f[i]=(f[i]-f[j]*x[i-j]%mod*y[j]%mod*C[i][j]%mod*(1-t)%mod+mod)%mod;
				g[i]=(g[i]-g[j]*x[i-j]%mod*y[j]%mod*C[i][j]%mod*(1-t)%mod+mod)%mod;
			}
		}
		for(int j=0;j<i;++j){
            f[i]=(f[i]-f[j]*x[i-1-j]%mod*y[j]%mod*C[i-1][j]%mod*t%mod+mod)%mod;
            g[i]=(g[i]-g[j]*x[i-1-j]%mod*y[j]%mod*C[i-1][j]%mod*t%mod+mod)%mod;
        }
        g[i]=(g[i]-1+mod)%mod;
        if(i<n)f[i]=f[i]*inv(y[i]*(1-t+mod)%mod)%mod,g[i]=g[i]*inv(y[i]*(1-t+mod)%mod)%mod;
		else f[i]=f[i]*inv((1-t+mod)%mod)%mod,g[i]=g[i]*inv((1-t+mod)%mod)%mod;
    }
    printf("%lld\n",(mod-g[n])*inv(f[n])%mod);
    return 0;
}
```

---

书接上回。我们可以做得更优。请看[加强版](https://www.luogu.com.cn/problem/U670089)。

先把关系式写出来：

$$
dp_{i-1}=\frac{i-1}{n}(\sum_{j=0}^{i-1} (1-p)^jp^{i-1-j}\binom{i-1}{j}dp_j)+(1-\frac{i-1}{n})(\sum_{j=0}^{i} (1-p)^jp^{i-j}\binom{i}{j}dp_j)+1
$$

以上式子对 $i=1,2,\dots,n-1$ 适用。

移项，将 $dp_i$ 置于一边：

$$
(1-p)^i(1-\frac{i-1}{n})dp_i=dp_{i-1}
-\frac{i-1}{n}(\sum_{j=0}^{i-1} (1-p)^jp^{i-1-j}\binom{i-1}{j}dp_j)
-(1-\frac{i-1}{n})(\sum_{j=0}^{i-1} (1-p)^jp^{i-j}\binom{i}{j}dp_j)
-1
$$

有经验的选手，容易发现这个递推式可以使用**分治 FFT** 优化。

具体地，考虑分治求出 $[1,n)$ 的 DP 值。假设当前递归到区间 $[l,r)$，取中点 $m$，先递归 $[l,m)$，然后计算 $[l,m)$ 的 DP 值对 $[m,r)$ 的贡献，再递归 $[m,r)$。这样，所有贡献都被正确计算了。

问题化为，计算 $[l,m)$ 的 DP 值对 $[m,r)$ 的贡献。

以上 DP 递推式的两个求和号是类似的。以前一个求和号举例：

$$
(1-p)^i(1-\frac{i-1}{n})dp_i\gets 
-\frac{i-1}{n}(\sum_{j} (1-p)^jp^{i-1-j}\binom{i-1}{j}dp_j)
$$

仅关于 $i$ 的系数以及一些零散项，可以最后单独处理。只考虑求和号的值，展开组合数：

$$
\sum_{j} (1-p)^jp^{i-1-j}\frac{(i-1)!}{j!(i-1-j)!}dp_j
$$

提出仅与 $i$ 有关的 $p^{i-1}(i-1)!$。

$$
\sum_{j} (1-p)^jp^{-j}\frac{1}{j!(i-1-j)!}dp_j
$$

这个式子是关于 $i,j$ 的差卷积。根据算贡献的思想，我们需要在 $j\in[l,m)$ 的范围下，对 $i\in[m,r)$ 求出求和号的值。这可以通过 FFT 在 $O((r-l)\log(r-l))$ 的时间复杂度内完成。

具体地，定义 $A(x)=\sum_{j=l}^{m-1} (1-p)^jp^{-j}(j!)^{-1}dp_jx^{j-l}$，$B(x)=\sum_{i=0}^{r-l}\frac{x^i}{i!}$。可以验证，$A(x)B(x)$ 的 $x^{i-l-1}$（$i\in[m,r)$）次系数，就是 $dp_i$ 收到的贡献。更多细节详见代码。

通过分治可以算出 $dp_0\sim dp_{n-1}$，最后一项单独递推算出 $dp_n$（前面算的都是 $dp_i$ 关于 $dp_0$ 的一次函数表达式）。然后依旧解方程算出 $dp_0$。

由主定理，这个算法的时间复杂度为

$$
T(n)=2T(\frac{n}{2})+O(n\log n)=O(n\log^2 n)
$$

这里需要注意，前面分治 FFT 的做法**可能**需要用到 $p$ 的逆元，如果 $p=0$ 就会寄。因此特殊性质 A（$p=0$）需要单独处理。

$p=0$ 时仍然可以 DP。设 $dp_i$ 表示当前在场店铺已品尝 $i$ 个时，达到目标的期望回合数。没有了撤场，每次转移只可能从 $i$ 转移到 $i$ 或 $i+1$，转移到 $i+1$ 的概率为 $1-\frac{i}{n}$。那么

$$
dp_i=\frac{i}{n}dp_i+(1-\frac{i}{n})dp_{i+1}+1
$$

发现 $dp_i=dp_{i+1}+\frac{n}{n-i}$，那么由 $dp_n=0$，

$$
dp_0=\sum_{i=0}^{n-1}\frac{n}{n-i}=\sum_{i=1}^n\frac{n}{i}
$$

直接计算即可。

::::info[Code]

```cpp
#include<bits/stdc++.h>
using namespace std;
#define N 800004
#define mod 998244353
#define ll long long
ll qpow(ll a,ll b){
    ll r=1;
    while(b)(b&1)&&(r=r*a%mod),a=a*a%mod,b>>=1;
    return r;
}
#define inv(x) qpow(x,mod-2)
const ll inv3=inv(3);
namespace polynomial{
    int rev[N];
	void fft(ll* x,int n,int type){
		for(int i=1;i<(1<<n);++i)rev[i]=(rev[i>>1]>>1)|((i&1)<<(n-1));
		for(int i=0;i<(1<<n);++i)if(i<rev[i])swap(x[i],x[rev[i]]);
		static ll wn,w0,a,b,w[N];
		for(int i=1;i<(1<<n);i<<=1){
			wn=qpow(type==1?3:inv3,(mod-1)/(i<<1));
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
			m=qpow(1<<n,mod-2);
		    for(int i=0;i<(1<<n);++i)x[i]=x[i]*m%mod;
		}
	}
}
using polynomial::fft;
ll fac[N],ifac[N];
void initfac(int n){
	fac[0]=1;
	for(int i=1;i<=n;++i)fac[i]=fac[i-1]*i%mod;
	ifac[n]=inv(fac[n]);
	for(int i=n;i>=1;--i)ifac[i-1]=ifac[i]*i%mod;
}
inline ll C(int n,int m){
	if(m<0||m>n)return 0;
	return fac[n]*ifac[m]%mod*ifac[n-m]%mod;
}
int n;ll in,a,b,p,f[N],g[N],x[N],y[N],ix[N],iy[N];
void solve(int l,int r){
	if(l==r-1){
		if(l==0){f[0]=1,g[0]=0;return;}
		if((f[l]+=f[l-1])>=mod)f[l]-=mod;
		if((g[l]+=g[l-1])>=mod)g[l]-=mod;
		if((--g[l])<0)g[l]+=mod;
		ll t=iy[l]*n%mod*inv(n-l+1)%mod;
		f[l]=f[l]*t%mod,g[l]=g[l]*t%mod;
		return;
	}
	int mid=(l+r)>>1;
	solve(l,mid);
	static ll a[N],b[N];
	int lim=1,pw=0;
	while(lim<r-l+mid-l)lim<<=1,++pw;
	for(int i=0;i<r-l;++i)b[i]=ifac[i];
	for(int i=r-l;i<lim;++i)b[i]=0;
	fft(b,pw,1);
	
	for(int i=l;i<mid;++i)a[i-l]=ix[i]*y[i]%mod*ifac[i]%mod*f[i]%mod;
	for(int i=mid-l;i<lim;++i)a[i]=0;
	fft(a,pw,1);
	for(int i=0;i<lim;++i)a[i]=a[i]*b[i]%mod;
	fft(a,pw,-1);
	for(int i=mid;i<r;++i)f[i]=(f[i]-(i-1)*x[i-1]%mod*fac[i-1]%mod*in%mod*a[i-1-l]%mod+mod)%mod;
	for(int i=mid;i<r;++i)f[i]=(f[i]-(n-i+1)*x[i]%mod*fac[i]%mod*in%mod*a[i-l]%mod+mod)%mod;
	
	for(int i=l;i<mid;++i)a[i-l]=ix[i]*y[i]%mod*ifac[i]%mod*g[i]%mod;
	for(int i=mid-l;i<lim;++i)a[i]=0;
	fft(a,pw,1);
	for(int i=0;i<lim;++i)a[i]=a[i]*b[i]%mod;
	fft(a,pw,-1);
	for(int i=mid;i<r;++i)g[i]=(g[i]-(i-1)*x[i-1]%mod*fac[i-1]%mod*in%mod*a[i-1-l]%mod+mod)%mod;
	for(int i=mid;i<r;++i)g[i]=(g[i]-(n-i+1)*x[i]%mod*fac[i]%mod*in%mod*a[i-l]%mod+mod)%mod;
	
	solve(mid,r);
}
int main(){
    scanf("%d%lld%lld",&n,&a,&b);p=a*inv(b)%mod;
    if(p==0){
        ll ans=0;
        for(int i=1;i<=n;++i)ans=(ans+n*inv(i))%mod;
        printf("%lld\n",ans);
        return 0;
    }
    initfac(n);in=inv(n);
    x[0]=y[0]=1;
    for(int i=1;i<=n;++i)x[i]=x[i-1]*p%mod,y[i]=y[i-1]*(1-p+mod)%mod;
    ix[n]=inv(x[n]),iy[n]=inv(y[n]);
    for(int i=n;i>=1;--i)ix[i-1]=ix[i]*p%mod,iy[i-1]=iy[i]*(1-p+mod)%mod;
    f[0]=1,g[0]=0;
    solve(0,n);
	f[n]=f[n-1],g[n]=g[n-1];
	ll t=(n-1)*inv(n)%mod;
	for(int j=0;j<n;++j){
		f[n]=(f[n]-f[j]*x[n-1-j]%mod*y[j]%mod*C(n-1,j)%mod*t%mod+mod)%mod;
		g[n]=(g[n]-g[j]*x[n-1-j]%mod*y[j]%mod*C(n-1,j)%mod*t%mod+mod)%mod;
	}
	g[n]=(g[n]-1+mod)%mod;
	f[n]=f[n]*inv((1-t+mod)%mod)%mod,g[n]=g[n]*inv((1-t+mod)%mod)%mod;
    printf("%lld\n",(mod-g[n])*inv(f[n])%mod);
    return 0;
}
```

::::
