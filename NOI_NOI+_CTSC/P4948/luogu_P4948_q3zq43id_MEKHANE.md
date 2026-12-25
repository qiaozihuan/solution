关于 $i^k$ 以及与 $i$ 有关的重要的处理方法。考虑分成两种情况讨论：

1. $a>1$

重点在于将 $i$ 变为 $i+1$ 然后将多余的项单独取出（扰动技巧），然后二项式展开，最后根据等式进行递推。记 $S_j=\sum_{i=1}i^ja^i$，那么有：

$$S_k=\sum_{i=1}^n i^ka^i=\sum_{i=1}^n(i+1)^ka^{i+1}-(n+1)^ka^{n+1}+a$$

前半部分二项式展开，提出一个 $a$ 变为 ：

$$\sum_{i=1}^n\sum_{j=0}^k\binom{k}{j}i^ja^{i+1}=\sum_{j=0}^k\binom{k}{j}S_j$$

因为 $a>1$ 导致左右两边 $S_k$ 系数不同，可以移项递推。

2. $a=1$

虽然 $a=1$ 导致我们系数相等消掉了，但是 $k-1$ 的系数没有消掉，也即：如果我们将上面的推导中 $k$ 替代为 $k+1$，那么最后也可得到递推式。

当然还有更简单的做法，因为 $\sum_{i=1}^ni^k$ 是关于 $n$ 的 $k+1$ 次多项式，所以可以插值。

```cpp
#include<bits/stdc++.h>
#define int long long
#define rep(i,j,k) for(int i=j;i<=k;i++)
using namespace std;
const int N=2005,mod=1e9+7;
int n,a,k,S[N],c[N][N];
int ksm(int x,int k){
    int res=1;
    for(;k;k/=2,x=x*x%mod) if(k&1) res=res*x%mod;
    return res;
}
signed main(){
    ios::sync_with_stdio(false);
    cin>>n>>a>>k;
    rep(i,0,N-1){c[i][0]=1; rep(j,1,i) c[i][j]=(c[i-1][j]+c[i-1][j-1])%mod;}
    if(a==1){
        S[0]=n%mod;
        rep(i,1,k){
            int sum=0;
            rep(j,0,i-1) sum=(sum+c[i+1][j]*S[j]%mod)%mod;
            sum=(mod-sum+ksm((n+1)%mod,i+1)-1)%mod;
            S[i]=sum*ksm(i+1,mod-2)%mod; 
        }cout<<S[k];
    }
    if(a>1){
        S[0]=(ksm(a,n+1)-a+mod)*ksm(a-1,mod-2)%mod;
        rep(i,1,k){
            int sum=0;
            rep(j,0,i-1) sum=(sum+c[i][j]*S[j]%mod)%mod;
            sum=(mod-sum+ksm((n+1)%mod,i)*ksm(a,n)%mod-1)%mod;
            S[i]=sum*a%mod*ksm(a-1,mod-2)%mod;
        }cout<<S[k];
    }
}
```
