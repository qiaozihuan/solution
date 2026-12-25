# 【题意】

定义数 $x$ 在 $B$ 进制下的一次操作为以下两种操作中的任意一种：

- 令 $x \rightarrow \lfloor \dfrac{x}{B} \rfloor$。

- 令 $x \rightarrow x \times B + t $。其中 $t \in [0,B-1]$。

现给定长度为 $n$ 的序列 $A$。$m$ 次询问，每次询问形如：

- `l r B` 表示询问将序列 $A$ 中下标在 $[l,r]$ 之内的数在 $B$ 进制下操作，至少多少次才能将所有数变为相同（注：每次操作是对**一个数**进行操作）。

询问间相互独立，即操作不会真的进行。

对于 $100\%$ 的数据：$1 \leq n,m \leq 10^5$，$2 \leq A_i,B \leq 10^8$，4s。

# 【题解】

就是可以在末尾添加和删除。

考虑一次询问怎么做。首先每个数保留的都是一个前缀，因为 $B\ge 2$ 所以只有最低 log 个位非零。呃，这个 $B$ 还是会变的。

我们考虑最终相同的数，每个数的贡献是 $-lcp(a_i,e)$。这个 $e$，是不是一定等于某个数？

感觉是不是尝试用 trie 来做一下 lcp。发现 $e$ 对应的路径，每一步都应该走向叶子个数最大的儿子 …… 吗？哦好像不是。应该是，找一个点到所有点距离之和最小。DP 是简单的。

这个进制也会变化，太诡异了。

---

这个性质很神秘啊。

观察转移方程，记 $sz_i$ 为 $i$ 子树内的叶子个数：$dp(i)\gets dp(fa_i)-sz_i+(sz_1-sz_i)$。

所以一个转移只有在 $2sz_i>sz_1$ 时才会被执行。

发现这个条件其实很苛刻，一个结点只有至多 1 个儿子会做这个转移。

也就是说如果把最优答案在树上的转移画出来，并称其为**最优路径**，那么首先这一定是一条从根出发的路径，而且以这条路径所代表的数为前缀的数一定超过总数的**一半**。

---

然后呢？

人类智慧。因为这条路径下方的叶子个数至少有一半。因此随机 $\log n$ 个点建出它们的 Trie，最优路径不在这个 Trie 上的概率只有 $\frac 1 n$。

现在我们知道这颗 Trie 上有最优路径，但是还是不知道 $sz$。咋做呢？

考虑怎么求一个点的 $sz$，本质其实是求，区间内有多少个数在 $B$ 进制下以它为前缀。怎么做呢？发现再枚举一下这个前缀后面接着的长度，就可以转化为：下标给定区间内、值位于给定区间内的数的个数。主席树即可 1log 查询这种信息。

一个可能会麻烦的地方是，这颗 Trie 是 $B$ 叉的，难道需要用 map 来存出边吗？其实因为只插入 $\log V$ 个点，所以每个点的度数也是 log 级别的，直接暴力遍历即可。

分析一下复杂度。

随机 $\log V$ 个点建 Trie，点数是 $\log V\log_BV$ 的。所以复杂度是 $O(n\log^3V)$ 的。

---

但是你发现很难过去。

注意有一个 $B$ 固定的部分分，考虑特殊处理 $B$ 较小的询问。

$B$ 固定的时候可以直接建出全局的 Trie。

发现我们可以对每个前缀建出可持久化 Trie，然后对每个结点记录它子树里的叶子之和。然后询问 $[l,r]$ 就可以用 $T_r,T_{l-1}$ 的 $sz$ 做差求出 $[l,r]$ 内的叶子个数，即可找出最优路径。

单个 $B$ 的复杂度 $O(n\log_B V)$。对 $B<6$ 都这么做即可。

轻微卡常。发现原因是我随机的次数太多了，实测不用随机 $30$ 次，$15$ 次即可。比较极限，不过如果把线段树的单点修改写成循环式的就可以快不少。

```cpp
#include <bits/stdc++.h>

using namespace std;
typedef long long ll;
typedef pair<int, int> pii;
typedef pair<ll, int> pli;
#define fi first
#define se second
#define mkp make_pair
#define pb push_back
#define eb emplace_back

const int N = 1e5 + 5, M = 1e7;

int n, q, a[N];
struct Query {
    int l, r, B, id;
} qry[N];
vector<Query> qsmall[10];
int ans[N];

namespace BIG {

    const int lim = 100000000;

    int tot = 0;
    int rt[N], val[M] = {}, ls[M] = {}, rs[M] = {};
    void pushup(int x) {
        val[x] = val[ls[x]] + val[rs[x]];
    }
    int mdf(int x, int lx, int rx, int p, int v) {
        // assert(x <= 1000000000);
        // assert(lx <= 1000000000);
        // assert(rx <= 1000000000);
        // assert(p <= 1000000000);
        // assert(v <= 1000000000);
        int nx = ++tot;
        val[nx] = val[x], ls[nx] = ls[x], rs[nx] = rs[x];
        if (lx + 1 == rx) {
            val[nx] += v;
            return nx;
        }
        int m = (lx + rx) / 2;
        if (p < m)
            ls[nx] = mdf(ls[nx], lx, m, p, v);
        else
            rs[nx] = mdf(rs[nx], m, rx, p, v);
        pushup(nx);
        return nx;
    }
    int qry(int x, int lx, int rx, int l, int r) {
        // assert(x <= 1000000000);
        // assert(lx <= 1000000000);
        // assert(rx <= 1000000000);
        assert(l <= 1000000000);
        assert(r <= 1000000000);
        if (!x)
            return 0;
        if (l <= lx && rx <= r)
            return val[x];
        if (l >= rx || lx >= r)
            return 0;
        int m = (lx + rx) / 2;
        return qry(ls[x], lx, m, l, r) + qry(rs[x], m, rx, l, r);
    }
    void prework() {
        rt[0] = 0;
        for (int i = 1; i <= n; i++) 
            rt[i] = mdf(rt[i - 1], 1, lim + 1, a[i], 1);
    }

    int qry(int l, int r, int L, ll R) { //左闭右闭：a[l~r]有多少个值在[L,R]内的数
        R = min(R, 100000000ll);
        return qry(rt[r], 1, lim + 1, L, R + 1) - qry(rt[l - 1], 1, lim + 1, L, R + 1);
    }
    //Trie

    int sztr = 0, l, r, B, len;
    int TTT = 15;
    vector<pii> e[M]; //fi是边权，se是点

    void clear_trie() {
        for (int i = 1; i <= sztr; i++)
            vector<pii>().swap(e[i]);
        sztr = 1;
    }
    int upbit;
    void insrt(int val) {
        // cerr << B << ' ';
        vector<int> d;
        while (val) {
            d.pb(val % B);
            val /= B;
        }
        while (d.size() > 1 && d.back() == 0)
            d.pop_back();
        reverse(d.begin(), d.end());
        int x = 1;
        for (int i = 0; i < d.size(); i++) {
            int to = 0;
            for (auto j: e[x])
                if (j.fi == d[i]) {
                    to = j.se;
                    break;
                }
            if (to == 0) {
                e[x].eb(d[i], ++sztr);
                to = sztr;
            }
            x = to;
        }
    }
    int cal(ll val) { //有多少个以val为前缀
        ll res = 0;
        ll L = val, R = val + 1;
        for (ll i = 0; L <= 100000000; i++) {
            res += qry(l, r, L, R - 1);
            L *= B, R *= B;
        }
        return res;
    }
    int res;
    void dfs(int x, ll val) {
        for (auto i: e[x]) {
            ll vv = val * B + i.fi;
            int cnt = cal(vv);
            if (cnt * 2 > len) {
                res += len - cnt * 2;
                dfs(i.se, vv);
                break;
            }
        }
    }

    mt19937 rnd(19491001);
    void solve() {
        prework();

        for (int i = 1; i <= q; i++) if (::qry[i].B > 5) {
            l = ::qry[i].l, r = ::qry[i].r, B = ::qry[i].B;
            TTT = 15;
            clear_trie();
            if (r - l + 1 <= TTT) {
                for (int j = l; j <= r; j++)
                    insrt(a[j]);
            }
            else {
                for (int j = 1; j <= TTT; j++) {
                    int node = rnd() % (r - l + 1) + l;
                    insrt(a[node]);
                }
            }
            len = r - l + 1;

            res = 0;
            for (ll j = 0, R = B; R <= 100000000ll * B; j++, R *= B) 
                res += (j + 1) * qry(l, r, R / B, R - 1);
            dfs(1, 0);
            ans[i] = res;
        }
    }
}
namespace SMALL {
    int B;

    int tot = 0;
    int rt[N] = {};
    int son[M][5] = {{}}, sz[M] = {};
    int sd[N] = {};

    vector<int> d;
    pii insrt(int x, int val) {
        d.clear();
        while (val) {
            d.pb(val % B);
            val /= B;
        }
        while (d.size() > 1 && d.back() == 0)
            d.pop_back();
        reverse(d.begin(), d.end());
        int nx = ++tot;
        for (int i = 0; i < B; i++)
            son[nx][i] = son[x][i];
        sz[nx] = sz[x];
        sz[nx]++;
        for (int i = 0, pre = nx; i < d.size(); i++) {
            int to = ++tot;
            int tmp = son[pre][d[i]];
            for (int i = 0; i < B; i++)
                son[to][i] = son[tmp][i];
            sz[to] = sz[tmp];
            son[pre][d[i]] = to;
            sz[to]++;
            pre = to;
        }
        return mkp(nx, d.size());
    }
    void prework() {
        rt[0] = 0;
        tot = 0;
        for (int i = 1; i <= n; i++) {
            auto tmp = insrt(rt[i - 1], a[i]);
            rt[i] = tmp.fi;
            sd[i] = sd[i - 1] + tmp.se;
        }
    }
    void solve(int base) {
        B = base;
        prework();
        // cerr << '\n';
        for (auto i: qsmall[B]) {
            int l = i.l, r = i.r, id = i.id;
            int lx = rt[l - 1], rx = rt[r], len = r - l + 1;
            int res = sd[r] - sd[l - 1];
            while (true) {
                bool flg = false;
                for (int i = 0; i < B; i++) {
                    int l0 = son[lx][i], r0 = son[rx][i];
                    if (2 * (sz[r0] - sz[l0]) > len) {
                        res += len - 2 * (sz[r0] - sz[l0]);
                        lx = l0, rx = r0;
                        flg = true;
                        break;
                    }
                }
                if (!flg)
                    break;
            }
            ans[id] = res;
        }
    }
}

int main() {
    ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
    cin >> n >> q;
    for (int i = 1; i <= n; i++)
        cin >> a[i];
    for (int i = 1; i <= q; i++) {
        cin >> qry[i].l >> qry[i].r >> qry[i].B, qry[i].id = i;
        if (qry[i].B <= 5)
            qsmall[qry[i].B].pb(qry[i]);
    }

    BIG::solve();
    for (int i = 2; i <= 5; i++)
        SMALL::solve(i);

    for (int i = 1; i <= q; i++)
        cout << ans[i] << '\n';
    cerr << "1.out runtime:" << (1. * clock() / CLOCKS_PER_SEC) << '\n';      
    return 0;
}
/*
g++ -std=gnu++17 untitled2.cpp -o untitled2
untitled2 < 1.in > 1.out
*/
```
