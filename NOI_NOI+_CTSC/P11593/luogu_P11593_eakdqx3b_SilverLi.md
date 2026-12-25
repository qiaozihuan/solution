> [Thin Ice の传送门](https://www.luogu.com.cn/problem/P11593)

看到题目中：

> 因为边缘格子的承受能力都不超过 $5$。

尝试倒推。

假设 $k$ 枚金币，从边缘的格子出发，在满足重量限制的情况下随意移动，并在未放置金币的格子上**放下**金币（正推是拿，倒推就是放）。

如果所有 $k$ 枚金币都能放下，则方案合法。显然，**能放就放的贪心**不会差。

这个 $k$ 可以二分。并在相邻两格间建边，权值为它们承受能力的较小值。

这样，点限制变成边限制，建**克鲁斯卡尔最大重构树**，可以保证限制最小。

---

### DP

设 $f_u$ 表示在节点 $u$ 的子树中随意移动时，最少剩下多少金币。

#### 初始

- 如果 $u$ 是叶子节点且对应边界格子，并且满足 $k \leq d_{u_x, u_y}$，则 $f_u = k - 1$（当前位置可以放一枚金币）。
- 否则，$f_u = \infty$。

#### 转移

对于非叶子节点 $u$：

- 如果左子树的 $f \leq lim_u$（$lim_u$ 是边限制），更新 $f_u = \min(f_u, f_{ls_u} - (si_u - si_{ls_u}))$ 满足当前限制后，右子树可以随意移动。

- 右子树同理。

#### 判合法

最后，如果根的 $f \leq 0$，就可以放下 $k$ 枚金币，合法。

---

排序桶排就是 $O \left ( nm \right )$。

```cpp
#include <bits/stdc++.h>
#define ls son[p][0]
#define rs son[p][1]
#define mid (l + r >> 1)
using namespace std;

inline int read()
{
    int f = 0, ans = 0;
    char c = getchar();
    while (!isdigit(c))
        f |= c == '-', c = getchar();
    while (isdigit(c))
        ans = (ans << 3) + (ans << 1) + c - 48, c = getchar();
    return f ? -ans : ans;
}
void write(int x)
{
    if (x < 0)
        putchar('-'), x = -x;
    if (x > 9)
        write(x / 10);
    putchar(x % 10 + '0');
}
constexpr int N = 1e6 + 5, M = N << 1;

#ifndef ATCODER_DSU_HPP
#define ATCODER_DSU_HPP 1

// #include <algorithm>
// #include <cassert>
// #include <vector>

namespace atcoder
{

    // Implement (union by size) + (path compression)
    // Reference:
    // Zvi Galil and Giuseppe F. Italiano,
    // Data structures and algorithms for disjoint set union problems
    struct dsu
    {
    public:
        dsu() : _n(0) {}
        explicit dsu(int n) : _n(n) /* , parent_or_size(n, -1) */
        {
            for (int i = 0; i < n; ++i)
                parent_or_size[i] = -1;
        }

        int merge(int x, int y)
        {
            // assert(0 <= a && a < _n);
            // assert(0 <= b && b < _n);
            // int x = leader(a), y = leader(b);
            // if (x == y)
            //     return x;
            // if (-parent_or_size[x] < -parent_or_size[y])
            //     std::swap(x, y);
            parent_or_size[x] += parent_or_size[y];
            parent_or_size[y] = x;
            return x;
        }

        // bool same(int a, int b)
        // {
        //     assert(0 <= a && a < _n);
        //     assert(0 <= b && b < _n);
        //     return leader(a) == leader(b);
        // }

        int leader(int a)
        {
            // assert(0 <= a && a < _n);
            if (parent_or_size[a] < 0)
                return a;
            return parent_or_size[a] = leader(parent_or_size[a]);
        }

        // int size(int a)
        // {
        //     assert(0 <= a && a < _n);
        //     return -parent_or_size[leader(a)];
        // }

        // std::vector<std::vector<int>> groups()
        // {
        //     std::vector<int> leader_buf(_n), group_size(_n);
        //     for (int i = 0; i < _n; i++)
        //     {
        //         leader_buf[i] = leader(i);
        //         group_size[leader_buf[i]]++;
        //     }
        //     std::vector<std::vector<int>> result(_n);
        //     for (int i = 0; i < _n; i++)
        //     {
        //         result[i].reserve(group_size[i]);
        //     }
        //     for (int i = 0; i < _n; i++)
        //     {
        //         result[leader_buf[i]].push_back(i);
        //     }
        //     result.erase(
        //         std::remove_if(result.begin(), result.end(),
        //                        [&](const std::vector<int> &v)
        //                        { return v.empty(); }),
        //         result.end());
        //     return result;
        // }

    private:
        int _n;
        // root node: -1 * component size
        // otherwise: parent
        // std::vector<int> parent_or_size;
        int parent_or_size[M];
    };

} // namespace atcoder

#endif // ATCODER_DSU_HPP
int n, m, f[M], si[M];
int val[M], son[M][2];
int t, q[M];
vector<vector<int>> a;
vector<pair<int, int>> cnt[N];
inline int get_hash(int x, int y) { return (x - 1) * m + y; }
inline int build()
{
    atcoder::dsu d(n * m << 1 | 1);
    int tot = n * m, p = n * m;
    for (int i = 1e6; tot != 1; --i)
        for (auto &[u, v] : cnt[i])
            if ((u = d.leader(u)) != (v = d.leader(v)))
            {
                val[++p] = i;
                ls = u, rs = v;
                d.merge(p, u), d.merge(p, v);
                q[++t] = p;
                if (--tot == 1)
                    break;
            }
    return p;
}
// void dfs(int p, int k)
// {
//     if (!ls && !rs)
//     {
//         if (k <= val[p] &&
//             ((p - 1) / m + 1 == 1 || (p - 1) / m + 1 == n || (p - 1) % m + 1 == 1 || (p - 1) % m + 1 == m))
//             f[p] = k - 1;
//         si[p] = 1;
//         return;
//     }
//     dfs(ls, k), dfs(rs, k);
//     if (f[ls] <= val[p])
//         f[p] = min(f[p], f[ls] - si[rs]);
//     if (f[rs] <= val[p])
//         f[p] = min(f[p], f[rs] - si[ls]);
//     si[p] = si[ls] + si[rs];
// }
inline void dfs_unrecursive(int k)
{
    for (int i = 1; i <= t; ++i)
    {
        int p = q[i];
        if (!ls && !rs)
        {
            if (k <= val[p] &&
                ((p - 1) / m + 1 == 1 || (p - 1) / m + 1 == n || (p - 1) % m + 1 == 1 || (p - 1) % m + 1 == m))
                f[p] = k - 1;
            si[p] = 1;
            continue;
        }
        if (f[ls] <= val[p])
            f[p] = min(f[p], f[ls] - si[rs]);
        if (f[rs] <= val[p])
            f[p] = min(f[p], f[rs] - si[ls]);
        si[p] = si[ls] + si[rs];
    }
}
signed main()
{
    // freopen(".in", "r", stdin);
    // freopen(".out", "w", stdout);
    n = read(), m = read();
    for (int i = 1; i <= n; ++i)
        for (int j = 1; j <= m; ++j)
            val[get_hash(i, j)] = read();
    for (int i = 1; i < n; ++i)
        for (int j = 1; j < m; ++j)
        {
            cnt[min(val[get_hash(i, j)], val[get_hash(i, j + 1)])].emplace_back(get_hash(i, j), get_hash(i, j + 1));
            cnt[min(val[get_hash(i, j)], val[get_hash(i + 1, j)])].emplace_back(get_hash(i, j), get_hash(i + 1, j));
        }
    for (int i = 1; i < n; ++i)
        cnt[min(val[get_hash(i, m)], val[get_hash(i + 1, m)])].emplace_back(get_hash(i, m), get_hash(i + 1, m));
    for (int j = 1; j < m; ++j)
        cnt[min(val[get_hash(n, j)], val[get_hash(n, j + 1)])].emplace_back(get_hash(n, j), get_hash(n, j + 1));
    for (int i = 1; i <= n * m; ++i)
        q[++t] = i;
    int l = 0, r = 1e6, ans = -1, rt = build();
    auto check = [&](int x)
    {
        memset(f, 0x3f, sizeof(f));
        // dfs(rt, x);
        dfs_unrecursive(x);
        return f[rt] <= 0;
    };
    while (l <= r)
        if (check(mid))
            ans = mid, l = mid + 1;
        else
            r = mid - 1;
    write(ans), putchar('\n');
    return 0;
}
```
