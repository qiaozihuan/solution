你说的对，但是这题在模拟赛中作为全程超速的大运出场。

题意是区间最小点覆盖求及其方案数，注意放的是**长为 $1$ 的段**。

## 思路

体感难度感觉在第一步想到 DP。

考虑经典贪心，发现贪心旨在构造出最小的方案，无法统计方案数。

考虑另一种做法，设 $f_i$ 表示使 $1 \sim i$ 的区间都合法的最小点数，$g_i$ 为方案数。

有 $f_i \gets f_j+ 1$，$j$ 能转移到 $i$ 而且仅当不存在任何一个区间被 $[j + 1, i]$ 包含，否则就会出现一个区间没被最终方案覆盖。

方案数是好维护的，有 $g_i \gets g_i + g_j \times (r_{j + 1} - l_i) \quad(f_j = f_i - 1)$。

直接转移是 $\mathcal{O}(n^2)$ 的。但不难发现这个是可以线段树维护的，具体离散化后预处理出每一个 $i$ 的合法最小 $j$，线段树维护 $f_i, g_i \times r_{i + 1}$ 和 $g_i$，每次查询并更新答案即可。

时间复杂度 $\mathcal{O}(n \log n)$，~~然后就做完了。~~

好了骗你的，联考卡了线段树，这里介绍一种常数更小的做法。

不难发现 $f_i$ 非严格递增，所以线段树维护的 $f_i$ 可以用指针代替，而后两者在查询的时候只会查到 $f_i$ 相等的位置，可以合并起来用桶维护，此时转移是 $\mathcal{O}(n)$ 的，瓶颈仅在于 $\mathcal{O}(n \log n)$ 的排序，比上一个算法常熟优秀很多。

## code

注意此题是一个长为 $1$ 的段而不是点，所以实现会有细微差别，具体详见代码。

```c++
#include <bits/stdc++.h>
#define int long long
using namespace std;
const int N = 2e6 + 7, Mod = 1e9 + 7;
int n, m, f[N], idx;//f[i]是到区间i的最小点数
int g[N];//g[i] 方案数
int qz1[N];//qz1[i] 维护对于f[j] = i的g[j] * r[j + 1]之和
int qz2[N];//qz2[i] 维护对于f[j] = i的g[j]之和 
struct big_luck {
    int l, r;
}c[N];
bool cmp(big_luck a, big_luck b) {
    if (a.r != b.r)
        return a.r < b.r;
    return a.l > b.l;
}
void add(int x) {//将位置i加入qz1, qz2
    if (x == -1)
        return;
    qz1[f[x]] += g[x] * c[x + 1].r, qz1[f[x]] %= Mod;
    qz2[f[x]] += g[x], qz2[f[x]] %= Mod;
}
void sub(int x) {//减去
    if (x == -1)
        return;
    qz1[f[x]] = (qz1[f[x]] - g[x] * c[x + 1].r % Mod + Mod) % Mod;
    qz2[f[x]] = (qz2[f[x]] - g[x] + Mod) % Mod;
}
void init() {
    idx = 0;
    for (int i = 0; i <= 2 * n; i ++) {
        g[i] = f[i] = qz1[i] = qz2[i] = 0;
        c[i] = {0, 0};
    }
}
signed main() {
    int T;
    cin >> T;
    while (T --) {
        cin >> m >> n;
        init();
        for (int i = 1; i <= n; i ++)
            cin >> c[i].l >> c[i].r;
        sort(c + 1, c + n + 1, cmp);
        for (int i = 1; i <= n; i ++)
            if (c[i].l > c[idx].l && c[i].r > c[idx].r)
                c[++ idx] = c[i];//去掉包含其他区间的区间，并保证 l, r 严格递增便于处理
        n = idx;
        
        f[0] = 0, g[0] = 1;
        qz1[0] = c[1].r, qz2[0] = 1;
        for (int i = 1, j = 0; i <= n; i ++) {
            while (j + 1 <= i && c[j].r <= c[i].l) {//指针前移，去除不合法的状态
                sub(j - 1);
                j ++;
            }
            
            g[i] = qz1[f[j - 1]] - qz2[f[j - 1]] * c[i].l % Mod;//计算方案
            g[i] = (g[i] + Mod) % Mod;
            f[i] = f[j - 1] + 1;
            add(i);
            
            if (i > 1 && f[i] == f[i - 1]) {
                //去重，g[i]和g[i-1]本身没问题
                //但若一个点同时包含区间i,j，qz1和qz2就会计算两次，此时需要减掉
                sub(i - 1);
                g[i - 1] -= g[i];
                g[i - 1] = (g[i - 1] + Mod) % Mod;
                add(i - 1);
            }
        }
        cout << f[n] << ' ' << g[n] << '\n';
    }
    return 0;
}
//你说的对但是校oj上跑不过线段树
```
