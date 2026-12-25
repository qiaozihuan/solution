去年模拟赛写的。（我写的）是依托答辩，警示后人，想清楚再写。

![](https://cdn.luogu.com.cn/upload/image_hosting/7ysv2u7t.png)

_这是赛时的结果_


因为它浪费了我三个小时，所以无论如何都要发点东西。

注意到 $u$，$v$，$w$ 之间的连边一定交汇于一点，并形成一个三爪鱼一样的东西，然后找到每个点分别连出去最长的链，可以三维偏序（二维也可以，但是赛时没想到）。

以下是我的代码（赛后美化了一点）：

AC code：

```cpp
#include <bits/stdc++.h>  
using namespace std;
namespace _0x0620AF {
    typedef long long ll;
    typedef long double ld;
    void swap(int &a, int &b) {
        a ^= b, b ^= a, a ^= b;
    }
    void swap(ll &a, ll &b) {
        a ^= b, b ^= a, a ^= b;
    }
    template <typename T>
    T Max(const T &a, const T &b) {
        if (a > b)
            return a;
        return b;
    }
    template <typename T>
    T Min(const T &a, const T &b) {
        if (a < b)
            return a;
        return b;
    }
#define epb emplace_back
#define ep emplace
    inline ll read() {
        ll x = 0;
        bool f = false;
        char c = getchar();
        while (!isdigit(c)) {
            if (c == '-')
                f = true;
            c = getchar();
        }
        while (isdigit(c)) {
            x = (x << 1) + (x << 3) + (c ^ 48);
            c = getchar();
        }
        return f ? -x : x;
    }
    int OutPut[100];
    inline void write(ll x, char end) {
        if (x == 0) {
            putchar('0');
            putchar(end);
            return;
        }
        int len = 0;
        if (x < 0) {
            x = -x;
            putchar('-');
        }
        while (x) OutPut[len++] = x % 10, x /= 10;
        while (len--) putchar(OutPut[len] ^ 48);
        putchar(end);
    }
    inline void write2(ll x, char end) {
        if (x == 0) {
            putchar('0');
            putchar(end);
            return;
        }
        int len = 0;
        if (x < 0) {
            x = -x;
            putchar('-');
        }
        while (x) OutPut[len++] = x & 1, x >>= 1;
        while (len--) putchar(OutPut[len] ^ 48);
        putchar(end);
    }
    inline void write(ll x) {
        if (x == 0) {
            putchar('0');
            return;
        }
        int len = 0;
        if (x < 0) {
            x = -x;
            putchar('-');
        }
        while (x) OutPut[len++] = x % 10, x /= 10;
        while (len--) putchar(OutPut[len] ^ 48);
    }
    inline void write2(ll x) {
        if (x == 0) {
            putchar('0');
            return;
        }
        int len = 0;
        if (x < 0) {
            x = -x;
            putchar('-');
        }
        while (x) OutPut[len++] = x & 1, x >>= 1;
        while (len--) putchar(OutPut[len] ^ 48);
    }
}
using namespace _0x0620AF;
const int maxn = 2e5 + 10;
class Node {
public:
    int a, b, c, num;
    Node() = default;
    Node(int a, int b, int c, int num) : a(a), b(b), c(c), num(num) {}
};
class MaxDis {
public:
    int v[3];
    int len[3];
    void Insert(int u, int dis) {
        if (dis >= len[0]) {
            v[2] = v[1];
            len[2] = len[1];
            v[1] = v[0];
            len[1] = len[0];
            v[0] = u;
            len[0] = dis;
        } else if (dis >= len[1]) {
            v[2] = v[1];
            len[2] = len[1];
            v[1] = u;
            len[1] = dis;

        } else if (dis >= len[2]) {
            v[2] = u;
            len[2] = dis;
        }
    }
};
class Pair {
public:
    int v, len;
    Pair() = default;
    Pair(int v, int len) : v(v), len(len) {}
    const bool operator<(const Pair &d) const {
        if (len != d.len)
            return len > d.len;
        else
            return v > d.v;
    }
};
class SegTree {
public:
#define lc (k << 1)
#define rc (k << 1 | 1)
    int tr[maxn << 2];
    void Update(int k) {
        if (tr[lc] && tr[rc]) {
            tr[k] = tr[lc];
            return;
        }
        tr[k] = tr[lc] + tr[rc];
    }
    void Modify(int k, int l, int r, int adr, int val) {
        if (l == r) {
            tr[k] = val;
            return;
        }
        int mid = (l + r) >> 1;
        if (adr <= mid)
            Modify(lc, l, mid, adr, val);
        else
            Modify(rc, mid + 1, r, adr, val);
        Update(k);
    }
    int Query(int k, int l, int r, int L, int R) {
        if (L <= l && r <= R) {
            return tr[k];
        }
        int res = 0;
        int mid = (l + r) >> 1;
        if (L <= mid)
            res = Query(lc, l, mid, L, R);
        if (res)
            return res;
        if (R > mid)
            res = Query(rc, mid + 1, r, L, R);
        return res;
    }
#undef lc
#undef rc
} sgt;
vector<int> G[maxn];
MaxDis to[maxn];
int fa[maxn][21];
int dep[maxn];
int dfn[maxn], cnt;
int siz[maxn];
void dfs(int u, int f) {
    fa[u][0] = f;
    dep[u] = dep[f] + 1;
    dfn[u] = ++cnt;
    siz[u] = 1;
    to[u].v[0] = to[u].v[1] = to[u].v[2] = u;
    for (int i = 1; i < 21; i++) {
        fa[u][i] = fa[fa[u][i - 1]][i - 1];
    }
    for (int v : G[u]) {
        if (v == f)
            continue;
        dfs(v, u);
        siz[u] += siz[v];
        to[u].Insert(to[v].v[0], (to[v].len[0]) + 1);
    }
}
Pair suf[maxn], pre[maxn];
Pair g[maxn];
void dfs2(int u, int f) {
    for (int i = 0; i < 3; i++) {
        if (dfn[u] <= dfn[to[f].v[i]] && dfn[to[f].v[i]] < dfn[u] + siz[u])
            continue;
        else {
            to[u].Insert(to[f].v[i], to[f].len[i] + 1);
            break;
        }
    }
    for (int v : G[u]) {
        if (v == f)
            continue;
        dfs2(v, u);
    }
}
bool cmp(const Node &a, const Node &b) {
    if (a.a != b.a)
        return a.a > b.a;
    if (a.b != b.b)
        return a.b > b.b;
    if (a.c != b.c)
        return a.c > b.c;
    return a.num > b.num;
}
bool cmp2(const Node &a, const Node &b) {
    if (a.b != b.b)
        return a.b > b.b;
    if (a.c != b.c)
        return a.c > b.c;
    return a.num > b.num;
}
int ans[maxn];
Node seq[maxn << 1];
Node tmp[maxn << 1];
Node qry[maxn];
int top;
int n, q;
int in[3];
int x[maxn], y[maxn], z[maxn];
int a[maxn], b[maxn], c[maxn];
void Merge(int l, int r) {
    int mid = (l + r) >> 1;
    int p1 = l, p2 = mid + 1;
    for (int i = l; i <= r; i++) {
        if (p2 > r) {
            tmp[i] = seq[p1];
            p1++;
        } else if (p1 > mid) {
            tmp[i] = seq[p2];
            p2++;
        } else if (cmp2(seq[p1], seq[p2])) {
            tmp[i] = seq[p1];
            p1++;
        } else {
            tmp[i] = seq[p2];
            p2++;
        }
    }
    for (int i = l; i <= r; i++) seq[i] = tmp[i];
}
void cdq(int l, int r) {
    if (l == r)
        return;
    int mid = (l + r) >> 1;
    cdq(l, mid);
    cdq(mid + 1, r);
    int p = l;
    for (int i = mid + 1; i <= r; i++) {
        while (p <= mid && seq[p].b >= seq[i].b) {
            if (seq[p].num > 0)
                sgt.Modify(1, 1, n + 1, seq[p].c + 1, seq[p].num);
            p++;
        }
        if (seq[i].num < 0) {
            int t = sgt.Query(1, 1, n + 1, seq[i].c + 1, n + 1);
            if (t != 0)
                ans[-seq[i].num] = t;
        }
    }
    for (int i = l; i < p; i++) {
        if (seq[i].num > 0)
            sgt.Modify(1, 1, n + 1, seq[i].c + 1, 0);
    }
    Merge(l, r);
}
int lca(int x, int y) {
    if (dep[x] < dep[y])
        swap(x, y);
    for (int i = 20; ~i; i--) {
        if ((1 << i) <= (dep[x] - dep[y]))
            x = fa[x][i];
    }
    if (x == y)
        return x;
    for (int i = 20; ~i; i--) {
        if (fa[x][i] != fa[y][i]) {
            x = fa[x][i];
            y = fa[y][i];
        }
    }
    return fa[x][0];
}
int Cut(int u, int v, int len) {
    if (dfn[u] <= dfn[v] && dfn[v] < dfn[u] + siz[u]) {
        int del = (dep[v] - dep[u]) - len;
        for (int i = 20; ~i; i--) {
            if ((1 << i) <= del) {
                v = fa[v][i];
                del -= (1 << i);
            }
        }
        return v;
    }
    int w = lca(u, v);
    if (dep[u] - dep[w] >= len) {
        int del = len;
        for (int i = 20; ~i; i--) {
            if ((1 << i) <= del) {
                u = fa[u][i];
                del -= (1 << i);
            }
        }
        return u;
    } else {
        int del = (dep[v] - dep[w]) - (len - (dep[u] - dep[w]));
        for (int i = 20; ~i; i--) {
            if ((1 << i) <= del) {
                v = fa[v][i];
                del -= (1 << i);
            }
        }
        return v;
    }
}
pair<int, int> h[maxn];
void Out(int k) {
    int u = a[ans[k]], v = b[ans[k]], w = c[ans[k]];
    int la = qry[k].a, lb = qry[k].b, lc = qry[k].c;
    u = Cut(ans[k], u, la);
    v = Cut(ans[k], v, lb);
    w = Cut(ans[k], w, lc);
    while (la + lb != x[k] && la + lc != y[k] && lb + lc != z[k]) {
        swap(la, lb);
        swap(u, v);
        swap(lb, lc);
        swap(v, w);
    }
    if (la + lb == x[k] && la + lc != y[k] && lb + lc != z[k]) {
        swap(la, lb);
        swap(u, v);
    }
    if (la + lb != x[k] && la + lc == y[k] && lb + lc != z[k]) {
        swap(la, lc);
        swap(u, w);
    }
    if (la + lb != x[k] && la + lc != y[k] && lb + lc == z[k]) {
        swap(lb, lc);
        swap(v, w);
    }
    write(u, ' '), write(v, ' '), write(w, '\n');
}
int main() {
    // freopen("game.in", "r", stdin);
    // freopen("game.out", "w", stdout);
    n = read();
    for (int i = 1; i < n; i++) {
        int u = read(), v = read();
        G[u].epb(v), G[v].epb(u);
    }
    dfs(n, n);
    dfs2(n, n);
    q = read();
    for (int i = 1; i <= q; i++) {
        int u = read(), v = read(), w = read();
        x[i] = u, y[i] = v, z[i] = w;
        in[0] = (u + v - w) / 2;
        in[1] = (u + w - v) / 2;
        in[2] = (v + w - u) / 2;
        sort(in, in + 3, greater<int>());
        qry[i] = Node(in[0], in[1], in[2], i);
        seq[++top] = Node(in[0], in[1], in[2], -i);
    }
    for (int i = 1; i <= n; i++) {
        a[i] = to[i].v[0], b[i] = to[i].v[1], c[i] = to[i].v[2];
        seq[++top] = Node(to[i].len[0], to[i].len[1], to[i].len[2], i);
    }
    sort(seq + 1, seq + top + 1, cmp);
    cdq(1, top);
    for (int i = 1; i <= q; i++) Out(i);
}

```
