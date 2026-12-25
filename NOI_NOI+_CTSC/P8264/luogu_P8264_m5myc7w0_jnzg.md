为什么不试试分块 + FHQ Treap？

要求 $|...|||v-a_1|-a_2|-a_3|-...|-a_n|$，考虑维护函数 $f(v)$，如果正着来，每次就要有 $f(v)\leftarrow |f(v)-a_i|$，不太好维护，考虑从右往左反着来，即每次 $f(v)\leftarrow f(|v-a_i|)$。

对于 $v\le a_i$，$f(v)\leftarrow f(a_i-v)$，即将区间 $[0,a_i]$ 翻转。

对于 $v> a_i$，$f(v)\leftarrow f(v-a_i)$，即将区间 $[1,V-a_i]$ 复制到 $[a_i+1,V]$，$V$ 为 $a_i$ 最大值。

可以使用可持久化平衡树来进行维护，算出一段序列的答案。

题目要进行区间查询，于是进行分块，维护出每一块的函数 $f_{i,v}$ 就好。对于每一块分别进行计算，每次暴力重建平衡树即可。

块长为 $B$，由于 $m,n$ 同阶，时间复杂度为 $O(n(B+T)+TV+n\log V)$，空间复杂度为 $O(nT)$。经测试，块长设成 $n^{\frac{3}{5}}$ 时跑得较快（预处理占了很大时间……）。

Code：
```cpp
/*
Debug
V 应该直接设成1e5
必须下传懒标记，不能没有 rv 标记就不复制子节点了
*/

/*
    Program: P8264.cpp
    Author: 1l6suj7
    DateTime: 2024-01-09 10:47:58
    Description:
*/

#include <bits/stdc++.h>
#define ll long long
#define ull unsigned long long
#define lp(i, j, n) for(int i = j; i <= n; ++i)
#define dlp(i, n, j) for(int i = n; i >= j; --i)
#define mst(n, v) memset(n, v, sizeof(n))
#define mcy(n, v) memcpy(n, v, sizeof(v))
#define INF 1e18
#define MAX4 0x3f3f3f3f
#define MAX8 0x3f3f3f3f3f3f3f3f
#define pii pair<int, int>
#define pll pair<ll, ll>
#define co(x) cerr << (x) << ' '
#define cod(x) cerr << (x) << endl
#define fi first
#define se second
#define eps 1e-8
#define lc(x) ((x) << 1)
#define rc(x) ((x) << 1 ^ 1)
#define pb(x) emplace_back(x)

using namespace std;

const int N = 100010, M = 400;
const int V = 100000;

int n, m, a[N];
int T, B, L[M], R[M], pos[N], f[M][N];

mt19937 rd(time(0));
namespace FHQ {
    const int K = 100;

    int tot, rt;
    int ch[N * K][2], val[N * K], sz[N * K], rv[N * K], cp[N * K];

    void prt(int);

    int cp_node(int x) { if(!x) return 0; ++tot, ch[tot][0] = ch[x][0], ch[tot][1] = ch[x][1], val[tot] = val[x], sz[tot] = sz[x], rv[tot] = rv[x], cp[tot] = cp[x]; return tot; }

    int nw_node(int v) { ++tot, ch[tot][0] = ch[tot][1] = rv[tot] = cp[tot] = 0, sz[tot] = 1, val[tot] = v; return tot; }

    void pushup(int x) { sz[x] = sz[ch[x][0]] + sz[ch[x][1]] + 1; }

    void setrv(int x) { if(x) swap(ch[x][0], ch[x][1]), rv[x] ^= 1; }

    void setcp(int & x) { if(x) cp[x] = 1, x = cp_node(x); }

    void pushdown(int x) {
        // if(!rv[x]) return;
        if(cp[x]) setcp(ch[x][0]), setcp(ch[x][1]), cp[x] = 0;
        if(rv[x]) setrv(ch[x][0]), setrv(ch[x][1]), rv[x] = 0;
    }

    pii spl(int now, int rk) {
        if(!now) return { 0, 0 };
        // cod(now);
        pushdown(now);
        if(rk <= sz[ch[now][0]]) {
            pii t = spl(ch[now][0], rk);
            ch[now][0] = t.se, pushup(now);
            return { t.fi, now };
        }
        pii t = spl(ch[now][1], rk - sz[ch[now][0]] - 1);
        ch[now][1] = t.fi, pushup(now);
        return { now, t.se };
    }

    int mer(int x, int y) {
        if(!x || !y) return x | y;
        if(rd() % (sz[x] + sz[y] + 1) < sz[x]) {
            pushdown(x);
            ch[x][1] = mer(ch[x][1], y), pushup(x);
            return x;
        }
        pushdown(y);
        ch[y][0] = mer(x, ch[y][0]), pushup(y);
        return y;
    }

    void mdfrv(int l, int r) {
        pii t1 = spl(rt, l - 1), t2 = spl(t1.se, r - l + 1);
        int rt1 = t1.fi, rt2 = t2.fi, rt3 = t2.se;
        setrv(rt2);
        rt = mer(mer(rt1, rt2), rt3);
    }

    void mdfcp(int l1, int r1, int l2, int r2) {
        int k = 0;
        if(l1 > l2) swap(l1, l2), swap(r1, r2), k = 1;
        if(r1 < l2) {
            pii t1 = spl(rt, l2 - 1), t2 = spl(t1.se, r2 - l2 + 1), t3 = spl(t1.fi, l1 - 1), t4 = spl(t3.se, r1 - l1 + 1);
            int rt1 = t3.fi, rt2 = t4.fi, rt3 = t4.se, rt4 = t2.fi, rt5 = t2.se;
            if(!k) setcp(rt2), rt4 = cp_node(rt2);
            else setcp(rt4), rt2 = cp_node(rt4);
            rt = mer(mer(mer(mer(rt1, rt2), rt3), rt4), rt5);
        }
        else {
            pii t1 = spl(rt, l1 - 1), t2 = spl(t1.se, l2 - l1), t3 = spl(t2.se, r1 - l2 + 1), t4 = spl(t3.se, r2 - r1);
            int rt1 = t1.fi, rt2 = t2.fi, rt3 = t3.fi, rt4 = t4.fi, rt5 = t4.se;
            if(!k) setcp(rt2), setcp(rt3), rt4 = cp_node(rt3), rt3 = cp_node(rt2);
            else setcp(rt3), setcp(rt4), rt2 = cp_node(rt3), rt3 = cp_node(rt4);
            rt = mer(mer(mer(mer(rt1, rt2), rt3), rt4), rt5);
        }
    }

    void build(int & now, int l, int r) {
        if(l > r) return;
        int mid = l + r >> 1;
        now = nw_node(mid);
        build(ch[now][0], l, mid - 1), build(ch[now][1], mid + 1, r);
        pushup(now);
    }

    int cnt;
    void pull(int now, int * a) {
        if(!now) return;
        pushdown(now);
        pull(ch[now][0], a);
        a[cnt++] = val[now];
        pull(ch[now][1], a);
    }

    void prt(int now) {
        if(!now) return;
        pushdown(now);
        prt(ch[now][0]), co(val[now]), prt(ch[now][1]);
    }
}
using namespace FHQ;

void init() {
    B = pow(n, 3.0 / 5), T = n / B;
    lp(i, 1, T) {
        L[i] = (i - 1) * B + 1, R[i] = i * B;
        lp(j, L[i], R[i]) pos[j] = i;
    }
    if(R[T] != n) {
        ++T, L[T] = R[T - 1] + 1, R[T] = n;
        lp(i, L[T], R[T]) pos[i] = T;
    }
    lp(i, 1, T) {
        rt = 0, tot = 0, build(rt, 0, V);
        dlp(j, R[i], L[i]) {
            if(a[j] < V) mdfcp(1 + 1, V - a[j] + 1, a[j] + 1 + 1, V + 1);
            mdfrv(0 + 1, a[j] + 1);
        }
        // cod(tot);
        FHQ::cnt = 0, pull(rt, f[i]);
    }
}

int s;

int qry(int l, int r, int v) {
    ++s;
    int res = v;
    if(pos[l] == pos[r]) {
        lp(i, l, r) res = abs(res - a[i]);
        return res;
    }
    lp(i, l, R[pos[l]]) res = abs(res - a[i]);
    lp(i, pos[l] + 1, pos[r] - 1) {
        res = f[i][res];
    }
    lp(i, L[pos[r]], r) res = abs(res - a[i]);
    return res;
}

signed main() {
    // freopen("P8264.in", "r", stdin);
    // freopen("P8264.out", "w", stdout);
#ifndef READ
    ios::sync_with_stdio(false);
    cin.tie(0);
#endif
    ll t1 = clock();
    cin >> n >> m;
    lp(i, 1, n) cin >> a[i];
    init();
    int lst = 0, l, r, v;
    lp(i, 1, m) {
        cin >> l >> r >> v;
        l ^= lst, r ^= lst, v ^= lst;
        cout << (lst = qry(l, r, v)) << endl;
    }
    ll t2 = clock();
    cod(t2 - t1);
    return 0;
}
```
