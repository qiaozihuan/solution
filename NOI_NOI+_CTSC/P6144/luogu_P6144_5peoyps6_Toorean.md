#### [P6144 [USACO20FEB] Help Yourself P](https://www.luogu.com.cn/problem/P6144)

设 $f_R$ 表示以 $R$ 结尾的区间的答案。对给出线段按照左端点排序，枚举线段，分类讨论：若 $R<l$，那么无交，使连通块个数 $+1$。若 $R\in[l,r]$，那么考虑选不选该线段，$f_r\gets 2f_r$。

对于高次幂如何维护呢？考虑二项式定理：$(x+1)^k=\sum\limits_{i=0}^k\dbinom kix^i$，即维护 $0\sim k$ 的每个次幂然后递推求解。

外层枚举线段，这部分显然是无法优化的。因此考虑优化内层，你发现第一步就是单点加，第二步就是区间乘，基础的线段树操作，拍到线段树上维护即可。

::::info[Code]
```cpp
#include <vector>
#include <cstring>
#include <iostream>
#include <algorithm>

using ll = long long;

using namespace std;

const int N = 2e5 + 10;
const ll P = 1e9 + 7;

int n, k;
pair <int, int> seg[N];
ll comb [12][12]; 

struct SegmenTree {
    struct Node {
        ll xs[12]; 
        ll tim;    
        Node() { memset(xs, 0, sizeof xs); tim = 1; }
    };
    
    vector<Node> t;
    int limit; 

    #define ls (u << 1)
    #define rs (u << 1 | 1)
    #define mid ((l + r) >> 1)

    SegmenTree (int x) { 
        limit = x + 5; 
        t.resize (limit << 2); 
    }

    Node merge (const Node &a, const Node &b) {
        Node res;
        res.tim = 1; 
        for (int i = 0; i <= k; i ++) res.xs[i] = (a.xs[i] + b.xs[i]) % P;
        return res;
    }

    void apply_times (int u, ll v) {
        t[u].tim = t[u].tim * v % P;
        for (int i = 0; i <= k; i ++) t[u].xs[i] = t[u].xs[i] * v % P;
    }

    void pushdown (int u) {
        if (t[u].tim != 1) {
            apply_times (ls, t[u].tim);
            apply_times (rs, t[u].tim);
            t[u].tim = 1;
        }
    }

    void pushup(int u) {
        for (int i = 0; i <= k; i ++) t[u].xs[i] = (t[ls].xs[i] + t[rs].xs[i]) % P;
    }

    void modify (int pos, const vector <ll>& val, int u, int l, int r) {
        if (l == r) {
            for (int i = 0; i <= k; i ++) t[u].xs[i] = (t[u].xs[i] + val[i]) % P;
            return;
        }
        pushdown (u);
        if (pos <= mid) modify (pos, val, ls, l, mid);
        else            modify (pos, val, rs, mid + 1, r);
        pushup (u);
    }

    void cross (int ql, int qr, int v, int u, int l, int r) {
        if (ql > qr) return ;
        if (l >= ql && r <= qr) return apply_times (u, v);
        pushdown (u);
        if (ql <= mid) cross (ql, qr, v, ls, l, mid);
        if (qr >  mid) cross (ql, qr, v, rs, mid + 1, r);
        pushup (u);
    }

    Node qry (int ql, int qr, int u, int l, int r) {
        if (ql > qr) return Node (); 
        if (l >= ql && r <= qr) return t[u];
        pushdown (u);
        if (qr <= mid) return qry (ql, qr, ls, l, mid);
        if (ql >  mid) return qry (ql, qr, rs, mid + 1, r);
        return merge (qry (ql, qr, ls, l, mid), qry (ql, qr, rs, mid + 1, r));
    }

    void modify (int pos, const vector <ll>& val) { modify (pos, val, 1, 0, limit); }
    void cross (int ql, int qr, int v) { cross (ql, qr, v, 1, 0, limit); }
    Node qry (int ql, int qr) { return qry (ql, qr, 1, 0, limit); }
};

int main (void) {

    scanf("%d%d", &n, &k);
    for (int i = 1; i <= n; i ++) scanf("%d%d", &seg[i].first, &seg[i].second);
    sort (seg + 1, seg + n + 1);
    for (int i = 0; i <= k; i ++) {
        comb[i][0] = 1;
        for (int j = 1; j <= i; j ++) comb[i][j] = (comb[i - 1][j - 1] + comb[i - 1][j]) % P;
    }

    SegmenTree tree (n << 1);
    vector <ll> tmp (k + 1, 0);
    tmp[0] = 1;
    tree.modify (0, tmp);
    for (int i = 1; i <= n; i ++) {
        auto [L, R] = seg[i];
        SegmenTree :: Node Smal = tree.qry (0, L - 1), Mid = tree.qry (L, R - 1);
        vector <ll> mm (k + 1, 0);
        for (int j = 0; j <= k; j ++) {
            ll sb = 0;
            for (int p = 0; p <= j; p ++) sb = (sb + comb[j][p] * Smal.xs[p]) % P;
            sb = (sb + Mid.xs[j]) % P;
            mm[j] = sb;
        }
        tree.cross (R, n << 1, 2);
        tree.modify (R, mm);
    }

    printf ("%lld\n", tree.qry(1, n << 1).xs[k]);

    return 0;
}
```
::::
