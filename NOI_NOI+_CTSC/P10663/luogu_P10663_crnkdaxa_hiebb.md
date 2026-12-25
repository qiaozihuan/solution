:::info[约定]
下文中集合默认要求不为空。
:::
先得到 $f$ 的递推式：
:::info[过程]
$$
\begin{aligned}
(1+\sqrt2)^n&=(1+\sqrt2)(1+\sqrt2)^{n-1}\\
&=(1+\sqrt2)(e(n-1)+f(n-1)\sqrt2)\\
&=(e(n-1)+2f(n-1))+(e(n-1)+f(n-1))\sqrt2
\end{aligned}
$$

于是

$$
\begin{aligned}
e(n)&=e(n-1)+2f(n-1)\\
f(n)&=e(n-1)+f(n-1)
\end{aligned}
$$

这个 $e(n-1)$ 太难看了，但是发现 $e(n)=f(n)+f(n-1)$，所以有：
:::
$$
f(n)=2f(n-1)+f(n-2)
$$
$\text{lcm}$ 的值可能非常大，考虑下式（gcd-lcm 容斥）：
$$
\text{lcm}(S)=\prod_{T\subseteq S}\gcd(T)^{(-1)^{|T|-1}}
$$
:::info[证明]
下文中，$cnt_{i,p}$ 为 $i$ 中质因子 $p$ 出现次数，$S,T$ 都默认不为空。

显然

$$
\begin{aligned}
\text{lcm}(S)&=\prod_{p}p^{\max_{i\in S}cnt_{i,p}}\\
\gcd(S)&=\prod_{p}p^{\min_{i\in S}cnt_{i,p}}
\end{aligned}
$$
>
又有（min-max 容斥）：

$$
\max(S)=\sum_{T\subseteq S}(-1)^{|T|-1}\min(T)
$$
>
于是
>
$$
\begin{aligned}
\text{lcm}(S)&=\prod_{p}p^{\max_{i\in S}cnt_{i,p}}\\
&=\prod_{p}p^{\sum_{T\subseteq S}(-1)^{|T|-1}\min_{i\in T}cnt_{i,p}}\\
&=\prod_{T\subseteq S}(\prod_{p}p^{\min_{i\in T}cnt_{i,p}})^{(-1)^{|T|-1}}\\
&=\prod_{T\subseteq S}\gcd(T)^{(-1)^{|T|-1}}
\end{aligned}
$$
:::
但 $\gcd(T)$ 也不太好求。但考虑到 $f$ 看着很像 Fib 数列，猜测：

$$
\gcd(f(n),f(m))=f(\gcd(n,m))
$$
::::info[证明]
先证明 $f(n+m)=f(n+1)f(m)+f(n)f(m-1)$。
:::info[证明]
考虑归纳证明。对于 $m=1,2$ 显然成立。考虑由 $m,m-1$ 推到 $m+1$：
$$
\begin{aligned}
f(n+m+1)&=2f(n+m)+f(n+m-1)\\
&=2(f(n+1)f(m)+f(n)f(m-1))+(f(n+1)f(m-1)+f(n)f(m-2))\\
&=f(n+1)(2f(m)+f(m-1))+f(n)(2f(m-1)+f(m-2))\\
&=f(n+1)f(m+1)+f(n)f(m)
\end{aligned}
$$
:::
显然

$$
\gcd(f(n+1),f(n))=\gcd(2f(n)+f(n-1),f(n))=\gcd(f(n),f(n-1))=\cdots=\gcd(f(1),f(0))=1
$$

因此
>
$$
\gcd(f(n+m),f(m))=\gcd(f(n)f(m-1),f(m))
$$
>
由于 $f(m)\perp f(m-1)$，因此 $\gcd(f(n+m),f(m))=\gcd(f(n),f(m))$。这很像辗转相除，最终会递归到 $\gcd(f(0),f(1))=1$。
::::
令 $U=\{1,2,\dots,n\}$，则
$$
\begin{aligned}
g(n)&=\prod_{T\subseteq U}\gcd_{i\in T}(f(i))^{(-1)^{|T|-1}}\\
&=\prod_{T\subseteq U}f(\gcd(T))^{(-1)^{|T|-1}}\\
&=\prod_{i=1}^nf(i)^{\sum_{T\subseteq U}[\gcd(T)=i](-1)^{|T|-1}}
\end{aligned}
$$

令 $h(i)=\sum_{T\subseteq U}[\gcd(T)=i](-1)^{|T|-1},H(i)=\sum_{i|d}h(d)$，则有一个重要的性质：
$$
H(i)=1
$$
:::info[证明]
令 $S=\{1,2,\dots,\lfloor\frac{n}{i}\rfloor\}$。
$$
\begin{aligned}
H(i)&=\sum_{i|d}\sum_{T\subseteq U}[\gcd(T)=d](-1)^{|T|-1}\\
&=\sum_{T\subseteq U}[i|\gcd(T)](-1)^{|T|-1}\\
&=\sum_{T\subseteq S}(-1)^{|T|-1}\\
&=-\sum_{T\subseteq S}(-1)^{|T|}\\
&=-(\sum_{i=0}^{|S|}C_{|S|}^i(-1)^i-1)\\
&=-(1-1)^{|S|}+1\\
&=1
\end{aligned}
$$
:::
莫比乌斯反演可得 $h(i)=\sum_{i|d} H(d)\mu(\frac{d}{i})=\sum_{i|d}\mu(\frac{d}{i})$

带回 $g(n)$ 中，有：
$$
\begin{aligned}
g(n)&=\prod_{i=1}^nf(i)^{h(i)}\\
&=\prod_{i=1}^nf(i)^{\sum_{i|d}\mu(\frac{d}{i})}\\
&=\prod_{i=1}^n\prod_{i|d}f(i)^{\mu(\frac{d}{i})}
\end{aligned}
$$
对于每个 $i$，枚举倍数 $d$，最后求前缀积即可。

时间复杂度 $O(\sum n\ln n)$。

:::success[code]
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=1e6+5;
int T,n,p,f[N],g[N],mu[N],fac[N];
void init(){
    for(int i=2;i<N;i++)
        if(!fac[i]) for(int j=i;j<N;j+=i) fac[j]=i;
    mu[1]=1;
    for(int i=2;i<N;i++) mu[i]=(i/fac[i]%fac[i]?-mu[i/fac[i]]:0);
}
int qpow(int a,int b){
    int s=1;
    while(b){
        if(b&1) s=s*a%p;
        a=a*a%p,b>>=1;
    }
    return s;
}
void solve(){
    cin>>n>>p;
    f[0]=0,f[1]=1;
    for(int i=2;i<=n;i++) f[i]=(2*f[i-1]+f[i-2])%p;
    for(int i=0;i<=n;i++) g[i]=1;
    for(int i=1;i<=n;i++){
        int x=f[i],y=qpow(f[i],p-2);
        for(int j=1;i*j<=n;j++) g[i*j]=g[i*j]*(!mu[j]?1:~mu[j]?x:y)%p;
    }
    int ans=0;
    for(int i=1;i<=n;i++) g[i]=g[i-1]*g[i]%p,ans=(ans+g[i]*i)%p;
    cout<<ans<<'\n';
}
signed main(){
    // freopen(".in","r",stdin);
    // freopen(".out","w",stdout);
    ios::sync_with_stdio(0);
    cin.tie(0);
    init();
    cin>>T;
    while(T--) solve();
    return 0;
}/*
*/
```
:::
