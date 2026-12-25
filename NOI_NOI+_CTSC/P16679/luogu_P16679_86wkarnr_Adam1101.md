## 题意简述
维护一个长度为 $n$ 的序列，初始全部为 $0$，支持：
1. 区间赋值。
2. 把所有的数 $x$ 变为 $y$。
3. 把所有的数 $x$ 变为 $y$，$y$ 变为 $x$。
4. 查询数 $x$ 有多少个。
5. 查询出现次数最多的数。

而且序列长度 $n$ 还大得离谱（$n \le 10^9$）。

## 思路
看到区间平推操作可以想到珂朵莉树。但这个 $x$ 变 $y$ 有些难处理，如果直接扫一遍是 $O(m)$ 的，显然承受不起，所以要考虑优化。

我们考虑把颜色拆成两种：逻辑颜色和实际颜色，珂朵莉树中存逻辑颜色，在输出时映射到实际颜色上，这样我们修改操作就只需要修改映射关系就可以了。

但绕不开的就是在合并操作时，要修改被合并数对应的色段的逻辑颜色，因为不能一种实际颜色对应多种逻辑颜色，所以我们对每个逻辑颜色开一个 `std::set`，记录它对应的色段在珂朵莉树中的位置，每次合并遍历这个 `set`，并到新颜色的 `set` 中。

但这样时间还是会爆炸，所以还要优化合并的过程。这时就要用到启发式合并技巧了，每次把小的合并到大的上面，时间复杂度直接降为 $O(\log m)$ 级别。

可这样还是不够（啊！！！），每次查询出现次数最多的数操作，都要 $O(m)$ 遍历每种颜色，肯定 T 非，于是我们想到用一棵线段树，支持单点修改，全局最大值查询，$O(\log m)$ 维护。

然后我们写出代码，交上去，哎嗨，就 [WA](https://www.luogu.com.cn/record/299774048) 了。

经过许久地查错，我发现是迭代器的问题。我们对每个逻辑颜色存储了它的所有色块在珂朵莉树中的迭代器，但珂朵莉树一进行 `erase` 操作，迭代器就有失效的风险。

于是我们想出一个折中的办法，在 `set` 中存储每个色段的初始左端点下标而不是迭代器，合并时再在珂朵莉树中 `lower_bound` 查找迭代器位置，这样能解决迭代器失效的问题，但是时间复杂度会多一个 $\log$。

恭喜你，[AC](https://www.luogu.com.cn/record/299782681) 了这道~~毒瘤~~题。

其实具体实现时细节还是有点多的，具体可以参考代码。

## 复杂度分析
珂朵莉树：均摊 $O(m \log m)$。

线段树：$O(m \log m)$。

启发式合并 + 二分查找：$O(m \log^2 m)$。

总复杂度：$O(m \log^2 m)$。

轻松通过。

## 代码实现
::::success[AC 代码]
```cpp
#include <bits/stdc++.h>
using namespace std;
struct OldDriverTree {  // ODT 珂朵莉树。
    OldDriverTree(int n, int m) : n(n), starts(m + 1) {
        tr.insert({1, n, n, 0});
        starts[0].insert(1);
    }
    auto Split(int pos) {  // ODT 基本操作。
        if (pos > n) return tr.end();
        auto it = tr.lower_bound({pos, 0, 0, 0});
        if (it != tr.end() && it->l == pos) return it;
        --it;
        int l = (*it).l, r = (*it).r, val = (*it).val;
        tr.erase(it);
        tr.insert({l, pos - 1, pos - l, val});
        starts[val].insert(pos);
        return tr.insert({pos, r, r - pos + 1, val}).first;
    }
    struct Node {
        int l, r, len;
        mutable int val;
        friend bool operator<(const Node& x, const Node& y) {
            return x.l < y.l;
        }
    };
    set<Node> tr;
    vector<set<int>> starts; // 记录每个逻辑颜色出现的色段的左端点。
    int n;
};
class SegmentTree {  // 线段树
public:
    SegmentTree(int n = 0) : n_(n), tr_(n_ * 4 + 1) { Build(1, 1, n_); }
    void Add(int pos, int k) { Add(1, 1, n_, pos, k); }
    pair<int, int> QueryMax() { return {tr_[1].maxn, tr_[1].max_id}; }

private:
    void PushUp(int node) {
        if (tr_[node << 1].maxn == tr_[node << 1 | 1].maxn) {
            tr_[node].maxn = tr_[node << 1].maxn;
            tr_[node].max_id =
                min(tr_[node << 1].max_id, tr_[node << 1 | 1].max_id);
        } else if (tr_[node << 1].maxn > tr_[node << 1 | 1].maxn) {
            tr_[node].maxn = tr_[node << 1].maxn;
            tr_[node].max_id = tr_[node << 1].max_id;
        } else {
            tr_[node].maxn = tr_[node << 1 | 1].maxn;
            tr_[node].max_id = tr_[node << 1 | 1].max_id;
        }
    }
    void Build(int node, int l, int r) {
        if (l == r) return tr_[node].max_id = l, void();
        int mid = l + r >> 1;
        Build(node << 1, l, mid);
        Build(node << 1 | 1, mid + 1, r);
        PushUp(node);
    }
    void Add(int node, int l, int r, int pos, int k) {
        if (l == r) return tr_[node].maxn += k, void();
        int mid = l + r >> 1;
        if (pos <= mid)
            Add(node << 1, l, mid, pos, k);
        else
            Add(node << 1 | 1, mid + 1, r, pos, k);
        PushUp(node);
    }
    int n_;
    struct Node {
        int maxn = 0, max_id = 0;
    };
    vector<Node> tr_;
};
int main() {
    int n, m, q;
    cin >> n >> m >> q;
    vector<int> label(m + 1);  // 实际 -> 逻辑
    vector<int> siz(m + 1);    // 逻辑 -> 大小
    vector<int> col(m + 1);    // 逻辑 -> 实际
    OldDriverTree odt(n, m);
    SegmentTree sgt(m);
    for (int i = 1; i <= m; ++i) label[i] = col[i] = i;
    siz[0] = n;
    while (q--) {
        int op;
        cin >> op;
        if (op == 1) {
            int l, r, x;
            cin >> l >> r >> x;
            x = label[x];
            auto itr = odt.Split(r + 1), itl = odt.Split(l);
            for (auto it = itl; it != itr; ++it) {
                int old_b = (*it).val, len = (*it).len;
                odt.starts[old_b].erase((*it).l);
                if (col[old_b]) sgt.Add(col[old_b], -len);
                siz[old_b] -= len;
            }
            odt.tr.erase(itl, itr);
            odt.tr.insert({l, r, r - l + 1, x});
            odt.starts[x].insert(l);
            if (col[x]) sgt.Add(col[x], r - l + 1);
            siz[x] += r - l + 1;
        } else if (op == 2) {
            int x, y;
            cin >> x >> y;
            x = label[x], y = label[y];
            if (x == y) continue;
            if (col[x]) sgt.Add(col[x], -siz[x]);
            if (col[y]) sgt.Add(col[y], siz[x]);
            if (siz[x] <= siz[y]) {  // 启发式合并
                while (!odt.starts[x].empty()) {
                    int l = *odt.starts[x].begin();
                    auto it = odt.tr.lower_bound({l, 0, 0, 0});
                    (*it).val = y;
                    odt.starts[y].insert(l);
                    odt.starts[x].erase(l);
                }
                siz[y] += siz[x];
                siz[x] = 0;
            } else {
                while (!odt.starts[y].empty()) {
                    int l = *odt.starts[y].begin();
                    auto it = odt.tr.lower_bound({l, 0, 0, 0});
                    (*it).val = x;
                    odt.starts[x].insert(l);
                    odt.starts[y].erase(l);
                }
                siz[x] += siz[y];
                siz[y] = 0;
                swap(label[col[x]], label[col[y]]);
                swap(col[x], col[y]);
            }
        } else if (op == 3) {  // 交换实际颜色映射，记得修改线段树。
            int x, y;
            cin >> x >> y;
            int d = siz[label[y]] - siz[label[x]];
            sgt.Add(x, d);
            sgt.Add(y, -d);
            swap(label[x], label[y]);
            swap(col[label[x]], col[label[y]]);
        } else if (op == 4) {  // 直接输出 siz 表示出现次数
            int x;
            cin >> x;
            cout << siz[label[x]] << '\n';
        } else {
            pair<int, int> ans = sgt.QueryMax();
            if (ans.first)
                cout << ans.second << '\n';
            else
                cout << "0\n";
        }
    }
    return 0;
}
```
::::

## 后记
其实存在并查集做法可以优化合并部分，能将复杂度降到 $O(m \log \alpha{(m)})$，但是蒟蒻~~太懒了~~就没去写了。

蒟蒻的题解如有错误，还请各位大佬评论区指正。
