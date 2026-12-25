大家的 DP 有点太吃操作了，提供一个无脑做法。

## Solution

不妨把 $1$ 作为根。

点亮灯泡有两种方式：

1. 从当前点开始点亮子树内所有点。

2. 在子树内所有点都已经点亮的情况下，可以向上点亮父亲。

对于第一类，一定是先点亮一个儿子子树内的所有点再去点另一个儿子，因为反复跳跃着点亮一定不优。对于第二类，这种从儿子点亮父亲的关系在树上呈现一条以根节点开头的链，并且根据题目限制，最多只能有一条。

这两种点亮方式具有鲜明的子结构特征，因此想到使用 DP。状态首先要记录当前处理到哪个点，因为转移与最后一个点亮的点有关，所以还要记录子树内最后一个点亮的点是谁，因为要保证第二类点亮的最多只有一条链，所以要记录 $u$ 的点亮方式。

设 $f[u][1 / 2][j]$：当前处理 $u$ 为根的子树，$u$ 是以何种方式点亮，$u$ 子树内最后一个点亮的是 $j$。它的值就是最少花费。

乍一看似乎状态数就已经 $\mathcal{O}(n^2)$ 了，实际上最后一个点亮的一般是叶子，唯一特殊情况是 $u$ 只有一个儿子的时候最后一个点亮的可能是 $u$。每个叶子会在它的每个祖先节点处贡献一个状态，因为树高是 $\mathcal{O}(\log n)$ 的，所以状态数实际上是 $\mathcal{O}(n \log n)$ 级别的。

转移需要枚举先点亮的是哪个儿子，这个儿子子树中最后一个点亮的是谁，类似上一段的讨论，每个叶子会在它的每个祖先节点处贡献一次转移，因此复杂度是 $\mathcal{O}(n \log n)$ 级别。

具体转移如下：

$lc$ 代表左儿子子树中的某个叶子，$rc$ 代表右儿子子树中的某个叶子。下面以转移到 $f[u][1 / 2][lc]$ 为例。

用 $D$ 表示 $rc$ 到 $u$ 的距离。枚举所有 $rc$，先处理两个量：

$$
mn1 = \min(f[u * 2 + 1][1][rc] + b[u * 2 + 1] * a[u * 2 + 1] + (D + b[u * 2]) * a[u * 2]) \\

mn2 = \min(f[u * 2 + 1][2][rc] + D * a[u] + b[u * 2] * a[u * 2])
$$

枚举所有 $lc$ 转移：

$$
f[u][1][lc] = mn1 + f[u * 2][1][lc] \\
f[u][2][lc] = mn2 + f[u * 2][1][lc]
$$

复杂度：$\mathcal{O}(n \log^2 n)$。因为使用了 $map$，所以多一个老哥。

## 实现细节

- 通过 $vector$ 直接合并叶子集合，对于只有一个儿子的特殊情况，为了方便后续转移把它也当做叶子。

- 通过 $map$ 存状态，可能出现 MLE 的情况，解决方法是：在 $u$ 节点计算完答案后，在函数中定义空 $map$，通过 $swap$ 清空它两个儿子的状态，空 $map$ 会在函数结束时自动销毁，释放空间。

- 为了方便转移，可以 $f[u][2][c] = \min(f[u][2][c], f[u][1][c])$。

## Code

:::::success[Code]

```
#include <bits/stdc++.h>
using namespace std;

#define int long long

const int N = 2e5 + 5;

bool MBE;

int n, a[N];
int b[N];
int dis[N];
vector<int> g[N];
map<int, int> f[N][3];

bool MED;

void DP(int x) {
    if (x * 2 > n) {
        f[x][1][x] = f[x][2][x] = 0;
        g[x].push_back(x);
        return ;
    }
    DP(x * 2);
    if (x * 2 + 1 <= n) DP(x * 2 + 1);
    f[x][1][x] = f[x][2][x] = 1e18;
    for (int c : g[x * 2]) {
        g[x].push_back(c);
        f[x][1][c] = f[x][2][c] = 1e18;
    }
    for (int c : g[x * 2 + 1]) {
        g[x].push_back(c);
        f[x][1][c] = f[x][2][c] = 1e18;
    }
    if (x * 2 + 1 > n) {
        for (int c : g[x * 2]) {
            int D = dis[c] - dis[x];
            f[x][1][c] = f[x * 2][1][c] + b[x * 2] * a[x * 2];
            f[x][2][x] = min(f[x][2][x], f[x * 2][2][c] + D * a[x]);
        }
        g[x].push_back(x);
    } else {
        int mn1 = 1e18, mn2 = 1e18;
        for (int c : g[x * 2]) {
            int D = dis[c] - dis[x];
            mn1 = min(mn1, f[x * 2][1][c] + b[x * 2] * a[x * 2] + (D + b[x * 2 + 1]) * a[x * 2 + 1]);
            mn2 = min(mn2, f[x * 2][2][c] + D * a[x] + b[x * 2 + 1] * a[x * 2 + 1]);
        }
        for (int c : g[x * 2 + 1]) {
            f[x][1][c] = mn1 + f[x * 2 + 1][1][c];
            f[x][2][c] = mn2 + f[x * 2 + 1][1][c];
        }
        mn1 = 1e18, mn2 = 1e18;
        for (int c : g[x * 2 + 1]) {
            int D = dis[c] - dis[x];
            mn1 = min(mn1, f[x * 2 + 1][1][c] + b[x * 2 + 1] * a[x * 2 + 1] + (D + b[x * 2]) * a[x * 2]);
            mn2 = min(mn2, f[x * 2 + 1][2][c] + D * a[x] + b[x * 2] * a[x * 2]);
        }
        for (int c : g[x * 2]) {
            f[x][1][c] = mn1 + f[x * 2][1][c];
            f[x][2][c] = mn2 + f[x * 2][1][c];
        }
    }
    for (int c : g[x]) f[x][2][c] = min(f[x][2][c], f[x][1][c]);
    map<int, int> emp1, emp2;
    emp1.swap(f[x * 2][1]);
    emp2.swap(f[x * 2][2]);
    map<int, int> emp3, emp4;
    emp3.swap(f[x * 2 + 1][1]);
    emp4.swap(f[x * 2 + 1][2]);
}

signed main() {
    // freopen("test.in", "r", stdin), freopen("test.out", "w", stdout);
    ios :: sync_with_stdio(0), cin.tie(0), cout.tie(0);

    cin >> n;
    for (int i = 1; i <= n; ++ i) cin >> a[i];
    for (int i = 2; i <= n; ++ i) cin >> b[i];
    for (int i = 2; i <= n; ++ i) dis[i] = dis[i >> 1] + b[i];
    DP(1);
    int ans = 1e18;
    for (int c : g[1]) ans = min(ans, f[1][2][c]);
    cout << ans << "\n";

    cerr << "Time: " << 1e3 * clock() / CLOCKS_PER_SEC << "ms\n";
    cerr << "Memory: " << (&MED - &MBE) / 1024.0 / 1024.0 << "MB\n";
    return 0;
}
```
