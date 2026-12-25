## Analysis

考虑一条初始重量为 $s$ 的鲨鱼如何用最少的步数达到目标重量 $k$。根据贪心策略，鲨鱼每次应该吃掉**当前重量严格小于 $s$ 的所有鱼中，重量最大的一条**。这样增重最快，消耗的步数最少。

但如果一条一条地模拟吃鱼，面对高达 $10^{18}$ 的数据范围必定会超时。容易发现，如果池塘里有一条重量为 $nxt \ge s$ 的鱼我们暂时吃不掉，那么当前的“小目标”就是把体重涨到 $nxt + 1$。因为鲨鱼每次吃下的都是尽可能大的鱼，所以每突破一次 $nxt$ 的限制，体重都会产生类似倍增的跨越。达到 $10^{18}$ 最多只需要约 $60$ 次跳跃。

我们将这个过程分为两个部分来高效处理：

1. **寻找阻碍：**

   使用一个 `std::multiset<ll> fish` 维护当前池塘里所有鱼的重量。

   对于当前体重 $s$，只需通过 `fish.lower_bound(s)` 就可以在 $O(\log N)$ 时间内找到第一条**暂时吃不掉**的鱼 $nxt$。本轮跳跃的目标体重即为 $\min(k, nxt + 1)$，我们需要增加的体重缺口为 $rem = \min(k, nxt + 1) - s$。

2. **批量进食：**

   将所有可能出现的鱼的重量离线并**离散化**，建一棵权值线段树。每个节点维护区间内鱼的个数 `cnt` 和总重量 `sum`。

   - **贪心扣除**：要在严格小于 $s$ 的鱼中吃够 $rem$ 的重量，可以在线段树上从大到小（优先走右子树）查询。如果某个子树的 `sum` $\le rem$，直接把整个子树的鱼“打包”吃掉；如果走到叶子节点，利用除法向上取整快速算出需要吃几条同等重量的鱼。

   - **回滚**：操作 1 只是“询问”，鲨鱼并没有真正吃掉鱼。如果在每次询问前拷贝线段树，时空开销极大。我们给线段树加一个 `savestat` 状态标记：在单次询问期间，任何节点在**第一次**被修改前，先将其初始状态存入 `tim` 数组并压入队列 `q`；询问结束后，遍历队列将这些节点状态原样恢复，既然修改的时候没有超时，那我恢复也一定不会。

单次询问的时间复杂度降为 $\mathcal{O}(\log W \times \log M)$，完全可以通过本题。

## Code

```cpp
#include <iostream>
#include <algorithm>
#include <queue>
#include <set>
#include <utility>
#include <map>

using ll = long long;
constexpr int MAXN = 3e5 + 10;
constexpr int MAXQ = 1e5 + 10;
constexpr int MAXM = 4e5 + 10;

namespace FastIO {
    const int BUF_SIZE = 1 << 22;
    char in_buf[BUF_SIZE], *in_p1 = in_buf, *in_p2 = in_buf;
    char out_buf[BUF_SIZE]; int out_pos = 0;
    
    inline char gc() {
        if (in_p1 == in_p2) {
            in_p2 = (in_p1 = in_buf) + fread(in_buf, 1, BUF_SIZE, stdin);
            if (in_p1 == in_p2) return EOF;
        }
        return *in_p1++;
    }
    inline ll read() {
        ll x = 0; bool f = false; char ch = gc();
        while (ch < '0' || ch > '9') { if (ch == '-') f = true; ch = gc(); }
        while (ch >= '0' && ch <= '9') { x = (x << 1) + (x << 3) + (ch ^ 48); ch = gc(); }
        return f ? -x : x;
    }
    inline void flush() { fwrite(out_buf, 1, out_pos, stdout); out_pos = 0; }
    inline void print(ll x, char end_ch = '\n') {
        if (out_pos > BUF_SIZE - 32) flush();
        if (x < 0) { out_buf[out_pos++] = '-'; x = -x; }
        if (x == 0) { out_buf[out_pos++] = '0'; }
        else {
            char tmp[20]; int top = 0;
            while (x) { tmp[top++] = (x % 10) + '0'; x /= 10; }
            while (top) out_buf[out_pos++] = tmp[--top];
        }
        out_buf[out_pos++] = end_ch;
    }
}
using FastIO::read;
using FastIO::print;

struct SegmentTree {
#define mid ((l + r) >> 1)
#define ls (root << 1)
#define rs (root << 1 | 1)
#define lson ls, l, mid
#define rson rs, mid + 1, r
    int n;

    struct Node {
        ll sum; int cov, cnt;
        Node() { sum = cov = cnt = 0; }
    } tr[MAXM << 2];

    int savestat, vis[MAXM << 2]; Node tim[MAXM << 2];
    std::queue <int> q;

    SegmentTree(int l) : n(l), savestat(0) {}

    inline void rec(int root) { if (!savestat || vis[root]) return; vis[root] = 1, tim[root] = tr[root], q.push(root); }
    inline void apply(int root) { rec(root); tr[root].cnt = tr[root].sum = 0; tr[root].cov = 1; }
    inline void push_up(int root) { rec(root); tr[root].sum = tr[ls].sum + tr[rs].sum; tr[root].cnt = tr[ls].cnt + tr[rs].cnt; }
    inline void push_down(int root) { if (!tr[root].cov) return; apply(ls); apply(rs); rec(root); tr[root].cov = 0; }

    void update(int root, int l, int r, int idx, ll val, int c) {
        if (l == r) {
            rec(root);
            tr[root].sum += val;
            tr[root].cnt += c;
            return;
        }
        push_down(root);
        if (idx <= mid) update(lson, idx, val, c);
        else update(rson, idx, val, c);
        push_up(root);
    }

    std::pair<int, ll> query(int root, int l, int r, int idx, ll rem) {
        if (tr[root].cnt == 0 || l > idx) return {0, 0};
        if (r <= idx && tr[root].sum <= rem) {
            std::pair<int, ll> res = {tr[root].cnt, tr[root].sum};
            apply(root);
            return res;
        }
        if (l == r) {
            ll val = tr[root].sum / tr[root].cnt;
            int c = (rem - 1) / val + 1;
            rec(root);
            tr[root].cnt -= c;
            tr[root].sum -= c * val;
            return {c, c * val};
        }
        push_down(root);
        rec(root);
        std::pair<int, ll> res = {0, 0};

        auto right = query(rson, idx, rem);
        res.first += right.first, res.second += right.second, rem -= right.second;
        if (rem > 0) {
            auto left = query(lson, idx, rem);
            res.second += left.second, res.first += left.first;
        }

        push_up(root);
        return res;
    }

    inline void save() { savestat = 1; }
    inline void clear() {
        while (!q.empty()) {
            int u = q.front(); q.pop();
            tr[u] = tim[u];
            vis[u] = 0;
        }
        savestat = 0;
    }

    inline void update(int idx, ll val, int c) { update(1, 1, n, idx, val, c); }
    inline std::pair<int, ll> query(int idx, ll rem) { return query(1, 1, n, idx, rem); }
};

struct Query { int opt; ll s, k, w; } qry[MAXQ];

ll w[MAXN];
ll vals[MAXM];

std::multiset<ll> fish;

inline ll findnxt(ll now) {
    auto idx = fish.lower_bound(now);
    if (idx == fish.end()) return -1;
    else return *idx;
}

int main() {
    int n, m, q;

    n = read(); m = 0;
    for (int i = 1; i <= n; i++) { w[i] = read(); vals[++m] = w[i]; }
    q = read();

    for (int i = 1; i <= q; i++) {
        int opt = read();
        if (opt == 1) { ll s = read(); ll k = read(); qry[i] = {opt, s, k, -1}; }
        else { ll w = read(); qry[i] = {opt, -1, -1, w}; vals[++m] = w; }
    }

    std::sort(vals + 1, vals + 1 + m);
    m = std::unique(vals + 1, vals + 1 + m) - vals - 1;

    SegmentTree sgt(m);

    for (int i = 1; i <= n; i++) {
        int widx = std::lower_bound(vals + 1, vals + 1 + m, w[i]) - vals;
        sgt.update(widx, w[i], 1);
        fish.insert(w[i]);
    }

    for (int i = 1; i <= q; i++) {
        auto [opt, s, k, w] = qry[i];
        if (opt == 1) {
            int res = 0, ok = 1;
            sgt.save();
            while (ok && s < k) {
                ll nxt = findnxt(s);
                nxt = (nxt == -1) ? k : std::min(k, nxt + 1);

                int idx = std::upper_bound(vals + 1, vals + 1 + m, s - 1) - vals - 1;
                if (idx < 1) {
                    ok = 0;
                    continue;
                }

                ll rem = nxt - s;
                auto get = sgt.query(idx, rem);

                if (get.second < rem) {
                    ok = 0;
                    continue;
                }

                s += get.second;
                res += get.first;
            }
            sgt.clear();
            if (ok) print(res, '\n');
            else print(-1, '\n');
            
        } else if (opt == 2) {
            int widx = std::lower_bound(vals + 1, vals + 1 + m, w) - vals;
            sgt.update(widx, w, 1);
            fish.insert(w);
        } else {
            int widx = std::lower_bound(vals + 1, vals + 1 + m, w) - vals;
            sgt.update(widx, -w, -1);
            fish.erase(fish.find(w));
        }
    }

    FastIO::flush();
    return 0;
}
```
