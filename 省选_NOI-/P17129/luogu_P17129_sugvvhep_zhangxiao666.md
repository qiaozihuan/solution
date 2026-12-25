首先 $(x⊕k)+(y⊕k)≥(x⊕y)$，因此一个数直接改为 $x$ 最优，那么题意转化为花费 $C$ 的代价删数。

想到朴素 dp：对于花费，可以转化为 $$f_0=(n+1)×C$$，每一次转移会少用一个 $C$，得到转移方程 $f_i=min_{j<i}(f_j+(a_i⊕a_j)-C)$，$O(n^2)$，需要优化。

考虑根号分治的思想，使用二进制平衡规划，我们令二进制前 $8$ 位为高位，后 $8$ 位位低位，记录 $g_{h,l}$，表示 $A$ 的高位为 $h$，$B$ 的低位为 $l$，$(A⊕B)+f_A$ 的最小值，修改直接枚举 $B$ 的低位，查询直接枚举 $A$ 的高位，复杂度 $O(n\sqrt V)$，其中 $V=2^{16}$。

:::info[代码]
```cpp
#include <bits/stdc++.h>
#define int long long
#define pi pair<int, int>
#define fi first
#define se second
#define mp make_pair
#define pb push_back
#define int long long
using namespace std;
const int N = 1e5 + 10, K = 1 << 9;
int n, C;
int a[N], f[N], g[K][K];

int Query(int x) { //查询j^x+f[j]-C min
    int h = x >> 9, l = x % K, res = 1e18;
    for (int i = 0; i < K; i++) res = min(res, g[i][l] + ((h ^ i) << 9) - C);
    return res;
}

void Update(int x, int val) {
    int h = x >> 9, l = x % K;
    for (int i = 0; i < K; i++) g[h][i] = min(g[h][i], (l ^ i) + val);
}

signed main() {
    ios::sync_with_stdio(false); cin.tie(0);
    int T; cin >> T;
    while (T--) {
        cin >> n >> C;
        for (int i = 1; i <= n; i++) cin >> a[i];
        a[n + 1] = 0;
        memset(g, 0x3f, sizeof g);
        f[0] = (n + 1) * C; Update(0, f[0]);
        for (int i = 1; i <= n + 1; i++) 
            f[i] = Query(a[i]), Update(a[i], f[i]);
        cout << f[n + 1] << '\n';
    }
    return 0;
}
```

:::
