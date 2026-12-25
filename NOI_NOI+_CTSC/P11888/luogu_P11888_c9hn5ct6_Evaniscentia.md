[题目传送门](https://www.luogu.com.cn/problem/P11888)。

这是一道融合了 gcd-lcm 容斥，莫比乌斯反演，逆元，数论分块，Dirichlet 卷积，原根，快速幂，欧拉函数，中国剩余定理的好题。

## 思路

不难想到 gcd-lcm 容斥（即 min-max 容斥），有 $ \mathrm{lcm}(S)=\prod_{T\subseteq S}\gcd(T)^{(-1)^{|T|-1}}$，代入原式得到：

$$
\begin{aligned}
\prod_{(a_1,\cdots,a_n)} \mathrm{lcm}(f_{a_1},\cdots,f_{a_n})&=\prod_{S=(a_1,\cdots,a_n)} \prod_{T\subseteq S}\left(\gcd_{i\in T}f_{i}\ \right)^{(-1)^{|T|-1}}\\
&=\prod_{(a_1,\cdots,a_n)} \prod_{T\subseteq S}f\left(\gcd_{i\in T}i\ \right)^{(-1)^{|T|-1}}

\end{aligned}
$$

第二步是因为 $\gcd(f_a,f_b)=f_{\gcd(a,b)}$，然后就是 [P5106](https://www.luogu.com.cn/problem/P5106) 的做法了，这里略过。

最终得到答案就是

$$
\prod_{i=1}^m \left( \prod_{d\mid i}f_d^{\mu(i/d)} \right)^{g(m/i)}
$$

其中 $g(i)=m^n-(m-i)^n$。

连乘很麻烦，不妨取对数：

$$
\sum_{i=1}^m g(m/i)\sum_{d\mid i}\mu(i/d)\ln f_d
$$

后面求和式是 $\mu$ 与 $\ln f$ 的卷积，可以用高维差分在 $\mathcal O(m\ln \ln m)$ 的时间复杂度下求出，前面的和式数论分块即可。答案再取 exp 即可，37426667 的原根是 2。

现在时间复杂度唯一的瓶颈在于无法快速计算 $g(k) \bmod (p-1)$，考虑分解质因数，得到 $37426666=2\times  18713333$，其中 $18713333$ 的原根为 $3$，这样我们能很快求出 $g(k)\bmod 18713333$ 和 $g(k)\bmod 2$，接下来就可以 $\mathcal O(1)$ CRT 合并了。

时间复杂度 $\mathcal O(T\sqrt m + m\ln\ln m+p)$，空间复杂度 $\mathcal O(p+m)$，$p$ 是模数。算是爆标了，不过跑的很慢。

我必须通过此题才能交题解，所以我写了代码。


```cpp
#include <bits/stdc++.h>
#define ll long long
using namespace std;

const int Mod=37426667,g=2,Maxn=2e7+7,Modm=Mod-1,G=3,modp=18713333,phi=modp-1,inv2=phi/2+1;

int dlog[Mod],pwg[Mod];
bitset<Maxn>isp;
int mu[Maxn];
int h[Maxn];

inline int ksm(int a,int b,int mod){
    int z=1;
    while(b){if(b&1) z=1ll*z*a%mod;a=1ll*a*a%mod;b>>=1;}
    return z;
}

inline void init(int N,int M){
    pwg[0]=1; mu[1]=1;
    for(int i=1;i<N-1;i++) pwg[i]=pwg[i-1]*g%Mod;
    for(int i=0;i<N-1;i++) dlog[pwg[i]]=i;

    h[1]=h[2]=1; 
    for(int i=3;i<=M;i++) h[i]=(h[i-1]+h[i-2])%Mod;
    for(int i=1;i<=M;i++) h[i]=dlog[h[i]];
 
    for(int i=2;i<=M;i++)
        if(!isp.test(i)){
            for(int j=M/i;j;j--) h[i*j]=(h[i*j]-h[j])%Modm,
                                 isp.set(i*j);
        }
        
    for(int i=1;i<=M;i++) h[i]=(h[i]+h[i-1]+Modm)%Modm;
    pwg[0]=1; 
    for(int i=1;i<phi;i++) pwg[i]=pwg[i-1]*G%modp;
    for(int i=0;i<phi;i++) dlog[pwg[i]]=i;
}

int T,m; ll n;

int main(){
	init(Mod,Maxn-5);
    scanf("%d",&T);

    while(T--){
        scanf("%lld%d",&n,&m); n%=phi;

        int ans=0,mn=ksm(m,n,Modm);
        for(int l=1,r;l<=m;l=r+1){
            r=m/(m/l); int k=m/l;
            int ret=pwg[1ll*n*dlog[(m-k)%modp]%phi]; if(!(m-k)) ret=0;
            ret=(modp*((m-k)&1)+2ll*inv2*ret)%Modm; 
            ret=(mn-ret+Modm)%Modm;
            ans=(ans+1ll*ret*(h[r]-h[l-1])%Modm+Modm)%Modm;
        }
        printf("%d\n",ksm(g,ans,Mod));
    }
	return 0;
}
```
