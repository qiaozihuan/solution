~~如果你看到这个题，没有什么思路，那就说明，你看到这个题的时候没有什么思路。~~

感觉有点阴间，要感谢 [Network_Flow](https://www.luogu.com.cn/user/673517) 的思路。

首先考虑一个比较神秘的性质。如果有 $n$ 个数字，每个数字以一个固定概率取 $0$ 或 $1$，如果有一个数字取 $0$ 的概率是 $\frac 1 2$，那么这 $n$ 个数字的异或和为 $0$ 的概率也是 $\frac12$。

::::info[证明]
  不妨设第一个数字取 $0$ 的概率为 $\frac12$，其他数字异或和为 $0$ 的概率是 $p$，为 $1$ 概率是 $1-p$，那么所有数字异或和为 $0$ 的概率是 $\frac p2 + \frac{1-p}{2}=\frac12$。
::::

现在考虑从高往低位去考虑，假设现在考虑第 $k$ 位，对于数字 $a_i$ 满足第 $k$ 位是 $1$，且 $a_i < 2^{k+1}$，那么取出来的 $b_i$ 只有两种情况，$[0,2^k)$ 或者 $[2^k,a_i]$。对于第一种情况，对于所有在 $k$ 之后的位，异或和为 $0$ 或 $1$ 的概率都是 $\frac12$，所以就不用向下考虑了。如果没有数字是第一种情况，那么就向下继续考虑。

值得注意的一点是，虽然 $k$ 下面的位不用考虑，但是 $k$ 这一位要考虑，所以我们需要一个简单的 dp。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define ll long long
#define il inline
#define N 200005
il int rd(){
    int s = 0, w = 1;
    char ch = getchar();
    for (;ch < '0' || ch > '9'; ch = getchar()) if (ch == '-') w = -1;
    for (;ch >= '0' && ch <= '9'; ch = getchar()) s = ((s << 1) + (s << 3) + ch - '0');
    return s * w;
}
const int P = 1e9 + 7, inv2 = (P + 1) >> 1;
il int ksm(int x, int r){
    int ans = 1;
    for (; r; x = 1ll * x * x % P, r >>= 1) if (r & 1) ans = 1ll * ans * x % P;
    return ans;
}
int n, a[N], pw[N], ipw[N], s, f[2];
signed Main(){
    n = rd(), s = 0;
    for (int i = 1; i <= n; i++) a[i] = rd(), s ^= a[i];
    int ans = 0, val = 1;
    for (int j = 30; ~j; j--){
        f[0] = 1, f[1] = 0; int cnt = 0, p = 1;
        for (int i = 1; i <= n; i++) if (a[i] >> j & 1){
            int p1 = 1ll * (a[i] - (1 << j) + 1) * ksm(a[i] + 1, P - 2) % P, p0 = (P - p1 + 1) % P;
            cnt ^= 1, p = 1ll * p * p1 % P;
            int f0 = f[0], f1 = f[1];
            f[0] = (1ll * f0 * p0 % P + 1ll * f1 * p1 % P) % P;
            f[1] = (1ll * f1 * p0 % P + 1ll * f0 * p1 % P) % P;
        }
        if (cnt == (s >> j & 1)) f[s >> j & 1] = (f[s >> j & 1] - p + P) % P;
        ans = (ans + 1ll * val * f[s >> j & 1] % P * ipw[j] % P) % P;
        if (cnt != (s >> j & 1)) break;
        val = 1ll * val * p % P;
        for (int i = 1; i <= n; i++) if (a[i] >> j & 1) a[i] ^= (1 << j);
        if (!j) ans = (ans + val) % P;
    }
    printf ("%d\n", ans);
    return 0;
}
signed main(){
    pw[0] = ipw[0] = 1;
    for (int i = 1; i <= 200000; i++) pw[i] = 2ll * pw[i - 1] % P, ipw[i] = 1ll * inv2 * ipw[i - 1] % P;
    for (int T = rd(); T--;) Main();
    return 0;
}
/*

g++ .cpp -o t -std=gnu++14 -O2 -static -Wall

*/
```
