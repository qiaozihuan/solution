前置知识：二项式定理，ntt。

两年前看这个题感觉巨大牛逼，打开第一篇题解说什么生成函数根本看不懂，而且当时还没学过卷积。

然后今天来看了一下，根据记忆中的关键词拟合出来了做法。

令 $n\gets n+1,m\gets k$，使用二项式定理展开，并交换求和顺序。

$$\sum_{i=0}^{m}\binom{m}{i}x^{m-i}\sum_{j=0}^{n-1}(-1)^{pc(j)}j^i$$

设 $f(n,m)=\sum_{i=0}^{n-1}(-1)^{pc(i)}i^j$，则只需要求出 $f(n,0\sim m)$。

由于 $pc$ 与二进制密切相关，先思考 $n=2^k$ 的情况。可以发现 $pc$ 后一半是前一半取反，于是就有：

$$f(2^k,m)=\sum_{i=0}^{2^{k-1}-1}(-1)^{pc(i)}(i^m-(i+2^{k-1})^m)$$

使用二项式定理展开。

$$\sum_{i=0}^{2^{k-1}-1}(-1)^{pc(i)}(i^m-\sum_{j=0}^{m}\binom{m}{j}i^j(2^{k-1})^{m-j})$$

交换求和顺序。

$$-\sum_{i=0}^{m-1}\binom{m}{i}(2^{k-1})^{m-i}\sum_{j=0}^{2^{k-1}-1}(-1)^{pc(j)}j^i$$

回代 $f$ 定义式。

$$-\sum_{i=0}^{m-1}\binom{m}{i}(2^{k-1})^{m-i}f(2^{k-1},i)$$

这是可以用 ntt 优化的卷积形式。接下来考虑一般的 $n$，我们考察 $n=2^k+p(p<2^k)$ 时的情形：

$$f(2^k+p,m)=\sum_{i=0}^{p-1}(-1)^{pc(i)}(i^m-(i+2^k)^m)+\sum_{i=p}^{2^k-1}(-1)^{pc(i)}i^m$$

类似的推法。

$$\sum_{i=0}^{p-1}(-1)^{pc(i)}(i^m-\sum_{j=0}^{m}\binom{m}{j}i^j(2^k)^{m-j})+f(2^k,m)-f(p,m)$$

$$f(2^k,m)-f(p,m)-\sum_{i=0}^{p-1}(-1)^{pc(i)}\sum_{j=0}^{m-1}\binom{m}{j}i^j(2^k)^{m-j}$$

$$f(2^k,m)-\sum_{i=0}^{m}\binom{m}{i}(2^k)^{m-i}f(p,i)$$

同样是一个卷积形式，这就得到了让 $p\gets p+2^k$ 的过程。

于是把 $n$ 二进制拆分，从低到高加上每一位即可，时间复杂度 $O(m\log m\log n)$。

整个过程中只需要维护 $f(2^k,0\sim m),f(p,0\sim m)$ 两个数组，空间复杂度 $O(m)$。

```cpp
#include<bits/stdc++.h>
#define rep(i,l,r) for(int qwp=(r),i=(l);i<=qwp;i++)
#define per(i,r,l) for(int qwp=(l),i=(r);i>=qwp;i--)
using namespace std;
typedef long long ll;
constexpr int mod=998244353,M=1e5+5;
inline int red(int x){return x>=mod?x-mod:x;}
inline void inc(int &x,int y){x=red(x+y);}
inline int ksm(int a,int b,int p){a%=p;int r=1;while(b){if(b&1)r=1ll*r*a%p;a=1ll*a*a%p,b>>=1;}return r%p;}
inline int inv(int x){return ksm(x,mod-2,mod);}
int fac[M],finv[M];
inline void Init(int n){
    fac[0]=1;rep(i,1,n)fac[i]=1ll*fac[i-1]*i%mod;
    finv[n]=inv(fac[n]);per(i,n,1)finv[i-1]=1ll*finv[i]*i%mod;
}
inline int C(int n,int m){return n<m||m<0?0:1ll*fac[n]*finv[m]%mod*finv[n-m]%mod;}
const int G=3,IG=inv(G);int to[M*4];
inline void ntt(int n,int *a,bool I){
    rep(i,0,n-1)if(i<(to[i]=(to[i>>1]>>1)|(i&1?n>>1:0)))swap(a[i],a[to[i]]);
    for(int k=1;k<n;k<<=1){
        int W=ksm(I?IG:G,(mod-1)/(k<<1),mod);
        for(int i=0;i<n;i+=k<<1)for(int j=0,w=1;j<k;j++,w=1ll*w*W%mod){
            int x=a[i|j],y=1ll*a[i|j|k]*w%mod;
            a[i|j]=red(x+y),a[i|j|k]=red(x+mod-y);
        }
    }
    if(I){int t=inv(n);rep(i,0,n-1)a[i]=1ll*a[i]*t%mod;}
}
ll n;int m,x,k;
int f[M],g[M],a[M*4],b[M*4],h[M*4];
inline void mul(){
    rep(i,m+1,k-1)a[i]=b[i]=h[i]=0;ntt(k,a,0),ntt(k,b,0);
    rep(i,0,k-1)h[i]=1ll*a[i]*b[i]%mod;ntt(k,h,1);
}
int main(){
    cin.tie(0)->sync_with_stdio(0);
    cin>>n>>x>>m,n++,Init(m);for(k=1;k<=m*2;k<<=1);
    f[0]=1;if(n&1)g[0]=1;for(ll pw=2;pw<=n;pw<<=1){
        for(int i=0,t=1;i<=m;i++,t=(pw>>1)%mod*t%mod)a[i]=1ll*finv[i]*f[i]%mod,b[i]=1ll*finv[i]*t%mod;b[0]=0;
        mul();rep(i,0,m)f[i]=red(mod-1ll*h[i]*fac[i]%mod),h[i]=0;
        if(n&pw){
            for(int i=0,t=1;i<=m;i++,t=pw%mod*t%mod)a[i]=1ll*finv[i]*g[i]%mod,b[i]=1ll*finv[i]*t%mod;
            mul();rep(i,0,m)g[i]=red(f[i]+mod-1ll*h[i]*fac[i]%mod),h[i]=0;
        }
    }
    int ans=0;rep(i,0,m)inc(ans,1ll*C(m,i)*ksm(x,m-i,mod)%mod*g[i]%mod);cout<<ans<<'\n';
    return 0;
}
/*
ulimit -s 1048576
g++ -O2 -std=c++14 -static A.cpp -o %;size %;time ./% < A.in > A.out
*/
```
