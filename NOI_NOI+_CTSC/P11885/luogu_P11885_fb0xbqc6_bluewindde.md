做法来自 [Rain_chr](https://www.luogu.com.cn/user/684254)。

接下来的描述把岛看成有向图，$v_i$ 表示存在有向边 $(i, v_i)$。称边 $(i, v_i)$ 包含边 $(j, v_j)$，当且仅当 $i < j \land v_i \geqslant v_j$。

题目特殊性质事实上允许直接维护任一个点到其他所有点的最短路。因为对于一条边 $(u, v_u)$，包含它的边都不会影响 $u$ 到其他点的最短路，它包含的跳跃一定没有它本身优。

倒序扫描，维护当前点 $u$ 到其他所有点的最短路 $d_{u, i}$，在两种转移中取较小值：

- 从边 $(u, u + 1)$ 转移，对 $i > u$，$d_{u, i} \leftarrow d_{u+1, i} + 1$；
- 从边 $(u, v_u)$ 转移，对 $i \geqslant v_u$，$d_{u, i} \leftarrow d_{u+1, i} + 1$。

第二种转移改写为：在第一种转移的基础上，对 $i \geqslant v_u$，同时进行 $d_{u, i} \leftarrow d_{u, i} - d_{u, v_u} + 1$。用支持后缀加、后缀查询小于 $k$ 的位置的个数的数据结构维护即可。

容易想到分块，块内用树状数组维护小于 $k$ 的位置个数。时间复杂度 $O(\frac {n^2} B + B n \log n) \geqslant O(n \sqrt{n \log n})$，其中 $B$ 是块长，在 $B = \sqrt{\frac n {\log n}}$ 时取到最小值。该做法不能通过，在 $B = 200$ 时可以得到 $33$ 分。

注意特殊性质也保证了第二种转移的 $d_{u, i} - d_{u, v_u} + 1$ 的相反数之和是不超过 $n - 1$ 的。所以可以在块内维护一个桶，用指针扫即可维护答案。时间复杂度 $O(\frac {n^2} B + Bn) \geqslant O(n \sqrt n)$，在 $B = \sqrt n \approx 550$ 时取到最小值。

---

分别给出分块 + 树状数组和分块 + 桶的代码。

```cpp
#include <iostream>

using namespace std;

const int block_size = 200;

int n, k;
int nxt[300005];

int a[300005];

static inline int lowbit(int x) { return x & (-x); }
struct BIT {
    unsigned char c[300005];
    inline void add(int x, int w) {
        x = max(x, 1);
        while (x <= n) {
            c[x] += w;
            x += lowbit(x);
        }
    }
    inline int query(int x) const {
        int ret = 0;
        while (x) {
            ret += c[x];
            x -= lowbit(x);
        }
        return ret;
    }
};

int b[300005];
struct block {
    int l, r, tag;
    BIT rk;
    inline void breakdown() {
        for (int i = l; i <= r; ++i) {
            rk.add(a[i], -1);
            a[i] += tag;
        }
        tag = 0;
    }
    inline void build() {
        for (int i = l; i <= r; ++i)
            rk.add(a[i], 1);
    }
    inline int query() const {
        return rk.query(max(k - tag, 0));
    }
} blk[300000 / block_size + 5];
static inline void add(int x, int w) {
    blk[b[x]].breakdown();
    for (int i = x; i <= blk[b[x]].r; ++i)
        a[i] += w;
    blk[b[x]].build();
    for (int i = b[x] + 1; i <= b[n]; ++i)
        blk[i].tag += w;
}
static inline int query(int x) {
    int ret = 0;
    for (int i = x; i <= blk[b[x]].r; ++i)
        if (a[i] + blk[b[x]].tag <= k)
            ++ret;
    for (int i = b[x] + 1; i <= b[n]; ++i)
        ret += blk[i].query();
    return ret;
}

int ans[300005];

signed main() {
    ios::sync_with_stdio(false);
    cin.tie(0);
    cout.tie(0);
    cin >> n >> k;
    for (int i = 1; i < n; ++i)
        cin >> nxt[i];
    for (int i = 1; i <= n; ++i)
        blk[b[i] = (i - 1) / block_size + 1].r = i;
    for (int i = 1; i <= b[n]; ++i) {
        blk[i].l = blk[i - 1].r + 1;
        blk[i].build();
    }
    ans[n] = 1;
    for (int i = n - 1; i; --i) {
        add(i + 1, 1);
        add(nxt[i], 1 - a[nxt[i]] - blk[b[nxt[i]]].tag);
        ans[i] = query(i);
    }
    for (int i = 1; i <= n; ++i)
        cout << ans[i] << ' ';
    cout << endl;
    return 0;
}
```

```cpp
#include <iostream>

using namespace std;

const int block_size = 550;

int n, k;
int nxt[300005];

int a[300005];

int b[300005];
struct block {
    int l, r, tag, ans, T;
    short c[300005];
    inline void breakdown() {
        for (int i = l; i <= r; ++i) {
            --c[a[i]];
            a[i] += tag;
        }
        tag = 0;
    }
    inline void build() {
        ans = 0;
        T = k;
        for (int i = l; i <= r; ++i) {
            ++c[a[i]];
            if (a[i] <= k)
                ++ans;
        }
    }
    inline void add(int w) {
        tag += w;
        if (w == 1) {
            if (T >= 0)
                ans -= c[T];
            --T;
        } else {
            for (int j = 1; j <= -w; ++j) {
                ++T;
                if (T >= 0)
                    ans += c[T];
            }
        }
    }
} blk[300000 / block_size + 5];
static inline void whole_add(int x, int w) {
    for (int i = x; i <= b[n]; ++i)
        blk[i].add(w);
}
static inline void fast_add(int x, int w) {
    for (int i = x; i <= blk[b[x]].r; ++i)
        a[i] += w;
    whole_add(b[x] + 1, w);
}
static inline void add(int x, int w) {
    blk[b[x]].breakdown();
    for (int i = x; i <= blk[b[x]].r; ++i)
        a[i] += w;
    blk[b[x]].build();
    whole_add(b[x] + 1, w);
}
static inline int query(int x) {
    int ret = 0;
    for (int i = x; i <= blk[b[x]].r; ++i)
        if (a[i] + blk[b[x]].tag <= k)
            ++ret;
    for (int i = b[x] + 1; i <= b[n]; ++i)
        ret += blk[i].ans;
    return ret;
}

int ans[300005];

signed main() {
    ios::sync_with_stdio(false);
    cin.tie(0);
    cout.tie(0);
    cin >> n >> k;
    for (int i = 1; i < n; ++i)
        cin >> nxt[i];
    for (int i = 1; i <= n; ++i)
        blk[b[i] = (i - 1) / block_size + 1].r = i;
    for (int i = 1; i <= b[n]; ++i)
        blk[i].l = blk[i - 1].r + 1;
    ans[n] = 1;
    for (int i = b[n]; i; --i) {
        int l = blk[i].l, r = blk[i].r;
        for (int j = min(r, n - 1); j >= l; --j) {
            if (j == r) // 这里的两个 if 在卡常
                whole_add(i + 1, 1);
            else
                fast_add(j + 1, 1);
            if (nxt[j] <= r)
                fast_add(nxt[j], 1 - a[nxt[j]] - blk[b[nxt[j]]].tag);
            else
                add(nxt[j], 1 - a[nxt[j]] - blk[b[nxt[j]]].tag);
            int ret = 0;
            for (int o = j; o <= blk[i].r; ++o)
                if (a[o] <= k)
                    ++ret;
            for (int o = i + 1; o <= b[n]; ++o)
                ret += blk[o].ans;
            ans[j] = ret;
        }
        blk[i].build();
    }
    for (int i = 1; i <= n; ++i)
        cout << ans[i] << ' ';
    cout << endl;
    return 0;
}
```
