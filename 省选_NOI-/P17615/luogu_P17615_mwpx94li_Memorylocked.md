[更好的阅读体验~](https://www.cnblogs.com/Memorylocked/p/23208664 "更好的阅读体验~")

## 思路

设 $q = \lfloor m/a \rfloor$，$r = m \bmod a$，则 $m = qa + r$。  
注意到递归调用 `inv(r, m)` 要求 $r$ 在模 $m$ 下可逆，即 $\gcd(r, m) = 1$。  
因为 $r = m - qa$，所以
$$
\gcd(r, m) = \gcd(m - qa, m) = \gcd(qa, m) = \gcd(q, m)
$$

因此，算法对所有与 $m$ 互质的 $a$ 都正确的充要条件是：
$$
\forall 1 \le a < m,\ \gcd(a,m)=1 \implies \gcd\left(\left\lfloor \frac{m}{a} \right\rfloor, m\right) = 1.
$$

我们通过分析上述条件（分类讨论 $m$ 的质因数分解），可以发现满足条件的合数 $m$ 只有以下五种形式：

1. $m = 4$
2. $m = 6$
3. $m = 10$
4. $m = p^2$，其中 $p$ 为奇素数
5. $m = p(2p+1)$，其中 $p$ 为奇素数且 $2p+1$ 也是素数

**“证明”**：
- 若 $m$ 是偶数：只有 $4,6,10$ 可行。$4$ 是 $2^2$；$6=2\times3$；$10=2\times5$。其他偶数要么含 $2^3$ 及以上，要么是 $2$ 乘以较大的素数或合数，均可构造出与 $m$ 不互质的商 $\lfloor m/a \rfloor$。
- 若 $m$ 是奇数：
  - 若 $m = p^k$，只有 $k=2$（即 $p^2$）可行，$k \ge 3$ 时失败。
  - 若 $m$ 有至少两个不同奇素因子，设最小素因子为 $p$，另一个为 $q$。可以证明当且仅当 $q = 2p+1$ 且 $q$ 为素数时，$m = p(2p+1)$ 满足条件。其他情况都可以构造反例。

因此，我们只需要预处理出所有不超过 $10^{14}$ 的上述形式的数。

这里我们可以用线性筛求出 $[2, N]$ 内的所有素数，其中 $N = 1.5 \times 10^7$。因为 $p^2 \le 10^{14} $ 所以 $p \le 10^7$，而 $p(2p+1) \le 10^{14} $ 所以 $ p \approx 7 \times 10^6$，因此 $1.5 \times 10^7$ 就足够。

时间复杂度是 $O(N \log \log N + T \log Q)$，这里的 $Q$ 大约为 $7 \times 10^5$，于是我们就成功地~~水~~通过这道题啦！

## 代码

```cpp
#include <bits/stdc++.h>
using namespace std;
const long long inf=0x3f3f3f3f3f3f3f3f;
int prime[1500002];
long long ans[2000005];
bool vis[15000002];
int main(){
    ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
    int cnt=0,cnt2=0;
    for(int i=2;i<=15000000;i++){
        if(!vis[i])prime[cnt++]=i;
        for(int j=0;j<cnt&&1LL*i*prime[j]<=15000000;j++){
            vis[i*prime[j]]=1;
            if(i%prime[j]==0)break;
        }
    }
    ans[cnt2++]=4,ans[cnt2++]=6,ans[cnt2++]=10;
    for(int k=0;k<cnt;k++){
        int p=prime[k];
        if(p==2)continue;
        long long p2=1LL*p*p,q=2LL*p+1;
        if(p2<=inf)ans[cnt2++]=p2;
        if(q<=15000000&&!vis[q]){
            long long m=1LL*p*q;
            if (m<=inf)ans[cnt2++]=m;
        }
    }
    sort(ans,ans+cnt2);
    int cnt3=0,T;
    for (int i=0;i<cnt2;i++)if(i==0||ans[i]!=ans[i-1])ans[cnt3++]=ans[i];
    cnt2=cnt3;
    cin>>T;
    while(T--){
        long long qwq;
        cin>>qwq;
        int l=0,r=cnt2;
        while(l<r){
            int mid=(l+r)>>1;
            if(ans[mid]<=qwq)l=mid+1;
            else r=mid;
        }
        cout<<l;
    }
    return ( 0 - 0 );
}
```
