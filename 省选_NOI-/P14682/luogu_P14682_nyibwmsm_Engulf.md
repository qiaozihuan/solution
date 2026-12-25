第一步，令 $c_i = a_i - b_i = -b_i$，题目转化成每次选择环上一段 $+1$，使 $c_i$ 全变为 $0$。

第二步，对 $c$ 差分得到 $d$，要通过使一些数 $\pm1$ 使 $d_i$ 全变为 $0$。

不妨把所有需要 $+1$ 的位置按递增顺序记为 $i_1,i_2,\dots,i_k$，把所有需要 $-1$ 的位置按递增顺序记为 $j_1,j_2,\dots,j_p$。

类似归并排序地两两配对，则某一组 $(i, j)$ 对应一个最终的区间 $(i, j - 1)$。

发现 $k \ge p$，也就是 $+1$ 一定不少于 $-1$，因为有后缀加的操作，$n+1$ 的 $-1$ 我们没有计入。但由于这是一个环结构，可以将剩下的 $i'$ 和前面满足 $j < i'$ 的二元组 $(1, j)$ 拼成一个操作。

如果没有这样的二元组，就只能单开一个 $(i', n)$。

可以做到线性，但我的实现为了方便用了 `set`。问题不大。

:::success[实现]
```cpp line-numbers
#include <bits/stdc++.h>

using namespace std;

#ifdef ONLINE_JUDGE
#define debug(...) 0
#else
#define debug(...) fprintf(stderr, __VA_ARGS__), fflush(stderr)
#endif

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    int n; cin >> n;
    vector<int> a(n + 1);
    for (int i = 1; i <= n; i++) cin >> a[i], a[i] *= -1;
    for (int i = n; i >= 1; i--) a[i] -= a[i - 1];
    set<pair<int, int>> u, v;
    for (int i = 1; i <= n; i++) {
        if (a[i] < 0) u.emplace(i, -a[i]);
        else if (a[i] > 0) v.emplace(i, a[i]);
    }

    debug("+1: "); for (auto [x, y]: u) debug("(%d, %d) ", x, y);
    debug("\n");
    debug("-1: "); for (auto [x, y]: v) debug("(%d, %d) ", x, y);
    debug("\n");

    long long sum = 0;
    set<tuple<int, int, int>> vec;
    vector<tuple<int, int, int>> ans;

    auto insert = [&](int l, int r, int d, int k) {
        while (k--) {
            if (ans.size() == 2e5 + 1) break;
            ans.emplace_back(l, r, d);
        }
    };

    for (auto [j, val]: v) {
        while (val) {
            auto [i, atai] = *u.begin(); u.erase(u.begin());
            int d = min(val, atai);
            sum += d;
            vec.emplace(i, j, d);
            // insert(i, j - 1, d);
            val -= d;
            if (atai - d > 0) u.emplace(i, atai - d);
        }
    }

    for (auto [l, r, d]: vec) debug("[%d, %d, %d]\n", l, r, d);
    debug("-1: ");
    for (auto [i, atai]: u) debug("(%d, %d)\n", i, atai);

    for (auto [p, x]: u) {
        while (x && !vec.empty()) {
            auto [l, r, d] = *vec.begin(); vec.erase(vec.begin());
            if (l != 1 || r > p) {
                vec.emplace(l, r, d);
                break;
            }
            int k = min(x, d);

            insert(l, r - 1, p, k);

            x -= k;
            if (d - k > 0) vec.emplace(l, r, d - k);
        }
        sum += x;
        insert(p, n, 0, x);
    }
    qwq:;
    for (auto [l, r, d]: vec) insert(l, r - 1, 0, d);

    cout << sum << "\n";
    if (sum <= 2e5) {
        for (auto [l, r, d]: ans) {
            if (!d) cout << l << " " << r << "\n";
            else cout << d << " " << r << "\n";
        }
    }

    return 0;
}
```
:::
