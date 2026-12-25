## $0$

我们需要求整数序列 $a_{1\dots n}$ 的个数，满足 $0\le a_i\le m$ 且 $n\mid \sum_{i=1}^n ia_i$。

以下令 $m\gets m+1$，即要求 $0\le a_i\lt m$。

注意到 $a_n$ 不会影响 $(\sum_{i=1}^n ia_i)\bmod n$ 的值，只会使答案乘以 $m$。以下只考虑 $a_{1\dots n-1}$。

## $1$

::::info[如何刻画]

写出普通生成函数：

$$
f(x)=\prod_{i=1}^{n-1}(1+x^i+x^{2i}+\dots+x^{(m-1)i})
$$

欲求所有 $x^{kn}$（$k\in \N$）的系数之和 $S$。

设 $\omega$ 为 $n$ 次单位根，$\omega^n=1$。考虑到

$$
\sum_{i=0}^{n-1}(\omega^k)^i=\begin{cases}n,\quad n\mid k\\ 0,\quad n\nmid k\end{cases}
$$

故易知

$$
S=\frac{1}{n}\sum_{k=0}^{n-1}f(\omega^k)
$$

由等比数列求和

$$
f(x)=\prod_{i=1}^{n-1}g(x^i)
$$

$$
g(x)=\begin{cases}\frac{1-x^m}{1-x},\quad x\neq 1 \\ m, \quad x=1\end{cases}
$$

则 $f(\omega^0)=f(1)=m^{n-1}$。对 $1\le k\le n-1$，

$$
f(\omega^k)=\prod_{i=1}^{n-1}g(\omega^{ki})
$$

::::

## $2$

::::info[如何计算]

令 $d=\gcd(k,n)$，则 $\omega^{ki}$ 当且仅当 $\frac{n}{d}\mid i$ 时为 $1$，且取值 $1$ 共 $d-1$ 次，取值 $\omega^{dt}$（$t=1,2,\dots, n-1$）各 $d$ 次。于是

$$
f(\omega^k)=m^{d-1}(\prod_{i=1}^{\frac{n}{d}-1}g(\omega^{di}))^d=m^{d-1}(\prod_{i=1}^{\frac{n}{d}-1}\frac{1-(\omega^{d})^{im}}{1-(\omega^{d})^{i}})^d
$$

若 $\gcd(m,\frac{n}{d})>1$，则存在 $1\le i\le\frac{n}{d}-1$ 使 $\frac{n}{d}\mid im$，从而 $1-(\omega^{d})^{im}=0$，故 $f(\omega^k)=0$。若不然，则 $im$（$1\le i\le\frac{n}{d}-1$）在模 $\frac{n}{d}$ 意义下遍历 $1\sim(\frac{n}{d}-1)$ 各一次，因此

$$
\prod_{i=1}^{\frac{n}{d}-1}\frac{1-(\omega^{d})^{im}}{1-(\omega^{d})^{i}}=1
$$

从而 $f(\omega^k)=m^{d-1}$。

::::

## $3$

::::info[求出答案]

由

$$
S=\frac{1}{n}\sum_{k=0}^{n-1}f(\omega^k)=\frac{1}{n}(m^{n-1}+\sum_{k=1}^{n-1}f(\omega^k))
$$

枚举 $d=\gcd(k,n)$（$d\neq n$），将 $1\le k\le n-1$ 的 $k$ 分为若干类，每类的 $f(\omega^k)$ 值相同，均为 $0$ 或 $m^{d-1}$，且当且仅当 $\gcd(m,\frac{n}{d})=1$ 时取 $m^{d-1}$。满足 $d=\gcd(k,n)$ 的 $k$ 的个数为 $\varphi(\frac{n}{d})$，因此

$$
S=\frac{1}{n}(m^{n-1}+\sum_{d\mid n,d<n}[\gcd(m,\frac{n}{d})=1]\varphi(\frac{n}{d})m^{d-1})
$$

浅浅合并一下……

$$
S=\frac{1}{n}\sum_{d\mid n}[\gcd(m,\frac{n}{d})=1]\varphi(\frac{n}{d})m^{d-1}
$$

最后加入 $a_n$ 的影响，答案为

$$
Sm=\frac{1}{n}\sum_{d\mid n}[\gcd(m,\frac{n}{d})=1]\varphi(\frac{n}{d})m^d
$$

::::

## $4$

::::::info[代码实现]

代码实现上，先对 $n$ 分解质因数，之后可以搜索因子 $d$。考虑 $\gcd(m,\frac{n}{d})=1$ 等价于 $\gcd(n,m^{+\infty})\mid d$（就是消去所有 $m$ 有的质因子的意思），可以 $O(1)$ 判定。$m^d$ 可以快速幂求出。由于 $n$ 的约数个数的量级不超过 $n 
^{(\log 2+o(1))/\log\log n}$，因此快速幂带来的 $\log n$ 系数不会成为时间瓶颈。而 $\varphi(\frac{n}{d})$ 就有点麻烦。

考虑改为搜索 $\frac{n}{d}$，这依旧是 $n$ 的因子。当由 $y$ 搜索到 $py$ 时（$p$ 为加入的质因子），有

$$
\varphi(py)=\begin{cases}p\times \varphi(y),\quad p\mid y \\ (p-1)\times \varphi(y),\quad p\nmid y\end{cases}
$$

从而可以递推求出。

这样，我们做到了 $O(\sqrt n)$ 的时间复杂度。最终完成了此题……吗？

:::::warning[特殊情况]

模数 $P=10^9+7$。若 $P\mid n$，那么 $n$ 没有逆元，计算答案最终除以 $n$ 就会遇到麻烦。

我们需要求 $\frac{S_0}{n}$，$S_0$ 就是那个求和号的值。为此，我们求出 $S_0\bmod P^2$ 的结果 $S_p$。这个结果一定是 $P$ 的倍数，且 $\frac{S_0}{P}\bmod P=\frac{S_p}{P}$。那么

$$
\frac{S_0}{n}=\frac{\frac{S_0}{P}}{\frac{n}{P}}
$$

$\frac{S_0}{P}\bmod P$ 已求出，而由 $n\le 10^{13}$，$\frac{n}{P}<P$，从而有逆元。这样就能计算答案了。

需要注意的是，由于模数很大，运算过程中需要使用 `__int128_t` 类型存储整数。

::::success[Bonus]

对于这道题，若想冲进最优解前列，那就得再凹一凹，`__int128_t` 是不能全程使用的。

回忆一下答案：

$$
Sm=\frac{1}{n}\sum_{d\mid n}[\gcd(m,\frac{n}{d})=1]\varphi(\frac{n}{d})m^d
$$

我们只处理 $P\mid n$ 的特殊情况。

由于 $n\le 10^{13}<P^2$，$n$ 至多只含一个质因子 $P$。我们需要计算求和号部分对 $P^2$ 取模的值。

若 $P\mid m$，则在模 $P^2$ 意义下，求和号只有 $d=1$ 有贡献，故答案取模后为

$$
\frac{1}{n}[\gcd(m,n)=1]\varphi(n)m
$$

由于 $P\mid n,m$，$P\mid\gcd(m,n)$，故上式为零。

若 $P\nmid m$，由 $\gcd(m,\frac{n}{d})=1$ 要求 $\gcd(m^{+\infty},n)\mid d$，而 $P\nmid\gcd(m,n)$，因此有贡献的 $d$ 可以两两配对，每对形如 $d_0,Pd_0$（$P\nmid d_0$）。

考虑这对因子的贡献和：

$$
\varphi(\frac{n}{d_0})m^{d_0}+\varphi(\frac{n}{Pd_0})m^{Pd_0}
$$

由于 $P\nmid \frac{n}{Pd_0}$，$\varphi(\frac{n}{d_0})=(P-1)\varphi(\frac{n}{Pd_0})$。进一步提取公因式，上式化为

$$
\varphi(\frac{n}{Pd_0})m^{d_0}(P-1+m^{(P-1)d_0})
$$

由费马小定理 $m^{P-1}\equiv 1\pmod P$，令 $c=m^{P-1}$，将上式写为

$$
\varphi(\frac{n}{Pd_0})m^{d_0}P(1+\frac{c-1}{P}(c^{d_0-1}+c^{d_0-2}+\dots +c+1))
$$

现在用 `__int128_t` 计算出 $\frac{c-1}{P}=\frac{m^{P-1}-1}{P}$ 对 $P$ 取模的值，也就是以 $P^2$ 为模数计算 $m^{P-1}-1$。注意此式仅与 $m$ 有关，**只需计算一次**。至此我们需计算的

$$
Sm=\frac{1}{n}\sum_{d\mid n}[\gcd(m,\frac{n}{d})=1]\varphi(\frac{n}{d})m^d
$$

化为

$$
\frac{1}{n/P}\sum_{\gcd(m,n)\mid d_0\mid n}\varphi(\frac{n}{Pd_0})m^{d_0}(1+\frac{c-1}{P}(c^{d_0-1}+\dots +c+1))
$$

进一步，由于公因子 $P$ 已经消去，当前的求和号只需对 $P$ 取模。而 $c=m^{P-1}\equiv 1\pmod P$，因此上式化为

$$
\frac{1}{n/P}\sum_{\gcd(m,n)\mid d_0\mid n/P}\varphi(\frac{n}{Pd_0})m^{d_0}(1+\frac{c-1}{P}d_0)
$$

仍搜索 $d_0$ 计算即可。时间复杂度不变。

::::

:::::

::::::

::::info[Code]

没有使用 Pollard-Rho。消耗时间 $53$ 毫秒。[记录](https://www.luogu.com.cn/record/283306833)。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define i128 __int128_t
#define mod 1000000007ll
ll qpow(ll a,ll b){
    ll r=1;
    while(b)(b&1)&&(r=r*a%mod),a=a*a%mod,b>>=1;
    return r;
}
ll qpow_2(i128 a,ll b){
    i128 r=1;
    while(b)(b&1)&&(r=r*a%(mod*mod)),a=a*a%(mod*mod),b>>=1;
    return (ll)r;
}
int T;
ll n,m,g,ans;
namespace still{
    ll n,m;
    ll p[32];int e[32],cnt;
    void fact(ll n){
        cnt=0;
        if((n&1)==0)p[cnt=1]=2,e[1]=__builtin_ctz(n),n>>=e[1];
        for(ll i=3;i*i<=n;i+=2)if(n%i==0){
            p[++cnt]=i,e[cnt]=0;
            while(n%i==0)n/=i,++e[cnt];
        }
        if(n>1)p[++cnt]=n,e[cnt]=1;
    }
    void dfs(int fl,ll phi,ll nd){
        if(fl==cnt+1){
            ll d=n/nd;
            if(d%g==0)ans=(ans+phi%mod*qpow(m,d))%mod;
        }
        else{
            dfs(fl+1,phi,nd);
            phi*=(p[fl]-1),nd*=p[fl];
            dfs(fl+1,phi,nd);
            for(int i=2;i<=e[fl];++i)phi*=p[fl],nd*=p[fl],dfs(fl+1,phi,nd);
        }
    }
    ll calc(ll _n,ll _m){
        n=_n,m=_m,g=1;
        ll h;
        while((h=gcd(_m,_n))>1)g*=h,_n/=h;
        ans=0;
        m%=mod;
        fact(n);
        dfs(1,1,1);
        return ans*qpow(n%mod,mod-2)%mod;
    }
}
namespace eternity{
    ll n,m,k;
    ll p[32];int e[32],cnt;
    void fact(ll n){
        cnt=0;
        if((n&1)==0)p[cnt=1]=2,e[1]=__builtin_ctz(n),n>>=e[1];
        for(ll i=3;i*i<=n;i+=2)if(n%i==0){
            p[++cnt]=i,e[cnt]=0;
            while(n%i==0)n/=i,++e[cnt];
        }
        if(n>1)p[++cnt]=n,e[cnt]=1;
    }
    void dfs(int fl,ll phi,ll nd){
        if(fl==cnt+1){
            ll d=n/nd;
            if(d%g==0)ans=(ans+phi%mod*qpow(m,d)%mod*(1+k*(d%mod)%mod))%mod;
        }
        else{
            dfs(fl+1,phi,nd);
            phi*=(p[fl]-1),nd*=p[fl];
            dfs(fl+1,phi,nd);
            for(int i=2;i<=e[fl];++i)phi*=p[fl],nd*=p[fl],dfs(fl+1,phi,nd);
        }
    }
    ll calc(ll _n,ll _m,ll _k){
        n=_n/mod,m=_m,k=_k,g=1;
        ll h;
        while((h=gcd(_m,_n))>1)g*=h,_n/=h;
        ans=0;
        m%=mod;
        fact(n);
        dfs(1,1,1);
        return ans*qpow(n%mod,mod-2)%mod;
    }
}
void work(){
    scanf("%lld%lld",&n,&m),++m;
    if(n%mod==0){
        if(m%mod==0)puts("0");
        else printf("%lld\n",eternity::calc(n,m,(qpow_2(m,mod-1)-1)/mod));
    }
    else printf("%lld\n",still::calc(n,m));
}
int main(){
    scanf("%d",&T);
    while(T--)work();
    return 0;
}
```

::::
