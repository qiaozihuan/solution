cmd 说的理论 $n^2\log n$ 做法......?

我们观察到答案为关于 $m$ 的 $n$ 次多项式后，就可以直接写出 EGF 了，大概是：

$$
F_i(x)=x\exp(G_{i-1}(x)+F_i(x))
$$
$$
G_i(x)=G_{i-1}(x)+F_i(x)
$$

$i$ 表示根的权值，$\exp$ 相当于枚举有多少个子树，这里不多加赘述。其中 $G_{i-1}$ 已知，我们可以得到两个方程组 $S_0(F_i,G_i)=0,S_1(F_i,G_i)=0$。套用二元牛顿迭代法，我们可以 $n\log n$ 解决。

二元牛顿迭代大概就是长这样的：
$$
H = \begin{bmatrix} \frac{\partial S_0}{\partial F} & \frac{\partial S_0}{\partial G} \\ \frac{\partial S_1}{\partial F} & \frac{\partial S_1}{\partial G} \end{bmatrix}
$$
$$
\begin{bmatrix} F' \\ G' \end{bmatrix} = \begin{bmatrix} F \\ G \end{bmatrix} - H^{-1}\begin{bmatrix} S_0(F,G) \\ S_1(F,G) \end{bmatrix}
$$

$F',G'$ 是模 $x^{2n}$ 意义下答案，$F,G$ 是模 $x^n$ 意义下答案，递归即可。可以用二元泰勒展开简单证明。

我们一共要做 $n$ 次，所以复杂度是 $n^2 \log n$。

最后拉格朗日插值，$n^2$ 的。

当然想想牛顿迭代的常数估计还没 $n^3$ 跑的快。

```cpp
using Poly=Math::ZPoly::Polynomial;
const int mod=998244353;
int ksm(int b,int p){int ret=1;while(p){if(p&1)ret=1ll*ret*b%mod;b=1ll*b*b%mod;p>>=1;}return ret;}
const int maxn=405;
int n,m;
int f[maxn][maxn],g[maxn][maxn],ansv[maxn],eg[maxn][maxn],dg[maxn][maxn],ef[maxn][maxn],df[maxn][maxn];
int tnum[maxn],fac[maxn],ifac[maxn],inv[maxn];
int ansp[maxn],Fp[maxn];
inline int ID(int x){return x&1?mod-1:1;}
Poly H;
inline void print(Poly x)
{
    for(int i=0;i<x.size();i++)cout<<x[i]<<' ';
    cout<<'\n';
}
pair<Poly,Poly> newton(int n)
{
    if(n==1)return {Poly({0}),Poly({0})};
    int mid=(n+1)/2;
    Poly F,G;tie(F,G)=newton(mid);
    F.resize(n),G.resize(n);
    Poly p00=Poly({1}),p01=Poly({0,mod-1})*exp(G),p10=Poly({mod-1}),p11=Poly({1});
    p00.resize(n);p01.resize(n);p10.resize(n);p11.resize(n);
    Poly detp=(p00*p11-p01*p10).inv();detp.resize(n);
    Poly nowH=H;nowH.resize(n);
    Poly S0=F-Poly({0,1})*exp(G),S1=G-F-nowH;
    S0.resize(n);S1.resize(n);
    Poly nF=F-detp*(p11*S0-p01*S1),nG=G-detp*(p00*S1-p10*S0);
    nF.resize(n),nG.resize(n);
    return {nF,nG};
}
int main()
{
    cin>>n>>m;
    tnum[0]=0;tnum[1]=1;
    for(int i=2;i<=n;i++)tnum[i]=ksm(i,i-1);
    fac[0]=ifac[0]=inv[1]=1;
    for(int i=2;i<=n;i++)inv[i]=1ll*inv[mod%i]*(mod-mod/i)%mod;
    for(int i=1;i<=n;i++)fac[i]=1ll*fac[i-1]*i%mod,ifac[i]=1ll*ifac[i-1]*inv[i]%mod;
    Poly F,G;F.resize(n+1),G.resize(n+1);
    for(int i=1;i<=n;i++)F[i]=G[i]=1ll*tnum[i]*ifac[i]%mod;ansv[1]=tnum[n];
    for(int d=2;d<=n;d++)
    {
        H=G;Poly nF,nG;
        tie(nF,nG)=newton(n+1);
        ansv[d]=1ll*nG[n]*fac[n]%mod;
        F=nF,G=nG;
    }
    Fp[0]=1;
    for(int i=0;i<=n;i++)
        for(int j=n+1;j>=0;j--)
        {
            if(j)Fp[j]=(Fp[j-1]-1ll*Fp[j]*i%mod+mod)%mod;
            else Fp[j]=(mod-1ll*Fp[j]*i%mod+mod)%mod;
        }
    
    for(int i=0;i<=n;i++)
    {
        int coef=1ll*ifac[i]*ifac[n-i]%mod*ID(n-i)%mod;
        if(!i)
        {
            for(int j=1;j<=n+1;j++)
                Fp[j-1]=Fp[j];
            Fp[n+1]=0;  
            for(int j=0;j<=n;j++)
                ansp[j]=(ansp[j]+1ll*coef*Fp[j]%mod*ansv[i]%mod)%mod;
            for(int j=n+1;j>=1;j--)
                Fp[j]=Fp[j-1];
            Fp[0]=0;
        }
        else 
        {
            for(int j=0;j<=n+1;j++)
            {
                if(!j)Fp[j]=1ll*Fp[j]*inv[i]%mod*(mod-1)%mod;
                else Fp[j]=1ll*(Fp[j]-Fp[j-1]+mod)%mod*inv[i]%mod*(mod-1)%mod;
            }
            for(int j=0;j<=n;j++)
                ansp[j]=(ansp[j]+1ll*coef*Fp[j]%mod*ansv[i]%mod)%mod;
            for(int j=n+1;j>=0;j--)
            {
                if(j)Fp[j]=(Fp[j-1]-1ll*Fp[j]*i%mod+mod)%mod;
                else Fp[j]=(mod-1ll*Fp[j]*i%mod+mod)%mod;
            }   
        }
    }
    int Ans=0;
    for(int i=0;i<=n;i++)
        Ans=(Ans+1ll*ansp[i]*ksm(m,i)%mod)%mod;
    cout<<Ans<<'\n';
}
```
