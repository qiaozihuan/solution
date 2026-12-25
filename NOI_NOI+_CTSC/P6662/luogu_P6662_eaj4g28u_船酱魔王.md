# P6662 [POI 2019] Przedszkole 题解

## 题意回顾

求出 $ n $ 点 $ m $ 边无向图有多少种 $ k $ 种颜色的染色方案使得相邻边不同色。

多测，$ z $ 次给定 $ k $ 的值，单测试点内图的规模和结构不变。

$ n,m \le 10^5 $，$ z \le 1000 $，$ k \le 10^9 $。

## 分析

图着色问题不存在多项式时间复杂度做法，因此本题不存在对于普适性解决方法，观察数据范围可以发现每个子任务都满足一定的特殊限制，即我们要对于不同特殊限制下的简化问题分别求解，这类 OI 题目我们通常称为『多合一』。

### Subtask 1~2：$ n \le 15 $（34 分）

因为 $ k $ 很大，显然不能直接暴力，但 $ n $ 这么小可以设计巧妙的暴力。

我们考虑把点分为 $ k $ 类，每一类都要染上同一种颜色，不同类颜色不同，分完类后问题染色方案数可以用乘法原理轻松解决。

为了避免算重，显然不能存在空类，类的编号必须连续地从 $ 1 $ 标到 $ n $，因为交换两类的所有点后本质上一样，所以我们规定编号小的类的最小点号必须小于编号大的类的最小点号。

本题解中所示代码使用的实现方法为：按照点号小到大考虑每个点，先排除掉相邻点的归属类，再依次考虑归属于之前出现过的类还是新开辟一类。

因为 $ z $ 次改变 $ k $，所以我们实现时不能直接统计答案，要记录每一种类数的总方案数，询问时再统计答案。

爆搜时间复杂度玄学，我们考虑对于每个连通块分别爆搜，这样边数很少时每个连通块都很小，边数很多时大量不合法状态被剪枝，可以过。

### Subtask 3：$ m \le 24 $（33 分）

如果你对于算法复杂度能在合理时间内解决问题的规模上界很熟悉的话，可以发现 $ m $ 的范围比较适合 $ O(2^m) $ 附带一个比较小变量规模因子或一个合理范围的常数。

$ n $ 很大，但是很多点都是无意义的孤点，最后快速幂把孤点对于答案的贡献乘上即可。

让相连的点颜色不同很难，但我们让相邻的点颜色相同很好做，考虑容斥原理钦定某些边两端颜色相同，某些边不作限制。

注意需要将点离散化，要不然初始化并查集会浪费很多时间。

复杂度 $ O(2^mm) $。

可以加一个优化节约一半常数：当二进制枚举最后一位由 $ 0 $ 变 $ 1 $ 无进位时，显然可以直接在上一次枚举的基础上加边，不用再初始化并查集。

### Subtask 4：每个点度数为 $ 2 $（33 分）

可以发现每个连通块都是环。

$ n $ 点环上的 $ k $ 染色方案数记为 $ F_n $。

显然有 $ F_1=k $，$ F_2=k(k-1) $。

对于 $ n $ 个点的环，断环为链后方案数为 $ k(k-1)^{n-1} $，断点两边相同颜色的方案数需要减去，可以当成合并为一个点，则方案数为 $ F_{n-1} $。

故递推式为 $ F_n=k(k-1)^{n-1}-F_{n-1} $。

显然递推的复杂度是 $ O(n) $ 的，所有环互相独立，把方案数乘起来即可。

因为常数不大，所以 $ O(zn) $ 每次暴力递推可行。

判断三种数据点特性，按照所具有特性依以上方法分类处理即可。

## AC 代码

```cpp
#include <iostream>
#include <cstdio>
#include <algorithm>
#include <vector>
#include <map>
using namespace std;
const int N = 1e5 + 5;
const int mod = 1e9 + 7;
int n, m, z;
int col[N];
int fp[33][33];
int bf[N];
vector<int> g[N];
int popc[65536];
int vs[N];
void block(int u, int clr) {
    if(vs[u] == clr) return;
    vs[u] = clr;
    for(int i = 0; i < g[u].size(); i++) block(g[u][i], clr);
}
void brute(int u, int ci) {
    if(u > n) {
        bf[ci]++;
        return;
    }
    if(vs[u] != 1) {
        brute(u + 1, ci);
        return;
    }
    int used = 0;
    for(int i = 0; i < g[u].size(); i++) {
        used |= (1 << col[g[u][i]]);
    }
    for(int i = 1; i <= ci; i++) {
        if(!(used & (1 << i))) {
            col[u] = i;
            brute(u + 1, ci);
        }
    }
    col[u] = ci + 1;
    brute(u + 1, ci + 1);
    col[u] = 0;
}
int fa[53];
int getfa(int u) {
    if(fa[u] == u) return u;
    return fa[u] = getfa(fa[u]);
}
int pl = 0;
int lp[N];
int loop(int u, int fath) {
    if(vs[u] == 1) return 0;
    vs[u] = 1;
    for(int i = 0; i < g[u].size(); i++) {
        if(g[u][i] != fath) return loop(g[u][i], u) + 1;
    }
    return 114514;
}
int dp[N];
int ksm(int x, int y) {
    int res = 1;
    int mul = x;
    while(y) {
        if(y & 1) res = (long long)res * mul % mod;
        mul = (long long)mul * mul % mod, y >>= 1;
    }
    return res;
}
int main() {
    for(int i = 0; i < 65536; i++) {
        popc[i] = 0;
        int ii = i;
        while(ii) {
            popc[i]++;
            ii = (ii - 1) & ii;
        }
    }
    scanf("%d%d%d", &n, &m, &z);
    if(n <= 15) {
        int u, v;
        for(int i = 1; i <= m; i++) {
            scanf("%d%d", &u, &v);
            g[u].push_back(v);
            g[v].push_back(u);
        }
        for(int i = 1; i <= n; i++) {
            if(vs[i] == 2) continue;
            for(int j = 1; j <= n; j++) bf[j] = 0;
            block(i, 1);
            brute(i, 0);
            block(i, 2);
            fp[i][0] = 1;
            for(int j = 1; j <= n; j++) fp[i][j] = bf[j];
        }
        int cl;
        for(int i = 1; i <= z; i++) {
            scanf("%d", &cl);
            int tot = 1;
            int ans = 0;
            for(int ii = 1; ii <= n; ii++) {
                if(fp[ii][0] != 1) continue;
                ans = 0;
                for(int j = 1; j <= n; j++) {
                    int now = fp[ii][j];
                    for(int k = cl; k >= cl - j + 1; k--) now = (long long)now * k % mod;
                    ans += now;
                    ans %= mod;
                }
                tot = (long long)tot * ans % mod;
            }
            printf("%d\n", tot);
        }
        return 0;
    }
    if(m <= 24) {
        int u[33];
        int v[33];
        for(int i = 0; i < m; i++) scanf("%d%d", &u[i], &v[i]);
        int ct = 0;
        int sav[53];
        for(int i = 1; i <= 2 * m; i++) sav[i] = 0;
        int tl = 0;
        int tp[53];
        for(int i = 0; i < m; i++) tp[++tl] = u[i], tp[++tl] = v[i];
        map<int, int> mp;
        mp.clear();
        for(int i = 1; i <= tl; i++) {
            mp[tp[i]] = i;
        }
        for(int i = 0; i < m; i++) u[i] = mp[u[i]], v[i] = mp[v[i]];
        if(m > 0) {
            for(int i = 0; i < (1 << m); i++) {
                if(i & 1) {
                    if(getfa(u[0]) != getfa(v[0])) ct--;
                } else {
                    for(int j = 1; j <= tl; j++) fa[j] = j;
                    ct = tl;
                    for(int j = 1; j < m; j++) {
                        if((1 << j) & i) {
                            int uu = getfa(u[j]);
                            int vv = getfa(v[j]);
                            if(uu != vv) ct--, fa[uu] = vv;
                        }
                    }
                }
                if((popc[i / 65536] + popc[i & 65535]) & 1) sav[ct]--;
                else sav[ct]++;
            }
        }
        int cl;
        for(int i = 1; i <= z; i++) {
            scanf("%d", &cl);
            int now = 1;
            int ans = 0;
            for(int j = 1; j <= tl; j++) {
                now = (long long)now * cl % mod;
                ans = (ans + (long long)now * sav[j] % mod) % mod;
                ans = (ans + mod) % mod;
            }
            if(m == 0) ans = 1;
            ans = (long long)ans * ksm(cl, n - tl) % mod;
            printf("%d\n", ans);
        }
        return 0;
    }
    for(int i = 1; i <= m; i++) {
        int u, v;
        scanf("%d%d", &u, &v);
        g[u].push_back(v);
        g[v].push_back(u);
    }
    for(int i = 1; i <= n; i++) {
        if(!vs[i]) lp[++pl] = loop(i, 0);
    }
    int cl;
    for(int i = 1; i <= z; i++) {
        scanf("%d", &cl);
        long long kk = (long long)cl * (cl - 1) % mod;
        dp[1] = cl, dp[2] = kk;
        for(int j = 3; j <= n; j++) {
            kk = (long long)kk * (cl - 1) % mod;
            dp[j] = (kk - dp[j - 1] + mod) % mod;
        }
        int ans = 1;
        for(int j = 1; j <= pl; j++) {
            ans = (long long)ans * dp[lp[j]] % mod;
        }
        printf("%d\n", ans);
    }
    return 0;
}

```

## 总结与评价

以往 OI 赛事的题目均以现有的算法与复杂度为限制来选择，这在一定程度上限制了选手们的思维和创新性，束缚了他们探索未知世界的勇气和信心。

本题对于激发同学们的想象力和创新性，鼓励同学们用掌握的知识探索题目完成的边界是有积极意义的，打破了算法复杂度计算以往的墨守成规，固定数据规模套用固定的算法复杂度。这个题目是一道有创新性的好题目。

这算不算『挑战 NPC』类型题目的始祖呢？
