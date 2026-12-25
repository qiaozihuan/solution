# P3438 题解

## 前言

作者参考了[这篇题解](https://www.luogu.com.cn/article/q179otrt)。思路与该题解中的“正经思路”一致。

这是一篇“启发式”题解，每一个提示都会指向思维路径中的下一步，循序渐进的启发你解决这道题。

当你想不出下一步时，就点开下一个提示，然后可以尝试继续思考。

---

## 题意简述

给定一个 $n \times m$ 的矩阵，其中有一些格子是“坏点”。

现在要从 $(sx, sy)$ 走到 $(tx, ty)$ ，求路径上所有点到最近坏点欧几里得距离最小值的最大值。

求这个最大值的平方。

---

## 题目分析

:::::info[提示 1：二分]

看到形如“最小值的最大值”，考虑二分答案。

::::info[提示 2：`BFS`]

二分的判定过程是一个连通性问题，可以使用`BFS`。

::::

::::info[提示 3：预处理]

使用`BFS`前需要知道哪些点可以经过，哪些点不可以经过。

::::

::::info[提示 4：需要优化]

暴力判断每个点是否可以经过复杂度过高！

::::

::::info[提示 5：优化预处理]

考虑预处理 $(i, j)$ 到最近坏点的距离，记为 $D_{ij}$ 。

:::info[提示 6：增加辅助状态]

考虑先求出每个点离本行内坏点的最小距离，记为 $F_{ij}$ 。

:::

:::info[提示 7：辅助状态计算]

枚举每一行 $i$，对于每一个 $j$，在当前行的坏点集合里二分查找即可。

:::

:::info[提示 8：状态转移方程]

考虑 $D_{ij}$ 和 $F_{ij}$ 的关系：

$$ \Large
D_{ij} = \underset{1 \le k \le n}{\min}\ \{F_{kj}^2 + (i - k)^2\}\\
$$

$$ \Large
D_{ij} = \underset{1 \le k \le n}{\min}\ \{F_{kj}^2 + i^2 - 2ik + k^2\}\\
$$

$$ \Large
D_{ij} = i^2 + \underset{1 \le k \le n}{\min}\ \{-2ki + F_{kj}^2 + k^2\}\\
$$

采用以上任意一个转移方程都可以实现暴力版本，后文暴力 DP 版代码来源于此，复杂度 $O(n^2m)$ 。

:::

:::info[提示 9 ：斜率优化技巧]

观察状态转移方程：

$$ \Large
D_{ij} = i^2 + \underset{1 \le k \le n}{\min}\ \{-2ki + F_{kj}^2 + k^2\}\\
$$

该式计算时可以在外层先枚举 $j$，对 $i$ 的维度可以使用斜率优化。

其中把 $-2k$ 看作斜率，把 $F_{kj}^2 + k^2$ 看作截距，把 $i$ 看作 $x$ 。

由于 $\min$ 内的式子与 $D_{ij}$ 无关，所以应该先加入所有直线，再完成所有查询。

:::

至此，预处理部分复杂度降至 $O(nm\ \log m)$，二分套`BFS`复杂度 $O(nm\ \log(n^2 + m^2))$，总复杂度可以接受，瓶颈在二分答案。

::::

:::::

---

:::warning[警示后人]

- 二分查找之前要排序。
  - ```cpp
    for (LL i = 1; i <= n; i++) {
        sort(bads[i].begin(), bads[i].end());
    }
    ```
- `BFS`最前面要先判断起点是否满足条件。
  - ```cpp
    if (dp[sr][sc] < x) {
        return false;
    }
    ```
- 使用`INF`时容易爆`long long`，尤其要注意两个`f`值的相乘（`0x3f` $\times$ `0x3f`）。
  - ```cpp
    if (f[k][j] > INF) {
        continue;
    }
    ```
- 注意斜率优化前的“哨兵”直线，为了满足单调性，斜率应为 $0$，截距应为一个足够大的数，但不宜使用`INF`，避免相乘过大爆`long long`。
  - ```cpp
    ConvexHull lines(0, 1e9);
    ```

:::

---

## 代码实现

- **代码仅供参考**。
- 作者的二分使用递归写法，并且二分区间左闭右开。
- 为了通用性，作者的斜率优化使用二分 $+$ 单调栈的写法。
- 作者斜率优化的写法较为不同，是将斜率维护封装成一个抽象数据结构来使用。

::::success[（暴力 DP 版）代码]

这个版本的代码不使用斜率优化，其余地方与正解一致。

```cpp
#include <iostream>
#include <algorithm>
#include <cstring>
#include <vector>
#include <queue>
using namespace std;

using LL = long long;

const LL INF = 1e18 + 10;
const LL N = 1010;
const LL dr[4] = {0, 0, -1, 1};
const LL dc[4] = {-1, 1, 0, 0};
LL f[N][N], dp[N][N];
bool pushed[N][N];
vector<LL> bads[N];
LL n, m, sr, sc, tr, tc, cnt;

bool connected(LL x) {
    if (dp[sr][sc] < x) {
        return false;
    }
    memset(pushed, false, sizeof(pushed));
    queue<pair<LL, LL>> q;
    q.push({sr, sc});
    pushed[sr][sc] = true;
    while (!q.empty()) {
        pair<LL, LL> point = q.front(); q.pop();
        LL r = point.first;
        LL c = point.second;
        for (LL i = 0; i < 4; i++) {
            LL nr = r + dr[i];
            LL nc = c + dc[i];
            if (nr < 1 || nr > n || nc < 1 || nc > m) {
                continue;
            }
            if (pushed[nr][nc] || dp[nr][nc] < x) {
                continue;
            }
            q.push({nr, nc});
            pushed[nr][nc] = true;
        }
    }
    return pushed[tr][tc];
}

LL _lower_bound(LL l, LL r) {
    if (l >= r) {
        return l;
    }
    LL mid = l + (r - l) / 2;
    if (connected(mid)) {
        return _lower_bound(mid + 1, r);
    } else {
        return _lower_bound(l, mid);
    }
}

int main() {
    cin >> n >> m >> sr >> sc >> tr >> tc >> cnt;
    for (LL i = 1; i <= cnt; i++) {
        LL r, c;
        cin >> r >> c;
        bads[r].push_back(c);
    }
    for (LL i = 1; i <= n; i++) {
        sort(bads[i].begin(), bads[i].end());
    }
    memset(f, 0x3f, sizeof(f));
    for (LL i = 1; i <= n; i++) {
        for (LL j = 1; j <= m; j++) {
            LL len = bads[i].size();
            LL pos = lower_bound(bads[i].begin(), bads[i].end(), j) - bads[i].begin();
            if (pos > 0) {
                f[i][j] = min(f[i][j], j - bads[i][pos - 1]);
            }
            if (pos < len) {
                f[i][j] = min(f[i][j], bads[i][pos] - j);
            }
        }
    }
    memset(dp, 0x3f, sizeof(dp));
    for (LL j = 1; j <= m; j++) {
        for (LL i = 1; i <= n; i++) {
            for (LL k = 1; k <= n; k++) {
                if (f[k][j] > INF) {
                    continue;
                }
                dp[i][j] = min(dp[i][j], i * i + -2 * k * i + f[k][j] * f[k][j] + k * k);
            }
        }
    }
    cout << _lower_bound(1, n * n + m * m) - 1 << endl;
    return 0;
}
```

::::

::::success[（斜率优化版）代码]

这个版本的代码使用斜率优化。

```cpp
#include <iostream>
#include <algorithm>
#include <cstring>
#include <vector>
#include <queue>
using namespace std;

using LL = long long;

struct Line {
    LL k, b;
};

struct ConvexHull {
    vector<Line> lines;

    ConvexHull(LL k = 0, LL b = 0) {
        lines.push_back({k, b});
    }

    void add_line(LL k, LL b) {
        Line l = lines.back();
        if (l.k == k && l.b <= b) {
            return;
        }
        LL len = lines.size();
        while (len >= 2) {
            Line l1 = lines[len - 1];
            Line l2 = lines[len - 2];
            LL k1 = l1.k; LL b1 = l1.b;
            LL k2 = l2.k; LL b2 = l2.b;
            if ((k - k1) * (b2 - b) >= (k - k2) * (b1 - b)) {
                lines.pop_back(); len--;
            } else {
                break;
            }
        }
        lines.push_back({k, b});
    }

    LL rec_min(LL l, LL r, LL x) {
        if (l >= r) {
            LL id = min(l - 1, LL(lines.size() - 1));
            return lines[id].k * x + lines[id].b;
        }
        LL mid = l + (r - l) / 2;
        LL k1 = lines[mid].k;
        LL b1 = lines[mid].b;
        if (mid == 0) {
            return rec_min(mid + 1, r, x);
        }
        LL k2 = lines[mid - 1].k;
        LL b2 = lines[mid - 1].b;
        if (b2 - b1 >= x * (k1 - k2)) {
            return rec_min(mid + 1, r, x);
        } else {
            return rec_min(l, mid, x);
        }
    }

    LL min_y(LL x) {
        LL len = lines.size();
        return rec_min(0, len, x);
    }
};

const LL INF = 1e18 + 10;
const LL N = 1010;
const LL dr[4] = {0, 0, -1, 1};
const LL dc[4] = {-1, 1, 0, 0};
LL f[N][N], dp[N][N];
bool pushed[N][N];
vector<LL> bads[N];
LL n, m, sr, sc, tr, tc, cnt;

bool connected(LL x) {
    if (dp[sr][sc] < x) {
        return false;
    }
    memset(pushed, false, sizeof(pushed));
    queue<pair<LL, LL>> q;
    q.push({sr, sc});
    pushed[sr][sc] = true;
    while (!q.empty()) {
        pair<LL, LL> point = q.front(); q.pop();
        LL r = point.first;
        LL c = point.second;
        for (LL i = 0; i < 4; i++) {
            LL nr = r + dr[i];
            LL nc = c + dc[i];
            if (nr < 1 || nr > n || nc < 1 || nc > m) {
                continue;
            }
            if (pushed[nr][nc] || dp[nr][nc] < x) {
                continue;
            }
            q.push({nr, nc});
            pushed[nr][nc] = true;
        }
    }
    return pushed[tr][tc];
}

LL _lower_bound(LL l, LL r) {
    if (l >= r) {
        return l;
    }
    LL mid = l + (r - l) / 2;
    if (connected(mid)) {
        return _lower_bound(mid + 1, r);
    } else {
        return _lower_bound(l, mid);
    }
}

int main() {
    cin >> n >> m >> sr >> sc >> tr >> tc >> cnt;
    for (LL i = 1; i <= cnt; i++) {
        LL r, c;
        cin >> r >> c;
        bads[r].push_back(c);
    }
    for (LL i = 1; i <= n; i++) {
        sort(bads[i].begin(), bads[i].end());
    }
    memset(f, 0x3f, sizeof(f));
    for (LL i = 1; i <= n; i++) {
        for (LL j = 1; j <= m; j++) {
            LL len = bads[i].size();
            LL pos = lower_bound(bads[i].begin(), bads[i].end(), j) - bads[i].begin();
            if (pos > 0) {
                f[i][j] = min(f[i][j], j - bads[i][pos - 1]);
            }
            if (pos < len) {
                f[i][j] = min(f[i][j], bads[i][pos] - j);
            }
        }
    }
    memset(dp, 0x3f, sizeof(dp));
    for (LL j = 1; j <= m; j++) {
        ConvexHull lines(0, 1e9);
        for (LL i = 1; i <= n; i++) {
            if (f[i][j] > INF) {
                continue;
            }
            lines.add_line(-2 * i, f[i][j] * f[i][j] + i * i);
        }
        for (LL i = 1; i <= n; i++) {
            dp[i][j] = i * i + min(dp[i][j], lines.min_y(i));
        }
    }
    cout << _lower_bound(1, n * n + m * m) - 1 << endl;
    return 0;
}
```

::::

---
