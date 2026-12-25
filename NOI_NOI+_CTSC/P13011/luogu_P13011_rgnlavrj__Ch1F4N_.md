通过观察结构和打表反例修补结论，可以得到一个排列合法的充要条件（不妨设 $x<y$）：

1. $p_y$ 是 $[x,y]$ 内最大值。

2. 设 $i$ 是最大的满足 $<x$ 且 $p_i>p_y$ 的位置，则 $x$ 是 $(i,x]$ 内的最大值。

第二个条件不好处理？考虑枚举 $i$ 先确定 $[i,y]$ 内数的大小相对关系，但是依然不好处理第二个条件，考虑**计数转概率**，对于 $(i,y)$ 内所有数而言，只考虑第一个条件其内部就是任意重排，在此基础上 $x$ 成为 $(i,x]$ 内的最大值的概率恰好为 $\frac{1}{x-i}$，所以可以写出枚举 $i$ 后的**总**方案数：$(y-i-1)!\frac{1}{x-i}(i-1+n-y)!{n \choose y-i+1}$，注意这里我们给位置 $i$ 放了数，所以要特判 $i=0$ 的情况（当然 $i=0$ 时容易用概率直接算出方案数）。

考虑加速这个求和，瓶颈在于算一个 $\sum_{i=1}^{x-1} \frac{1}{(x-i)(y-i)(y-i+1)}$，对于这种分母里面乘了一堆乱七八糟的东西的式子可以考虑**分式分解**，更进一步地我们希望将枚举 $i$ 的过程去掉，所以将 $i$ 看成变元将 $\frac{1}{(x-i)(y-i)(y-i+1)}$ 分解为 $\frac{A}{x-i}+\frac{B}{y-i}+\frac{C}{y-i+1}$ 其中 $A,B,C$ 都是不包含变元 $i$ 的常数项（并不是这里不能带 $i$ 而是这里**应该不带 $i$**，理由是如果带 $i$ 那么可以分离常数，但是显然原式没法分离常数）。

考虑通过对变元 $i$ **代入特殊值**解出 $A,B,C$，当然在此之前需要先乘上分母建立恒等式 $A(y-i)(y-i+1)+B(x-i)(y-i+1)+C(x-i)(y-i)=1$，我们先不管这个恒等式（甚至可以先不管这个恒等式的存在性），定义关于变元 $i$ 的多项式 $F(i)=A(y-i)(y-i+1)+B(x-i)(y-i+1)+C(x-i)(y-i)-1$，然后考察使得 $F(x),F(y),F(y+1)$ 为 $0$ 的系数 $A,B,C$，可以发现此时有解 $A=\frac{1}{(y-x)(y-x+1)},B=\frac{1}{x-y},C=\frac{1}{y-x+1}$ 满足 $F(x)=F(y)=F(y+1)=0$，注意到 $F(i)$ 最高次项次数为 $2$，故当 $x,y,y+1$ 两两不同时（同理需要特判 $x=y$ 的情况）满足 $F(x)=0,F(y)=0,F(y+1)=0$ 的多项式**唯一**，容易验证 $F(i)=0$ 就是一个合法的多项式所以这里必定有 $F(i)=0$，也就是在该 $A,B,C$ 下原恒等式成立！

然后只需要预处理调和级数即可快速计算，时间复杂度 $O(n+T)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
int mod;
const int maxn = 5e6+114;
int fac[maxn],inv[maxn];
int qpow(int a,int b){
    if(b==0) return 1;
    if(b==1) return a;
    int res=qpow(a,b>>1);
    res=res*res%mod;
    if(b&1) res=res*a%mod;
    return res;
}
int H[maxn];
void work(){
    int n,x,y;
    cin>>n>>x>>y;
    if(x>y) swap(x,y);
    if(x==y){
        cout<<fac[n]<<"\n";
    }else{
        int res=inv[x]%mod*fac[x-1]%mod*inv[y]%mod*fac[y-1]%mod;
        if(x>1){
            res=(res+H[x-1]*inv[y-x+1]%mod*fac[y-x-1]+(H[y-1]+mod-H[y-x])*(mod-1)%mod*inv[y-x]%mod*fac[y-x-1]+(H[y]+mod-H[y-x+1])*inv[y-x+1]%mod*fac[y-x])%mod;
        }
        res=res*fac[n]%mod;
        cout<<res<<"\n";
    }
}
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    int t;
    cin>>t>>mod;
    fac[0]=1;
    for(int i=1;i<maxn;i++) fac[i]=fac[i-1]*i%mod;
    inv[maxn-1]=qpow(fac[maxn-1],mod-2);
    for(int i=maxn-2;i>=0;i--) inv[i]=inv[i+1]*(i+1)%mod;
    H[0]=0;
    for(int i=1;i<maxn;i++){
        H[i]=(H[i-1]+inv[i]*fac[i-1])%mod;
    }
    while(t--) work();
    return 0;
}
```
