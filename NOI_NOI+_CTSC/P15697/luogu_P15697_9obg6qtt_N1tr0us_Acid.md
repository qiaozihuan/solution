模拟赛放 T3 的题，场上想到李超树但不知道怎么维护新鲜度限制被严肃击杀，遂写题解。


# $\texttt{solution}$
自然想到 $\mathrm{DP}$，考虑朴素的 $\mathrm{DP}$ 咋做，不难想到，由于最后一天一定要做饭，所以令 $F_i$ 表示考虑了前 $i$ 天，第 $i$ 天一定做饭的美味度之和的最大值，不难想到枚举上一次做饭是啥时候，可以得到一个 $O(n^2)$ 的转移：


$$F_i = \max_{j = 0}^{j - 1}\left( F_j+\left( f_{j + 1} + j + 1 - i \right) c_i \right)[f_{j + 1} + j + 1 - i \ge l_i]$$ 


考虑如何优化，发现这个 $f_{j + 1} + j + 1 - i \ge l_i$ 非常烦人，我们先把它扔掉，整理整理原来的转移方程得到：


$$
\begin{aligned}
F_i &= F_j+\left( f_{j + 1} + j + 1 - i \right) c_i \\
&= F_j+\left( f_{j + 1} + j + 1\right)c_i - i \cdot c_i
\end{aligned}
$$ 


把只跟 $i$ 有关的移到左边得到：


$$F_i + i \cdot c_i = F_j+\left( f_{j + 1} + j + 1\right)c_i$$


这显然是一个一次函数的形式，其中 $k = \left( f_{j + 1} + j + 1\right)$，$b=F_j$，不难想到直接李超树每次插入直线维护。


现在我们解决了没有新鲜度限制的问题，那如果加上 $f_{j + 1} + j + 1 - i \ge l_i$ 呢？


整理一下得到 $f_{j + 1} + j + 1 \ge l_i + i$，可以立刻知道，对于一个确定的 $i$ 能转移到 $i$ 的直线的斜率是一段后缀，这启发我们开一棵线段树维护斜率的取值，在线段树上每个节点动态开点一棵李超线段树，存储所有斜率范围在当前节点左右端点之间的所有直线，每次查询线段树上的后缀时找到其分散在线段树上的 $\log$ 个区间，分别把当前的 $c_i$ 扔进去求最大值即可完成转移。


由于插入的是直线，所以复杂度是 $O(n \log F \log C)$ 的，其中 $F= \max_{i = 1}^n f_i+i$，即斜率的最大值。而 $C=\max_{i = 1}^n c_i$。


# $\texttt{Code}$
```cpp
#include <bits/stdc++.h>
using namespace std;
#define endl '\n'
#define int long long
int n;
const int N = 300005, M = 250005, maxx = 30000, inf = 1e18;
int tt;
int l[N], c[N], f[N];
int F[N];
struct line {
    int k, b;
    int calc(int x) {
        return k * x + b;
    }
} li[N];
int lcnt;
struct node {
    int id, ls, rs;
} tr[M * 14 * 22];
int cnt;
struct LiChao {
    bool check(int x, int y, int pos) {
        if(!y) return 1;
        return li[x].calc(pos) >= li[y].calc(pos);
    }
    void modify(int &u, int l, int r, int id) {
        if(!u) u = ++ cnt, tr[u] = {0, 0, 0};
        int pl = check(id, tr[u].id, l), pr = check(id, tr[u].id, r);
        if(pr + pl == 0) return ;
        if(pr + pl == 2) return tr[u].id = id, void();
        int mid = l + r >> 1;
        if(check(id, tr[u].id, mid)) swap(id, tr[u].id);
        if(check(id, tr[u].id, l)) modify(tr[u].ls, l, mid, id);
        if(check(id, tr[u].id, r)) modify(tr[u].rs, mid + 1, r, id);
    }
    void query(int u, int l, int r, int x, int &res) {
        if(!u) return ;
        if(tr[u].id) res = max(res, li[tr[u].id].calc(x));
        int mid = l + r >> 1;
        if(x <= mid) query(tr[u].ls, l, mid, x, res);
        else query(tr[u].rs, mid + 1, r, x, res);
    }
};
struct seg {
    LiChao t[N << 2];
    int root[N << 2];
    #define ls (u << 1)
    #define rs (u << 1 | 1)
    void build(int u, int l, int r) {
        root[u] = 0;
        if(l == r) return ;
        int mid = l + r >> 1;
        build(ls, l, mid);
        build(rs, mid + 1, r);
    }
    void modify(int u, int l, int r, int k, int id) {
        t[u].modify(root[u], 1, maxx, id);
        if(l == r) return ;
        int mid = l + r >> 1;
        if(k <= mid) modify(ls, l, mid, k, id);
        else modify(rs, mid + 1, r, k, id);
    }
    int query(int u, int l, int r, int L, int R, int nx) {
        if(L <= l && r <= R) {
            int res = -inf;
            t[u].query(root[u], 1, maxx, nx, res);
            return res;
        }
        int res = -inf;
        int mid = l + r >> 1;
        if(L <= mid) res = max(res, query(ls, l, mid, L, R, nx));
        if(mid < R) res = max(res, query(rs, mid + 1, r, L, R, nx));
        return res;
    }
} t;
signed main(void) {
    ios :: sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    cin >> n;
    int maxk = 0;
    for (int i = 1; i <= n; i ++) {
    	cin >> f[i];
        maxk = max(maxk, f[i] + i);
    }
    for (int i = 1; i <= n; i ++) {
    	cin >> c[i];
    }
    for (int i = 1; i <= n; i ++) {
    	cin >> l[i];
    }
    for (int i = 1; i <= n; i ++) {
    	F[i] = -inf;
    }
    F[0] = 0;
    li[++ lcnt] = {f[1] + 1, 0};
    t.modify(1, 1, maxk, f[1] + 1, lcnt);
    for (int i = 1; i <= n; i ++) {
        int v = t.query(1, 1, maxk, l[i] + i, maxk, c[i]);
        F[i] = v - i * c[i];
        if(i == n) break ;
        li[++ lcnt] = {f[i + 1] + i + 1, F[i]};
        t.modify(1, 1, maxk, f[i + 1] + i + 1, lcnt); 
    }
    if(F[n] < 0) cout << "Impossible" << endl;
    else cout << F[n] << endl;
    return 0;
}
```
