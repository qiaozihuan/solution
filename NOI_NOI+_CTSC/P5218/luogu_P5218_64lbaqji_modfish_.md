## 思路
题意简单来说就是求 $\{1,2,\dots,n\}$ 有多少个子集的最大公约数为 $1$。

考虑容斥。减去最大公约数不是 $1$ 的集合数量即可。

一个显然的想法是枚举所有质数 $p$，计算有多少个集合的公约数是 $p$ 的倍数，容易看出有 $2^{\lfloor\frac{n}{p}\rfloor}$ 个，故答案减去这么多个。

这样必定是多减了的，考虑某两个质数 $p_1,p_2$ 的乘积 $p_1p_2$，最大公约数是 $p_1p_2$ 倍数的集合被 $p_1$ 和 $p_2$ 各减掉了一次，答案得加回来 $2^{\lfloor\frac{n}{p_1p_2}\rfloor}$。

对于三个、四个、更多个质数的乘积同理，所以直接给每个数定一个容斥系数即可。十分巧合的是，我们惊喜地发现，$\mu(i)$ 恰好可以作为容斥系数。所以答案为：

$$\sum_{i=1}^n\mu(i)2^{\lfloor\frac{n}{i}\rfloor}$$

数论分块套杜教筛即可。

## 代码

```cpp
#include <bits/stdc++.h>
#define ll long long

using namespace std;

const int maxn = 3e7 + 5, p = 1e9 + 7;

int pr[maxn], isp[maxn], cnt = 0, mu[maxn];
unordered_map<ll, ll> mu2;

void prime(int m){
    mu[1] = 1;
    for(int i = 2; i <= m; i ++){
        if(!isp[i]) pr[++ cnt] = i, mu[i] = p - 1;
        for(int j = 1; j <= cnt && i * pr[j] <= m; j ++){
            isp[i * pr[j]] = 1;
            if(i % pr[j]) mu[i * pr[j]] = (p - mu[i]) % p;
            else{
                mu[i * pr[j]] = 0;
                break;
            }
        }
    }
}
ll n2 = 0;
ll F(ll n){
    if(n <= n2) return mu[n];
    if(mu2.count(n)) return mu2[n];
    ll res = 0, l = 2, r;
    while(l <= n){
        r = n / (n / l);
        res = (res + (r - l + 1) % p * F(n / l) % p) % p;
        l = r + 1;
    }
    res = (p + 1 - res) % p;
    mu2[n] = res;
    return res;
}
ll qpow(ll a, ll x){
    ll res = 1;
    while(x){
        if(x & 1) res = res * a % p;
        a = a * a % p;
        x >>= 1;
    }
    return res;
}

int main(){
    ll n;
    scanf("%lld", &n);
    n2 = pow(n, 2.0 / 3.0);
    prime(n2);
    for(int i = 2; i <= n2; i ++) mu[i] = (mu[i] + mu[i - 1]) % p;
    ll l = 1, r, ans = 0;
    while(l <= n){
        r = n / (n / l);
        ans = (ans + (F(r) + p - F(l - 1)) * (qpow(2, (n / l) % (p - 1)) + p - 1) % p) % p;
        l = r + 1;
    }
    printf("%lld\n", ans);
    return 0;
}
```
