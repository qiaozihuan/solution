考虑生成函数，设 $[z^n]F=\sum_{i=1}^{n}a_{i}^{n}$，有：
$$
\begin{aligned}
F(z)&=\sum_{i=0}^{\infty}\sum_{j=1}^{n}a_{j}^iz^i\\
&=\sum_{j=1}^{n}\sum_{i=0}^{\infty}a_{j}^iz^i\\
&=\sum_{j=1}^{n}\sum_{i=0}^{\infty}(a_{j}z)^i\\
&=\sum_{i=1}^{n}\frac{1}{1-a_{i}z}\\
&=\frac{\sum_{i=1}^{n}\prod_{j\ne i}(1-a_{j}z)}{\prod_{i=1}^{n}(1-a_{i}z)}\\
\end{aligned}
$$
显然分子分母均可以用大力分治 NTT，在 $O(n\log^2n)$ 的复杂度求出，然后多项式求逆即可。

这里介绍一个不同解法，首先我们有 $(\ln(x))'=\frac{1}{x}$，所以：
$$
\begin{aligned}
&\sum_{i=1}^{n}\frac{1}{1-a_{i}z}\\
=&\sum_{i=1}^{n}(1-\frac{-a_{i}z}{1-a_{i}z})\\
=&\sum_{i=1}^{n}(1-z(\ln(1-a_{i}z))')\\
=&n-z\sum_{i=1}^{n}(\ln(1-a_{i}z))'\\
=&n-z(\sum_{i=1}^{n}\ln(1-a_{i}z))'\\
=&n-z(\ln(\prod_{i=1}^{n}1-a_{i}z))'\\
\end{aligned}
$$
我们可以在 $O(n\log^2n)$ 的复杂度求出 $\prod_{i=1}^{n}(1-a_{i}z)$，然后多项式 ln、求导即可，复杂度仍然是 $O(n\log^2n)$。

```cpp
// Fzrcy
#include <bits/stdc++.h>
#define cint const int&
using namespace std;
typedef long long LL;
constexpr int Mod=998244353,N=8e5+9;
inline int suf(int x,cint y){return (x+=y)>=Mod?x-Mod:x;}
inline int sub(int x,cint y){return (x-=y) <  0?x+Mod:x;}
inline int ksm(int x,int y=Mod-2){
    int ret=1;
    for(;y;y>>=1,x=(LL)x*x%Mod)
        if(y&1)ret=(LL)ret*x%Mod;
    return ret;
}
int REV[N],W[N];
inline void DFT(int*a,cint Len,bool fl){
    for(int i=1;i<Len;i++)if(REV[i]>i)swap(a[REV[i]],a[i]);
    for(int d=1;d<Len;d<<=1){
        int w=ksm(3,(Mod-1)/(d<<1));if(fl)w=ksm(w);W[0]=1;
        for(int i=1;i<d;i++)W[i]=(LL)W[i-1]*w%Mod;
        for(int i=0;i<Len;i+=d<<1){
            for(int j=0;j<d;j++){
                int a0=a[i+j],a1=(LL)a[i+j+d]*W[j]%Mod;
                a[i+j]=suf(a0,a1), a[i+j+d]=sub(a0,a1);
            }
        }
    }
    if(fl){
        int x=ksm(Len);
        for(int i=0;i<Len;i++)a[i]=(LL)a[i]*x%Mod;
    }
}
int NTT_F[N],NTT_G[N];
inline void Mul(int*a,int*b,int al,int bl,int*c,int cl){
    int len=1;while(len<=(al+bl+1))len<<=1;
    for(int i=1;i<len;i++)REV[i]=(REV[i>>1]>>1)+(i&1?len>>1:0);
    memset(NTT_F,0,len<<2),memcpy(NTT_F,a,al<<2);
    memset(NTT_G,0,len<<2),memcpy(NTT_G,b,bl<<2);
    DFT(NTT_F,len,0),DFT(NTT_G,len,0);
    for(int i=0;i<len;i++)NTT_F[i]=(LL)NTT_F[i]*NTT_G[i]%Mod;
    DFT(NTT_F,len,1),memcpy(c,NTT_F,cl<<2);
}
int Tmp1[N];
inline void PolyInv(int*a,int n,int*inv){
    if(n==1){inv[0]=ksm(a[0]);return;}
    int m=(n+1)>>1;  PolyInv(a,m,inv);
    Mul(a,inv,n,m,Tmp1,n),Tmp1[0]=sub(Tmp1[0],2);
    for(int i=0;i<n;i++)  Tmp1[i]=sub(0,Tmp1[i]);
    return Mul(inv,Tmp1,m,n,inv,n);
}
int Tmp2[N],ninv[N];
inline void dao(int*a,int n){for(int i=0;i<n-1;i++)a[i]=(LL)a[i+1]*(i+1)%Mod;a[n-1]=0;}
inline void jifen(int*a,int n){for(int i=n-1;i;i--)a[i]=(LL)a[i-1]*ninv[i]%Mod;a[0]=0;}
inline void Ln(int*a,int n,int*b){PolyInv(a,n,Tmp2),memcpy(b,a,n<<2),dao(b,n),Mul(b,Tmp2,n,n,b,n),jifen(b,n);}
int Tmp3[N];
inline void Exp(int*a,int n,int*b){
    if(n==1){b[0]=1;return;}
    int m=n+1>>1;Exp(a,m,b);
    for(int i=m;i<n;i++)b[i]=0;
    Ln(b,n,Tmp3);Tmp3[0]=sub(Tmp3[0],1);
    for(int i=0;i<n;i++)Tmp3[i]=sub(a[i],Tmp3[i]);
    return Mul(b,Tmp3,m,n,b,n);
}
typedef vector<int> V;
inline V Mul(const V&A,const V&B){
    int len=1,al=A.size(),bl=B.size();while(len<=(al+bl+1))len<<=1;
    for(int i=1;i<len;i++)REV[i]=(REV[i>>1]>>1)+(i&1?len>>1:0);
    memset(NTT_F,0,len<<2);for(int i=0;i<al;i++)NTT_F[i]=A[i];
    memset(NTT_G,0,len<<2);for(int i=0;i<bl;i++)NTT_G[i]=B[i];
    DFT(NTT_F,len,0),DFT(NTT_G,len,0);
    for(int i=0;i<len;i++)NTT_F[i]=(LL)NTT_F[i]*NTT_G[i]%Mod;
    DFT(NTT_F,len,1);V z(al+bl-1,0);
    for(int i=0;i<z.size();i++)z[i]=NTT_F[i];
    return z;
}
int T,n,a[N],A[N],Tmp[N];
inline V solve(int l,int r){
    if(l==r)return {1,(Mod-a[l])%Mod};int m=l+r>>1;
    return Mul(solve(l,m),solve(m+1,r));
}
int main(){
    ninv[0]=ninv[1]=1;
    for(int i=2;i<N;i++)ninv[i]=(LL)ninv[Mod%i]*(Mod-Mod/i)%Mod;
    for(scanf("%d",&T);T--;){
        scanf("%d",&n);for(int i=1;i<=n;i++)scanf("%d",&a[i]),a[i]%=Mod;
        V ret=solve(1,n);for(int i=0;i<=n;i++)A[i]=ret[i];
        Ln(A,n+1,Tmp);dao(Tmp,n+1);
        for(int i=0;i<n;i++)Tmp[i]=(Mod-Tmp[i])%Mod;
        for(int i=n;i>=1;i--)Tmp[i]=Tmp[i-1];Tmp[0]=n;
        int ans=0;for(int i=1;i<=n;i++)ans^=Tmp[i];
        cout<<ans<<endl;
    }
    return 0;
}
```
