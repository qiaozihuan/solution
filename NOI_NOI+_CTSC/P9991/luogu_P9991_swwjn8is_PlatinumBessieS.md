人类做法。

此题不需要离线、线段树或树状数组。

显然，此题等价于找到：

$$
\max \limits_{1 \leq k \leq n} \max \limits_{i = 1}^{c_{l, r, k} + 1} p_{l, r, k, i} - p_{l, r, k, i - 1} - [1 < i \leq c_{l, r, k}].
$$

其中 $c_{l, r, k}$ 表示值 $k$ 在 $[l, r]$ 中出现的次数，$p_{l, r, k, i}$ 表示 $[l, r]$ 中值 $k$ 第 $i$ 次出现的位置，特别的，$p_{l, r, k, 0} = l, p_{l, r, k, c_{l, r, k} + 1} = r$。

那我们目前就有三种对答案的贡献：$r - p_{l, r, k, c_{l, r, k}}$，$p_{l, r, k, 1} - l$ 与 $p_{l, r, k, i + 1} - p_{l, r, k, i} - 1~~(1 \leq i < c_{l, r, k})$。

先考虑最后一种贡献如何求。注意到固定 $p_{l, r, k, i}$ 后对于任意的 $l, r$，该贡献都相同。考虑用一个 ST 表记录每个位置对应的这种贡献，并据此二分这种贡献，这是简单的。注意到这样二分其实也考虑了第一种贡献，而第一种贡献与第二种贡献对称，反着再把上述这个算法做一遍就都考虑到了。那么我们就简单地得出了一个 $\mathcal{O}(n \log n)$ 的在线算法。

代码如下。

```cpp
#include <bits/stdc++.h>
using namespace std;

int n, m, l, r, bl, br, ans; int a[2000009], cnxt[2000009], logn[2000009]; int st[21][2000009], ust[21][2000009];

inline int stquery(int x, int y) { int logl = logn[y - x + 1], l = (1 << logl); return max(st[logl][x], st[logl][y - l + 1]); }
inline int ustquery(int x, int y) { int logl = logn[y - x + 1], l = (1 << logl); return max(ust[logl][x], ust[logl][y - l + 1]); }

int main() {
    scanf("%d %d", &n, &m);
    logn[0] = -1; for(int i = 1; i <= n; i++) scanf("%d", a + i), logn[i] = logn[i >> 1] + 1;
    for(int i = 1; i <= 2000000; i++) cnxt[i] = n + 1;
    for(int i = n; i >= 1; i--) st[0][i] = cnxt[a[i]] - i - 1, cnxt[a[i]] = i;
    for(int i = 1; i <= logn[n]; i++) for(int j = 1; j <= n - (1 << i) + 1; j++) st[i][j] = max(st[i - 1][j], st[i - 1][j + (1 << i - 1)]);
    for(int i = 1; i <= 2000000; i++) cnxt[i] = 0;
    for(int i = 1; i <= n; i++) ust[0][i] = i - cnxt[a[i]] - 1, cnxt[a[i]] = i;
    for(int i = 1; i <= logn[n]; i++) for(int j = 1; j <= n - (1 << i) + 1; j++) ust[i][j] = max(ust[i - 1][j], ust[i - 1][j + (1 << i - 1)]);
    for(int i = 1; i <= m; i++) {
        scanf("%d %d", &l, &r);
        if(l == r) { printf("0\n"); continue; }
        bl = 0, br = r - l; while(bl <= br) {
            int mid = bl + br >> 1;
            if(stquery(l, r - mid) >= mid) bl = mid + 1;
            else br = mid - 1; 
        }
        ans = br; bl = br, br = r - l; while(bl <= br) {
            int mid = bl + br >> 1;
            if(ustquery(l + mid, r) >= mid) bl = mid + 1;
            else br = mid - 1; 
        }
        printf("%d\n", max(ans, br));
    }
    return 0;
}
```
