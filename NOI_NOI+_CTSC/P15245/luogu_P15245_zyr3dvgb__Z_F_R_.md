发掘性质，发现：
- 将一个 $x$ 乘 $2$ 后不会连续执行两次加 $1$，不然可以调整至乘 $2$ 前。

  于是最优操作方案会形如：先令 $x \gets x'$，$y \gets y'$，然后通过在 $x, y$ 后加 $0/1$ 来使 $x, y$ 相等。
- $x, y$ 只有一个数可能会执行乘 $2$ 操作。

  显然在两个数后面同时加一位不优。

不妨令 $x$ 不会执行乘 $2$ 操作，发现操作后 $x'$ 应当和 $y'$ 的一个前缀对齐。那么不妨先枚举前缀长度，然后再考虑 $y$ 剩下的后缀，发现只有恰好一个后缀都发生进位的情况是有用的，那么可以做到单次 $O(\log^2 V)$。

进一步观察，记 $f(x) = \lfloor \log_2 x \rfloor$，发现当 $f(x')$ 和选取的 $y'$ 的前缀 $z$ 的 $f(z)$ 差大于 $1$ 时是显然不优的，所以复杂度降低至 $O(\log V)$。

然后考虑优化枚举进位后缀的过程，发现后缀一定要满足这个后缀前面的位是 $0$，这也意味着你往前推一个后缀就要带来形如 $2^p$ 的额外代价，而你如果什么都不干也能只有 $O(\log V)$ 的额外代价，于是只用枚举 $O(\log \log V)$ 个后缀，但是常数较大难以通过。

进一步的，发现后缀长度超过 $\log \log V$ 的情况只有一种，而后缀长度不超过 $\log \log V$ 的情况不会对枚举的 $z$ 产生影响，那么可以对可能的 $O(\log V)$ 个数预处理，那么单次询问可以做到 $O(1)$。

```cpp
#include <bits/stdc++.h>
#define ll long long
#define C(x) __builtin_popcountll(x)
using namespace std;
const ll inf = 2e18;
ll p[8][1000];
ll D(ll x) { return x ? 63 - __builtin_clzll(x) : -1ll; }
void init(int c, int t) {
    ll i, j; 
    for(i = 0; i < 128; i++) {
        p[0][i] = C(i);
        for(j = 0; j <= 6; j++) {
            ll dt = (1ll << j) - (i & ((1ll << j) - 1)); p[j + 1][i] = p[j][i];
            if(i + dt < 128) p[j + 1][i] = min(p[j + 1][i], dt + C(i + dt));
        }
    }
}
inline ll Calc(ll d, ll x) {
    ll res = C(x >> 7) + p[min(7ll, d)][x & 127], dt = 128 - (x & 127);
    if(d > 6 && x + dt < (1ll << d)) res = min(res, dt + C(x + dt));
    return res;
}
inline ll Solve(ll x, ll y, ll d) {
    ll res = inf, t = max(x, y >> d);
    res = min(res, t - x + max((t << d) - y, 0ll) + (t == (y >> d) ? Calc(d, y & ((1ll << d) - 1)) : 0ll));
    res = min(res, t + 1 - x + ((t + 1) << d) - y);
    return res + d;
}
ll binary(ll x, ll y) {
    ll dx = D(x), dy = D(y);
    if(dx == dy) return min(Solve(x, y, 0), min(Solve(x, y, 1), Solve(y, x, 1)));
    return min(Solve(x, y, dy - dx), min(Solve(x, y, dy - dx - 1), Solve(x, y, dy - dx + 1)));
}
```
