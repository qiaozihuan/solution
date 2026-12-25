这道题感觉用到的小技巧还是很多的，写篇题解总结一下。

---

首先就是对题目所给式子进行化简。看到 $\left\lfloor\frac{x^2}{n}\right\rfloor$ 很容易想到对下取整后答案相同的 $x$ 归类。令 $i\le\left\lfloor\frac{x^2}{n}\right\rfloor<i+1(0\le i<n)$，则有 $\left\lceil\sqrt{ni}\right\rceil\le x<\left\lceil\sqrt{n(i+1)}\right\rceil$。
因为 $x$ 是整数，所以 $i$ 对答案的贡献为 
$$
i(\left\lceil\sqrt{n(i+1)}\right\rceil-\left\lceil\sqrt{ni}\right\rceil)=i( \left\lfloor \sqrt{n(i+1)} \right\rfloor- \left\lfloor \sqrt{ni} \right\rfloor+\left[\sqrt{n(i+1)}\notin \mathbb N\right]-\left[\sqrt{ni}\notin\mathbb N\right])
$$

考虑计算 $\sum_{i=1}^{n-1}i(\left[\sqrt{n(i+1)}\notin \mathbb N\right]-\left[\sqrt{ni}\notin\mathbb N\right])$。考虑 $\sqrt{ni}$ 的贡献，若 $\sqrt{ni}\notin\mathbb N$，则 $i$ 对答案的贡献为 $i-1-i=-1$。所以总贡献为 $-\sum_{i=1}^{n-1}\left[n\nmid i^2\right]$。

于是
$$
\begin{align*}
\sum_{x=1}^{n} \left\lfloor \frac{x^2}{n} \right\rfloor + \left\lfloor \sqrt{nx} \right\rfloor&=2n+\sum_{i=1}^{n-1}i(\left\lfloor \sqrt{n(i+1)} \right\rfloor- \left\lfloor \sqrt{ni} \right\rfloor)+\left\lfloor \sqrt{ni} \right\rfloor-\sum_{i=1}^{n-1}\left[n\nmid i^2\right]\\
&=2n+\sum_{i=1}^{n-1}-(i-1)\left\lfloor \sqrt{ni} \right\rfloor+i\left\lfloor \sqrt{n(i+1)} \right\rfloor+\sum_{i=1}^{n-1}\left[n\mid i^2\right]-n+1\\
&=n+1+n(n-1)+\sum_{i=1}^{n-1}\left[n\mid i^2\right]\\
&=n^2+\sum_{i=1}^{n}\left[n\mid i^2\right]
\end{align*}
$$

---

接下来考虑如何计算 $\sum_{i=1}^{n}\left[n\mid i^2\right]$。考虑求出最小的满足 $n\mid i^2$ 的 $i$。考虑从 $n$ 中拆出最大平方因子 $a^2$，则 $n=a^2\times b$，其中 $b$ 不包含平方因子，所以要凑出平方数只能乘 $b$，则最小的 $i$ 为 $\sqrt{nb}=ab$。

此时对于任意 $i=kab,k\in\mathbb N^+$，$n\mid i^2$。因为 $kab\le n=a^2\times b$，所以 $k\le a$，那么 $\sum_{i=1}^{n}\left[n\mid i^2\right]=a$。

---

这下又出现一个新的问题，如何快速求出 $a$。一个直接的想法是对 $n$ 分解质因数，显然不行，时间复杂度很高。注意到 $n=a^2\times b$ 的乘积式，即 $\min(a,b)\le n^{\frac{1}{3}}$。所以我们直接找到最大的 $a\le n^{\frac{1}{3}}$ 和最小的 $b\le n^{\frac{1}{3}}$，然后计算答案即可。

令 $n$ 质因数分解为 $\prod p_j^{a_j}$，则 $a=\prod p_j^{\left\lfloor\frac{a_j}{2}\right\rfloor},b=\prod p_j^{a_j\bmod 2}$。

时间复杂度 $O(T\frac{n^{\frac{1}{3}}}{\ln n})$。

代码：
```cpp
#include<bits/stdc++.h>
#define LL long long
using namespace std;
const int N=1e6+10,mod=1e9+7;
int T,primes[N],st[N],cnt;
LL n;
int main(){
	cin>>T;
    for(int i=2;i<=1e6;i++){
        if(!st[i]) primes[++cnt]=i;
        for(int j=1;j<=cnt&&primes[j]*i<=1e6;j++){
            st[primes[j]*i]=1;
            if(i%primes[j]==0) break;
        }
    }
    while(T--){
        cin>>n;
        LL x=(n%mod)*(n%mod),na=n,nb=n,a=1,b=1;
        for(int i=1;i<=cnt;i++){
            while(na%(1ll*primes[i]*primes[i])==0) na/=1ll*primes[i]*primes[i],a*=primes[i];
            int s=0;
            while(nb%primes[i]==0) nb/=primes[i],s++;
            if(s&1) b*=primes[i];
        }
        LL d=sqrt(n/b);
        LL ans=a;
        if(d*d==n/b) ans=max(a,d);//注意要判断a^2=n/b能否取到
        cout<<(ans%mod+x)%mod<<'\n';
    }
	return 0;
}
```
