先考虑在两种击败 BOSS 的方式下，$k_{i,0}$ 已知时 $k_{i,1},k_{i,2}$ 的取值的方案数：

- 对于第一种方式，显然 $k_{i,1}=k_{i,2}=k_{i,0}$，方案数只有一种。
- 对于第二种方式，显然 $\frac{1}{k_{i,0}}=\frac{k_{i,1}+k_{i,2}}{k_{i,1}k_{i,2}}$。

有：
$$
k_{i,0}(k_{i,1}+k_{i,2})=k_{i,1}k_{i,2}
$$

$$
k_{i,0}^2=k_{i,1}k_{i,2}-k_{i,0}(k_{i,1}+k_{i,2})+k_{i,0}^2=(k_{i,0}-k_{i,1})(k_{i,0}-k_{i,2})
$$

所以 $(k_{i,0}-k_{i,1})|k_{i,0}^2$，$(k_{i,0}-k_{i,2})|k_{i,0}^2$，当 $k_{i,0}-k_{i,1}$ 确定时，$k_{i,2}$ 也确定了，所以 $(k_{i,1},k_{i,2})$ 的方案数为 $k_{i,0}^2$ 的因子数 $d(k_{i,0}^2)$，这个可以用筛法加上质因数分解求解，复杂度似乎是 $O(V\log\log V)$。

由于击败 BOSS 的方式只有两种，并且转移方程只和使用哪种方式击败 BOSS 有关，所以我们考虑生成函数，设 $A$ 为用第一种方式击败的 BOSS 的个数，$B$ 为用第二种方式击败的 BOSS 的个数，生成函数 $F(x)=\sum_{i=1}^{\infty}x^i$、$G(x)=\sum_{i=1}^{\infty}d(i^2)x^i$。

则答案为：
$$
[x^m]F^{A}(x)G^{B}(x)
$$
$F^{A}(x)$ 可以直接用组合意义计算，对于 $G^{B}(x)$ 直接快速幂即可。

有一个细节：由于$[x^0]G$ 为 $0$、$[x^1]G$ 为 $1$，所以我们要将多项式 $G$ 除以一个 $x$，再做多项式快速幂，最后乘上 $x^{B}$ 即可。

复杂度 $O(n\log n)$。

```cpp
// Fzrcy
#include <bits/stdc++.h>
using namespace std;
typedef long long LL;
constexpr int N=6.1e5+9;
constexpr int mod=998244353;
inline int suf(int x,int y){return (x+y)>mod?x+y-mod:x+y;}
inline int sub(int x,int y){return (x-y)<  0?x-y+mod:x-y;}
inline int pmo(int x){return x>=mod?x-mod:x;}
inline int ksm(int x,int y=mod-2){
    int ret=1;y<0&&(y+=mod-1);
    for(;y;y>>=1,x=(LL)x*x%mod)
        if(y&1)ret=(LL)ret*x%mod;
    return ret;
}
int REV[N];
inline void DFT(int*a,int len,int op){
    for(int i=1;i<len;i++)if(REV[i]>i)swap(a[REV[i]],a[i]);
    for(int d=1;d<len;d<<=1)for(int i=0,w=ksm(ksm(3,(mod-1)/(d<<1)),op);i<len;i+=d<<1)
        for(int j=0,a0,a1,W=1;j<d;j++,W=(LL)W*w%mod)
            a0=a[i+j],a1=(LL)a[i+j+d]*W%mod,a[i+j]=suf(a0,a1),a[i+j+d]=sub(a0,a1);
    if(op==-1){for(int i=0,x=ksm(len);i<len;i++)a[i]=(LL)a[i]*x%mod;}
}
inline int init(int n){
    int len=1;while(len<n)len<<=1;
    for(int i=1;i<len;i++)REV[i]=(REV[i>>1]>>1)+(i&1?len>>1:0);
    return len;
}
int NF[N<<1],NG[N<<1];
inline void mul(int*a,int*b,int A,int B,int*c,int C){
    int len=init(A+B);
    memcpy(NF,a,A<<2),memset(NF+A,0,(len-A)<<2);
    memcpy(NG,b,B<<2),memset(NG+B,0,(len-B)<<2);
    DFT(NF,len,1),DFT(NG,len,1);
    for(int i=0;i<len;i++)NF[i]=(LL)NF[i]*NG[i]%mod;
    DFT(NF,len,-1);memcpy(c,NF,C<<2);
}
int Tmp1[N];
inline void PolyInv(int*a,int n,int*b){
    if(n==1){b[0]=ksm(a[0]);return;}
    int m=(n+1)>>1;  PolyInv(a,m,b);
    mul(a,b,n,m,Tmp1,n),Tmp1[0]=sub(Tmp1[0],2);
    for(int i=0;i<n;i++)  Tmp1[i]=sub(0,Tmp1[i]);
    return mul(b,Tmp1,m,n,b,n);
}
int Tmp2[N],ninv[N];
inline void dao(int*a,int n){for(int i=0;i<n-1;i++)a[i]=(LL)a[i+1]*(i+1)%mod;a[n-1]=0;}
inline void jifen(int*a,int n){for(int i=n-1;i;i--)a[i]=(LL)a[i-1]*ninv[i]%mod;a[0]=0;}
inline void Ln(int*a,int n,int*b){PolyInv(a,n,Tmp2),memcpy(b,a,n<<2),dao(b,n),mul(b,Tmp2,n,n,b,n),jifen(b,n);}
int Tmp3[N];
inline void Exp(int*a,int n,int*b){
    if(n==1){b[0]=1;return;}
    int m=n+1>>1;Exp(a,m,b);
    for(int i=m;i<n;i++)b[i]=0;
    Ln(b,n,Tmp3);Tmp3[0]=sub(Tmp3[0],1);
    for(int i=0;i<n;i++)Tmp3[i]=sub(a[i],Tmp3[i]);
    return mul(b,Tmp3,m,n,b,n);
}
int Tmp4[N];
inline void PolyKsm(int*a,int n,int K){
    memset(Tmp4,0,n<<3);
    Ln(a,n,Tmp4);
    for(int i=0;i<n;i++)Tmp4[i]=(LL)Tmp4[i]*K%mod;
    memset(a,0,n<<2);Exp(Tmp4,n,a);
}
int n,Q,q[N],op1,op2,pr[N],pc,vis[N],ci[N],f[N],A[N],B[N];
void sieve(int n){
    vis[1]=1;f[0]=1;
    for(int i=2;i<=n;i++){
        if(!vis[i])pr[++pc]=i,ci[i]=1,vis[i]=i;
        for(int j=1;j<=pc&&i*pr[j]<=n;j++)
            if(i%pr[j])ci[i*pr[j]]=1,vis[i*pr[j]]=pr[j];
            else {ci[i*pr[j]]=ci[i]+1;vis[i*pr[j]]=vis[i]*pr[j];break;}
    }
    for(int i=2;i<=n;i++){
        int cur=1,x=i;
        while(x>1){
            cur=1ll*cur*(ci[x]*2+1)%mod;
            x/=vis[x];
        }
        f[i-1]=cur;
    }
}
int jc[N],ijc[N];
int main(){
    int Max=-2.5e5+1; cin>>n>>Q;
    ijc[0]=ijc[1]=ninv[0]=ninv[1]=jc[0]=jc[1]=1;
    for(int i=1,x;i<=n;i++) cin>>x,(x==1?op1:op2)++;
    for(int i=1;i<=Q;Max=max(Max,q[i]),i++)cin>>q[i];
    for(int i=2;i<=Max;i++)ninv[i]=(LL)ninv[mod%i]*(mod-mod/i)%mod;
    for(int i=2;i<=Max;i++)jc[i]=(LL)jc[i-1]*i%mod,ijc[i]=(LL)ijc[i-1]*ninv[i]%mod;
    if(!op1)A[0]=1;
    else{
        for(int i=0;i<=Max;i++)A[i]=(LL)jc[i+op1-1]*ijc[i]%mod*ijc[op1-1]%mod;
    }
    if(!op2)B[0]=1;
    else{
        sieve(Max+2);
        for(int i=0;i<=Max;i++)B[i]=f[i];
        PolyKsm(B,Max+1,op2);
    }
    mul(A,B,Max,Max,A,Max);
    for(int i=1;i<=Q;i++)
        printf("%d\n",q[i]<n?0:A[q[i]-n]);
    return 0;
}
```
