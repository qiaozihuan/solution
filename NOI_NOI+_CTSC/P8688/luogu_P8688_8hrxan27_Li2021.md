题意：给定 $n,m,p$，求 $(i,j)$ 的对数满足 $1 \le i \le n,0 \le j \le \min(i,m)$ 且 ${i\choose j} \equiv 0\pmod{p}$，$p$ 是质数。

观察到这个条件是一个组合数对一个质数取模后的东西，可以联想到 Lucas 定理。则

$$
{i\choose j}\equiv \prod_{k}{i_k\choose j_k}\equiv0\pmod{p}
$$

其中 $i_k,j_k$ 分别是 $i,j$ 在 $p$ 进制意义下的第 $k$ 位。

那么要想让这么多个数乘起来是 $p$ 的倍数，则其中必有一个数是 $p$ 的倍数。即存在 $k,{i_k\choose j_k}\equiv 0\pmod{p}$。

又由于 $0\le i_k,j_k<p$，则若 $i_k\ge j_k$，那么 ${i_k\choose j_k}=\frac{i_k!}{j_k!(i_k-j_k)!}$ 是正整数，而且这个东西是没有 $p$ 的质因子的。否则 ${i_k\choose j_k}=0$。即，${i_k\choose j_k}\equiv 0\pmod{p}$ 等价于 $i_k<j_k$。

存在这件事难以刻画，我们考虑容斥，现在需要求 $(i,j)$ 的对数，其中 $i,j$ 在 $p$ 进制下的每一位 $i_k,j_k$ 都满足 ${i_k\choose j_k}\not\equiv 0\pmod{p}$ 即 $i_k\ge j_k$。

那么就可以开始数位 dp 了，设 $f_{i,0/1,0/1}$ 表示从高到低考虑到前 $i$ 位，$i$ 有没有顶到头，$j$ 有没有顶到头。然后转移进行讨论：

+ $f_{i,1,1}=f_{i+1,1,1}\times[n_i\ge m_i]$。
+ $f_{i,1,0}=f_{i+1,1,1}\times\min(n_i+1,m_i)+f_{i+1,1,0}\times(n_i+1)$。
+ $f_{i,0,1}=f_{i+1,1,1}\times\max(n_i-m_i,0)+f_{i+1,0,1}\times(k-m_i)$。
+ $f_{i,0,0}=f_{i+1,1,1}\times s(n_i,m_i)+f_{i+1,1,0}\times s(n_i,k)+f_{i+1,0,1}\times s(k,m_i)+f_{i+1,0,0}\times s(k,k)$。

其中 $s(n,m)=\sum\limits_{i=0}^{n-1}\sum\limits_{j=0}^{m-1}[i\ge j]$，可以 $O(1)$ 计算。

这样就做完了，时间复杂度 $O(T\log_{k}n)$。

```cpp
#include <bits/stdc++.h>
#define N 1002
#define MOD 1000000007
#define ll long long
using namespace std;
ll dp[N][2][2],n,m,T,k,a[N],b[N];
ll f(ll n,ll m){
    if(n>=m){
        n%=MOD,m%=MOD;
        return ((m*(m+1)/2)%MOD+((n-m+MOD)%MOD)*m%MOD)%MOD;
    }else{
        n%=MOD;
        return (n*(n+1)/2%MOD);
    }
}
void solve(){
    memset(dp,0,sizeof dp);
    cin>>n>>m;ll n1=n,m1=m;
    for(int i=0;i<=63;i++){
        a[i]=n1%k;b[i]=m1%k;
        n1/=k,m1/=k;
    }
    dp[64][1][1]=1;
    for(int i=63;i>=0;i--){
        dp[i][1][1]=dp[i+1][1][1]*(a[i]>=b[i]);
        dp[i][1][0]=(dp[i+1][1][1]*min(a[i]+1,b[i])%MOD+dp[i+1][1][0]*(a[i]+1)%MOD)%MOD;
        dp[i][0][1]=(dp[i+1][1][1]*max(a[i]-b[i],0ll)%MOD+dp[i+1][0][1]*(k-b[i])%MOD)%MOD;
        dp[i][0][0]=(dp[i+1][1][1]*f(a[i],b[i])%MOD+dp[i+1][1][0]*f(a[i],k)%MOD+dp[i+1][0][1]*f(k,b[i])%MOD+dp[i+1][0][0]*f(k,k)%MOD)%MOD;
    }
    ll ans=((f(n+1,m+1)-dp[0][1][1]-dp[0][1][0]-dp[0][0][1]-dp[0][0][0])%MOD+MOD)%MOD;
    cout<<ans<<"\n";
}
int main(){
    ios::sync_with_stdio(0);
    cin>>T>>k;
    while(T--)  solve();
    return 0;
}
```
