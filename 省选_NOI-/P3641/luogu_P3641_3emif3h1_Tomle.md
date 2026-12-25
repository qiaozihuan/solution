# Subtask 1

考虑第一次问 $[0,10^{18}]$ 可得 $a_1,a_n$，第二次问 $[a_1+1,a_n-1]$ 可得 $a_2,a_{n-1}$。每次都能得到 $2$ 个值，查询次数为 $\lceil\frac n2\rceil$。

# Subtask 2

第一次问 $[0,10^{18}]$ 大概省不了，这部分 $n+1$。

考虑答案有下界 $\lceil\frac{a_n-a_1}{n-1}\rceil$。

我们把 $[a_1,a_n]$ 按照 $\lceil\frac{a_n-a_1}{n-1}\rceil$ 分成 $\le n-1$ 块，块内不会更新答案，块间的更新是容易的。

每块问一次是 $2n-1$，刚好 $3n$。

其实可以做到 $3n-2$，因为可以块内可以避免询问 $a_1,a_n$。

```cpp
#include <bits/stdc++.h>
using namespace std;

typedef long long ll;
#define rep(i, a, b) for (int i = (a); i <= (b); ++i)
#define repr(i, a, b) for (int i = (a); i < (b); ++i)
#define per(i, a, b) for (int i = (a); i >= (b); --i)
#define perr(i, a, b) for (int i = (a); i > (b); --i)
template <class T1, class T2> inline void ckmn(T1 &a, T2 b) { (a > b) && (a = b, 0); }
template <class T1, class T2> inline void ckmx(T1 &a, T2 b) { (a < b) && (a = b, 0); }

extern "C" void MinMax(ll, ll, ll*, ll*);
extern "C" long long findGap(int, int);

ll a[100005];

ll findGap(int t, int n) {
    if (t == 1) {
        MinMax(0, 1e18, &a[1], &a[n]);
        int l = 2, r = n - 1;
        while (l <= r) {
            MinMax(a[l - 1] + 1, a[r + 1] - 1, &a[l], &a[r]);
            l++, r--;
        }
        ll ans = 0;
        repr(i, 1, n) ckmx(ans, a[i + 1] - a[i]);
        return ans;
    }
    MinMax(0, 1e18, &a[1], &a[n]);
    ll blc = (a[n] - a[1] - 1) / (n - 1) + 1;
    ll L = a[1], las = a[1];
    ll ans = blc;
    repr(i, 1, n) {
        ll mn, mx;
        MinMax(min((ll)1e18, L + 1), min((ll)1e18, L + blc), &mn, &mx);
        if (mn == -1) { L += blc; continue; }
        ckmx(ans, mn - las), las = mx;
        L += blc;
    }
    return ans;
}
```
