令 $f_i$ 表示目前已经吃了 $i$ 家店，期望要在过多长时间才能吃玩，则

$$ f_i = \sum\limits_{j=0}^i \binom{i}{j} p^{i-j} (1-p)^j g_j $$
$$ g_i = \frac{i}{n} f_i + \frac{n-i}{n} f_{i+1} + 1 $$
$$ f_i = \sum\limits_{j=0}^i \binom{i}{j} p^{i-j} (1-p)^j (\frac{j}{n} f_j + \frac{n-j}{n} f_{j+1} + 1) $$
$$ n f_i = n + (1-p)^i (i f_i + (n-i) f_{i+1}) \sum\limits_{j=0}^{i-1} \binom{i}{j} p^{i-j} (1-p)^j (j f_j + (n-j) f_{j+1}) $$
$$ f_{i+1} = \frac{n f_i - n - (1-p)^i i f_i - \sum\limits_{j=0}^{i-1} \binom{i}{j} p^{i-j} (1-p)^j (j f_j + (n-j) f_{j+1})}{(1-p)^i (n-i)} $$

那么设 $f_i = k_i ans + b_i$，有 $k_0 = 1, b_0 = 0, f_n = k_n ans + b_n = 0 \to ans = -\frac{b_n}{k_n}$，因此直接递推 $k_i,b_i$，最后直接算出 $ans$ 即可。

---

### Code:
```cpp
#include<bits/stdc++.h>
#define ll long long
#define pn putchar('\n')
#define mclear(a) memset(a,0,sizeof a)
#define fls() fflush(stdout)
#define maxn 3005
#define mod 998244353
#define int ll
using namespace std;
int re()
{
    int x=0,t=1;char ch=getchar();
    while(ch>'9'||ch<'0'){if(ch=='-')t=-1;ch=getchar();}
    while(ch>='0'&&ch<='9')x=(x<<1)+(x<<3)+(ch^48),ch=getchar();
    return t==1?x:-x;
}
int n,p;
int f[maxn],g[maxn];
int ksm(int x,int y)
{
    int ret=1;
    while(y)
    {
        if(y&1)ret=ret*x%mod;
        x=x*x%mod,y>>=1;
    }
    return ret;
}
namespace ZH
{
    int jc[maxn],inv[maxn];
    void zh_init()
    {
        jc[0]=1;
        for(int i=1;i<=n;i++)
            jc[i]=jc[i-1]*i%mod;
        inv[n]=ksm(jc[n],mod-2);
        for(int i=n;i;i--)
            inv[i-1]=inv[i]*i%mod;
    }
    int A(int x,int y)
    {
        if(x<y)return 0;
        return jc[x]*inv[x-y]%mod;
    }
    int C(int x,int y)
    {
        return A(x,y)*inv[y]%mod;
    }
}
using namespace ZH;
signed main()
{
    #ifndef ONLINE_JUDGE
    freopen("in.txt","r",stdin);
    #endif
    n=re(),p=re()*ksm(re(),mod-2)%mod;
    zh_init();
    f[0]=1;
    for(int i=0;i<n;i++)
    {
        f[i+1]=(n*f[i]-ksm(1-p,i)*i%mod*f[i])%mod;
        g[i+1]=(n*g[i]-n-ksm(1-p,i)*i%mod*g[i])%mod;
        for(int j=0;j<i;j++)
            f[i+1]=(f[i+1]-C(i,j)*ksm(p,i-j)%mod*ksm(1-p,j)%mod*(j*f[j]%mod+(n-j)*f[j+1]%mod))%mod;
        for(int j=0;j<i;j++)
            g[i+1]=(g[i+1]-C(i,j)*ksm(p,i-j)%mod*ksm(1-p,j)%mod*(j*g[j]%mod+(n-j)*g[j+1]%mod))%mod;
        f[i+1]=f[i+1]*ksm(ksm(1-p,i)*(n-i)%mod,mod-2)%mod;
        g[i+1]=g[i+1]*ksm(ksm(1-p,i)*(n-i)%mod,mod-2)%mod;
    }
    int ans=-g[n]*ksm(f[n],mod-2)%mod;
    if(ans<0)ans+=mod;
    printf("%lld",ans);
    return 0;
}
```
