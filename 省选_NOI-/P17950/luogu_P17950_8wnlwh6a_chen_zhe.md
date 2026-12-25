该题解使用 ChatGPT 生成，已经通过测试数据评测验证

# 题意简述

有一个长度为 $n$ 的未知字符串。每次收到一个回文区间，或被问到两个子串是否一定相等、一定不相等，还是两种情况都可能。

# 思路

已知某段是回文，就相当于给这一段的每对对称位置加上一条相等约束。这些约束把位置划分为若干等价类。类内的字符必须相同，因此把每个位置换成它所属的类编号，两个等长子串的编号序列一致，就能输出 `Equal`。如果编号不一致，仍可把所有类都填成同一个字符，使两段相等。也可以找出一对编号不同的对齐位置，把对应两类填成不同的字符，使两段不相等。两种填法都满足所有已知约束，所以此时输出 `Unknown`。只有长度不同时才输出 `Not equal`。

逐个处理回文的对称位置可能很慢。例如，一段回文已经出现过，第二次收到同样的信息时，整段都无需处理。为一次跳过大段已经配对的位置，在线段树里维护编号序列的正向和反向哈希。设多项式哈希的底数为 $b$，拼接 $X$ 和 $Y$ 得到的正向哈希为 $h(X)b^{|Y|}+h(Y)$，所有运算在模数下进行。把两个子段反过来，并交换拼接顺序，就得到反向哈希。底数幂可以预处理，相同长度的子串可以直接比较哈希值。

处理一个回文区间时，按从外向内的顺序排列两侧的位置。左边用正向哈希，右边用反向哈希，两个待比较的序列都只取到中点，奇数长度时跳过中心字符。如果哈希不同，就二分寻找第一对不同类的位置。二分比较的是从区间两端向内数的前 $k$ 对。找到这一对之后，把对应的两个类合并，并跳过直到这一对的前缀，继续处理中间。此前跳过的每对位置已经在同一类，合并只会让更多位置相等，这些等式不会失效。如果剩余两侧整体相同，就结束这次操作。只要哈希比较无碰撞，这样恰好落实了所有对称位置的相等约束，并且每次合并都有题目给出的等式作为依据。

二分每找到一对不同类的位置，类的数量就减少一个，整个过程中最多发生 $n-1$ 次。合并时把小类的位置移到大类，将这些位置的编号改为大类编号，并对每个改动位置更新线段树。同一位置被改编号后，所在类的大小至少翻倍。因此，即使每次都显式搬运小类的所有成员，一个位置也只会搬 $O(\log n)$ 次。询问操作则直接比较两个等长区间的正向哈希。

代码用素数 $2^{61}-1$ 取模，并随机选择底数。对于两段不同的等长序列，哈希相等意味着底数是一个非零多项式的根，可能的根至多有序列长度减一个。固定输入后，在第一次碰撞之前，各次比较的对象都与逐位比较时相同。这样的比较至多有 $q+O(n\log n)$ 次，可以用并集上界估计整个程序出错的概率。代码使用 GNU C++17 的 128 位整数完成模乘。

# 复杂度分析

一次哈希查询或单点更新耗时 $O(\log n)$。$O(n\log n)$ 次成员搬运在更新线段树时共花费 $O(n\log^2 n)$ 时间，至多 $n-1$ 次二分也共花费 $O(n\log^2 n)$ 时间。每次操作还有常数次额外查询，总时间复杂度为 $O(n\log^2 n+q\log n)$。线段树、类编号和当前各类的成员表共使用 $O(n)$ 空间。

# 参考代码

对称段哈希与小并大参考了官方题目包的 `joakim.cc`。下方实现在线段树的同一个结点中维护正反两个方向的哈希。 [NCPC 2022 官方题目包](https://nordic.icpc.io/ncpc2022/)

```cpp
#include <bits/stdc++.h>
using namespace std;

using u64 = uint64_t;
constexpr u64 mod = (1ULL << 61) - 1;

u64 appendHash(u64 a, u64 b, u64 pw) {
    // 模数满足 2^61 等价于 1，可把乘积折成高、低两段求和。
    __uint128_t x = (__uint128_t)a * pw + b;
    u64 res = (u64(x) & mod) + u64(x >> 61);
    return res >= mod ? res - mod : res;
}

struct Node {
    u64 forward = 0, backward = 0;
    int len = 0;
};

class SegTree {
    int size = 1;
    vector<u64> power;
    vector<Node> tr;

    Node join(const Node& a, const Node& b) const {
        return {
            appendHash(a.forward, b.forward, power[b.len]),
            appendHash(b.backward, a.backward, power[a.len]),
            a.len + b.len
        };
    }
public:
    SegTree(int n, u64 base) {
        while (size < n) size *= 2;
        power.resize(n + 1, 1);
        for (int i = 1; i <= n; ++i) {
            power[i] = appendHash(power[i - 1], 0, base);
        }
        tr.resize(2 * size);
        for (int i = 0; i < n; ++i) {
            u64 label = i + 1;
            tr[size + i] = {label, label, 1};
        }
        for (int u = size - 1; u > 0; --u) tr[u] = join(tr[2 * u], tr[2 * u + 1]);
    }

    void change(int i, u64 label) {
        int u = size + i;
        tr[u] = {label, label, 1};
        for (u /= 2; u > 0; u /= 2) tr[u] = join(tr[2 * u], tr[2 * u + 1]);
    }

    Node query(int l, int r) const {
        Node a, b;
        for (l += size, r += size; l < r; l /= 2, r /= 2) {
            if (l & 1) a = join(a, tr[l++]);
            if (r & 1) b = join(tr[--r], b);
        }
        return join(a, b);
    }
};

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n, q;
    cin >> n >> q;
    mt19937_64 rng(chrono::steady_clock::now().time_since_epoch().count());
    u64 base = uniform_int_distribution<u64>(2, mod - 2)(rng);
    SegTree tree(n, base);
    vector<int> id(n);
    vector<vector<int>> members(n);
    for (int i = 0; i < n; ++i) {
        id[i] = i;
        members[i].push_back(i);
    }

    auto unite = [&](int a, int b) {
        a = id[a];
        b = id[b];
        if (members[a].size() < members[b].size()) swap(a, b);
        for (int i : members[b]) {
            id[i] = a;
            members[a].push_back(i);
            tree.change(i, a + 1);
        }
        // 释放旧类成员表占用的容量，当前只需保存活跃类。
        vector<int>().swap(members[b]);
    };
    auto same = [&](int l, int r, int len) {
        return tree.query(l, l + len).forward == tree.query(r - len, r).backward;
    };

    while (q--) {
        int type, l, r;
        cin >> type >> l >> r;
        --l;
        if (type == 1) {
            while (int len = (r - l) / 2) {
                if (same(l, r, len)) break;
                int lo = 0, hi = len;
                // lo 对已经吻合，hi 对还包含第一个不一致的位置。
                while (lo + 1 < hi) {
                    int mid = (lo + hi) / 2;
                    if (same(l, r, mid)) lo = mid;
                    else hi = mid;
                }
                unite(l + lo, r - 1 - lo);
                l += hi;
                r -= hi;
            }
        } else {
            int x, y;
            cin >> x >> y;
            --x;
            if (r - l != y - x) cout << "Not equal\n";
            else if (tree.query(l, r).forward == tree.query(x, y).forward) cout << "Equal\n";
            else cout << "Unknown\n";
        }
    }
}
```
