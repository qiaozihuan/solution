首先考虑修改时怎么考虑，假设原来相邻的三个数是 $a,k,b$，将 $k$ 改成 $t$，则 $(a\operatorname{xor} t)+(t\operatorname{xor} b)\ge (a\operatorname{xor} t)\operatorname{xor}(t\operatorname{xor} b)=a\operatorname{xor}b$，构造一个使等号成立的 $t$ 只需要不让加法进位，即在 $a,b$ 两二进制位都为 $1$ 时为 $1$，都为 $0$ 时为 $0$，否则无关。

这样发现一次修改等价于删除。设 $f_i$ 代表以 $a_i$ 结尾的最小代价，则：

$$
f_i=\min_{k=0}^{i-1}\{f_k+C(i-k-1)+(a_i\operatorname{xor}a_k)\}
$$

令 $g_k=f_k-Ck$，等价于：

$$
f_i-Ci+C=\min_{k=0}^{i-1}\{g_k+(a_i\operatorname{xor}a_k)\}
$$

相当于维护一个数据结构，支持插入 $(g,a)$，查询时给定 $t$ 求 $g+(a\operatorname{xor} t)$ 的最小值。如果我们直接暴力做的话我们记录给定的 $a$ 时 $g$ 的最小值，那么插入是 $O(1)$ 而查询是 $O(V)$ 的，看到这个值域范围不难想到围绕值域去做一些根号平衡。

让插入时多枚举一些信息，比如查询的数的一部分。这里枚举查询的数的二进制后 $9$ 位。也就是说，我们维护 $h_{H,L}$ 表示查询的数的二进制后 $9$ 位为 $H$，插入的信息的二进制前 $9$ 位为 $L$，这样在插入时就可以直接统计后 $9$ 位的贡献（因为这部分查询的数已知），查询的时候只需要维护前 $9$ 位的贡献即可。

```cpp
#include <bits/stdc++.h>
using namespace std;
constexpr int N = 1e5 + 5;

int n, C;
int a[N]; 
long h[1 << 9][1 << 9], f[N], g[N];
inline void ckmin(long &x, long t) { x = (x < t ? x : t); }

void ins(long g, int a) {
    for (int k = 0; k < 512; ++k)
        ckmin(h[k][a & 511], g + (((a >> 9) ^ k) << 9));
}

void solve() {
    memset(h, 0x3f, sizeof h);
    cin >> n >> C;
    for (int i = 1; i <= n; ++i) cin >> a[i];
    a[n + 1] = 0;

    ins(f[0] = g[0] = 0, 0);
    for (int i = 1; i <= n + 1; ++i) {
        f[i] = 1e18;
        for (int t = 0; t < 512; ++t)
            ckmin(f[i], h[a[i] >> 9][t] + ((a[i] & 511) ^ t));
        f[i] += 1l * i * C - C;
        g[i] = f[i] - 1l * C * i;
        ins(g[i], a[i]);
    }
    cout << f[n + 1] << '\n';
}

int main(void) {
    ios::sync_with_stdio(false); 
    int T = 1; cin >> T; 
    while (T--) solve();
    return 0;
}
```
