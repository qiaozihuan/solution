非常好贪心题。

首先最优情况下 $c_i$ 应当刚好够被某个起点走到或直接为 $0$，即 $c_i=d_{X,i}$ 或 $c_i=d_{Y,i}$ 或 $c_i=0$。若 $c_i=\min(d_{X,i},d_{Y,i})$ 则贡献为 $1$，$c_i=\max(d_{X,i},d_{Y,i})$ 则贡献为 $2$，否则为 $0$。发现这个形式很像 CF436E，但是此题为限制代价（这个转化是容易的），且具有树形的依赖关系。

考虑 $X$ 和 $Y$ 各自覆盖的连通块，如果两者无交是容易处理的，直接排序贪心。否则考虑如果直接按照 CF436E 做会怎样，令 $a_i=\min(d_{X,i},d_{Y,i})$，$b_i=\max(d_{X,i},d_{Y,i})$。

取出 $X-Y$ 的路径。对于不在路径上的点，将路径视为根，则显然有 $a_{fa_i}<a_i,b_{fa_i}<b_i$，即如果自己被选而父亲未被选一定不优。所以树形依赖一定满足。

对于路径上的点，首先可以发现每个点一定贡献至少 $1$，于是先默认将他们选上并考虑哪些点贡献为 $2$，发现由于依赖关系，一定是路径上连续的一段。此时考虑令这些点的 $a_i=\max(d_{X,i},d_{Y,i})-\min(d_{X,i},d_{Y,i})$ 并直接贪心，可以发现这样取出的一定是一段。证明的话考虑取出“中边” $u-v$ 分别满足 $d_{X,a}<d_{Y,a}$，$d_{X,b}>d_{Y,b}$，则发现选择靠近“中边”的点一定优于远离“中边”的点，因此选择的一定是包含“中边”（或与之相邻）的一段点。（可以直接令 $b_i=\inf$）

因此原题转化为 CF436E 的形式，限制代价问最大贡献。考虑按照 $b_i$ 排序，然后对于一对 $i<j$，容易发现若 $i$ 选择贡献 $0$ 则 $j$ 一定不会贡献 $2$（否则可以交换不劣）。于是最优解一定满足一段前缀贡献全部 $>0$，其余贡献全部 $<2$。于是枚举前缀长度，前缀中的数可以用 $b_i-a_i$ 代价多产生 $1$ 贡献，后缀中的数可以用 $a_i$ 代价产生 $1$ 贡献，用数据结构维护即可。

我原题代码使用了平衡树，于是喜提最劣解。

```cpp
// #include "closing.h"

#include <bits/stdc++.h>

#define int long long
using namespace std;
const int N = 4e5 + 10, INF = 1e18;
namespace Cardboard {
    namespace FhqTreap {
        struct node {
            int ls, rs, sum, val, siz, pri;
        } t[N];
        int tot;
        mt19937 rnd;
        void clear() {
            for (int i = 0; i <= tot; i++) t[i] = node();
            tot = 0;
        }
        int newnode(int v) {
            t[++tot].pri = rnd();
            t[tot].sum = v;
            t[tot].val = v;
            t[tot].siz = 1;
            return tot;
        }
        void push_up(int p) { t[p].sum = min(INF, t[t[p].ls].sum + t[t[p].rs].sum + t[p].val), t[p].siz = t[t[p].ls].siz + t[t[p].rs].siz + 1; }
        void split_k(int p, int k, int &x, int &y) {
            if (!p) {
                x = y = 0;
                return;
            }
            if (t[t[p].ls].siz < k) {
                x = p;
                split_k(t[p].rs, k - t[t[p].ls].siz - 1, t[p].rs, y);
                push_up(x);
            } else {
                y = p;
                split_k(t[p].ls, k, x, t[p].ls);
                push_up(y);
            }
        }
        void split(int p, int v, int &x, int &y) {
            if (!p) {
                x = y = 0;
                return;
            }
            if (t[p].val <= v) {
                x = p;
                split(t[p].rs, v, t[p].rs, y);
                push_up(x);
            } else {
                y = p;
                split(t[p].ls, v, x, t[p].ls);
                push_up(y);
            }
        }
        int merge(int x, int y) {
            if (!x || !y) return x + y;
            if (t[x].pri < t[y].pri) {
                t[x].rs = merge(t[x].rs, y);
                push_up(x);
                return x;
            } else {
                t[y].ls = merge(x, t[y].ls);
                push_up(y);
                return y;
            }
        }
        void insert(int &p, int v) {
            int x, y, o = newnode(v);
            split(p, v, x, y);
            p = merge(merge(x, o), y);
        }
        void erase(int &p, int v) {
            int x, y, o;
            split(p, v, x, y);
            split(x, v - 1, x, o);
            o = merge(t[o].ls, t[o].rs);
            p = merge(merge(x, o), y);
        }
        int kth_sum(int p, int s) {
            if (!p) return 0;
            if (t[t[p].ls].sum <= s && t[t[p].ls].sum + t[p].val > s) return t[t[p].ls].siz;
            if (t[t[p].ls].sum > s) return kth_sum(t[p].ls, s);
            else return t[t[p].ls].siz + 1 + kth_sum(t[p].rs, s - t[t[p].ls].sum - t[p].val);
        }
    }  // namespace FhqTreap
    int rt;
    struct item {
        int a, b;
    } t[N];
    int calc(int n, int w, int a[], int b[]) {
        FhqTreap::clear(), rt = 0;
        for (int i = 1; i <= n; i++) t[i].a = a[i], t[i].b = b[i];
        sort(t + 1, t + n + 1, [](const item &a, const item &b) { return a.b < b.b; });
        for (int i = 1; i <= n; i++) FhqTreap::insert(rt, t[i].a);
        int sum = 0, ans = 0;
        for (int i = 0; i <= n; i++) {
            if (i) {
                FhqTreap::erase(rt, t[i].a);
                FhqTreap::insert(rt, t[i].b - t[i].a);
                sum += t[i].a;
            }
            if (sum > w) break;
            int x = FhqTreap::kth_sum(rt, w - sum);
            ans = max(ans, i + x);
        }
        return ans;
    }
}  // namespace Cardboard
vector<pair<int, int>> G[N];
int d[2][N];
void dfs(int u, int fa, bool s) {
    for (auto [v, w] : G[u]) {
        if (v == fa) continue;
        d[s][v] = d[s][u] + w;
        dfs(v, u, s);
    }
}
vector<int> dfv, pat;
bool onp[N];
void dfs_path(int u, int fa, int t) {
    dfv.push_back(u);
    if (u == t) pat = dfv;
    for (auto [v, w] : G[u]) {
        if (v == fa) continue;
        dfs_path(v, u, t);
    }
    dfv.pop_back();
}
int aa[N], bb[N];
signed max_score(signed n, signed x, signed y, int k, std::vector<signed> U, std::vector<signed> V, std::vector<signed> W) {
    ++x, ++y;
    for (int i = 1; i <= n; i++) G[i].clear(), onp[i] = 0;
    for (int i = 0, u, v, w; i < n - 1; i++) {
        u = U[i] + 1, v = V[i] + 1, w = W[i];
        G[u].emplace_back(v, w), G[v].emplace_back(u, w);
    }
    d[0][x] = d[1][y] = 0;
    dfs(x, 0, 0), dfs(y, 0, 1);
    dfv.clear(), pat.clear(), dfs_path(x, 0, y);
    for (auto u : pat) onp[u] = 1;
    int ans = 0;
    {
        vector<int> vec;
        for (int i = 1; i <= n; i++) vec.push_back(d[0][i]), vec.push_back(d[1][i]);
        sort(vec.begin(), vec.end());
        int sum = 0;
        for (auto v : vec) {
            if ((sum += v) <= k) ++ans;
            else break;
        }
    }
    {
        int sum = 0;
        for (int i = 1; i <= n; i++) {
            if (onp[i]) sum += min(d[0][i], d[1][i]), aa[i] = max(d[0][i], d[1][i]) - min(d[0][i], d[1][i]), bb[i] = INF;
            else aa[i] = min(d[0][i], d[1][i]), bb[i] = max(d[0][i], d[1][i]);
        }
        if (sum <= k) ans = max(ans, (int)pat.size() + Cardboard::calc(n, k - sum, aa, bb));
    }
    return ans;
}

```
