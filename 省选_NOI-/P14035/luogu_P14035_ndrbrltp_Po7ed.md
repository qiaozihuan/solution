这题何意味？只有套路的叠加。多校联考放 T4 可真是这个是这个啊！

一句话题解：

$$
\sum_{\substack{i\in[l_1,r_1]\\j\in[l_2,r_2]}}\left(\sum a_i+a_j\right)\left(\sum_{l,c}\left(\sum_x[2^l\operatorname{and}x=c]\right)\Big(2^l\operatorname{and}\gcd(p_i,s_j)^k\oplus c\Big)+(V+1)\Big((\gcd(p_i,s_j)^k \bmod 998244353)-(\gcd(p_i,s_j)^k\bmod 2^{30})\Big)\right)
$$

首先考虑经典结论 $\gcd$ 最多变化 $\log V$ 次，因为每次变化至少折半。因此 $\gcd(a_1,\dots,a_i)$ 只有 $O(\log V)$ 个连续段。后缀 $\gcd$ 同理。因此直接枚举连续段 $i\in[l_1,r_1],j\in[l_2,r_2]$ 即可。

发现我们可以直接计算满足条件的 $i,j$ 的 $a_i+a_j$ 的和，然后把这部分提出来。

剩下的式子形如对于每一个 $x\in [0,V]$，一个常数的 $k$ 次方异或 $x$ 求和。使用经典套路按位拆贡献，对于较低位直接钦定 $x$ 的第 $l$ 位为 $c$，然后即可算贡献，要乘上 $x$ 的方案数的系数。对于较高位，异或 $x$ 无法影响到，所以直接计算 $k$ 次方的高位，乘上 $V+1$ 的系数即可。

钦定某一位的 $x$ 的方案数使用类似数位 dp，或直接枚举 lcp 计算。$2^l\operatorname{and}\gcd(p_i,s_j)^k$ 使用快速幂对 $2^{l+1}$ 取模，最后取最高位即可计算。

时间复杂度 $O(n\log V+\log^4V)$。

:::success[代码]{open}
**由 ChatGPT5 理解题意和本人做法后完成，由本人调试、修改为交互题格式并检查正确性。**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;
const int MOD = 998244353;
ll modpow(ll a, ll e){
    ll r=1%MOD; a%=MOD;
    while(e){
        if(e&1) r = (__int128)r*a%MOD;
        a = (__int128)a*a%MOD; e>>=1;
    }
    return r;
}
uint64_t modpow2(uint64_t a, uint64_t e){
    uint64_t r=1, m = 1ull<<30;
    while(e){
        if(e&1) r = (unsigned __int128)r*a % m;
        a = (unsigned __int128)a*a % m; e >>= 1;
    }
    return r;
}
int calculate_sum(int N_, int K_, int U_, vector<int> A_)
{
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    int n=N_; ll k=K_; uint64_t V=U_;
    // if(!(cin>>n>>k>>V)) return 0;
    vector<uint32_t> a(n+1);
    std::copy(A_.begin(),A_.end(),a.begin()+1);
    // for(int i=1;i<=n;i++) cin>>a[i];
    vector<uint32_t> p(n+1), s(n+2);
    for(int i=1;i<=n;i++) p[i] = i==1 ? a[i] : gcd(p[i-1], a[i]);
    for(int i=n;i>=1;i--) s[i] = gcd(a[i], s[i+1]);
    const int B = 30;
    uint64_t N = V + 1;
    vector<uint64_t> ones(B);
    for(int b=0;b<B;b++){
        uint64_t cycle = 1ull<<(b+1);
        uint64_t full = N / cycle;
        uint64_t rem = N % cycle;
        uint64_t o = full * (1ull<<b);
        if(rem > (1ull<<b)) o += rem - (1ull<<b);
        ones[b] = o;
    }
    unordered_map<uint32_t, pair<ll,ll>> pref; // g -> (cnt, sumAi)
    pref.reserve(64);
    unordered_map<uint32_t, ll> W; W.reserve(1<<10);
    for(int j=2;j<=n;j++){
        uint32_t key = p[j-1];
        auto &pr = pref[key];
        pr.first += 1;
        pr.second += a[j-1];
        uint32_t sj = s[j];
        for(auto &it : pref){
            uint32_t gp = it.first;
            uint32_t g = gcd(gp, sj);
            ll cnt = it.second.first;
            ll sumA = it.second.second % MOD;
            ll add = (sumA + (cnt%MOD)*(a[j]%MOD)%MOD) % MOD;
            W[g] = (W[g] + add) % MOD;
        }
    }
    ll ans = 0;
    for(auto &it: W){
        uint32_t g = it.first;
        ll w = it.second % MOD;
        ll tmod = modpow(g, k);
        uint64_t tlow = modpow2(g, k);
        ll high = ( (N%MOD) * ((tmod - (ll)(tlow%MOD) + MOD)%MOD) ) % MOD;
        ll low = 0;
        for(int b=0;b<B;b++){
            uint64_t tb = (tlow>>b)&1ull;
            uint64_t cnt = tb ? (N - ones[b]) : ones[b];
            low = (low + ((1ll<<b)%MOD) * (cnt%MOD)) % MOD;
        }
        ll S = (high + low) % MOD;
        ans = (ans + w * S) % MOD;
    }
    return (ans%MOD+MOD)%MOD;
}
```
:::
