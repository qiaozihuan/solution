### 思路

设第 $i$ 条线段位于 $x=x_i$，上下端点纵坐标分别为 $l_i,h_i$。光源位于 $(-d,0)$ 时，端点 $(x_i,y)$ 在墙 $x=w$ 上的投影纵坐标为

$$
y\cdot\frac{w+d}{x_i+d}.
$$

因此，第 $i$ 条线段在墙上的阴影为

$$
\left[l_i\frac{w+d}{x_i+d},\ h_i\frac{w+d}{x_i+d}\right].
$$

所有阴影端点都乘有同一个正数 $w+d$。同时除以这个正数不会改变区间之间的相交关系，也不会改变阴影的连通性。所以只需要考虑以下角度区间：

$$
I_i(d)=\left[\frac{l_i}{x_i+d},\frac{h_i}{x_i+d}\right].
$$

这也说明，虽然输入给出了墙的位置 $w$，但最终答案与 $w$ 无关。

把每条线段看作一个点。如果 $I_i(d)$ 与 $I_j(d)$ 相交，就在点 $i,j$ 之间连边。这样得到一个随 $d$ 变化的图 $G(d)$。

若图连通，那么从任意区间出发，都可以通过一条相邻区间相交的链到达其他区间，所以所有区间的并是一个连续区间。反过来，如果区间的并连续，那么这些区间不可能被分成两个互不相交的集合，对应的相交图也必须连通。因此，题目等价于求所有使 $G(d)$ 连通的 $d$ 的总长度。

接下来求一条边会在哪些 $d$ 上存在。两个区间相交，当且仅当

$$
\frac{l_i}{x_i+d}\le\frac{h_j}{x_j+d},
\qquad
\frac{l_j}{x_j+d}\le\frac{h_i}{x_i+d}.
$$

因为所有分母都为正，第一个不等式可以整理为

$$
(l_i-h_j)d\le h_jx_i-l_ix_j,
$$

第二个不等式同理。每个不等式都是 $Ad\le B$ 的形式：

- 若 $A=0$，它要么恒成立，要么恒不成立；
- 若 $A>0$，它给出一个上界 $d\le B/A$；
- 若 $A<0$，它给出一个下界 $d\ge B/A$。

再与 $d\ge 0$ 取交，可以得到边 $(i,j)$ 的存在区间 $[L_{i,j},R_{i,j}]$。其中右端点可能是正无穷。两个一次不等式的交仍然只有一个区间，不会分裂成多段。只有单个点的区间长度为零，对答案没有影响，可以直接忽略。

于是问题转化为：

- 一共有 $n$ 个点；
- 每条边 $e$ 只在时间区间 $[L_e,R_e]$ 内存在；
- 求动态图连通的总时间。

边数最多为 $\binom n2$，不能在每个事件之间重新建图。下面按边的出现时间 $L_e$ 从小到大扫描。

扫描到某个位置 $s$ 时，先加入所有满足 $L_e=s$ 的边。对于所有已经加入的边，将它的消失时间 $R_e$ 当作边权。设下一个出现事件为 $s'$。在区间 $(s,s')$ 内没有新边出现，而在具体位置 $d$ 上仍然存在的边，正是所有满足 $R_e\ge d$ 的已加入边。

现在维护已加入边构成图的一棵最大生成森林。若它还不是生成树，那么连所有已经出现过的边都不能使图连通，当前这一段一定没有答案。

若最大生成森林已经是一棵生成树，设树上最小边权为 $B$。那么当前图恰好在 $d\le B$ 时连通。原因可以从最大生成树的瓶颈性质理解：

- 如果树上所有边权都不小于 $d$，这棵树在位置 $d$ 上仍然存在，所以图连通；
- 如果存在另一棵生成树的所有边权都不小于 $d$，按边权从大到小执行 Kruskal 时，一定能只用权值不小于 $d$ 的边连通所有点，因此最大生成树的最小边权也不会小于 $d$。

所以，从当前事件 $s$ 到下一个事件 $s'$ 之间，对答案的贡献为

$$
\max\bigl(0,\min(B,s')-s\bigr).
$$

最后一个事件之后可以把 $s'$ 看作正无穷。如果此时 $B$ 也是正无穷，说明图在所有足够大的 $d$ 上都连通，答案包含无界区间，直接输出 $-1$。

还需要解决如何动态维护最大生成森林。插入一条权值为 $R$ 的边 $(u,v)$ 时：

- 如果 $u,v$ 原来不连通，直接把新边加入森林；
- 如果 $u,v$ 已经连通，新边会形成一个环。查询原来 $u$ 到 $v$ 路径上的最小边权。如果新边更大，就用新边替换这条最小边；否则丢弃新边。

这是最大生成树的标准环上替换操作。用 Link-Cut Tree 可以在 $O(\log n)$ 时间内完成路径最小值查询、删边和加边。

实现中将每条树边也建成一个 Link-Cut Tree 结点，结点权值就是这条边的 $R$。原来的 $n$ 个点权值设为正无穷，于是路径最小值一定会落在边结点上。森林中同时只会保留至多 $n-1$ 条边，被替换掉的边结点可以直接重复使用。

所有事件位置都是整数之比。为了避免两个非常接近的事件被错误排序，代码用分数 $(p,q)$ 保存它们，并使用 `__int128` 交叉相乘进行精确比较。只有在最终累加区间长度时才转换为 `long double`。

区间端点是否包含只会影响有限个单点，单点长度为零，因此不影响最终答案。

### 复杂度分析

任意两条线段之间至多产生一条边，边数为 $O(n^2)$。

计算所有边的存在区间需要 $O(n^2)$ 时间，将它们按左端点排序需要 $O(n^2\log n)$ 时间。每条边只进行一次 Link-Cut Tree 插入，单次操作为 $O(\log n)$，所以总时间复杂度为

$$
O(n^2\log n).
$$

需要保存至多 $\binom n2$ 条边，空间复杂度为 $O(n^2)$。在 $n=3000$ 时最多约有 $450$ 万条边，参考代码中的边数组约占 $180\text{ MB}$，满足题目的 $2\text{ GB}$ 内存限制。

### 参考代码

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

struct Frac {
    ll p, q; // q=0 表示正无穷
};

int cmp(Frac a, Frac b) {
    if (!a.q || !b.q) return !a.q ? (!b.q ? 0 : 1) : -1;
    __int128 x = (__int128)a.p * b.q;
    __int128 y = (__int128)b.p * a.q;
    return (x > y) - (x < y);
}

Frac norm(ll p, ll q) {
    if (q < 0) p = -p, q = -q;
    return {p, q};
}

long double value(Frac x) {
    return (long double)x.p / x.q;
}

struct Edge {
    int u, v;
    Frac l, r;
};

struct LinkCut {
    static const int N = 6005; // n 个点和至多 n-1 个树边结点
    int ch[N][2]{}, fa[N]{}, mn[N], eu[N], ev[N], tot;
    bool rev[N]{};
    Frac val[N];

    LinkCut(int n) : tot(n) {
        for (int i = 1; i <= n; ++i) {
            val[i] = {1, 0};
            mn[i] = i;
        }
    }

    bool root(int x) {
        return ch[fa[x]][0] != x && ch[fa[x]][1] != x;
    }

    int better(int x, int y) {
        if (!x) return y;
        if (!y) return x;
        return cmp(val[x], val[y]) < 0 ? x : y;
    }

    void pull(int x) {
        mn[x] = better(x, better(mn[ch[x][0]], mn[ch[x][1]]));
    }

    void flip(int x) {
        if (!x) return;
        swap(ch[x][0], ch[x][1]);
        rev[x] ^= 1;
    }

    void push(int x) {
        if (!rev[x]) return;
        flip(ch[x][0]);
        flip(ch[x][1]);
        rev[x] = false;
    }

    void rotate(int x) {
        int y = fa[x], z = fa[y];
        int d = ch[y][1] == x, w = ch[x][d ^ 1];

        if (!root(y)) ch[z][ch[z][1] == y] = x;
        fa[x] = z;

        ch[x][d ^ 1] = y;
        fa[y] = x;
        ch[y][d] = w;
        if (w) fa[w] = y;

        pull(y);
        pull(x);
    }

    void splay(int x) {
        static int st[N];
        int y = x, top = 0;
        st[++top] = y;
        while (!root(y)) st[++top] = y = fa[y];
        while (top) push(st[top--]);

        while (!root(x)) {
            y = fa[x];
            int z = fa[y];
            if (!root(y)) {
                if ((ch[y][0] == x) == (ch[z][0] == y))
                    rotate(y);
                else
                    rotate(x);
            }
            rotate(x);
        }
    }

    void access(int x) {
        int y = 0;
        while (x) {
            splay(x);
            ch[x][1] = y;
            pull(x);
            y = x;
            x = fa[x];
        }
    }

    void makeRoot(int x) {
        access(x);
        splay(x);
        flip(x);
    }

    int findRoot(int x) {
        access(x);
        splay(x);
        push(x);
        while (ch[x][0]) {
            x = ch[x][0];
            push(x);
        }
        splay(x);
        return x;
    }

    void split(int x, int y) {
        makeRoot(x);
        access(y);
        splay(y);
    }

    void link(int x, int y) {
        makeRoot(x);
        fa[x] = y;
    }

    void cut(int x, int y) {
        makeRoot(x);
        access(y);
        splay(y);
        ch[y][0] = 0;
        fa[x] = 0;
        pull(y);
    }

    int newEdge(int u, int v, Frac w) {
        int x = ++tot;
        ch[x][0] = ch[x][1] = fa[x] = 0;
        rev[x] = false;
        val[x] = w;
        mn[x] = x;
        eu[x] = u;
        ev[x] = v;
        return x;
    }

    void resetEdge(int x, int u, int v, Frac w) {
        ch[x][0] = ch[x][1] = fa[x] = 0;
        rev[x] = false;
        val[x] = w;
        mn[x] = x;
        eu[x] = u;
        ev[x] = v;
    }
};

struct FracLess {
    bool operator()(Frac a, Frac b) const {
        return cmp(a, b) < 0;
    }
};

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n, wall;
    cin >> n >> wall;

    vector<ll> x(n), lo(n), hi(n);
    for (int i = 0; i < n; ++i)
        cin >> x[i] >> lo[i] >> hi[i];

    if (n == 1) {
        cout << -1 << '\n';
        return 0;
    }

    const Frac ZERO{0, 1}, INF{1, 0};
    vector<Edge> e;
    e.reserve(1LL * n * (n - 1) / 2);

    for (int i = 0; i < n; ++i) {
        for (int j = i + 1; j < n; ++j) {
            Frac l = ZERO, r = INF;
            bool ok = true;

            // 加入一个形如 a*d<=b 的限制
            auto add = [&](ll a, ll b) {
                if (!a) {
                    if (b < 0) ok = false;
                } else if (a > 0) {
                    Frac t = norm(b, a);
                    if (cmp(t, r) < 0) r = t;
                } else {
                    Frac t = norm(b, a);
                    if (cmp(l, t) < 0) l = t;
                }
            };

            add(lo[i] - hi[j], hi[j] * x[i] - lo[i] * x[j]);
            add(lo[j] - hi[i], hi[i] * x[j] - lo[j] * x[i]);

            if (ok && cmp(l, r) < 0)
                e.push_back({i + 1, j + 1, l, r});
        }
    }

    sort(e.begin(), e.end(), [](const Edge &a, const Edge &b) {
        return cmp(a.l, b.l) < 0;
    });

    LinkCut lct(n);
    multiset<Frac, FracLess> tree;
    int comp = n;
    long double ans = 0;

    for (size_t i = 0; i < e.size();) {
        size_t j = i;
        while (j < e.size() && cmp(e[i].l, e[j].l) == 0)
            ++j;

        // 同一时刻出现的边必须一起加入
        for (size_t t = i; t < j; ++t) {
            int u = e[t].u, v = e[t].v;

            if (lct.findRoot(u) != lct.findRoot(v)) {
                int id = lct.newEdge(u, v, e[t].r);
                lct.link(u, id);
                lct.link(id, v);
                tree.insert(e[t].r);
                --comp;
            } else {
                lct.split(u, v);
                int id = lct.mn[v];

                if (cmp(lct.val[id], e[t].r) < 0) {
                    tree.erase(tree.find(lct.val[id]));

                    lct.cut(id, lct.eu[id]);
                    lct.cut(id, lct.ev[id]);
                    lct.resetEdge(id, u, v, e[t].r);

                    lct.link(u, id);
                    lct.link(id, v);
                    tree.insert(e[t].r);
                }
            }
        }

        Frac nxt = j < e.size() ? e[j].l : INF;

        if (comp == 1) {
            Frac end = cmp(*tree.begin(), nxt) < 0
                     ? *tree.begin() : nxt;

            if (!end.q) {
                cout << -1 << '\n';
                return 0;
            }

            if (cmp(e[i].l, end) < 0)
                ans += value(end) - value(e[i].l);
        }

        i = j;
    }

    cout << fixed << setprecision(10) << ans << '\n';
    return 0;
}
```
