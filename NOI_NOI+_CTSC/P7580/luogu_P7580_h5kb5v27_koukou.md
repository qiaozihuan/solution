:::info[狄利克雷卷积]{open}
设 $f$ 和 $g$ 都是两个数论函数（定义域为正整数），他们的狄利克雷卷积 $h=f*g$ 定义为：

$$
h(n)=(f*g)(n)=\sum_{d|n}f(d)g(\frac nd)
$$

它满足交换律结合律等性质。你可以用它来推导莫比乌斯反演之类的东西。
:::

注意到本题的式子很像一个狄利克雷卷积状物，我们不妨令

$$
g(d)=\prod_{i=1}^{k_d}{C_{c_{d,i}+m}^{m}}
$$

那么有 $f=a*g$。

我们显然有 $g$ 是积性函数，那么配合线性筛可以做到 $O(n)$ 预处理。

但是直接算贡献去做是 $O(n\log n)$ 的，被出题人[卡掉了](https://www.luogu.com.cn/record/297310427)。

考虑类似 P5495 的做法，$d|x$ 即 $d$ 和 $x$ 的唯一分解中都有 $d$ 的指数 $\le x$ 的指数，于是每个质因子间互不干扰，对每个质数维度做一次卷积即可。可以理解为一个带系数的高维前缀和。注意这本质是 01 背包所以我们需要倒序枚举。

然后因为这样 $g$ 函数里面的参数都是质数，直接用组合数计算即可，不需要预处理。

类似埃氏筛的时间复杂度分析可得这是 $O(n \log\log n)$ 的。

:::success[代码]
```cpp line-numbers
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
typedef unsigned int uint;
const int N = 1e7 + 5;
const int M = 1e5 + 30;
const int mod = 998244353;
uint seed;
bool isp[N];
vector<int> prime;
int n, m, f[N], fac[M], inv[M];
inline uint get()
{
	seed ^= seed << 13;
	seed ^= seed >> 17;
	seed ^= seed << 5;
	return seed;
}
ll qpow(ll x, ll y)
{
    ll res = 1;
    while(y)
    {
        if(y & 1) res = res * x % mod;
        x = x * x % mod;
        y >>= 1;
    }
    return res;
}
void init()
{
    fac[0] = 1;
    for(int i = 1; i < M; i++) fac[i] = 1ll * fac[i - 1] * i % mod;
    inv[M - 1] = qpow(fac[M - 1], mod - 2);
    for(int i = M - 2; i >= 0; i--) inv[i] = 1ll * inv[i + 1] * (i + 1) % mod;
    for(int i = 2; i <= n; i++)
    {
        if(!isp[i]) prime.push_back(i);
        for(auto x : prime)
        {
            if(1ll * i * x > n) break;
            isp[i * x] = 1;
            if(i % x == 0) break;
        }
    }
    return;
}
int main()
{
    ios::sync_with_stdio(0);
    cin.tie(0);cout.tie(0);
    // freopen(".in", "r", stdin);
    // freopen(".out", "w", stdout);
	cin >> n >> m >> seed;
    for(int i = 1; i <= n; i++) f[i] = get() % mod;
    init();
    auto C = [&](int _n, int _m) -> int
    {
        if(_m < 0 || _m > _n) return 0;
        return 1ll * fac[_n] * inv[_m] % mod * inv[_n - _m] % mod;
    };
    for(auto x : prime)
    {
        for(int i = n / x; i >= 1; i--)
        {
            for(ll j = 1ll * x * i, cnt = 1; j <= n; j *= x, cnt++) f[j] = (f[j] + 1ll * f[i] * C(cnt + m, m) % mod) % mod;
        }
    }
    int ans = 0;
    for(int i = 1; i <= n; i++) ans ^= f[i];
    cout << ans;
    return 0;
}
```
:::
