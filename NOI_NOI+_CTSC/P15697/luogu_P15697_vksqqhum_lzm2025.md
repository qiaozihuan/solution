随机跳题跳到的，秒了。

## 题意简述

有 $n$ 天，每一天都可以完成如下操作（可以同时做或者不做）：

- 购买食材。
- 烹饪。

第 $i$ 天购买的食材新鲜度为 $f_i$，食材每过一天新鲜度减少 $1$。在第 $i$ 天烹饪新鲜度为 $x$ 的食材贡献为 $xc_i$，且要求：

- $x \ge l_i$。
- 第 $i + 1$ 天必须完成购买食材的操作。

要求第 $n$ 天必须完成烹饪操作，问 $n$ 天的总贡献之和最大值是多少。$n \le 2.5 \times 10^5$，$f_i \le 5 \times 10^4$，$c_i$ 单调不降且 $c_i \le 10^4$。

## 思路

有显然的一个 DP 是，设 $dp_i$ 表示上一次烹饪的时间为第 $i$ 天。转移时枚举上一次烹饪的时间 $j$，整理一下转移式可以得到：

$$
dp_i = \max_{\substack{0 \le j < i \\ f_{j + 1} + j + 1 \ge i + l_i}} dp_j + (f_{j + 1} + j + 1)c_i - ic_i
$$

考虑优化转移。如果没有 $f_{j + 1} + j + 1 \ge i + l_i$ 的限制，再去掉 $ic_i$ 一项之和 $i$ 有关的常数，可以发现贡献是关于 $c_i$ 的一次函数，可以使用李超线段树维护。

考虑加上这个条件，其实就是在 $f_{j + 1} + j + 1$ 的位置插入一条直线和查询所有大于等于 $i + l_i$ 的位置的一次函数最大值，也就是一个单点更新区间 $\max$ 的问题。开一棵后缀树状数组维护所有的李超线段树即可。

设 $F = \max f_i$，$C = \max c_i$，时空复杂度均为 $O(n \log (n + F) \log C)$，可以通过。

## 代码

```cpp
#include <bits/stdc++.h>
using namespace std;
using i64 = long long;
constexpr int C = 10000;
constexpr int F = 300000;
struct seg {
    i64 k, b;
    seg(i64 _k = 0, i64 _b = 0) : k(_k), b(_b) {}
    i64 operator()(const int x) const { return k * x + b; }
} a[250007];
bool cmp(int x, int y, int d) { return y == -1 || a[x](d) >= a[y](d); }
struct lichao_in_fenwick {
    struct lichao_sgt {
        struct node {
            int id, ls, rs;
            node(int idx = -1, int l = -1, int r = -1) : id(idx), ls(l), rs(r) {}
        } tree[67500007];
        int cur = 0;
        void update(int d, int l, int r, int &p) {
            if (p == -1)
                p = ++cur;
            int mid = (l + r) >> 1;
            if (cmp(d, tree[p].id, mid))
                swap(d, tree[p].id);
            if (d != -1) {
                if (cmp(d, tree[p].id, l))
                    update(d, l, mid, tree[p].ls);
                if (cmp(d, tree[p].id, r))
                    update(d, mid + 1, r, tree[p].rs);
            }
        }
        i64 query(int pos, int l, int r, int p) {
            if (p == -1)
                return -1;
            int mid = (l + r) >> 1;
            i64 ans = tree[p].id != -1 ? a[tree[p].id](pos) : -1;
            if (pos <= mid)
                ans = max(ans, query(pos, l, mid, tree[p].ls));
            else
                ans = max(ans, query(pos, mid + 1, r, tree[p].rs));
            return ans;
        }
    } t;
    int rt[F + 7];
    lichao_in_fenwick() { memset(rt, -1, sizeof(rt)); }
    void update(int p, int d) {
        while (p > 0) {
            t.update(d, 1, C, rt[p]);
            p -= p & -p;
        }
    }
    i64 query(int p, int pos) {
        i64 ans = -1;
        while (p <= F) {
            ans = max(ans, t.query(pos, 1, C, rt[p]));
            p += p & -p;
        }
        return ans;
    }
} t;
int n;
int f[250007];
int c[250007];
int l[250007];
i64 dp[250007];
signed main() {
    cin.tie(nullptr);
    cout.tie(nullptr);
    ios::sync_with_stdio(false);
    // freopen("P15697_16.in", "r", stdin);
    cin >> n;
    for (int i = 1; i <= n; i++)
        cin >> f[i];
    for (int i = 1; i <= n; i++)
        cin >> c[i];
    for (int i = 1; i <= n; i++)
        cin >> l[i];
    a[0] = seg(1 + f[1], 0);
    t.update(1 + f[1], 0);
    for (int i = 1; i <= n; i++) {
        dp[i] = t.query(i + l[i], c[i]) - (i64)i * c[i];
        if (i < n && dp[i] >= 0) {
            a[i] = seg(i + 1 + f[i + 1], dp[i]);
            t.update(i + 1 + f[i + 1], i);
        }
    }
    if (dp[n] < 0)
        cout << "Impossible\n";
    else
        cout << dp[n] << '\n';
}
```
