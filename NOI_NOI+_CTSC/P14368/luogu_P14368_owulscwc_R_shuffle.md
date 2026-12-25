考虑说人话，就是给出一个 $[1,n]$ 的排列，求这个排列能被划分成 $K$ 个极长的上升连续段的方案数。

首先考虑提出一个多项式做法，设 $f_{i,j}$ 表示插入了 $[1,i]$，且分成了 $j$ 个连续段的方案数。考虑插入 $i+1$，不难发现只有三种情况，一种是插入到两段之间的的位置，这样会多出来一段，转移到 $f_{i+1,j+1}$，一种是插入到一段末尾，这样就不会多出来一段，转移到 $f_{i+1,j}$，一种是插入到开头，这样也会多出来一段，转移到 $f_{i+1,j+1}$。这样可以轻松拿到 49pts。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define __MY_TEST__ 0
#define int long long
inline int read()
{
    int re=0,f=1;
    char ch=getchar();
    while(!isdigit(ch)){if(ch=='-') f=-1; ch=getchar();}
    while( isdigit(ch)) re=(re<<3)+(re<<1)+(ch^48),ch=getchar();
    return re*f;
}
const int N=3005,mod=1e9+7;
int f[N][N];
signed main(){
#if __MY_TEST__
    freopen(".in","r",stdin);
    freopen(".out","w",stdout);
#endif
    ios::sync_with_stdio(0);
    cin.tie(0);cout.tie(0);
    int n=read(),k=read();
    f[0][0]=1;
    for(int i=1;i<=n;i++) for(int j=1;j<=i;j++) f[i][j]=(f[i-1][j-1]*(i-j+1)+f[i-1][j]*j)%mod;
    cout<<f[n][k]<<endl;
}
```


考虑优化一下这个不带什么脑子的暴力，

首先问题等价于考虑把 $[1,n]$ 划分成 $k$ 段进行排列，且每段内部升序，且段间不满足升序的方案数。首先不考虑段间不满足升序，问题相当于把 $n$ 个数往 $k$ 段里面塞，每个数有 $k$ 种选择，就是 $k^n$。但是这样可能导致有些段为空，考虑容斥一下，枚举哪些段为空，答案就是 $\sum\limits_{i=0}^{k-1}(-1)^i{k\choose i}(k-i)^n$

然后这样还可能导致相邻两段段间不升序的情况，所以还要再容斥，可以得到最终答案。就是欧拉数的 Worpitzky 恒等式。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define __MY_TEST__ 0
#define int long long
inline int read()
{
    int re=0,f=1;
    char ch=getchar();
    while(!isdigit(ch)){if(ch=='-') f=-1; ch=getchar();}
    while( isdigit(ch)) re=(re<<3)+(re<<1)+(ch^48),ch=getchar();
    return re*f;
}
const int N=1e5+5,mod=1e9+7;
int fac[N],inv[N];
int ksm(int a,int b)
{
    int k=1;
    while(b)
    {
        if(b&1) k*=a,k%=mod;
        a*=a,a%=mod;
        b/=2;
    }
    return k;
}
int C(int n,int m)
{
    if(n<0||m<0||n<m) return 0;
    return fac[n]*inv[m]%mod*inv[n-m]%mod;
}
signed main(){
#if __MY_TEST__
    freopen(".in","r",stdin);
    freopen(".out","w",stdout);
#endif
    ios::sync_with_stdio(0);
    cin.tie(0);cout.tie(0);
    fac[0]=inv[0]=inv[1]=1;
    for(int i=2;i<=100001;i++) inv[i]=(mod-mod/i)*inv[mod%i]%mod;
    for(int i=1;i<=100001;i++) fac[i]=fac[i-1]*i%mod,inv[i]=inv[i-1]*inv[i]%mod;
    int n=read(),k=read()-1;
    int ans=0;
    for(int j=0;j<=k;j++) ans=(ans+(j&1?mod-1:1)*C(n+1,j)%mod*ksm(k+1-j,n))%mod;
    cout<<ans<<endl;
}

```
