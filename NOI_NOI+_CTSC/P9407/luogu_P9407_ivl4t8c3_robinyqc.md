做过最复杂的复杂度。

看到这个题的第一眼：这不就质数筛一下然后双指针吗。也就是，先把 $10^8$ 以内的质数筛出来，枚举区间右端点 $p_r$，找到满足 $\left(\sum_{i = l}^{r} p_i\right) \leq n$ 的最小的 $l$，判断是否有 $\left(\sum_{i = l}^{r} p_i\right) = n$ 即可。

仔细一想发现不是一眼题，以上做法复杂度 $O(n)$，而本题范围是 $n\leq 10^{11}$，还需要优化。

但是，可以发现，如果 $[1, 10^8]$ 以内的质数都不能凑出 $n$，那么和可以为 $n$ 的质数会在 $\Omega(10^8)$ 级别。而范围一大，数量就会小：最多 $1000$ 个 $10^8$ 级别的质数，它们的和等于 $n$。再多一定大于 $n$。

这启发我们设置一个阈值 $B$，先跑 $[1, B]$ 的质数看是否可行。如果不行，枚举质数个数 $x$（$1\leq x\leq \frac nB$），由于质数密度那套理论，质数大致是均匀的，可行的区间将会在 $\frac nx$ 左右。所以可以设置一个常数 $K$，只需要判断 $[\frac nx - K, \frac nx + K]$ 是否存在一个子区间质数和为 $n$。根据质数密度 $\frac 1{\ln n}$，$K$ 取 $x\ln n$。

怎么判断 $[L, R]$ 内是否存在子区间质数和为 $n$ 呢？显然可以类似开头的方法，筛出 $[L, R]$ 的质数，然后双指针。更具体地，枚举 $1\sim \sqrt R$ 的质数 $p$（开头筛过质数，这里可以直接用），和 Eratosthenes 筛一样，将 $[L, R]$ 内 $p$ 的倍数标记。最终未被标记的就是质数。复杂度分析和 Eratosthenes 筛一样，是 $O[(R - L)\ln\ln R]$ 的。加上前面枚举质数，总的复杂度是 $O[(R - L)\ln\ln R + \frac {\sqrt R}{\ln n}]$。

分析整个程序的复杂度：开始跑 $[1, B]$ 是 $O(B)$ 的，然后枚举 $x$，$O(\frac nB)$，判断区间是否可行，$O[x\ln n\ln\ln (\frac nx + x\ln n) + \frac {\sqrt{\frac nx + x\ln n}}{\ln n}]$。所以总复杂度是：

$$
O\left(B + \left(\frac nB\right)^2\ln n \ln\ln \left(B + \frac nB \ln n\right) + \frac {n\sqrt{B + \frac nB \ln n}}{B\ln n}\right)
$$

有点绕，可以仔细想想。恕我能力有限只能大概化成这样了，也许还存在更紧的界。你也可以理解为 $O(\text{能过})$。极值我也不会求，反正 $B = 10^8$ 稳过。


### 代码实现

实现复杂度可能和上文略有不同，但大致一样。

```cpp
#include <iostream>
#include <cstdio>
#include <vector>
#include <cstring>
#include <algorithm>
#include <bitset>
using namespace std;

#define LL long long

const int N = 100000000;

LL n;
bitset<N + 8> v;
bitset<100008> nv;
vector<int> p;

template<bool type, int len>
void solve(LL l, LL r, bitset<len>& b)
{
    if (type) {
        b.reset();
        for (LL i : p) {
            if (i * i > r) break;
            for (LL j = (l + i - 1) / i * i; j <= r; j += i) b.set(j - l);
        }
    }
    LL sum = 0, pl = l;
    for (LL i = l; i <= r; i++) {
        if (!b[i - l]) {
            sum += i;
            while (sum > n) {
                if (!b[pl - l]) sum -= pl;
                ++pl;
            }
            if (sum == n) {
                cout << max(pl, 1ll) << ' ' << i << '\n';
                exit(0);
            }
        }
    }
}

signed main() 
{
    cin >> n;
    p.reserve(min(n, (LL)N) / 14);
    v.set(1), v.set(0);
    for (int i = 2, q = min(n, (LL)N); i <= q; i++) {
        if (!v[i]) p.push_back(i);
        for (int j : p) {
            if (i * j > q) break;
            v.set(i * j);
            if (i % j == 0) break;
        }
    }
    solve<0, N + 8>(0, min(n, (LL)N), v);
    if (n > N) {
        for (int i = 1, ed = n / N; i <= ed; i++) {
            LL mid = n / i;
            solve<1, 100008>(max(1ll, mid - 50 * i), mid + 50 * i, nv);
        }
    }
    cout << "NIE\n";
    return 0;
}
```
