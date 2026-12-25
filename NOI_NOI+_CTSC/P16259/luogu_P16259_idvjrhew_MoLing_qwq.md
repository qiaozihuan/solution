## 题意

有一个 $1$ 到 $n$ 的排列 $a$。有一个 $1$ 到 $n$ 的排列 $b$。

定义 $x_i$ 为 $a_1,a_2,\dots,a_i$ 的最大值。定义 $y_i$ 为 $b_1,b_2,\dots,b_i$ 的最大值。

定义 $u$ 为长为 $n$ 的序列，若 $x_i\ge y_i$ 则 $u_i=1$，否则 $u_i=0$。定义 $z$ 为 $1$ 到 $n-1$ 中满足 $u_i\neq u_{i+1}$ 的整数的个数。

对所有 $(n!)^2$ 种可能的排列 $a,b$，求出对应的 $z$ 的值之和，对 $998244353$ 取模的结果。

$2\le n\le 4\times 10^5$。

## 题解

易知 $x_i=\max\{x_{i-1},a_i\}$，$y_i=\max\{y_{i-1},b_i\}$。

对 $z$ 求和不方便，所以要对每个位置算贡献。考虑 $z$ 代表 $u_i\neq u_{i+1}$ 的个数，我们对 $i_0=1,2,\dots,n-1$，计算有多少排列 $a,b$ 使 $u_{i_0}\neq u_{i_0+1}$（**除 $i_0$ 外其它位置无限制**），求和即得答案。这叫，「算两次」。

那么有两种情况：

### Case $1$

$u_i=1$，$u_{i+1}=0$。

对每个 $i$，我们需要求满足 $x_i\ge y_i,x_{i+1}\lt y_{i+1}$ 的排列 $a,b$ 的数量，然后将所有 $i$ 的答案求和。记 $j=x_i,k=y_{i+1}$。由于 $y_i\le x_i\le x_{i+1}\lt y_{i+1}$，按以下几步计数：

- 确定 $a_1,\dots,a_i$：要求这 $i$ 个数的最大值恰为 $j=x_i$，先选数再排序，方案数为 $\binom{j-1}{i-1}i!$；
- 确定 $b_1,\dots,b_i$：要求这 $i$ 个数的最大值 $y_i$ 不超过 $j=x_i$，即每个数均 $\le j$，方案数为 $\binom{j}{i}i!$；
- 由 $y_i\lt y_{i+1}$，$b_{i+1}$ 唯一确定，值为 $y_{i+1}$。
- 确定 $a_{i+1}$：$a_{i+1}\lt y_{i+1}=k$，又 $a_1,\dots,a_i$ 用去了 $i$ 个数，因此这步的方案数 $k-1-i$。
- 确定 $a_{i+2},\dots,a_n$：无额外限制，方案数 $(n-i-1)!$。
- 确定 $b_{i+2},\dots,b_n$：无额外限制，方案数 $(n-i-1)!$。

由乘法原理，总方案数为

$$
w_1=\sum_{i\le j<k}\binom{j-1}{i-1}i!\times \binom{j}{i}i!\times(k-1-i)\times((n-i-1)!)^2
$$

### Case $2$

$u_i=0$，$u_{i+1}=1$。

别急着写一堆阶乘然后乘起来，有更快的做法。设 $w_2$ 为这种情况对答案的贡献，那么答案为 $w_1+w_2$。我们考虑 $w_1$ 与 $w_2$ 之**差**。

$w_2-w_1$ 的组合意义是，对所有可能的排列 $a,b$，求出其中 $(u_i,u_{i+1})=(0,1)$ 与 $(u_i,u_{i+1})=(1,0)$ 的出现次数之差，这些差值之和。由于 $u$ 是 $0/1$ 序列，一定形如 $0/1$ 连续段交替，因此 $(u_i,u_{i+1})=(0,1)$ 与 $(u_i,u_{i+1})=(1,0)$ 的**出现次数十分地接近**。

事实上，由于 $a,b$ 为 $1\sim n$ 的排列，必有 $x_n=y_n=n$，则 $u_n=1$。容易验证，若 $u_1=0$，则 $(u_i,u_{i+1})=(0,1)$ 比 $(u_i,u_{i+1})=(1,0)$ 多出现 $1$ 次；若 $u_1=1$，则二者出现次数相同。

因此 $w_2-w_1$ 的值，就是使 $u_1=0$ 的排列 $a,b$ 的个数。$u_1=0$ 当且仅当 $x_1<y_1$，即 $a_1<b_1$。满足此条件的排列 $a,b$ 的个数是

$$
\Delta=\frac{n(n-1)}{2}\times ((n-1)!)^2
$$

那么 $w_2=w_1+\Delta$。

### 统计答案

答案为 $w_1+w_2=2w_1+\Delta$，问题化为计算 $w_1$。

$$
w_1=\sum_{i\le j<k}\binom{j-1}{i-1}i!\times \binom{j}{i}i!\times(k-1-i)\times((n-i-1)!)^2
$$

直接计算是 $O(n^3)$，不能通过。注意到式子中 $k$ 是一次的，而且范围是一个区间。考虑用等差数列求和消除 $k$。顺便整理一下式子。

$$
\begin{aligned}
& \sum_{i\le j<k}\binom{j-1}{i-1}i!\times \binom{j}{i}i!\times(k-1-i)\times((n-i-1)!)^2 \\
&=\sum_{i=1}^{n-1}(i!)^2((n-i-1)!)^2\sum_{i\le j\lt k\le n}\binom{j-1}{i-1}\binom{j}{i}\times(k-1-i) \\
&=\sum_{i=1}^{n-1}(i!)^2((n-i-1)!)^2\sum_{i\le j\lt k\le n}\frac{(j-1)!}{(i-1)!(j-i)!}\frac{j!}{i!(j-i)!}(k-1-i) \\
&=\sum_{i=1}^{n-1}i((n-i-1)!)^2\sum_{j=i}^{n-1}\frac{(j-1)!}{(j-i)!}\frac{j!}{(j-i)!}\sum_{k=j+1}^n(k-1-i) \\
&=\sum_{i=1}^{n-1}i((n-i-1)!)^2\sum_{j=i}^{n-1}\frac{(j-1)!j!}{((j-i)!)^2}\sum_{k=j-i}^{n-i-1}k \\
&=\sum_{i=1}^{n-1}i((n-i-1)!)^2\sum_{j=i}^{n-1}\frac{(j-1)!j!}{((j-i)!)^2}(\frac{(n-i-1)(n-i)-(j-i-1)(j-i)}{2})
\end{aligned}
$$

至此消去 $k$，直接计算是 $O(n^2)$，仍不能通过。

考虑凑卷积以快速计算所有内层求和。

$$
\begin{aligned}
2w_1&=\sum_{i=1}^{n-1}i((n-i-1)!)^2\sum_{j=i}^{n-1}\frac{(j-1)!j!}{((j-i)!)^2}((n-i-1)(n-i)-(j-i-1)(j-i)) \\
&=A-B \\
A&=\sum_{i=1}^{n-1}i(n-i-1)(n-i)((n-i-1)!)^2\sum_{j=i}^{n-1}\frac{(j-1)!j!}{((j-i)!)^2} \\
B&=\sum_{i=1}^{n-1}i((n-i-1)!)^2\sum_{j=i}^{n-1}\frac{(j-1)!j!}{((j-i)!)^2}(j-i-1)(j-i)
\end{aligned}
$$

对于 $A,B$，对每个 $i$ 求的对 $j$ 求和的式子，是一个形如 $f(j)g(j-i)$ 的多项式的系数。这是一个差卷积，FFT 即可。时间复杂度 $O(n\log n)$。

::::info[Code std]

```cpp
#include<bits/stdc++.h>
using namespace std;
#define N 400004
#define ll long long
#define mod 998244353
int n;
ll fac[N],ifac[N];
ll qpow(ll a,ll b,ll p){
	ll r=1;
	while(b)(b&1)&&(r=r*a%p),a=a*a%p,b>>=1;
	return r;
}
#define inv(x) (qpow(x,mod-2,mod))
const ll inv3=inv(3);
int rev[N<<2];
void fft(ll* x,int n,int type){
    for(int i=1;i<(1<<n);++i)rev[i]=(rev[i>>1]>>1)|((i&1)<<(n-1));
    for(int i=0;i<(1<<n);++i)if(i<rev[i])swap(x[i],x[rev[i]]);
    static ll wn,w0,a,b;
    for(int i=1;i<(1<<n);i<<=1){
        wn=qpow(type==1?3:inv3,(mod-1)/(i<<1),mod);
        for(int j=0;j<(1<<n);j+=(i<<1)){
            w0=1;
            for(int k=0;k<i;++k,w0=w0*wn%mod){
                a=x[j+k],b=w0*x[i+j+k]%mod;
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
ll solve3(ll n){
	int limit=1,power=0;
	while(limit<(n<<1))limit<<=1,++power;
    ll ans=0,sum=0;static ll a[N<<2],b[N<<2];
    for(int i=0;i<limit;++i)a[i]=b[i]=0;
    for(int i=0;i<n;++i)a[i]=fac[i-1]*fac[i]%mod;
    for(int i=0;i<n;++i)b[i]=ifac[n-1-i]*ifac[n-i-1]%mod;
    fft(a,power,1);fft(b,power,1);
    for(int i=0;i<limit;++i)a[i]=a[i]*b[i]%mod;
    fft(a,power,-1);
    for(int i=1;i<n;++i)ans=(ans+
        i*(n-i-1)%mod*(n-i)%mod*fac[n-i-1]%mod
        *fac[n-i-1]%mod*a[n-1+i]%mod)%mod;
    for(int i=0;i<limit;++i)a[i]=b[i]=0;
    for(int i=0;i<n;++i)a[i]=fac[i-1]*fac[i]%mod;
    for(int i=0;i<n;++i)b[i]=ifac[n-1-i]
        *ifac[n-i-1]%mod*(n-i-2)%mod*(n-i-1)%mod;
    fft(a,power,1);fft(b,power,1);
    for(int i=0;i<limit;++i)a[i]=a[i]*b[i]%mod;
    fft(a,power,-1);
    for(int i=1;i<n;++i)ans=(ans+mod-i*fac[n-i-1]%mod
        *fac[n-i-1]%mod*a[n-1+i]%mod)%mod;
    ans=(ans+n*(n-1)/2%mod*fac[n-1]%mod*fac[n-1]%mod)%mod;
    return ans;
}
int main(){
    scanf("%d",&n);
    fac[0]=1;
    for(int i=1;i<=n;++i)fac[i]=fac[i-1]*i%mod;
    ifac[n]=inv(fac[n]);
    for(int i=n-1;i>=0;--i)ifac[i]=ifac[i+1]*(i+1)%mod;
    printf("%lld\n",solve3(n));
    return 0;
}
```

::::

## 题目定位

本题预计难度 **省选/NOI-**。本题考察组合计数与 FFT/NTT，对选手的数学水平有一定要求，并要求选手掌握通过构造卷积加速求和式计算的技巧。
