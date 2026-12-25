[![](https://img.shields.io/badge/luogu-P5902-blue?logo=luogu)](https://www.luogu.com.cn/problem/P5902)

## 解题思路

首先考虑没有同一天展销会的情况。

暴力 dp 是显然的，按日期排序后 $n^2$ 转移即可：

$$
dp_i = \max_{1 \leq j < i} \big(dp_j - cost(j, i)\big) + M_i
\\
cost(j, i) = \begin{cases} U(L_j - L_i) & L_j > L_i \\ D(L_i - L_j) & L_i > L_j \\ 0 & L_i = L_j\end{cases}
$$

考虑优化，先将 $cost$ 拆开：

$$
dp_i = \max_{1 \leq j < i} \left( dp_j - 
\begin{cases}
UL_j & L_j > L_i \\
DL_i & L_i > L_j \\
0 & L_i = L_j
\end{cases} + 
\begin{cases} 
UL_i & L_j > L_i \\
DL_j & L_i > L_j \\
0 & L_i = L_j
\end{cases}
\right) + M_i
$$

我们可以考虑对顺流而下和逆流而上两种情况分别建线段树 / 树状数组。支持单点修改，前 / 后缀查询最大值。

然后考虑有同一天展销会的情况。

不难发现同一天内的转移是不可能出现迂回路线的，因为这样一定不优。

所以我们从左往右扫一遍，从右往左扫一遍，最后更新 dp 值即可。

## AC Code
::::success[[ Accepted](https://www.luogu.com.cn/record/309420104)]
```cpp
#include <bits/stdc++.h>
#define int long long
#define epk emplace_back
using namespace std;
const int N = 5e5 + 5;
const int inf = 1e18;
int n, u, d, s;
int b[N], dp[N];
vector<int> pos;
struct node {
    int t, l, m, id;
}h[N];
bool cmp(node x, node y) {
    if (x.t == y.t) return x.l < y.l;
    return x.t < y.t;
}
struct BIT {
    int tr[N];
    inline void init() {
        memset(tr, -0x3f, sizeof tr);
        return ;
    }
    inline int lowbit(int x) {
        return x & -x;
    }
    void update(int x, int k) {
        while (x < N) {
            tr[x] = max(tr[x], k);
            x += lowbit(x);
        }
        return ;
    }
    int query(int x) {
        int res = -inf;
        while (x > 0) {
            res = max(res, tr[x]);
            x -= lowbit(x);
        }
        return res;
    }
}tr1, tr2;
void insert(int id, int x, int f) {
    tr1.update(id, f + d * x);
    tr2.update((int)pos.size() - id + 1, f - u * x);
    return ;
}
signed main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    cin >> n >> u >> d >> s;
    tr1.init(), tr2.init();
    pos.epk(s);
    for (int i = 1; i <= n; i++) {
        cin >> h[i].t >> h[i].l >> h[i].m;
        pos.epk(h[i].l);
    }
    sort(pos.begin(), pos.end());
    pos.erase(unique(pos.begin(), pos.end()), pos.end());
    for (int i = 1; i <= n; i++) {
        h[i].id = lower_bound(pos.begin(), pos.end(), h[i].l) - pos.begin() + 1;
    }
    sort(h + 1, h + 1 + n, cmp);
    int ans = 0;
    insert(lower_bound(pos.begin(), pos.end(), s) - pos.begin() + 1, s, 0);
    for (int l = 1; l <= n; l++) {
        int r = l;
        while (r <= n && h[l].t == h[r].t) r++;
        for (int i = l; i <= r - 1; i++) {
            int id = h[i].id, x = h[i].l;
            int val1 = tr1.query(id) - d * x;
            int val2 = tr2.query((int)pos.size() - id + 1) + u * x;
            b[i] = max(val1, val2);
        }
        dp[l] = b[l] + h[l].m;
        for (int i = l + 1; i <= r - 1; i++) {
            int dist = h[i].l - h[i - 1].l;
            dp[i] = max(b[i], dp[i - 1] - d * dist) + h[i].m;
        }
        int tmp = b[r - 1] + h[r - 1].m;
        dp[r - 1] = max(dp[r - 1], tmp);
        for (int i = r - 2; i >= l; i--) {
            int dist = h[i + 1].l - h[i].l;
            tmp = max(b[i], tmp - u * dist) + h[i].m;
            dp[i] = max(dp[i], tmp);
        }
        for (int i = l; i <= r - 1; i++) {
            int x = h[i].l;
            insert(h[i].id, x, dp[i]);
            int back;
            if (x <= s) {
                back = d * (s - x);
            } else {
                back = u * (x - s);
            }
            ans = max(ans, dp[i] - back);
        }
        l = r - 1;
    }
    cout << ans;
    return 0;
}
```
::::
