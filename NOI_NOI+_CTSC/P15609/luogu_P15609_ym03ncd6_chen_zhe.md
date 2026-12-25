**这是官方题解的 AI 中文翻译。**

首先，让我们处理平凡情况：如果所有权重之和不大于上限 $T$，那么最大总价值就等于所有价值之和。剩余的讨论将聚焦于更有趣的情况，即 $\sum W_i > T$，因此，无法拿走所有物品。

我们将从这个引理开始：导致贪婪算法返回最大总价值的 $M$ 值必须位于 $[T - W_{max} + 1, T]$ 区间内，其中 $W_{max} = \max\{W_i\}$。证明省略。

利用这个引理，我们可以将寻找最优 $M$ 的搜索范围仅聚焦在 $[\max(1, T - W_{max} + 1), T]$ 上。注意，即使对于这个缩减后的范围，重复模拟贪婪算法仍然无法通过时限，因为它具有 $O(N W_{max})$ 的时间复杂度。

我们的方法是逐个遍历从 $1$ 到 $N$ 的所有物品，同时维护一组 $M$ 的有效范围及其可能的总价值。起初，唯一的有效范围是 $[\max(1, T - W_{max} + 1), T]$，其长度为 $H = \min(W_{max}, T)$。

当轮到第 $i$ 个物品时，我们需要处理所有可用于拿走第 $i$ 个物品的范围。设该范围为 $[L, R]$，那么仅当 $W_i \le R$ 时我们才考虑此范围。存在 $2$ 种可能的情况：

1. $W_i < L$。在这种情况下，直接拿走第 $i$ 个物品并将范围更新为 $[L - W_i, R - W_i]$。
2. $L \le W_i \le R$。贪婪算法可能发生 $2$ 种情况。
* 物品被拿走→仅当 $M \in [W_i, R]$ 时发生。此时，范围变为 $[0, R - W_i]$。
* 物品无法被拿走→仅当 $M \in [L, W_i - 1]$ 时发生。

无论哪种方式，我们都需要创建这两个范围以考虑这两种情况。

回想一下，我们仅当 $W_i \le R$ 时才考虑范围 $[L, R]$（否则第 $i$ 个物品无法被拿走）。我们可以通过使用优先队列来存储范围（较大的 $R$ 优先）来加速范围处理，因此，最多只有 $1$ 个无法用于拿走第 $i$ 个物品的范围会被该过程“访问”。操作次数随后将由第 $2$ 种情况创建的范围总数所限制。

从上述操作来看，始终最多存在 $1$ 个满足 $0 < L$ 的范围，因此，第 $1$ 种情况只有 $1$ 个范围。对于第 $2$ 种情况，观察到每当我们要创建新范围时，所有范围的总长度保持不变。由于我们从一个长度为 $H$ 的范围开始，那么总共（对于所有物品）最多只能有 $H$ 个长度 $\ge 1$ 的有效范围。这意味着第 $2$ 种情况只能发生 $O(H)$ 次。

该解法的运行时间为 $O(N \log H)$，其中 $H = \min(W_{max}, T)$。本题解省略了一些细节。

```cpp
#include <bits/stdc++.h>
using namespace std;

const int N = 1e5 + 5;
const int MAX_VAL = 100000;

int n;
long long m;
int w[N];
int v[N];


void read() {
    scanf("%d %lld", &n, &m);
    for (int i = 1 ; i <= n ; i++) {
        scanf("%d", &w[i]);
    }
    for (int i = 1 ; i <= n ; i++) {
        scanf("%d", &v[i]);
    }
}

long long work() {
    priority_queue<pair<long long, pair<int, long long>>> pq;
    int initLength = min(m, MAX_VAL * 1ll);
    pq.push({m, {initLength, 0}});

    long long ret = 0;
    for (int i = 1 ; i <= n ; i++) {
        vector<pair<long long, pair<int, long long>>> upd;

        while (!pq.empty() && pq.top().first >= w[i]) {
            auto cur = pq.top();
            pq.pop();

            long long nval = cur.second.second + v[i];
            ret = max(ret, nval);

            long long en = cur.first;
            int len = cur.second.first;
            long long st = en - len + 1;

            if (st > w[i]) {
                upd.push_back({en-w[i], {len, nval}});
            } else {
                // split
                if (en > w[i]) {
                    upd.push_back({en-w[i], {en-w[i], nval}});
                }
                if (st < w[i]) {
                    upd.push_back({w[i]-1, {w[i]-st, cur.second.second}});
                }
            }
        }

        for (auto x : upd) {
            pq.push(x);
        }
    }

    return ret;
}

int main() {
    read();
    long long ret = work();
    printf("%lld\n", ret);
    return 0;
}
```

另解：

```cpp
#include <bits/stdc++.h>
using namespace std;

const int N = 1e5 + 5;
const int MAX_VAL = 100000;
const int INF = 1e9;
const int NO_CHANGE = -INF;

struct node {
    int minVal;
    int mins;

    int lazySet;
    int lazyAdd;

    node() {
        minVal = mins = 0;
        lazySet = NO_CHANGE;
        lazyAdd = NO_CHANGE;
    }

    void addLazy(int x) {
        if (lazySet != NO_CHANGE) {
            lazySet += x;
        } else {
            if (lazyAdd == NO_CHANGE) lazyAdd = x;
            else lazyAdd += x;
        }

        mins += x;
    }

    void setLazy(int x) {
        lazyAdd = NO_CHANGE;
        lazySet = x;
        mins = minVal + x;
    }

    node operator +(node other) const {
        node ret;
        ret.lazySet = ret.lazyAdd = NO_CHANGE;
        ret.minVal = min(minVal, other.minVal);
        ret.mins = min(mins, other.mins);
        return ret;
    }
};

int n;
long long m;
int w[N];
int v[N];

node stree[4 * N];

void read() {
    scanf("%d %lld", &n, &m);
    for (int i = 1 ; i <= n ; i++) {
        scanf("%d", &w[i]);
    }
    for (int i = 1 ; i <= n ; i++) {
        scanf("%d", &v[i]);
    }
}

void init(int id, int l, int r) {
    if (l == r) {
        stree[id].minVal = w[l];
        stree[id].mins = w[l];
        stree[id].lazyAdd = stree[id].lazySet = NO_CHANGE;
    } else {
        int mid = (l + r) / 2;
        int chld = id << 1;
        init(chld, l, mid);
        init(chld+1, mid+1, r);
        stree[id] = stree[chld] + stree[chld+1];
    }
}

void propagate(int id) {
    int chld = id << 1;
    for (int i = 0 ; i < 2 ; i++) {
        if (stree[id].lazySet != NO_CHANGE) {
            stree[chld+i].setLazy(stree[id].lazySet);
        } else if (stree[id].lazyAdd != NO_CHANGE) {
            stree[chld+i].addLazy(stree[id].lazyAdd);
        }
    }

    stree[id].lazyAdd = NO_CHANGE;
    stree[id].lazySet = NO_CHANGE;
}

void updateSet(int id, int l, int r, int x, int y, int val) {
    if (x <= l && r <= y) {
        stree[id].setLazy(val);
    } else {
        int mid = (l + r) / 2;
        int chld = id << 1;

        propagate(id);
        if (x <= mid)   updateSet(chld, l, mid, x, y, val);
        if (y > mid)    updateSet(chld+1, mid+1, r, x, y, val);
        stree[id] = stree[chld] + stree[chld+1];
    }
}

int getLowest(int id, int l, int r) {
    if (l == r) {
        return l;
    }

    int mid = (l + r) / 2;
    int chld = id << 1;

    propagate(id);
    if (stree[id].mins == stree[chld].mins) {
        return getLowest(chld, l, mid);
    }
    return getLowest(chld+1, mid+1, r);
}

long long work() {
    init(1, 1, n);
    vector<int> taken;
    long long total = 0;

    long long start = max(0ll, m - MAX_VAL);
    long long left = start;
    for (int i = 1 ; i <= n ; i++) {
        if (left >= w[i]) {
            taken.push_back(i);
            total += v[i];
            left -= w[i];
            updateSet(1, 1, n, i, i, INF);
        } else {
            updateSet(1, 1, n, i, i, -left);
        }
    }

    long long ret = total;
    for (long long i = start+1 ; i <= m ; i++) {
        stree[1].addLazy(-1);
        if (stree[1].mins > 0) {
            continue;
        }

        int newIdx = getLowest(1, 1, n);
        updateSet(1, 1, n, newIdx, newIdx, INF);
        if (newIdx < n) {
            updateSet(1, 1, n, newIdx+1, n, 0);
        }

        {
            while(!taken.empty() && taken.back() > newIdx) {
                total -= v[taken.back()];
                taken.pop_back();
            }
            taken.push_back(newIdx);
            total += v[newIdx];
        }

        // printf("i %lld newIdx %d:", i, newIdx);
        // for (int x : taken) printf(" %d", x);
        // puts("");

        ret = max(ret, total);
    }

    return ret;
}

int main() {
    read();
    long long ret = work();
    printf("%lld\n", ret);
    return 0;
}
```
