题意较为复杂，考虑将其形式化：

> 给定两个方阵 $C_{n\times n}, B_{n\times n}$ 和两个正整数 $W, n$，构造一张 $n$ 个点，$m$ 条边的带权无向图 $G$，可以有重边；使得对于图上的任意两个不同的 $u, v$，满足 $f(u, v) = C_{u, v}, g(u, v) = B_{u, v}$。    
> 其中 $f(u, v)$ 表示将每条边 $(u_i, v_i, w_i)\in E_G$ 的边权视为 $W - w_i$ 时，$u\to v$ 最大瓶颈路的权值；$g(u, v)$ 表示图 $G$ 中 $u\to v$ 最大瓶颈路的权值。     
> 你需要保证构造的图中满足 $m \le 2023$。

考虑所有 $C_{i, j}$ 相等，所有 $B_{i, j}$ 相等的做法。此时分别对 $C$ 和 $B$ 随便建两颗生成树出来，在 $C$ 树上所有边权均赋为 $W - C_{i, j}$，在 $B$ 树上将所有边权均赋为 $B_{i, j}$，然后把两棵树拼一起组成图即可。对于一条边 $(u, v)$，当 $B_{u, v} + C_{u, v} < W$ 时显然无解，因为 $W - B_{u, v}$ 会使得 $C$ 树的最小瓶颈路大于限制的值，而 $B$ 树也是同理。

考虑刻画有解的必要条件。由于是最大瓶颈路，所以可以先对初始方阵 $C, B$ 做一个 Floyd 判定初始方阵是否合法。其正确性在于：考虑 $C$ 中一个 $a\overset{w_1}{\longleftrightarrow}  b \overset{w_2}{\longleftrightarrow} c$ 的图，在此基础上 $a\overset{w_3}{\longleftrightarrow} c$ 还有一条边。若 $w_3 < \min\{w_1, w_2\}$，那么 $w_3$ 这条边一定是没用的，他不会出现在传递闭包后的图中；否则若 $w_3>\max\{w_1, w_2\}$，假设 $w_1 \ge w_2$，那么 $w_2$ 这条边就一定没用了，他就不会出现在传递闭包后的图中。因此必然有 $w_3 = \min\{w_1, w_2\}$。一个初始方阵合法必须满足 Floyd 传递闭包后方阵不变。

接下来考虑所有 $B_{i, j}$ 相等的部分分，显然此时 $C$ 中的所有边均需要满足 $C_{i, j}\ge W - B_{i, j}$。由于 $C$ 方阵本质上是限制了两者之间的最大瓶颈路，所以先从大到小考虑边权，将所有边权最大的边找出来合并成若干个连通块，显然只要每个连通块里搞出一颗生成树就可以了；接下来考虑次小边权，也是找出来形成若干个连通块，再找出生成树。如此往复，容易发现这本质上就是用 Kruskal 算法求最大生成树，间接求最大瓶颈路的过程。

最后考虑正解，容易想到一种拓展思路，就是也给 $B$ 搞出这样一颗最大生成树，就能满足最大瓶颈路的要求。但是有个问题，有可能存在一些边不满足 $B_{i, j} + C_{i, j} \ge W$ 的要求。此时我们直接不把这些边加入最大生成树的初始边集中，他就不会影响答案了。如果最后连不成两颗生成树，就一定无解。

时间复杂度 $O(n^3)$。

```cpp
#include <bits/stdc++.h>
#include <bits/extc++.h>
#define fi first
#define se second
#define eb(x) emplace_back(x)
#define pb(x) push_back(x)
#define lc(x) (tr[x].ls)
#define rc(x) (tr[x].rs)
using namespace std;
using namespace __gnu_pbds;
typedef long long ll;
typedef unsigned long long ull;
typedef unsigned int uint;
typedef long double ldb;
typedef __int128 i128;
using pi = pair<int, int>;
using pii = pair<pi, int>;
const int N = 505, inf = 0x3f3f3f3f;
int n, W, C[N][N], B[N][N], f[N][N];
vector<pii> ans;
vector<pii> egs;

void floyd(int ori[N][N]) {
    for(int i = 0; i < n; i++) {
        for(int j = 0; j < n; j++) {
            f[i][j] = max(ori[i][j], ori[j][i]);
        }
        f[i][i] = inf;
    }
    for(int k = 0; k < n; k++) {
        for(int i = 0; i < n; i++) {
            for(int j = 0; j < n; j++) {
                f[i][j] = max(f[i][j], min(f[i][k], f[k][j]));
            }
        }
    }
    for(int i = 0; i < n; i++) {
        for(int j = i + 1; j < n; j++) {
            if(ori[i][j] != f[i][j]) {
                cout << "NO\n";
                exit(0);
            }
        }
    }            
    memcpy(ori, f, sizeof(f));
}

struct DSU {
    int fa[N];
    void init() {
        for(int i = 0; i < n; i++) {
            fa[i] = i;
        }
    }
    int findf(int x) {
        if(fa[x] != x) fa[x] = findf(fa[x]);
        return fa[x];
    }
    void combine(int x, int y, int w) {
        int fx = findf(x), fy = findf(y);
        if(fx == fy) return;
        fa[fx] = fy;
        ans.push_back({{x, y}, w});
    }
} dsu;

int g1[N][N], g2[N][N];

bool cmp(pii x, pii y) {
    return x.se > y.se;
}

int main()
{
    //freopen("sample.in", "r", stdin);
    //freopen("sample.out", "w", stdout);
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    cin >> n >> W;
    for(int j = 0; j < n; j++) {
        for(int i = 0; i < j; i++) {
            cin >> C[i][j];
        }
    }
    for(int j = 0; j < n; j++) {
        for(int i = 0; i < j; i++) {
            cin >> B[i][j];
        }
    }    
    floyd(C);
    floyd(B);

    dsu.init();
    egs.clear();
    for(int i = 0; i < n; i++) {
        for(int j = i + 1; j < n; j++) {
            if(C[i][j] + B[i][j] < W) continue;
            egs.push_back({{i, j}, C[i][j]});
        }
    } 
    sort(egs.begin(), egs.end(), cmp);
    for(auto itm : egs) {
        int u = itm.fi.fi, v = itm.fi.se, w = itm.se;
        dsu.combine(u, v, W - w);
    }

    dsu.init();
    egs.clear();
    for(int i = 0; i < n; i++) {
        for(int j = i + 1; j < n; j++) {
            if(C[i][j] + B[i][j] < W) continue;
            egs.push_back({{i, j}, B[i][j]});
        }
    } 
    sort(egs.begin(), egs.end(), cmp);
    for(auto itm : egs) {
        int u = itm.fi.fi, v = itm.fi.se, w = itm.se;
        dsu.combine(u, v, w);
    }
    
    if(ans.size() < 2 * n - 2) {
        cout << "NO\n";
        return 0;
    }
    cout << ans.size() << "\n";
    for(auto itm : ans) {
        cout << itm.fi.fi << " " << itm.fi.se << " " << itm.se << "\n";
    }

    return 0;
}
```
