独特的无脑做法。

考虑先将询问离线下来，设 $f_{u, i}$ 表示在 $u$ 子树内选 $i$ 个点的答案，容易发现只有凸包上的点对答案有贡献。

考虑如何合并 $u$ 的两个子树答案，发现其实就是求闵可夫斯基和。

查询就相当与求斜率 $> -x$ 的向量和，线段树合并维护即可，叶子结点上的向量集合合并可以用左偏树维护。

时间复杂度 $O(n \log nm + m \log m)$。

```cpp
#include <bits/extc++.h>
#define N 1000005
#define inf 100000000000001
#define fi first
#define se second
#define ll long long
#define ull unsigned ll
#define pii pair<int, int>
static char buf[1048576], obuf[1048576], Stk[40], *P1 = buf, *P2 = buf, *P3 = obuf, *P4 = Stk;
#define getchar() P1 == P2 && (P2 = (P1 = buf) + fread(buf, 1, 1048576, stdin), P1 == P2) ? EOF : *P1 ++
#define putchar(c) (P3 - obuf < 1048576) ? (*P3 ++ = c) : (fwrite(obuf, 1048576, 1, stdout), P3 = obuf, *P3 ++ = c)
#define flush() fwrite(obuf, P3 - obuf, 1, stdout)
#define file(s) freopen(#s".in", "r", stdin), freopen(#s".out", "w", stdout)
using namespace std;
inline void read(char &c) {while ((c = getchar()) <= 32);}
inline void read(char *s) {while ((*s = getchar()) <= 32) ; ++ s; while ((*s = getchar()) > 32) ++ s; *s = 0;}
inline void read(string &s) {s.clear(); char c; while ((c = getchar()) <= 32) ; s.push_back(c); while ((c = getchar()) > 32) s.push_back(c);}
template <typename T> inline void read(T &x)
{
    x = 0; short flag = 1, ch = getchar();
    for (; ch < '0' || ch > '9'; ch = getchar()) flag = (ch ^ '-' ? 1 : -1);
    for (; ch >= '0' && ch <= '9'; ch = getchar()) x = (x << 3) + (x << 1) + (ch ^ 48);
    x *= flag;
}
template <typename T, typename... More>
inline void read(T &x, More&... more) {read(x), read(more...);}
inline void print(const char s[]) {while (*s) putchar(*s ++);}
inline void print(char *s) {while (*s) putchar(*s ++);}
inline void print(const string s) {for (const char ch : s) putchar(ch);}
inline void print(const char c) {putchar(c);}
template <typename T> inline void print(T x)
{
    if (!x) return putchar('0'), void(); if (x < 0) putchar('-'), x = ~(x - 1);
    while (x) *++ P4 = x % 10 | 48, x /= 10; while (P4 != Stk) putchar(*P4 --);
}
template <typename T, typename... More>
inline void print(T x, More... more) {print(x), print(more...);}
template <typename T> inline bool ckmin(T &x, T y) {return (y < x) && (x = y, true);}
template <typename T> inline bool ckmax(T &x, T y) {return (x < y) && (x = y, true);}
struct {int to, next;} e[N << 1];
struct seg
{
    int x; ll y;
    inline bool operator < (const seg &p) const {if (!x || !p.x) return x < p.x; return (__int128_t)y * p.x < (__int128_t)p.y * x;}
    inline seg friend operator + (const seg a, const seg b) {return {a.x + b.x, a.y + b.y};}
    inline seg friend operator - (const seg a, const seg b) {return {a.x - b.x, a.y - b.y};}
    inline void operator += (const seg a) {x += a.x, y += a.y;}
    inline void operator -= (const seg a) {x -= a.x, y -= a.y;}
};
int n, m, tot, head[N], a[N], idx, rt[N], val[N], len; ll ans[N]; __gnu_pbds::priority_queue<seg> q[N]; basic_string<pii> qry[N];
inline void adde(int u, int v) {e[++ tot] = {v, head[u]}, head[u] = tot;}
struct
{
#define ls(rt) tr[rt].ls
#define rs(rt) tr[rt].rs
#define id(rt) tr[rt].id
#define mx(rt) tr[rt].mx
#define sum(rt) tr[rt].sum
#define ct(rt) tr[rt].ct
#define pushup(rt) mx(rt) = max(mx(ls(rt)), mx(rs(rt))), sum(rt) = sum(ls(rt)) + sum(rs(rt)), ct(rt) = ct(ls(rt)) + ct(rs(rt))
    int num = 0;
    struct {int ls, rs, id, ct; seg mx, sum;} tr[N * 21];
    inline void update(int &u, int l, int r, int p, seg s)
    {
        if (!u) u = ++ num, mx(u) = sum(u) = s, ct(u) = 1;
        else ckmax(mx(u), s), sum(u) += s, ++ ct(u);
        if (l == r)
        {
            if (!id(u)) return id(u) = ++ idx, q[idx].push(s), void();
            else return q[id(u)].push(s), void();
        }
        int mid = l + r >> 1;
        if (p <= mid) update(ls(u), l, mid, p, s);
        else update(rs(u), mid + 1, r, p, s);
    }
    inline int merge(int u, int v, int l, int r)
    {
        if (!u || !v) return u | v;
        if (l == r) return ckmax(mx(u), mx(v)), sum(u) += sum(v), ct(u) += ct(v), q[id(u)].join(q[id(v)]), u;
        int mid = l + r >> 1;
        return ls(u) = merge(ls(u), ls(v), l, mid), rs(u) = merge(rs(u), rs(v), mid + 1, r), pushup(u), u;
    }
    inline void erase(int rt, int l, int r)
    {
        if (l == r)
        {
            q[id(rt)].pop(), sum(rt) -= mx(rt), -- ct(rt);
            if (ct(rt)) mx(rt) = q[id(rt)].top();
            else mx(rt) = {0, 0}; return ;
        }
        int mid = l + r >> 1;
        if (ct(rs(rt))) erase(rs(rt), mid + 1, r);
        else erase(ls(rt), l, mid); pushup(rt);
    }
    inline seg query(int rt, int L)
    {
        if (!L) return sum(rt);
        int l = 0, r = len, mid; seg res = {0, 0ll};
        while (l != r)
        {
            mid = l + r >> 1;
            if (L > mid + 1) l = mid + 1, rt = rs(rt);
            else if (L == mid + 1) return res + sum(rs(rt));
            else res += sum(rs(rt)), r = mid, rt = ls(rt);
            if (!rt) return res;
        }
    }
} tr;
inline void dfs(int u)
{
    for (int i = head[u], v; i; i = e[i].next)
        if (v = e[i].to, dfs(v), !rt[u]) rt[u] = rt[v];
        else rt[u] = tr.merge(rt[u], rt[v], 0, len);
    seg s;
    for (pii cur : qry[u])
        if (!rt[u]) ans[cur.se] = a[u] - cur.fi;
        else s = tr.query(rt[u], lower_bound(val + 1, val + len + 1, cur.fi) - val), ans[cur.se] = s.y - 1ll * s.x * cur.fi + a[u] - cur.fi;
    s = {1, a[u]};
    while (tr.ct(rt[u]) && s < tr.mx(rt[u])) s += tr.mx(rt[u]), tr.erase(rt[u], 0, len);
    int p;
    if (s.y >= 0) p = upper_bound(val + 1, val + len + 1, s.y / s.x) - val - 1;
    else p = upper_bound(val + 1, val + len + 1, (s.y - s.x + 1) / s.x) - val - 1;
    tr.update(rt[u], 0, len, p, s);
}
signed main()
{
    read(n, m);
    for (int i = 2, u; i <= n; ++ i) read(u), adde(u, i);
    for (int i = 1; i <= n; ++ i) read(a[i]);
    for (int i = 1, u, x; i <= m; ++ i) read(u, x), x = -x, qry[u].push_back({x, i}), val[i] = x;
    sort(val + 1, val + m + 1), len = unique(val + 1, val + m + 1) - val - 1;
    dfs(1);
    for (int i = 1; i <= m; ++ i) print(ans[i], '\n');
    return flush(), 0;
}
```
