容斥做法。

显然，操作的总次数一定等于 $\frac{\sum b_i}{2}$。如果这个东西不是整数显然无解。记 $t=\frac{\sum b_i}{2}$。

将所有操作排在一起，形成一个长度为 $2t$ 的序列 $P$，满足：

- $i$ 出现的次数恰好为 $b_i$。
- $\forall 1 \leq i \leq t$，都有 $p_{2i-1} < p_{2i}$。

答案即为序列个数。

不妨把第二个条件改为：$\forall 1 \leq i \leq t$，都有 $p_{2i-1} \neq p_{2i}$。

最后给答案乘上 $\frac{1}{2^t}$ 就可以了。

于是，这就是个很明显的容斥了。

假设有 $c_i$ 个 $j$ 满足 $p_{2j-1}=p_{2j}=i$，$s=\sum c_i$，序列个数为：
$$
\sum(-1)^{s}\binom{t}{c_1,c_2,\cdots,c_n,t-s}\binom{2(t-s)}{b_1-2c_1,b_2-2c_2,\cdots,b_n-2c_n}
$$
$t$ 是定值，$s$ 是枚举容斥，都可以提出来，于是直接构造：
$$
F_i(x)=\sum_{j}\frac{x^j}{j!(b_i-2j)!}
$$
序列个数即为：
$$
\sum_{s}\frac{t!(2(t-s))!(-1)^s}{(t-s)!}[x^s]\prod_{i}F_i
$$
最后乘上 $\frac{1}{2^t}$。

```cpp
#include<bits/stdc++.h>
#define int long long
const int mod=998244353,inv2=499122177;
using namespace std;
int n,b[5005],t;
int f[60005],g[60005],h[60005],nf,ng,nh;
int fac[60005],ifac[60005];
int fpow(int a,int b=mod-2){
    int r=1;
    while(b){
        if(b&1)r=r*a%mod;
        a=a*a%mod;
        b>>=1;
    }
    return r;
}
signed main(){
    ios::sync_with_stdio(false);
    cin.tie(0);
    cout.tie(0);
    for(int i=fac[0]=ifac[0]=1;i<=60000;i++)fac[i]=fac[i-1]*i%mod;
    ifac[60000]=fpow(fac[60000]);
    for(int i=59999;i>=1;i--)ifac[i]=ifac[i+1]*(i+1)%mod;
    cin>>n;
    for(int i=1;i<=n;i++)cin>>b[i],t+=b[i];
    if(t&1){
        cout<<"0";
        return 0;
    }
    t>>=1;
    f[0]=nf=1;
    for(int i=1;i<=n;i++){
        ng=nh=0;
        for(int j=0;2*j<=b[i];j++){
            ng++;
            g[j]=ifac[j]*ifac[b[i]-2*j]%mod;
        }
        nh=nf+ng-1;
        for(int j=0;j<nh;j++)h[j]=0;
        for(int j=0;j<nf;j++){
            for(int k=0;k<ng;k++){
                h[j+k]=(h[j+k]+f[j]*g[k]%mod)%mod;
            }
        }
        for(int j=0;j<nh;j++)f[j]=h[j];
        nf=nh;
    }
    int ans=0;
    for(int i=0;i<=t;i++){
        ans=(ans+fac[2*(t-i)]*ifac[t-i]%mod*f[i]%mod*((i&1)?mod-1:1)%mod)%mod;
    }
    for(int i=1;i<=t;i++){
        ans=ans*inv2%mod;
    }
    cout<<ans*fac[t]%mod;
    return 0;
}
```
