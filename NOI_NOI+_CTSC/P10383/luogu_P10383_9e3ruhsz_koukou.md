好有趣的题，学到了。

考虑将这个分数对一个大质数取模，保证它在模意义下唯一，如 $9000000000000000041$。另外还要尽量小一点，可以使用 `__int128` 存下，这样不用写高精度。

设这个分数的值为 $V$，此时应该有 $p\equiv V\cdot q\pmod{mod}$。

因为我们的模数 $\ge(3\times10^9)^2$，所以这个方程的解唯一。

:::info[证明]
不妨假设有一对 $x\equiv V\cdot y\pmod{mod}$，那么应该有 $xq\equiv yp\pmod{mod}$，但是因为左右两边都严格 $<mod$，所以有 $xq=yp$，即 $\frac xy=\frac pq$。

所以任意找出一对 $x,y$ 约分之后就是答案。
:::

考虑类似 BSGS 的方法求这个东西，设 $y=aB+b$，其中 $0\le a,b<B$，且 $B^2>3\times10^9$，如 $55000$。

带入 $x\equiv V\cdot y\pmod{mod}$，得 $x\equiv a(VB)+bV\pmod{mod}$。

枚举 $a(VB)$，丢进一个数组，排序，然后我们发现它要求 $a(VB)$ 和 $-bV$ 在模意义下差不超过 $3\times10^9$，直接二分查表即可，注意处理绕环的情况。

因为 $mod$ 极大，一个区间内期望点数约等于 $0$，所以这个很快。时间复杂度 $O(n+m+B\log B)$。

:::success[Code]
```cpp line-numbers
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
typedef __int128 i128;
typedef unsigned long long ull;
const int B = 55000;
const ull lim = 3e9;
const ull mod = 9000000000000000041;
int n, m;
i128 V, K;
pair<i128, int> cnt[B];
static char ibuf[1 << 26];
static int ip = 0, il = 0;
inline char gc()
{
    if(ip == il)
    {
        il = fread(ibuf, 1, sizeof(ibuf), stdin), ip = 0;
        if(!il) return 0;
    }
    return ibuf[ip++];
}
ull readU64()
{
    ull x = 0;
    char c = gc();
    while(c < '0' || c > '9') c = gc();
    while(c >= '0' && c <= '9') x = x * 10 + c - '0', c = gc();
    return x;
}
bool check(i128 x, i128 y)
{
    if(!x || !y || x > lim || y > lim) return 0;
    i128 g = __gcd(x, y);
    printf("%llu %llu\n", (ull)(x / g), (ull)(y / g));
    return 1;
}
bool query()
{
    for(int b = 0; b < B; b++)
    {
        i128 bv = b * V % mod;
        i128 t = bv ? mod - bv : 0;
        auto it = lower_bound(cnt, cnt + B, make_pair(t, -1));
        for(int i = it - cnt; i < B; i++)
        {
            if(cnt[i].first - t > lim) break;
            i128 x = cnt[i].first - t;
            int a = cnt[i].second;
            if(check(x, (i128)a * B + b)) return 1;
        }
        if(t >= mod - lim)
        {
            i128 bound = t - (mod - lim);
            for(int i = 0; i < B && cnt[i].first <= bound; i++)
            {
                i128 x = mod - t + cnt[i].first;
                int a = cnt[i].second;
                if(check(x, (i128)a * B + b)) return 1;
            }
        }
    }
    return 0;
}
int main()
{
    n = readU64(), m = readU64();
    (void)readU64();
    auto qpow = [](i128 x, i128 y)
    {
        i128 res = 1;
        while(y)
        {
            if(y & 1) res = res * x % mod;
            x = x * x % mod;
            y >>= 1;
        }
        return res;
    };
    i128 num = 1, den = 1;
    for(int i = 0; i < n; i++) num = num * readU64() % mod;
    for(int i = 0; i < m; i++) den = den * readU64() % mod;
    V = num * qpow(den, mod - 2) % mod, K = V * B % mod;
    for(int i = 0; i < B; i++) cnt[i] = {i * K % mod, i};
    sort(cnt, cnt + B);
    if(!query()) printf("%llu 1\n", (ull)V);
    return 0;
}
```
:::
