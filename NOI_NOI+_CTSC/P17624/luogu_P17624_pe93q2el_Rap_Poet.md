这是简单题啊。

-----
你考虑不含根节点的集合 $S$ 怎么求 $S$ 中所有点都是叶子的方案数，设 $|S|=j$，显然剩下 $n-j$ 个点构成一棵有根树，方案数为 $(n-j)^{n-j-2}$，然后 $S$ 中的每个节点都可以在 $n-j$ 个点中任意选择父节点，即 $(n-j)^j$，所以总方案数为 $(n-j)^{n-2}$，因此固定大小为 $j$ 的集合可能的树有 $\binom{n-1}{j}(n-j)^{n-2}$.

设 $R=\left\lfloor\frac{n}{2}\right\rfloor+1$，接下来你考虑容斥算叶子节点数至少为 $R$ 的树的数量，你考虑恒等式 $\sum_{i=R}^{|L|} (-1)^{i-R}\binom{i-1}{R-1}\binom{|L|}{i}=[|L|\ge R]$，因此这个东西算出来即为 $\sum_{i=R}^{n-1} (-1)^{i-R}\binom{i-1}{R-1}\binom{n-1}{i}(n-i)^{n-2}$，这就做完了。

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
const ll mod=998244353;
ll T,n,fac[100005],inv[100005],ans;
ll qpow(ll a,ll b,ll ans=1){
    while(b){
        if(b&1) ans=ans*a%mod;
        a=a*a%mod,b>>=1;
    } return ans;
} void init(){
    fac[0]=inv[0]=1;
    for(int i=1;i<=100000;i++)
        fac[i]=fac[i-1]*i%mod,inv[i]=qpow(fac[i],mod-2);
} ll C(ll n,ll m){ return n<m || n<0 || m<0?0:fac[n]*inv[m]%mod*inv[n-m]%mod; }
void solve(){
    cin >> n,ans=0;
    if(n<=2) return cout << (n==1) << '\n',void();
    for(int i=n/2+1;i<n;i++){
        ll Ans=C(n-1,i)*C(i-1,n/2)%mod*qpow(n-i,n-2)%mod;
        ans=(((i+n/2+1)%2==0)?(ans+Ans)%mod:(ans+mod-Ans)%mod);
    } cout << ans << '\n';
} int main(){
    ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
    cin >> T,init(); while(T--) solve(); return 0;
}
```
