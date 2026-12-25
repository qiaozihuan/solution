题意即动态维护一个数据结构，支持区间修改为最大值和区间查询最小值。

区间维护极值很难做到撤销修改操作的影响，且对于每个广告牌，摆下后可能会被撤销至多一次，即在时间轴的一段区间内是有效的，所以容易想到使用线段树分治，里面套一个标记永久化线段树维护区间内单点最大值的最小值，并用一个栈来保存标记永久化线段树上值的修改来撤销操作的影响。

思路一眼，代码大份。

```cpp
#include <iostream>
#include <vector>
#include <algorithm>

using namespace std;

const int N = 2e5 + 5, inf = 2e9;
int n, ls[N * 6], len;

struct Ad {
    int a, b, h, st, ed;
} tmp;
vector <Ad> ad;

pair <int, int> qry[N];

struct HJM_Tree {
    struct Node {
        int mn, tag;
    } node[N * 10];
    struct Memory {
        int* it;
        int val;
    } mem[N * 5]; int tp;
    inline void pushup (int p) {
        mem[++ tp] = (Memory){&node[p].mn, node[p].mn};
        node[p].mn = min(node[p << 1].mn, node[p << 1 | 1].mn);
        node[p].mn = max(node[p].mn, node[p].tag);
    }
    void update (int p, int l, int r, int x, int y, int val) {
        if (val < node[p].mn) return;
        if (l >= x and r <= y) {
            mem[++ tp] = (Memory){&node[p].mn, node[p].mn};
            mem[++ tp] = (Memory){&node[p].tag, node[p].tag};
            node[p].tag = max(node[p].tag, val);
            node[p].mn = max(node[p].mn, val);
            return;
        }
        int mid = l + r >> 1;
        if (x <= mid) update(p << 1, l, mid, x, y, val);
        if (y > mid) update(p << 1 | 1, mid + 1, r, x, y, val);
        pushup(p);
    }
    int query (int p, int l, int r, int x, int y, int tg) {
        if (l >= x and r <= y)
            return max(tg, node[p].mn);
        int mid = l + r >> 1;
        int ret = inf;
        if (x <= mid)
            ret = query(p << 1, l, mid, x, y, max(tg, node[p].tag));
        if (y > mid)
            ret = min(ret, query(p << 1 | 1, mid + 1, r, x, y, max(tg, node[p].tag)));
        return ret;
    }
    inline void rollback (int old) {
        while (tp > old) {
            *mem[tp].it = mem[tp].val;
            tp --;
        }
    }
} seg;

struct SegmentTree {
    vector <Ad> node[N << 2];
    void update (int p, int l, int r, int x, int y, Ad adv) {
        if (l >= x and r <= y)
            return node[p].push_back(adv), void();
        int mid = l + r >> 1;
        if (x <= mid) update(p << 1, l, mid, x, y, adv);
        if (y > mid) update(p << 1 | 1, mid + 1, r, x, y, adv);
    }
    void query (int p, int l, int r) {
        int rcd = seg.tp;
        for (auto o : node[p])
            seg.update(1, 1, len, o.a, o.b, o.h);
        if (l == r) {
            if (qry[l] != make_pair(0, 0))
                cout << seg.query(1, 1, len, qry[l].first, qry[l].second, 0)
                     << '\n';
        } else {
            int mid = l + r >> 1;
            query(p << 1, l, mid);
            query(p << 1 | 1, mid + 1, r);
        }
        seg.rollback(rcd);
    }
} divt;

int main () {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    cin >> n;
    for (int i = 1; i <= n; ++ i) {
        char opt; cin >> opt;
        switch (opt) {
            case '+': {
                cin >> tmp.a >> tmp.b >> tmp.h;
                ls[++ len] = tmp.a, ls[++ len] = tmp.b;
                tmp.st = i, tmp.ed = n;
                ad.push_back(tmp);
                break;
            }
            case '-': {
                int x; cin >> x;
                ad[x - 1].ed = i;
                break;
            }
            case '?': {
                int x, y; cin >> x >> y;
                ls[++ len] = x, ls[++ len] = y;
                qry[i].first = x, qry[i].second = y;
            }
        }
    }
    sort(ls + 1, ls + len + 1);
    len = unique(ls + 1, ls + len + 1) - ls - 1;
    for (int i = 1; i <= n; ++ i) if (qry[i].first) {
        qry[i].first =
            ((lower_bound(ls + 1, ls + len + 1, qry[i].first) - ls) << 1);
        qry[i].second = 
            ((lower_bound(ls + 1, ls + len + 1, qry[i].second) - ls) << 1);
    }
    for (auto o : ad) {
        o.a = ((lower_bound(ls + 1, ls + len + 1, o.a) - ls) << 1);
        o.b = ((lower_bound(ls + 1, ls + len + 1, o.b) - ls) << 1);
        divt.update(1, 1, n, o.st, o.ed, o);
    }
    len <<= 1; len ++;
    divt.query(1, 1, n);
    return 0;
}
```
