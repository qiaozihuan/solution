提供一种奇奇怪怪的 $\mathcal O(\pi(a_k)\sqrt n\log^2 n)$ 的做法，虽然复杂度上过不去，但是实在是跑不满，所以卡常后勉强可以通过本题。

下面用 $p_i$ 表示第 $i$ 个质数。

首先，题目要求第 $k$ 大，自然二分答案，于是就需要求出比二分到的 $mid$ 大的伪光滑数有多少个。

差分后就是需要对于 $n$ 求出 $1\sim n$ 中伪光滑数的个数。首先枚举伪光滑数的最大质因子，记为 $p_k$，于是最大质因子为 $p_k$ 的伪光滑数在除以 $p_k$ 后，要满足的条件就变成了不存在大于 $p_k$ 的质因数，同时质因子分解后的项数 $c$ 使 $p_k^c\le n$。

考虑 dp，设 $f(n,i,j)$ 表示 $1\sim n$ 中最大质因子不超过 $p_i$，并且分解项数不超过 $j$ 的数的个数。转移时枚举 $p_i$ 的幂次，有

$$f(n,i,j)=\sum_{c\ge0,p_i^c\le n}f\left(\left\lfloor\frac n{p_i^c}\right\rfloor,i-1,j-c\right)$$

这样第一维只会访问到 $\lfloor\frac nd\rfloor$ 这样的值，一共有 $\mathcal O(\sqrt n)$ 个。于是记忆化递归转移可以做到 $\mathcal O(\pi(a_k)\sqrt n\log n)$。单次询问时，虽然要枚举最大质因子，但是这不会改变复杂度，单次查询复杂度为 $\mathcal O(\pi(a_k)\sqrt n\log n)$。

于是总时间复杂度 $\mathcal O(\pi(a_k)\sqrt n\log^2n)$，

为了优化常数，可以把 $f(n,i,j)$ 改成 $f(l,r,i,j)$，表示求 $l\sim r$ 中的数，同时抛弃掉记忆化（虽然复杂度伪掉了），然后把枚举最大质因子的过程合并到 dp 中。这样每个点差不多跑 900ms 左右，可以通过。具体实现看代码。

```cpp
#include <cassert>
#include <cmath>
#include <cstdint>
#include <cstring>
#include <iostream>

using namespace std;

using ll = int64_t;

constexpr int N = 1e5, M = 78, K = 60;
constexpr int XN = N + 1, XM = M + 1, XK = 62;
constexpr int pr[XM] = {
    0, 2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, 37, 41, 43, 47, 53, 59, 61, 67, 71, 73, 79, 83, 89, 97, 101, 103, 107, 109, 113, 127,
    131, 137, 139, 149, 151, 157, 163, 167, 173, 179, 181, 191, 193, 197, 199, 211, 223, 227, 229, 233, 239, 241, 251, 257, 263, 269,
    271, 277, 281, 283, 293, 307, 311, 313, 317, 331, 337, 347, 349, 353, 359, 367, 373, 379, 383, 389, 397
};
int b[XM];

ll solve(ll l, ll r, int i, int j) {
    if (l > r) {
        return 0;
    } else if (!j) {
        return l <= 1;
    } else if (i == 1) {
        int cr = __lg(r) + 1, cl = l == 1 ? 0 : int(__lg(l - 1) + 1);
        return ~j ? min(cr, j + 1) - min(cl, j + 1) : cr - cl;
    } else {
        ll res = 0; int c = 0; ll tl = l - 1, tr = r;
        for (; tr && c <= (~j ? j : b[i]); c++, tl /= pr[i], tr /= pr[i])
            res += solve(tl + 1, tr, i - 1, ~j ? j - c : c ? b[i] - c : -1);
        return res;
    }
}

ll calc(ll l, ll r) {
    return solve(l, r, M, -1);
}

int main() {
    ll n; int k;
    cin >> n >> k;
    for (int i = 1; i <= M; i++)
        for (ll t = n; t /= pr[i]; b[i]++);
    ll l = 1, r = n;
    while (l < r) {
        ll mid = (l + r) >> 1;
        ll t = calc(mid + 1, r);
        if (t >= k) l = mid + 1;
        else r = mid, k -= t;
    }
    cout << l << endl;
    return 0;
}
```
