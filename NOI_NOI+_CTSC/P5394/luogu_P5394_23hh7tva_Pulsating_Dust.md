我们考虑类似于 fft 的思路。

也就是将其转为点值再做点值的乘法最后再转换回去。

不难证明 $n$ 次下降幂唯一对应一个 $n$ 次多项式，且可以由 $n + 1$ 组点值确定。

那么接下来有多种推导思路，它们都是殊途同归的。

## 方法一

边界条件:

显然下降幂在 $0$ 处的取值为其常数项。

考虑 $n$ 次项。

$F(n)$ 的点值只与前 $n + 1$ 项系数有关。

超过前 $n + 1$ 项的都是 $x^{\underline {n+1}}$ 的倍数而 $x^{\underline {n+1}}$ 有 $n + 1$ 个零点为 $[0,n]$。

由此考虑 $n$ 处的点值 即为

$F(n) = \sum\limits_{i=0}^n a_in^{\underline i} = \sum\limits_{i=0}^n \frac{a_in!}{(n-i)!} = n! \sum\limits_{i=0}^n \frac {a_i}{(n - i)!}$

这是一个显然的卷积形式。

考虑逆变换。

一个简单的想法是机械的反转正变换的过程。

也就是我们直接把我们正变换的过程倒着做一遍即为其逆变换。

这个做法正确性显然。

不过需要多项式求逆。

如果注意到 $\sum\limits_{i=0}^{\infty} \frac{z^i}{i!} = e^z $。

也可以直接 $\frac1{e^x} = e^{-x}$。

## 方法二

不妨考虑 $x^{\underline n}$ 点值的 $EGF$。

则有

$x^{\underline n} = \sum\limits_{i=0}^{\infty} \frac{{i}^{\underline n}z^i}{i!}$ 

不难发现其前 $n$ 项都是 $0$ 由此可得

$=\sum\limits_{i=n}^{\infty} \frac{{i}^{\underline n}z^i}{i!} = \sum\limits_{i=n}^{\infty} \frac{z^i}{(i-n)!} = z^n\sum\limits_{i=0}^{\infty} \frac{z^i}{i!} = e^z z^n$。

记下降幂 $A(x) = \sum\limits_{i=0}^n a_ix^{\underline i}$。

其点值的 $EGF$ 为 $G(x) = \sum\limits_{i=0}^n \frac{a_ix^{i}}{i!}$。

则带入可得 $G(x) = {e}^{x}A(x)$。

反之可得逆变换 $A(x) = {e}^{-x}G(x)$。

## 其他

根据以上的推导结果可知使用一次卷积即可完成点值与系数的转换。

因此我们只需要先进行两次卷积把多项式转换为点值再点乘最后再做一次卷积转换回去即可。

时间复杂度 $O(n\log n)$。

## 代码

```cpp
#include<bits/stdc++.h>

using u64=unsigned long long;
using Poly=std::vector<int>;

constexpr int mod=998244353,_g=3,N=1<<18;

constexpr int dil(int x){
    return x<0?x+mod:x;
}
constexpr int mul(int x,int y){
    return (u64)x*y%mod;
}
constexpr int bceil(int x){
    return x<2?1:2<<std::__lg(x-1);
}
constexpr int qpow(int a,int b,int r=1){
    for(;b;b>>=1,a=mul(a,a))
        b&1?r=mul(r,a):r;
    return r;
}

namespace FNTT{
    constexpr int mp2=__builtin_ctz(mod-1),G=qpow(_g,(mod-1)>>mp2),GI=qpow(G,mod-2);
    void _init(int*w,int l,int g){
        int t=std::__lg(l-1);
        l=1<<t,w[0]=1;
        for(int i=0;i<t;++i)
            w[1<<i]=qpow(g,1<<(mp2-2-i));
        for(int i=1;i<l;++i)
            w[i]=mul(w[i&(i-1)],w[i&-i]);
    }
    int w[N],wI[N];
    void init(int l){
        _init(w,l,G),_init(wI,l,GI);
    }
    void dif(int *f,int lim){
        for(int l=lim>>1,r=lim;l;l>>=1,r>>=1)
            for(int*j=f,*o=w;j!=f+lim;j+=r,++o)
                for(int*k=j,x,y;k!=j+l;++k)
                    x=dil(*k-mod),y=mul(k[l],*o),*k=x+y,k[l]=x-y+mod;
    }
    void dit(int *f,int lim){
        for(int l=1,r=2;l<lim;l<<=1,r<<=1)
            for(int*j=f,*o=wI;j!=f+lim;j+=r,++o)
                for(int*k=j,x,y;k!=j+l;++k)
                    x=*k,y=mod-k[l],*k=dil(x-y),k[l]=mul(x+y,*o);
        for(int i=0,iv=mod-(mod-1)/lim;i<lim;++i)
            f[i]=mul(f[i],iv);
    }
}

int fac[N],ifac[N];
void initfac(int n){
    fac[0]=1;
    for(int i=1;i<n;++i)
        fac[i]=mul(fac[i-1],i);
    ifac[n-1]=qpow(fac[n-1],mod-2);
    for(int i=n-1;i>0;--i)
        ifac[i-1]=mul(ifac[i],i);
}

namespace Falling_Factorial{
    void _Mul(const int*f,int n,const int*g,int m,int*h,int lim){
        using namespace FNTT;
        static int b[N<<1],c[N<<1];
        int lim2=lim<<1;
        std::fill(std::copy_n(ifac,lim,b),b+lim2,0),dif(b,lim2);
        std::fill(std::copy_n(f,n,h),h+lim2,0),dif(h,lim2);
        std::fill(std::copy_n(g,m,c),c+lim2,0),dif(c,lim2);
        for(int i=0;i<lim2;++i)
            h[i]=mul(h[i],b[i]),c[i]=mul(c[i],b[i]);
        dit(h,lim2),dit(c,lim2);
        for(int i=0;i<lim;++i)
            h[i]=mul(h[i],mul(fac[i],c[i]));
        std::fill(h+lim,h+lim2,0),dif(h,lim2);
        for(int i=0;i<lim2;++i)
            h[i]=mul(h[i],b[i^1]);
        dit(h,lim2);
    }
    Poly Mul(const Poly&f,const Poly&g){
        int u=f.size()+g.size()-1,lim=bceil(u);
        initfac(lim),FNTT::init(lim<<1);
        Poly h(lim<<1);
        return _Mul(f.data(),f.size(),g.data(),g.size(),h.data(),lim),h.resize(u),h;
    }
}

void solve(){
    int n,m;
    std::cin>>n>>m;
    Poly F(n+1),G(m+1);
    for(auto &x:F)
        std::cin>>x;
    for(auto &x:G)
        std::cin>>x;
    for(auto x:Falling_Factorial::Mul(F, G))
        std::cout<<x<<' ';
}

int main(){
    std::cin.tie(nullptr);
    std::ios::sync_with_stdio(false);
    solve();
    return 0;
}
```
