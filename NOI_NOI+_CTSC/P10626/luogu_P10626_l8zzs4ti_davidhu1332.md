提供一个没有什么思维量的做法。

我不会线段树合并！
我不会修改上传！
我不会动态DP！
我只会暴力！

首先显然要先建表达式树，需要的可以看其他题解。

先考虑最暴力的：对于每个询问，直接暴力在表达式树上求值，复杂度 $O(NQ)$

然后考虑进行小优化：注意到叶子最多 $2.5\times10^5$ 个，所以考虑在每个叶子上存 bitset（只考虑叶子），然后暴力上传，复杂度 $O(\frac{n^2}{\omega})$，实现好可以过。

注意到 $N\leq10^6$，但 $Q\leq 2\times 10^5$，所以把询问离散化，然后再用手写 `bitset`，复杂度 $O(\frac{NQ}{\omega})$，写得好可以过。

以上写的好其实需要用后缀表达式，用栈模拟。

定义下 $w(u)$ 为 $u$ 到根路径上的 `&` `|` `^` 节点个数

发现直接 DFS 空间 $O(\frac{Q\max\limits_{i=1}^{n}w(i)}{\omega})$，可能会爆。

然后我们可以用类似 DSU-on-Tree 的思路，每次复用数组到较重的儿子。

然后空间就变为 $O(\frac{Q\log n}{\omega})$ 了，可以过。

然后**一定不要开局部 bitset！** 要开全局 bitset 池

code，仅供参考

```cpp
#include <bits/stdc++.h>

using i64 = long long;
using u64 = unsigned long long;
auto& IG = std::ignore;
const int MAXN = 1e6 + 10, MAXQ = 2e5 + 10, MAXB = 3140, MAXK = 25;
struct node_t {
    char op;
    int lson, rson, val;
} tr[MAXN];
int n, q, idx, vsz, siz[MAXN];
std::vector<int> vr;
std::string s;

// 手写 bitset，因为需要 >= bit 的位置1
struct bitset_t {
    int sz;
    u64 bs[MAXB];
    bitset_t(int sz_ = 0) {
        reset(sz_);
    }
    void reset(int sz_) {
        sz = (sz_ + 63) >> 6;
        if (sz == 0) sz = 1;
        memset(bs, 0, sz * sizeof(u64));
    }
    bitset_t& operator &= (const bitset_t& o) {
        for (int i = 0; i < sz; ++i) bs[i] &= o.bs[i];
        return *this;
    }
    bitset_t& operator |= (const bitset_t& o) {
        for (int i = 0; i < sz; ++i) bs[i] |= o.bs[i];
        return *this;
    }
    bitset_t& operator ^= (const bitset_t& o) {
        for (int i = 0; i < sz; ++i) bs[i] ^= o.bs[i];
        return *this;
    }
    void flip() {
        for (int i = 0; i < sz; ++i) bs[i] = ~bs[i];
    }
    void setu(int st) {
        int w = st >> 6;
        int b = st & 63;
        if (w >= sz) return;
        bs[w] |= (~0ull) << b;
        for (int i = w + 1; i < sz; ++i) {
            bs[i] = ~0ull;
        }
    }
    int getb(int st) const {
        return (int) ((bs[st >> 6] >> (st & 63)) & 1);
    }
} pool[MAXK];

// build 函数：建表达式树，返回根节点
int build() {
    std::stack<int> nstk;
    std::stack<char> ostk;
    auto new_node = [&] (char ch, int v, int ls, int rs) -> int {
        tr[++idx] = {ch, ls, rs, v};
        return idx;
    };
    // get_pri：返回优先级
    auto get_pri = [&] (char ch) -> int {
        if (ch == '!') return 3;
        else if (ch == '&') return 2;
        else if (ch == '^') return 1;
        else if (ch == '|') return 0;
        return -1;
    };
    // 取出操作并建树
    auto oppop = [&] (void) -> void {
        char op = ostk.top();
        ostk.pop();
        if (op == '!') {
            int ls = nstk.top();
            nstk.pop();
            nstk.emplace(new_node(op, 0, ls, 0));
        }
        else {
            int rs = nstk.top();
            nstk.pop();
            int ls = nstk.top();
            nstk.pop();
            nstk.emplace(new_node(op, 0, ls, rs));
        }
    };
    for (int i = 0; i < n; ) {
        if (s[i] == '[') {
            ++i;
            int a = 0;
            while (isdigit(s[i])) {
                a = a * 10 + s[i++] - '0';
            }
            ++i;
            nstk.emplace(new_node('n', a, 0, 0));
        }
        else if (s[i] == '(') {
            ostk.emplace('(');
            ++i;
        }
        else if (s[i] == ')') {
            while (ostk.size() && ostk.top() != '(') {
                oppop();
            }
            ostk.pop();
            ++i;
        }
        else {
            char op = s[i];
            while (ostk.size() && (get_pri(ostk.top()) > get_pri(op) || (get_pri(ostk.top()) == get_pri(op) && op != '!'))) {
                oppop();
            }
            ostk.emplace(op);
            ++i;
        }
    }
    while (ostk.size()) {
        oppop();
    }
    return nstk.top();
}

// 选重孩子lson
void dfs1(int u) {
    siz[u] = 1;
    if (tr[u].op == '!') {
        dfs1(tr[u].lson);
        siz[u] += siz[tr[u].lson];
    }
    else if (tr[u].op == '&' || tr[u].op == '|' || tr[u].op == '^') {
        dfs1(tr[u].lson);
        dfs1(tr[u].rson);
        siz[u] += siz[tr[u].lson];
        siz[u] += siz[tr[u].rson];
        if (siz[tr[u].lson] < siz[tr[u].rson]) {
            std::swap(tr[u].lson, tr[u].rson);
        }
    }
}

// dfs 进行 bitset 合并
void dfs2(int u, bitset_t& res, int dep = 0) {
    if (tr[u].op == 'n') {
        auto it = std::lower_bound(vr.begin(), vr.end(), tr[u].val);
        if (it != vr.end()) {
            res.setu((int) (it - vr.begin()));
        }
        return;
    }
    if (tr[u].op == '!') {
        dfs2(tr[u].lson, res, dep);
        res.flip();
        return;
    }
    if (tr[u].op == '&' || tr[u].op == '|' || tr[u].op == '^') {
        dfs2(tr[u].lson, res, dep);
        bitset_t& tmp = pool[dep];
        tmp.reset(vsz);
        dfs2(tr[u].rson, tmp, dep + 1);
        if (tr[u].op == '&') res &= tmp;
        else if (tr[u].op == '|') res |= tmp;
        else if (tr[u].op == '^') res ^= tmp;
        return;
    }
}

void solve() {
    std::cin >> n >> q >> s;
    std::vector<int> qr(q + 1);
    for (int i = 1; i <= q; ++i) {
        std::cin >> qr[i];
        vr.push_back(qr[i]);
    }
    // 离散化以降低复杂度
    std::sort(vr.begin(), vr.end());
    vr.erase(std::unique(vr.begin(), vr.end()), vr.end());
    vsz = (int) vr.size();
    int root = build();
    bitset_t res(vsz);
    dfs1(root);
    dfs2(root, res);
    for (int i = 1; i <= q; ++i) {
        int pos = (int) (std::lower_bound(vr.begin(), vr.end(), qr[i]) - vr.begin());
        if (res.getb(pos)) {
            std::cout << "True\n";
        }
        else {
            std::cout << "False\n";
        }
    }
}

int main() {
    // IG = freopen("circuit.in", "r", stdin);
    // IG = freopen("circuit.out", "w", stdout);

    std::ios::sync_with_stdio(0);
    std::cin.tie(0);
    std::cout.tie(0);

    solve();

    return 0;
}

```
