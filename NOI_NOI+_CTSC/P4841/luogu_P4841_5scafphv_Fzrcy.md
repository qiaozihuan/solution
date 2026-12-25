> 简要题意：求出 $n$ 个点的简单有标号无向连通图数目。

设 $f_i$ 表示 $i$ 个点的简单有标号无向连通图数目，$g_i$ 表示 $i$ 个点的有标号无向图数目，有 $g_i=2^{\binom{n}{2}}$。

考虑枚举 1 号点所在的连通块的大小，则有：
$$
\begin{aligned}
g_n&=\sum_{i=1}^{n}\binom{n-1}{i-1}f_ig_{n-i}\\
&=(n-1)!\sum_{i=1}^{n}\frac{f_i\times g_{n-i}}{(i-1)!(n-i)!}\\
&=(n-1)!\sum_{i=1}^{n}\frac{f_i}{(i-1)!}\times\frac{g_{n-i}}{(n-i)!}\\
\end{aligned}
$$
设 $\dfrac{g_i}{(i-1)!}$ 的生成函数为 $S$、$\dfrac{f_i}{(i-1)!}$ 的生成函数为 $F$、$\dfrac{g_{i}}{i!}$ 的生成函数为 $G$，则：
$$
S=F*G(\bmod x^{n+1})
$$
有：
$$
G=G*S^{-1}(\bmod x^{n+1})
$$
直接多项式逆、多项式乘法计算即可。

```cpp
// qwq
#include <bits/stdc++.h>
using namespace std;
typedef long long LL;
constexpr int mo=1004535809,G=3;
constexpr int N=2e6+1;
int rev[N]; LL w[N];
LL ksm(LL x,LL y){
    LL ret=1;
    for(;y;y>>=1,x=x*x%mo)
        if(y&1)ret=ret*x%mo;
    return ret;
}
void NTT(LL* a,int Len,bool ok){
    for(int i=0;i<Len;i++){
        rev[i]=(rev[i>>1]>>1)+(i&1?Len>>1:0);
        if(rev[i]>i)swap(a[rev[i]],a[i]);
    }
    for(int d=1;d<Len;d<<=1){
        LL W=ksm(G,(mo-1)/(d<<1));if(ok)W=ksm(W,mo-2);
        w[0]=1;for(int i=1;i<d;i++)w[i]=w[i-1]*W%mo;
        for(int fi=0;fi<Len;fi+=d<<1){
            int se=fi+d;
            for(int i=0;i<d;i++){
                LL a0=a[fi+i],a1=a[se+i]*w[i]%mo;
                a[fi+i]=(a0+a1)%mo,a[se+i]=(a0-a1+mo)%mo;
            }
        }
    }
    if(ok){
        LL x=ksm(Len,mo-2);
        for(int i=0;i<Len;i++)a[i]=a[i]*x%mo;
    }
}
LL X[N],Y[N];
void Mul(LL* x,LL* y,LL* z,int n,int m,int nm){
    int Len=1;while(Len<=(n+m+2))Len<<=1;
    for(int i=0;i<Len;i++)X[i]=Y[i]=0;
    for(int i=0;i<n;i++)X[i]=x[i];
    for(int i=0;i<m;i++)Y[i]=y[i];
    NTT(X,Len,0),NTT(Y,Len,0);
    for(int i=0;i<Len;i++)X[i]=X[i]*Y[i]%mo;
    NTT(X,Len,1);
    for(int i=0;i<nm;i++)z[i]=X[i];
}
LL Tmp[N];
void PolyInv(LL* a,LL* Inv,LL n){
    if(n==1){Inv[0]=ksm(a[0],mo-2);return;}
    int m=n+1>>1;PolyInv(a,Inv,m);
    Mul(Inv,Inv,Tmp,m,m,n);Mul(Tmp,a,Tmp,n,n,n);
    for(int i=0;i<n;i++)Inv[i]=(2ll*Inv[i]%mo-Tmp[i]+mo)%mo;
}
LL fac[N],ifac[N],n,f[N],g[N],I[N];
LL Get(LL x){return ksm(2,x*(x-1)/2%(mo-1));}
int main(){
    cin>>n;fac[0]=ifac[0]=1;
    for(int i=1;i<=n;i++)fac[i]=fac[i-1]*i%mo;
    ifac[n]=ksm(fac[n],mo-2);
    for(int i=n-1;i;i--)ifac[i]=ifac[i+1]*(i+1)%mo;
    for(int i=0;i<=n;i++)f[i]=Get(i)*ifac[i-1]%mo,g[i]=Get(i)*ifac[i]%mo;
    PolyInv(g,I,n+1);Mul(f,I,f,n+1,n+1,n+1);
    cout<<f[n]*fac[n-1]%mo<<'\n';
    return 0;
}
```
