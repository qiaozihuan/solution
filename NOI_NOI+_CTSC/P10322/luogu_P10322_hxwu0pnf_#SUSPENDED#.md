[题目传送门](https://www.luogu.com.cn/problem/P10322)。

## 思路

容易得到我们要求的是

$$\sum_{i=1}^n\sum_{k\ge 0} i^{k+1 }[d\mid i^k\land d\nmid i^{k-1}]$$

对于 $d$ 的质因数分解 $d=\displaystyle \prod_{i=1}^q p_i^{\beta_i}$，令 $f_k(d)=\displaystyle \prod_{i=1}^k p_i^{\lceil \beta_i/k \rceil}$。

若 $d\mid i^k$，那么一定有 $f_k(d)\mid i$，这是充分必要的，原式便转换成了

$$\sum_{i=1}^n \sum_{k\ge 0} i^{k+1}[f_k(d)\mid i\land f_{k-1}(d)\nmid i]$$

改变上指标得到

$$\sum_{k\ge 0}f_k(d)^{k+1}\sum_{i=1}^{n/f_k(d)}i^{k+1}\biggl[\frac{f_{k-1}(d)}{f_k(d)}\not\biggl\lvert  i\biggl]$$

令 $g_k(d)=\dfrac{f_{k-1}(d)}{f_k(d)}$（容易发现这是整数），对原式进行容斥得到

$$\sum_{k\ge 1}f_k(d)^{k+1}\left(\sum_{i=1}^{n/f_k(d)}i^{k+1}-g_k(d)^{k+1}\sum_{i=1}^{n/f_k(d)g_k(d)}i^{k+1}\right)$$
注意当 $k=1$ 时 $k-1$ 为 $0$，我们要特殊处理这一部分，这是平凡的，这一部分贡献是

$$d^2\sum_{i=1}^{n/d}i^2$$

特别的，当 $k=0$ 时，记 $r=f_{\inf}(d)$，这一部分的贡献是

$$\sum_{i=1}^n i-r\sum_{i=1}^{n/r}i$$

由于 $k$ 是 $\mathcal{O}(\log n)$ 级别的，后面算自然数的 $k$ 次方和可以做到 $\mathcal O (k)$，因此总时间复杂度就是 $\mathcal O(T(\sqrt d+\log^2n))$。

自然数 $k$ 次方和可以看 [CF622F](https://www.luogu.com.cn/problem/CF622F)，其实就是差分得到其为 $k+1$ 次多项式后进行一遍拉格朗日插值法。

```cpp
#include <bits/stdc++.h>
#define ll long long
using namespace std;

const int Maxn=1e5+7,N=1e5;
const int Mod=998244353;
int T,d;
ll n;
vector<pair<int,int> >divs;
bitset<Maxn>isp;
vector<int>prm;

inline int ksm(ll a,int b,int mod){
    ll z=1;
    while(b){
        if(b&1) z=1ll*a*z%mod;
        a=1ll*a*a%mod;
        b>>=1;
    }
    return z;
}
inline int f(int k){
    int nd=1;
    for(auto [p,b]:divs) for(int j=1;j<=(b/k+(b%k!=0));j++) nd=nd*p;
    return nd;
}
inline int g(int k){
    return f(k-1)/f(k);
}
ll Smk[Maxn];
ll pre[Maxn],suf[Maxn];
ll fac[Maxn],Inv[Maxn];
inline ll upd(ll x){
    return (x%Mod+Mod)%Mod;
}
inline ll solvek(ll m,int k){
    for(int i=1;i<=k+2;i++) Smk[i]=(Smk[i-1]+ksm(i,k,Mod))%Mod;
    if(m<=k+2) return Smk[m];
    pre[0]=suf[k+3]=1;
    ll mm=m%Mod;
    for(int i=1;i<=k+2;i++) pre[i]=pre[i-1]*upd(mm-i)%Mod;
    for(int i=k+2;i;i--) suf[i]=suf[i+1]*upd(mm-i)%Mod;
    ll ret=0;
    for(int i=1;i<=k+2;i++){
        ll res=Smk[i]*Inv[i-1]%Mod*Inv[k+2-i]%Mod;
        if((k+2-i)&1) res=(Mod-res);
        res=res*pre[i-1]%Mod*suf[i+1]%Mod;
        ret=(ret+res)%Mod;
    }
    return ret;
}


int main(){
    scanf("%d",&T);
    for(int i=2;i<=N;i++)
        for(int j=i+i;j<=N;j+=i)
            isp.set(j);
    for(int i=2;i<=N;i++) if(!isp.test(i)) prm.emplace_back(i);
    fac[0]=1;
    for(int i=1;i<=N;i++) fac[i]=fac[i-1]*i%Mod;
    Inv[N]=ksm(fac[N],Mod-2,Mod);
    for(int i=N-1;~i;i--) Inv[i]=Inv[i+1]*(i+1)%Mod;

    while(T--){
        scanf("%lld%d",&n,&d);
        divs.resize(0);
        int nd=d,pd=1;
        for(auto p:prm){
            if(!(nd%p)){
                int cnt=0;
                pd*=p;
                while(!(nd%p)) nd/=p,cnt++;
                divs.emplace_back(p,cnt);
            }
        }
        if(nd!=1) divs.emplace_back(nd,1),pd*=p;

        ll ans=1ll*solvek(n/d,2)*d%Mod*d%Mod;
        ans=(ans+upd(solvek(n,1)-1ll*solvek(n/pd,1)*pd%Mod))%Mod;
        for(int k=2;k<=63;k++){
            ll now1=f(k),now2=g(k);
            ll z=upd(solvek(n/now1,k+1)-ksm(now2,k+1,Mod)*solvek(n/now1/now2,k+1)%Mod)%Mod;
            ans=(ans+z*ksm(now1,k+1,Mod)%Mod)%Mod;
        }
        printf("%lld\n",upd(ans));
    }
    return 0;
}
/*
100
9982443530 17
*/
```
