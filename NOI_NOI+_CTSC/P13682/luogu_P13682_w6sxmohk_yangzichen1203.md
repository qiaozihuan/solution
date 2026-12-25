推式子。

对每一个区间 $[l,r]$ 统计贡献。

# $l=1,r=n$

$$ans=\dfrac{pre_n}{n}$$

# $l=1\lor r=n$

假设 $l=1$，枚举 $r$ 和右侧连续段数 $i$，则

$$ans=\sum_{r=1}^{n-1}\sum_{i=1}^{n-r}\dfrac{pre_r}{r(i+1)}\binom{n-r-1}{i-1}$$

$$ans=\sum_{r=1}^{n-1}\dfrac{pre_r}{r}\sum_{i=1}^{n-r}\dfrac{1}{i+1}\binom{n-r-1}{i-1}$$

$$\sum_{i=0}^{k}\dfrac{1}{i+2}\binom{k}{i}$$

$$=\sum_{i=0}^{k}\dfrac{1}{i+2}\binom{k+2}{i+2}\frac{(i+2)(i+1)}{(k+2)(k+1)}$$

$$=\dfrac{1}{(k+1)(k+2)}\sum_{i=0}^{k}(i+1)\binom{k+2}{i+2}$$

递推式子

$$f_k=\sum_{i=0}^{k}(i+1)\binom{k+2}{i+2}$$

$$=\sum_{i=0}^{k}(i+1)\binom{k+1}{i+1}+\sum_{i=0}^{k}(i+1)\binom{k+1}{i+2}$$

$$=\sum_{i=0}^{k}\binom{k+1}{i+1}+\sum_{i=1}^{k}i\binom{k+1}{i+1}+\sum_{i=0}^{k-1}(i+1)\binom{k+1}{i+2}$$

$$=\sum_{i=0}^{k}\binom{k+1}{i+1}+\sum_{i=0}^{k-1}(i+1)\binom{k+1}{i+2}+\sum_{i=0}^{k-1}(i+1)\binom{k+1}{i+2}$$

$$=\sum_{i=0}^{k}\binom{k+1}{i+1}+2f_{k-1}$$

$$=2^{k+1}-1+2f_{k-1}$$

$$f_0=1$$

$r=n$ 同理。

时间复杂度：$O(n)$。

# $1<l\le r<n$

枚举 $[l,r]$，枚举左侧连续段数 $i$ 和右侧连续段数 $j$，则

$$ans=\sum_{l=2}^{n-1}\sum_{r=l}^{n-1}\sum_{i=1}^{l-1}\sum_{j=1}^{n-r}\dfrac{pre_r-pre_{l-1}}{(r-l+1)(i+j+1)}\binom{l-2}{i-1}\binom{n-r-1}{j-1}$$

$$=\sum_{s=1}^{n-2}\dfrac{1}{s}\sum_{t=1}^{n-s}\dfrac{1}{t+1}\sum_{l=2}^{n-s}(pre_{l+s-1}-pre_{l-1})\sum_{i=1}^{l-1}\binom{l-2}{i-1}\binom{n-(l+s-1)-1}{(t-i)-1}$$

$$=\sum_{s=1}^{n-2}\dfrac{1}{s}\sum_{t=1}^{n-s}\dfrac{1}{t+1}\sum_{l=2}^{n-s}(pre_{l+s-1}-pre_{l-1})\binom{n-s-2}{t-2}$$

$$=\sum_{s=1}^{n-2}\dfrac{prepre_{n-1}-prepre_{s}-prepre_{n-s-1}}{s}\sum_{t=1}^{n-s}\dfrac{1}{t+1}\binom{n-s-2}{t-2}$$

$$\sum_{i=0}^{k}\dfrac{1}{i+3}\binom{k}{i}$$

$$=\sum_{i=0}^{k}\dfrac{1}{i+3}\binom{k+3}{i+3}\frac{(i+3)(i+2)(i+1)}{(k+3)(k+2)(k+1)}$$

$$=\dfrac{1}{(k+1)(k+2)(k+3)}\sum_{i=0}^{k}(i+1)(i+2)\binom{k+3}{i+3}$$

递推式子

$$g_k=\sum_{i=0}^{k}(i+1)(i+2)\binom{k+3}{i+3}$$

$$=\sum_{i=0}^{k}(i+1)(i+2)\binom{k+2}{i+2}+\sum_{i=0}^{k-1}(i+1)(i+2)\binom{k+2}{i+3}$$

$$=\sum_{i=0}^{k}(2i+2)\binom{k+2}{i+2}+\sum_{i=0}^{k}i(i+1)\binom{k+2}{i+2}+\sum_{i=0}^{k-1}(i+1)(i+2)\binom{k+2}{i+3}$$

$$=2\sum_{i=0}^{k}(i+1)\binom{k+2}{i+2}+\sum_{i=0}^{k-1}(i+1)(i+2)\binom{k+2}{i+3}+\sum_{i=0}^{k-1}(i+1)(i+2)\binom{k+2}{i+3}$$

$$=2f_k+2g_{k-1}$$

$$g_0=2$$

时间复杂度：$O(n)$。

# 总结

不要忘了对答案乘 $\dfrac{1}{2^{n-1}}$。

时间复杂度：$O(n)$。

:::success[Code]
```cpp
#include<bits/stdc++.h>
#define For(i,j,k) for(int i=(j);i<=(k);i++)
#define dFor(i,j,k) for(int i=(j);i>=(k);i--)
using namespace std;
#define N 1000005
#define MAXN (N+5)
#define Mod 998244353
inline int md(int x){
    return x>=Mod?x-Mod:x;
}
inline void add(int &x,int k){
    x=md(x+k);
}
int Pow(int x,int y){
    int ans=1;
    while(y){
        if(y&1){
            ans=1ll*ans*x%Mod;
        }
        x=1ll*x*x%Mod;
        y>>=1;
    }
    return ans;
}
int n,a[MAXN],pre[MAXN],prepre[MAXN],suf[MAXN];
int fra[MAXN],dfra[MAXN],inv[MAXN],pw[MAXN];
int f[MAXN],g[MAXN];
void init(){
    cin>>n;
    For(i,1,n){
        cin>>a[i];
        pre[i]=md(pre[i-1]+a[i]);
        prepre[i]=md(prepre[i-1]+pre[i]);
    }
    dFor(i,n,1){
        suf[i]=md(suf[i+1]+a[i]);
    }
    fra[0]=1;
    For(i,1,N){
        fra[i]=1ll*fra[i-1]*i%Mod;
    }
    dfra[N]=Pow(fra[N],Mod-2);
    dFor(i,N-1,0){
        dfra[i]=1ll*dfra[i+1]*(i+1)%Mod;
    }
    For(i,1,N){
        inv[i]=1ll*dfra[i]*fra[i-1]%Mod;
    }
    pw[0]=1;
    For(i,1,N){
        pw[i]=2ll*pw[i-1]%Mod;
    }
    f[0]=1;
    g[0]=2;
    For(i,1,n){
        f[i]=(pw[i+1]-1+2ll*f[i-1])%Mod;
        g[i]=(2ll*f[i]+2ll*g[i-1])%Mod;
    }
    For(i,0,n){
        f[i]=1ll*f[i]*inv[i+1]%Mod*inv[i+2]%Mod;
        g[i]=1ll*g[i]*inv[i+1]%Mod*inv[i+2]%Mod*inv[i+3]%Mod;
    }
}
inline int C(int n,int m){
    if(m>n) return 0;
    else return 1ll*fra[n]*dfra[m]%Mod*dfra[n-m]%Mod;
}
int main(){
    ios::sync_with_stdio(0);
    cin.tie(0);
    init();
    int ans=1ll*pre[n]*inv[n]%Mod;
    For(r,1,n-1){
        add(ans,1ll*pre[r]*inv[r]%Mod*f[n-r-1]%Mod);
    }
    For(l,2,n){
        add(ans,1ll*suf[l]*inv[n-l+1]%Mod*f[l-2]%Mod);
    }
    For(s,1,n-2){
        add(ans,1ll*md((0ll+prepre[n-1]-prepre[s]-prepre[n-s-1])*inv[s]%Mod+Mod)*g[n-s-2]%Mod);
    }
    ans=1ll*ans*Pow(pw[n-1],Mod-2)%Mod;
    cout<<ans<<endl;
    return 0;
}
```

:::
