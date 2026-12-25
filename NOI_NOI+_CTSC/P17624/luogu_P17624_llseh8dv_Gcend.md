哦，这个题怎么被爆了，严肃谴责 [BuQiuRu4587](/user/481476)。

此处为验题人题解。

### Sub1
手模分。

### Sub2

考虑 $\text{Prufer}$ 序列，

如果一个节点是叶子节点，当且仅当其在 $\text{Prufer}$ 序列中未出现。

那么我们直接枚举每一种序列，对合法的计数。

时间复杂度 $O(Tn^{n-2})$。

不一定能通过 $n \le 10$，可以打表。

### Sub3 & Sub4

枚举每一种序列过于浪费，我们可以考虑枚举每个点是否为叶子节点。

枚举完之后，设叶子节点数为 $k$，接下来，我们要统计答案。

本质上，我们是要将 $n-k$ 个数，填到 $n-2$ 个位置中，每个数至少要出现一次，这是经典的盒子与球问题。

即将 $n-2$ 个球放到 $n-k$ 个盒子中，每个盒子里至少有一个球。

$$ans_k=\binom{n}{k}{n-2\brace n-k}(n-k)!$$

时间复杂度 $O(T2^n)$。

---
我们发现根本不需要枚举叶子节点分别是什么，只需要知道数量即可。

~~所以，事实上 Sub3 是我乱出的。~~
$$ans=\sum_{i=\lfloor \frac{n}{2} \rfloor +1}^{n-1} \binom{n}{i}{n-2\brace n-i}(n-i)!$$

但是当 $1$ 号点的度数为 $1$ 且叶子节点数为 $\lfloor \frac{n}{2} \rfloor +1$ 时，此时 $1$ 号点也会被算作叶子节点，从而计入贡献，但实际上它不是 brr 树，所以要减去这一部分的贡献。

$$ans'=ans-\binom{n-1}{\lfloor \frac{n}{2} \rfloor }{n-2\brace n-\lfloor \frac{n}{2} \rfloor -1}\left(n-\left\lfloor\frac n2\right\rfloor-1\right)!
$$

时间复杂度 $O(Tn^2)$。
### Sub5

我们考虑我们 Sub4 做法的瓶颈在哪。

组合数可以预处理阶乘以及阶乘的逆元，从而做到单次 $O(1)$。

那么瓶颈在于第二类斯特林数的预处理。

注意到，我们需要使用到的第二类斯特林数都是第 $n-2$ 行的。

考虑用 $\text{NTT}$ 快速求出第二类斯特林数的第 $n-2$ 行。

[详见 P5395 题解](https://www.luogu.com.cn/problem/solution/P5395)

于是我们可以在 $O(n\log n)$ 的时间内求出第二类斯特林数的第 $n-2$ 行。

那么本题就做完了。

时间复杂度 $O(Tn\log n)$，空间复杂度 $O(n)$。

:::success[code]
```cpp
#include <bits/stdc++.h>
#define int long long
#define poly vector<int> 
using namespace std;
const int mod=998244353,N=100010;
int fac[N];
int qpow(int a,int b){
    int ret=1;
    while(b){
        if(b&1) ret=ret*a%mod;
        a=a*a%mod,b>>=1;
    }
    return ret;
}
int ri[1<<22];
void init_NTT(int n,int lim){
    for(int i=1;i<n;i++) ri[i]=(ri[i>>1]>>1)|((i&1)<<(lim-1));
    return ;
}
int G=3;
void NTT(poly &f,int op){
    int n=f.size();
    for(int i=0;i<n;i++) if(i<ri[i]) swap(f[i],f[ri[i]]);
    for(int len=2,k=1;len<=n;len<<=1,k<<=1){
        int Wn=qpow((op==1)?G:qpow(G,mod-2),(mod-1)/len);
        for(int i=0;i<n;i+=len){
            for(int j=0,w=1;j<k;j++,w=1ll*w*Wn%mod){
                int x=f[i+j],y=1ll*f[i+j+k]*w%mod;
                f[i+j]=x+y;
                if(f[i+j]>=mod) f[i+j]-=mod;
                f[i+j+k]=x-y;
                if(f[i+j+k]<0) f[i+j+k]+=mod;
            }
        }
    }
    if(op==-1){
        int Inv=qpow(n,mod-2);
        for(int i=0;i<n;i++) f[i]=1ll*f[i]*Inv%mod;
    }
    return ;
}
poly operator *(poly a,poly b){
    int n=1,lim=0;int len=a.size()+b.size();
    while(n<=len) n<<=1,lim++;
    init_NTT(n,lim);
    a.resize(n),b.resize(n);NTT(a,1),NTT(b,1);
    for(int i=0;i<n;i++) a[i]=1ll*a[i]*b[i]%mod;
    NTT(a,-1);return a;
}
int C(int n,int i){
    return fac[n]*qpow(fac[i],mod-2)%mod*qpow(fac[n-i],mod-2)%mod;
}
signed main(){
    int T;
    cin >>T,fac[0]=1;
    for(int i=1;i<N;i++) fac[i]=fac[i-1]*i%mod;
    while(T--){
        int n,ans=0;
        cin >>n;
        if(n<=2){
            cout <<(n&1)<<"\n";
            continue;
        }
        poly A,B;
        for(int i=0;i<=n-2;i++) A.push_back(qpow(i,n-2)*qpow(fac[i],mod-2)%mod),B.push_back(qpow(mod-1,i)*qpow(fac[i],mod-2)%mod);
        poly S=A*B;
        for(int i=n/2+1;i<n;i++) ans=(ans+C(n,i)*S[n-i]%mod*fac[n-i]%mod);
        ans-=C(n-1,n/2)*S[n-n/2-1]%mod*fac[n-n/2-1]%mod,ans=(ans%mod+mod)%mod;
        cout <<ans<<"\n";
    }
    return 0;
}
```
:::
