LCT 做法。

首先把边当作点插入 LCT。对每个点维护：

1. 是否有葡萄，
2. 边权及 splay 子树边权和 $sumW$，
3. splay 子树中最浅的点到原树子树中最近的葡萄距离 $uD$，
4. splay 子树中最深的点到原树子树中最近的葡萄距离 $dD$，
5. 所有虚儿子的 $uD$ 的集合，保存在 $iD$ 中。

查询时对询问点 $x$ 做 makeRoot 操作，答案即为 $uD_x$。修改就是普通的 LCT 修改。

时间复杂度 $O((N + Q) \log ^ 2 N)$。

AC 代码：

```cpp
#include <bits/stdc++.h>

constexpr int N = 2e5 + 1;

namespace LCT {
    int fa[N], ch[N][2];
    bool tagF[N];

    bool grape[N];
    int w[N];

    long long sumW[N], uD[N], dD[N];
    std::multiset<long long> iD[N];

    void init() {
        uD[0] = LLONG_MAX / 2;
        dD[0] = LLONG_MAX / 2;
    }

    bool dir(int x) {
        return ch[fa[x]][1] == x;
    }

    bool isRoot(int x) {
        return ch[fa[x]][0] != x && ch[fa[x]][1] != x;
    }

    void pushUp(int x) {
        sumW[x] = w[x] + sumW[ch[x][0]] + sumW[ch[x][1]];
        long long dx = grape[x] ? 0 : LLONG_MAX / 2;
        dx = std::min(dx, uD[ch[x][1]]);
        dx = std::min(dx, dD[ch[x][0]]);

        if (!iD[x].empty()) {
            dx = std::min(dx, *iD[x].begin());
        }

        dx += w[x];
        uD[x] = std::min(uD[ch[x][0]], dx + sumW[ch[x][0]]);
        dD[x] = std::min(dD[ch[x][1]], dx + sumW[ch[x][1]]);
    }

    void flip(int x) {
        std::swap(ch[x][0], ch[x][1]);
        std::swap(uD[x], dD[x]);
        tagF[x] ^= 1;
    }

    void pushDown(int x) {
        if (tagF[x]) {
            flip(ch[x][0]);
            flip(ch[x][1]);
            tagF[x] = 0;
        }
    }

    void rotate(int x) {
        int y = fa[x];
        bool z = dir(x);
        fa[x] = fa[y];

        if (!isRoot(y)) {
            ch[fa[y]][dir(y)] = x;
        }

        ch[y][z] = ch[x][!z];
        fa[ch[x][!z]] = y;
        ch[x][!z] = y;
        fa[y] = x;

        pushUp(y);
        pushUp(x);

        if (fa[x]) {
            pushUp(fa[x]);
        }
    }

    int stack[N], top;

    void splay(int x) {
        stack[top++] = x;

        for (int i = x; !isRoot(i); i = fa[i]) {
            stack[top++] = fa[i];
        }

        while (top) {
            pushDown(stack[--top]);
        }

        while (!isRoot(x)) {
            if (!isRoot(fa[x])) {
                rotate(dir(x) == dir(fa[x]) ? fa[x] : x);
            }

            rotate(x);
        }
    }

    void access(int x) {
        for (int y = 0; x; y = x, x = fa[x]) {
            splay(x);

            if (ch[x][1]) {
                iD[x].emplace(uD[ch[x][1]]);
            }

            ch[x][1] = y;

            if (ch[x][1]) {
                iD[x].erase(iD[x].find(uD[ch[x][1]]));
            }

            pushUp(x);
        }
    }

    void makeRoot(int x) {
        access(x);
        splay(x);
        flip(x);
    }

    void modify(int x, bool gx, int wx) {
        access(x);
        splay(x);
        grape[x] ^= gx;
        w[x] = wx;
        pushUp(x);
    }

    void link(int x, int y) {
        makeRoot(x);
        access(y);
        splay(y);
        fa[x] = y;
        iD[y].emplace(uD[x]);
        pushUp(y);
    }

    long long query(int x) {
        makeRoot(x);
        return uD[x] == LLONG_MAX / 2 ? -1 : uD[x];
    }
}

int main() {
    std::ios::sync_with_stdio(false);
    std::cin.tie(nullptr);

    int n, q;
    std::cin >> n >> q;

    LCT::init();

    std::map<std::pair<int, int>, int> id;

    for (int i = n + 1; i < 2 * n; i++) {
        int a, b, w;
        std::cin >> a >> b >> w;

        if (a > b) {
            std::swap(a, b);
        }

        id[{a, b}] = i;
        LCT::modify(i, 0, w);
        LCT::link(i, a);
        LCT::link(i, b);
    }

    for (int i = 0; i < q; i++) {
        int op, a, b, w;
        std::cin >> op >> a;

        if (op == 1) {
            std::cout << LCT::query(a) << '\n';
        } else if (op == 2) {
            LCT::modify(a, 1, 0);
        } else {
            std::cin >> b >> w;

            if (a > b) {
                std::swap(a, b);
            }

            LCT::modify(id[{a, b}], 0, w);
        }
    }

    return 0;
}
```
