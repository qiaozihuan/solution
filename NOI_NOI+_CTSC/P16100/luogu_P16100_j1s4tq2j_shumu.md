## 题意简述

给一棵 $n$ 个点的有根树，每个点 $i$ 有个上界 $b_i$，在 $[0, b_i]$ 里均匀随机选一个实数 $x_i$。求所有 $x_i$ 满足小根堆性质的概率，对 $10^9 + 7$ 取模。

$n \le 300$，$b_i \le 10^9$。

## 做法

先把要算的东西写出来，本质就是个 $n$ 重积分：

$$\prod_{i=1}^{n} \frac{1}{b_i} \int \cdots \int \prod_{(u,v) \in E} [x_u \le x_v] \, dx_1 \cdots dx_n$$

直接算肯定没戏，但树结构可以自底向上搞，所以考虑把子树信息压缩成关于父节点约束的函数。

定义 $f_u(x)$ 表示节点 $u$ 的值 $\ge x$ 时，$u$ 子树内满足堆性质的概率：

$$f_u(x) = \frac{1}{b_u} \int_x^{b_u} \prod_{v \in \operatorname{ch}(u)} f_v(t) \, dt$$

$x > b_u$ 时 $f_u(x) = 0$。$t$ 就是 $u$ 实际选的值，子节点独立所以取乘积。答案是 $f_{\text{root}}(0)$。

那问题就是怎么维护 $f_u(x)$。先看叶子：

$$f_u(x) = \frac{b_u - x}{b_u}, \quad x \in [0, b_u]$$

是个 $1$ 次多项式。内部节点呢？$\prod_v f_v(t)$ 是若干分段多项式乘起来，还是分段多项式，积分一下次数加 $1$，归纳可得子树大小为 $s$ 的节点 $f_u(x)$ 每段是 $s$ 次多项式。

断点就是子树里出现过的所有不同 $b$ 值——$x$ 越过某个 $b_v$ 的时候 $f_v$ 从非零变成零，表达式就变了。

想到这里基本就做完了，剩下的就是实现上的细节。

对每段 $[B_j, B_{j+1}]$，多项式用左端点为基来表示：$p_j(x) = \sum_k c_k (x - B_j)^k$。合并断点集的时候需要平移基，二项式展开一下：

$$c_k' = \sum_{i \ge k} \binom{i}{k} c_i \, \delta^{i-k}$$

单次 $O(d^2)$。

合并流程：收集所有子节点的断点加上 $b_u$，排序去重；初始化 $g(t) = 1$，逐个把 $f_v$ 细化到公共断点集上然后逐段乘进去；最后对 $g(t)$ 从右往左做后缀积分得到 $f_u(x)$。具体来说每段上：

$$f_u(x) = \frac{1}{b_u}\Bigl(\text{suffix}[i+1] + G_i(B_{i+1}) - G_i(x)\Bigr)$$

$G_i$ 是 $g$ 在第 $i$ 段的不定积分。

拿第一个样例验一下：$b_1 = b_2 = 10^9$，$2$ 是 $1$ 的儿子。$f_2(x) = 1 - \frac{x}{10^9}$，$f_1(0) = \frac{1}{10^9}\int_0^{10^9}(1 - \frac{t}{10^9})dt = \frac{1}{2}$，模意义下 $500000004$，没问题。

## 复杂度

合并两棵子树时段数 $O(s_1 + s_2)$，每段多项式乘法 $O(s_1 \cdot s_2)$，树上背包经典结论 $\sum s_1 \cdot s_2 = O(n^2)$，总共 $O(n^3)$。$n \le 300$ 随便跑。

## 代码

```cpp
#include <bits/stdc++.h>
using namespace std;

const int MOD = 1e9 + 7;

long long power(long long a, long long b, long long mod) {
    a %= mod;
    long long res = 1;
    while (b > 0) {
        if (b & 1) res = res * a % mod;
        a = a * a % mod;
        b >>= 1;
    }
    return res;
}

long long inv(long long a) {
    return power(a % MOD + MOD, MOD - 2, MOD);
}

struct Poly {
    vector<long long> c;
    int deg() const { return (int)c.size() - 1; }
};

Poly polyMul(const Poly& a, const Poly& b) {
    if (a.c.empty() || b.c.empty()) return Poly{{}};
    int n = a.deg() + b.deg() + 1;
    Poly res;
    res.c.assign(n, 0);
    for (int i = 0; i <= a.deg(); i++)
        for (int j = 0; j <= b.deg(); j++)
            res.c[i + j] = (res.c[i + j] + a.c[i] * b.c[j]) % MOD;
    return res;
}

Poly polyShift(const Poly& p, long long delta) {
    int d = p.deg();
    if (d < 0) return p;
    delta = (delta % MOD + MOD) % MOD;
    vector<long long> nc(d + 1, 0);
    vector<long long> dpow(d + 1);
    dpow[0] = 1;
    for (int i = 1; i <= d; i++) dpow[i] = dpow[i - 1] * delta % MOD;
    vector<vector<long long>> C(d + 1, vector<long long>(d + 1, 0));
    for (int i = 0; i <= d; i++) {
        C[i][0] = 1;
        for (int j = 1; j <= i; j++)
            C[i][j] = (C[i - 1][j - 1] + C[i - 1][j]) % MOD;
    }
    for (int k = 0; k <= d; k++)
        for (int j = k; j <= d; j++)
            nc[k] = (nc[k] + C[j][k] % MOD * p.c[j] % MOD * dpow[j - k]) % MOD;
    return Poly{nc};
}

Poly polyIntegrate(const Poly& p) {
    int d = p.deg();
    if (d < 0) return Poly{{0}};
    Poly res;
    res.c.assign(d + 2, 0);
    for (int k = 0; k <= d; k++)
        res.c[k + 1] = p.c[k] % MOD * inv(k + 1) % MOD;
    return res;
}

long long polyEval(const Poly& p, long long val) {
    val = (val % MOD + MOD) % MOD;
    long long res = 0, pw = 1;
    for (int k = 0; k <= p.deg(); k++) {
        res = (res + p.c[k] * pw) % MOD;
        pw = pw * val % MOD;
    }
    return res;
}

struct PiecewisePoly {
    vector<long long> breaks;
    vector<Poly> polys;
};

PiecewisePoly refine(const PiecewisePoly& pp, const vector<long long>& nb) {
    PiecewisePoly res;
    res.breaks = nb;
    int m = (int)nb.size() - 1;
    res.polys.resize(m);
    int j = 0, pm = (int)pp.breaks.size() - 1;
    for (int i = 0; i < m; i++) {
        while (j < pm - 1 && pp.breaks[j + 1] <= nb[i]) j++;
        if (j >= pm || nb[i] >= pp.breaks[pm]) {
            res.polys[i] = Poly{{0}};
        } else {
            long long delta = (nb[i] - pp.breaks[j]) % MOD;
            res.polys[i] = polyShift(pp.polys[j], delta);
        }
    }
    return res;
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<long long> b(n + 1);
    vector<int> par(n + 1);
    vector<vector<int>> ch(n + 1);
    int root = -1;
    for (int i = 1; i <= n; i++) {
        cin >> b[i] >> par[i];
        if (par[i] == 0) root = i;
        else ch[par[i]].push_back(i);
    }

    vector<int> order;
    {
        stack<pair<int, bool>> stk;
        stk.push({root, false});
        while (!stk.empty()) {
            auto [u, vis] = stk.top(); stk.pop();
            if (vis) order.push_back(u);
            else {
                stk.push({u, true});
                for (int v : ch[u]) stk.push({v, false});
            }
        }
    }

    vector<PiecewisePoly> f(n + 1);

    for (int u : order) {
        if (ch[u].empty()) {
            long long ib = inv(b[u]);
            f[u].breaks = {0, b[u]};
            f[u].polys = {Poly{{1, (MOD - ib) % MOD}}};
        } else {
            vector<long long> ab = {0, b[u]};
            for (int v : ch[u])
                for (long long bp : f[v].breaks)
                    ab.push_back(bp);
            sort(ab.begin(), ab.end());
            ab.erase(unique(ab.begin(), ab.end()), ab.end());
            int m = (int)ab.size() - 1;

            PiecewisePoly g;
            g.breaks = ab;
            g.polys.resize(m);
            for (int i = 0; i < m; i++) g.polys[i].c = {1};

            for (int v : ch[u]) {
                PiecewisePoly fv = refine(f[v], ab);
                for (int i = 0; i < m; i++)
                    g.polys[i] = polyMul(g.polys[i], fv.polys[i]);
            }

            int bi = (int)(lower_bound(ab.begin(), ab.end(), b[u]) - ab.begin());

            vector<long long> si(m, 0);
            for (int i = 0; i < bi; i++) {
                Poly G = polyIntegrate(g.polys[i]);
                si[i] = polyEval(G, (ab[i + 1] - ab[i]) % MOD);
            }

            vector<long long> suf(bi + 1, 0);
            for (int i = bi - 1; i >= 0; i--)
                suf[i] = (suf[i + 1] + si[i]) % MOD;

            long long ib = inv(b[u]);
            PiecewisePoly fu;
            fu.breaks.assign(ab.begin(), ab.begin() + bi + 1);
            fu.polys.resize(bi);
            for (int i = 0; i < bi; i++) {
                Poly G = polyIntegrate(g.polys[i]);
                long long len = (ab[i + 1] - ab[i]) % MOD;
                long long cst = (suf[i + 1] + polyEval(G, len)) % MOD;
                Poly p;
                p.c.resize(G.c.size());
                p.c[0] = cst % MOD * ib % MOD;
                for (int k = 1; k < (int)G.c.size(); k++)
                    p.c[k] = (MOD - G.c[k]) % MOD * ib % MOD;
                fu.polys[i] = p;
            }
            f[u] = fu;
        }
    }

    long long ans = 0;
    if (!f[root].polys.empty())
        ans = polyEval(f[root].polys[0], 0);
    cout << (ans % MOD + MOD) % MOD << endl;
    return 0;
}
```

::::info[AI 使用说明]
写作完成后，使用 Claude-opus 润色了部分段落表述并优化了代码可读性
::::
