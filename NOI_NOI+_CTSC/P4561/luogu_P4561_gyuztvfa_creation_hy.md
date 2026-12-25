~~这也能紫是吧~~

考虑相同数字的相对关系不管怎么排都是对的，于是最终答案即为：

$$\dfrac{(n+m)!}{\prod a_i!}$$

然后来看怎么加数字，对于 $a_i$ 来说，把它加一会使答案多除以 $a_i+1$，于是应该优先加出现次数最小的。看一眼数据范围，最终复杂度看上去应该是 $O(\sum n\log n)$ 这样的。

把出现次数相同的数字放到一起考虑即可。记 $c_i$ 表示 $[L,R]$ 中出现次数为 $i$ 的有多少个数，显然最开始给你的每个数出现次数最多为 $n$。然后遍历一遍这个数组，如果还没放完（$m>0$）就把 $c_i$ 的数分别再放一次。

即 `c[i+1]+=c[i],m-=c[i],c[i]=0`。

最后如果全都出现 $n$ 次了还没放完，那就算一下最后会放到多少次，即 $\lfloor\dfrac{m}{c_n}\rfloor$。

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N = 2e5 + 5;
const int M = 1e7 + 2e5 + 1;
const int mod = 998244353;
int T, n, m, L, R, a[N], c1[N], c2[N], tot;
ll fac[M + 5], inv[M + 5];
inline ll qpow(ll x, ll y)
{
    ll res = 1;
    while (y)
    {
        if (y & 1)
            res = res * x % mod;
        x = x * x % mod;
        y >>= 1;
    }
    return res;
}
int main()
{
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    fac[0] = 1;
    for (int i = 1; i <= M; i++)
        fac[i] = fac[i - 1] * i % mod;
    inv[M] = qpow(fac[M], mod - 2);
    for (int i = M; i; i--)
        inv[i - 1] = inv[i] * i % mod;
    cin >> T;
    while (T--)
    {
        cin >> n >> m >> L >> R, tot = n + m;
        for (int i = 1; i <= n; i++)
            cin >> a[i];
        sort(a + 1, a + 1 + n), a[n + 1] = -1;
        c2[0] = R - L + 1;
        for (int i = 1, cur = 0; i <= n + 1; i++)
            if (a[i] == a[i - 1] || i == 1)
                cur++;
            else if (L <= a[i - 1] && a[i - 1] <= R)
                c2[cur]++, c2[0]--, cur = 1;
            else
                c1[cur]++, cur = 1;
        for (int i = 0; i < n; i++)
            if (m <= c2[i])
            {
                c2[i + 1] += m, c2[i] -= m, m = 0;
                break;
            }
            else
                m -= c2[i], c2[i + 1] += c2[i], c2[i] = 0;
        ll ans = fac[tot];
        if (!m)
            for (int i = 2; i <= n; i++)
                (ans *= qpow(inv[i], c1[i] + c2[i])) %= mod;
        else
        {
            for (int i = 2; i <= n; i++)
                (ans *= qpow(inv[i], c1[i])) %= mod;
            int k = m / c2[n], d = m - k * c2[n];
            (ans *= qpow(inv[n + k], c2[n] - d) * qpow(inv[n + k + 1], d) % mod) %= mod;
        }
        cout << ans << '\n';
        for (int i = 1; i <= n + 1; i++)
            c1[i] = c2[i] = 0;
    }
    return 0;
}
```
