考虑设 $dp[0/1/2][x][y]$ 表示标记了一个技能，上一次学习另外两个技能分别是在第 $x$ 天和第 $y$ 天，在此之后一直在学习被标记的技能。

假设我们在第 $k$ 天时改为学习另一项技能，那么转移应该是将 $x,y$ 中的一者变为 $k$ ，然后加上 $a[k]-a[\max(x,y)]-(k-\max(x,y))^2$。

容易发现每次转移时只会转移 $x$ 和 $y$ 中相同的项，所以对每一行和每一列维护一个李超线段树即可。其实因为只会加入新的项，所以只需要用单调队列维护一个凸包。复杂度 $O(n^2)$。

但是题目中提到技能熟练度不会小于 $0$，很显然如果出现了这种情况我们只要将这一项技能换成别的技能即可收益最大化，但是这个做法无法正确维护这种情况。

脑测发现如果有这种情况，那么在某一天之前一定不会学习这一项技能。于是我们设 $g[0/1/2][0/1/2][x]$ 标记从来没碰过的技能，当前正在学习的技能和另一项技能上次学习的时间。

转移同上。总复杂度 $O(n^2)$。

code by gpt:
```cpp
#include <bits/stdc++.h>
using namespace std;
using i64 = long long;
using i128 = __int128_t;

const i64 NEG = -(1LL << 60);

struct Hull {
    struct Line {
        i64 k, b;
        i64 value(i64 x) const { return k * x + b; }
    };
    deque<Line> q;

    // 斜率严格递增；判断中间的直线 b 是否可以删去。
    static bool bad(const Line &a, const Line &b, const Line &c) {
        return (i128)(a.b - b.b) * (c.k - b.k)
             >= (i128)(b.b - c.b) * (b.k - a.k);
    }

    void add(i64 k, i64 b) {
        Line c{k, b};
        while (q.size() >= 2 && bad(q[q.size() - 2], q.back(), c))
            q.pop_back();
        q.push_back(c);
    }

    // 每个凸包的查询横坐标单调递增。
    i64 query(i64 x) {
        if (q.empty()) return NEG;
        while (q.size() >= 2 && q[0].value(x) <= q[1].value(x))
            q.pop_front();
        return q.front().value(x);
    }
};

void solve() {
    int n;
    cin >> n;
    vector<i64> sum[3];
    for (int p = 0; p < 3; p++) sum[p].assign(n + 1, 0);
    for (int i = 1; i <= n; i++) {
        for (int p = 0; p < 3; p++) {
            i64 a;
            cin >> a;
            sum[p][i] = sum[p][i - 1] + a;
        }
    }

    // 辅助模型：未练过的技能不扣分，练过以后允许等级为负。
    // 只练过 p、q：当前练 p，q 上次在第 x 天练习。
    // g = 当前总等级 - sum[p][i] + i*(i+1)/2 - i*x。
    vector<i64> g[3][3], next3[3][3];
    Hull hull2[3][3];
    // 三项都练过：当前练 p，第三项 r 上次在第 y 天练习。
    // hull3[p][q][y] 存直线 x*t + H，其中 x 是 q 上次练习的日期。
    // H = 当前总等级 - sum[p][i] + i*(i+1) - i*(x+y)。
    vector<Hull> hull3[3][3];
    for (int p = 0; p < 3; p++) {
        for (int q = 0; q < 3; q++) {
            if (p == q) continue;
            g[p][q].assign(n + 1, NEG);
            next3[p][q].assign(n + 1, NEG);
            hull3[p][q].resize(n + 1);
        }
    }

    i64 ans = max({sum[0][n], sum[1][n], sum[2][n]});
    const i64 tri_n = 1LL * n * (n + 1) / 2;

    for (int i = 1; i < n; i++) {
        // 先查询：只能使用第 i 天结束时已经存在的状态。
        i64 next2[3][3]{};
        i64 square = 1LL * i * i;
        i64 tri_prev = 1LL * i * (i - 1) / 2;

        for (int p = 0; p < 3; p++) {
            for (int q = 0; q < 3; q++) {
                if (p == q) continue;
                int r = 3 - p - q;
                i64 diff = sum[p][i] - sum[q][i];

                // 第 i+1 天从 p 切换到 q，之后恰好练过两项技能。
                // 分别考虑 q 第一次练习，以及之前已经练过 q。
                next2[q][p] = diff + max(
                    -tri_prev, hull2[p][q].query(i) - square
                );

                for (int y = 1; y < i; y++) {
                    // 第 i+1 天从 p 切换到 q，第三项 r 上次在 y 天练习。
                    // 分别考虑 q 第一次练习，以及之前三项都已经练过。
                    next3[q][p][y] = diff + max(
                        g[p][r][y] - tri_prev,
                        hull3[p][q][y].query(i) - square
                    );
                }
            }
        }

        // 再统一插入第 i+1 天的新状态，避免同一天的转移相互影响。
        for (int p = 0; p < 3; p++) {
            for (int q = 0; q < 3; q++) {
                if (p == q) continue;
                int r = 3 - p - q;

                i64 v = next2[p][q];
                g[p][q][i] = v;
                hull2[p][q].add(i, v);
                // 此后一直练 p，直到第 n 天，更新答案。
                ans = max(ans, v + sum[p][n] - tri_n + 1LL * n * i);

                for (int y = 1; y < i; y++) {
                    v = next3[p][q][y];
                    // 当前练 p，q 上次在 i 天练习，r 上次在 y 天练习。
                    // 同一状态放入两个凸包，分别供下一次切换到 q、r 使用。
                    hull3[p][q][y].add(i, v);
                    hull3[p][r][i].add(y, v);
                    ans = max(ans, v + sum[p][n] - 2 * tri_n
                                   + 1LL * n * (i + y));
                }
            }
        }
    }
    cout << ans << '\n';
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    int T;
    cin >> T;
    while (T--) solve();
    return 0;
}
```
