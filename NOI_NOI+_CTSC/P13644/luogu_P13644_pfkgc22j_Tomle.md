$O(n\sqrt n)$ 做法，常数大甚至跑不过我之前的 1.5log。

回顾官解 6。使用回滚莫队解决这个问题。当加入一个点时，往上跳祖先找到第一个产生贡献的点。同时，我们在回滚莫队向右扩展时有神秘优化：若当前答案为 $ans$，加入点 $u$ 时，判断 $u$ 的深度为 $ans+1$ 的祖先，一直跳直到不合法，$ans$ 最多增加 $n$ 次。

而向左扩展时不能这么优化，因为这样均摊是错的。

真的吗？稍微改一下就行。

默认块长 $B=\sqrt n$。向左扩展时只会加入 $O(B)$ 个点。

那么我们先遍历需要加的点。对于点 $u$，判断 $u$ 的深度为 $ans+B$ 的祖先，一直跳直到不合法。

接着重新遍历一遍，判断深度为 $ans+1$ 的祖先。

容易证明，这样只需要进行 $O(B)$ 次查询。

至此，复杂度能做到 $O(n\sqrt nA)$，其中 $A$ 是查询一个点子树内编号在一个区间的个数的复杂度。

查询显然有很多 $O(n\log n)-O(\log n)$ 的做法：主席树，线段树合并。

可能有人和我一样最开始觉得线段树合并不能做，也许是写线段树合并的时候将一个点的信息合并到另一个点，导致不能持久化。实际上，我们只需要在合并的时候创建一个新点，将要合并的两个点的信息加到新点即可。

延续线段树合并的思路，考虑 $O(n\sqrt n)-O(1)$ 的做法。

一般我们把查询 $O(\log n)$ 优化成 $O(1)$ 都是把树型数据结构换成分块。类似的，我们考虑把线段树换成分块。

可以理解成分成 $O(\sqrt n)$ 叉的线段树，树高为 $2$。合并仿照普通线段树合并即可，维护整块前缀和、块内前缀和即可做到 $O(1)$ 查询。

空间是 $O(n\sqrt n)$，128MB 过不去。然后有奇技淫巧，两次分块，即以 $n^{\frac 23}$ 分块，每块再以 $n^{\frac 13}$ 分块。相当于树高为 $3$ 的线段树。

即便如此，也需要卡空间，我的代码极限 125MB。也可以三次分块，但是很赤石。

代码中还需要求 k 级祖先，使用长剖 $O(n\log n)-O(1)$ 做。

```cpp
#include <bits/stdc++.h>
using namespace std;

#define us unsigned

const us N = 100005;
const us B1 = 500;
const us B2 = 2209;
const us B3 = 47;

#define rep(i, a, b) for (us i(a); i <= (b); ++i)

bool Mbe;

namespace IO {
    char buf[1 << 23], *p1 = buf, *p2 = buf;
    #define getchar() (p1 == p2 && (p2 = (p1 = buf) + fread(buf, 1, 1 << 21, stdin), p1 == p2) ? EOF : *p1++)
    template <class T> void rd(T &a, unsigned c = 0) {
        while (c = getchar(), c < 48 || c > 57);
        for (a = 0; c >= 48 && c <= 57; c = getchar()) a = (a << 3) + (a << 1) + (c ^ 48);
    }
    template <class T> void wrt(T x) { if (x > 9) wrt(x / 10); putchar(x % 10 ^ 48); }
} using IO::rd; using IO::wrt;

us n, q, k, u, v;
struct ed { us v, nxt; } e[N << 1];
us et, H[N];
us tot1, l1[N], r1[N], pos1[N];
us tot2, r2[N], pos2[N];
us tot3, r3[N], pos3[N];
us ans[N / B1 + 5][N / B1 + 5];
us dep[N];
us tmp[N], siz;

namespace KFA {
    namespace Pool {
        us O[N * 4], *Oc = O;
        us* $(us n) { auto R = Oc; Oc += n; return R; }
        us* $(int l, int r) { return $(r - l + 1) - l; }
    } using Pool::$;
    us lg[N], anc[N][20];
    us mdp[N], ls[N], top[N];
    us *f[N];
    void dfs1(us u, us fa) {
        mdp[u] = dep[u] = dep[fa] + 1, anc[u][0] = fa;
        for (us i = H[u]; i; i = e[i].nxt) {
            us v = e[i].v;
            if (v == fa) continue;
            dfs1(v, u);
            if (mdp[v] > mdp[u]) ls[u] = v, mdp[u] = mdp[v];
        }
    }
    void dfs2(us u, us fa, us tp) {
        top[u] = tp;
        if (ls[u]) dfs2(ls[u], u, tp);
        for (us i = H[u]; i; i = e[i].nxt) {
            us v = e[i].v;
            if (v == fa || v == ls[u]) continue;
            dfs2(v, u, v);
        }
        if (u == tp) {
            int siz = mdp[u] - dep[u];
            f[u] = $(-siz, siz);
            us p = u, q = u;
            rep(i, 0, siz) {
                f[u][i] = p, f[u][-(int)i] = q;
                p = ls[p], q = anc[q][0];
            }
        }
    }
    void init() {
        rep(i, 2, n) lg[i] = lg[i >> 1] + 1;
        dfs1(1, 0), dfs2(1, 0, 1);
        rep(j, 1, 19) rep(i, 1, n) anc[i][j] = anc[anc[i][j - 1]][j - 1];
    }
    inline us jmp(us u, us k) {
        if (!k) return u;
        us p = top[anc[u][lg[k]]];
        return f[p][(int)(dep[u] - k) - (int)dep[p]];
    }
} using KFA::jmp;

struct BLOCK1 {
    us char a[B3 + 1];
    inline us qry(us x) { return a[x]; }
} b1[N << 1];
us ind1;
struct BLOCK2 {
    us short a[B3 + 1];
    us id[B3 + 1];
    inline us qry(us x) {
        if (!x) return 0;
        us p = pos3[x];
        return a[p - 1] + b1[id[p]].qry(x - r3[p - 1]);
    }
} b2[N << 1];
us ind2;
struct BLOCK3 {
    us a[B3 + 1], id[B3 + 1];
    inline us qry(us x) {
        if (!x) return 0;
        us p = pos2[x];
        return a[p - 1] + b2[id[p]].qry(x - r2[p - 1]);
    }
} b3[N];
us merge1(us u, us v) {
    if (!u || !v) return u | v;
    us R = ++ind1;
    rep(i, 1, B3) b1[R].a[i] = b1[u].a[i] + b1[v].a[i];
    return R;
}
us merge2(us u, us v) {
    if (!u || !v) return u | v;
    us R = ++ind2;
    rep(i, 1, B3) {
        b2[R].id[i] = merge1(b2[u].id[i], b2[v].id[i]);
        b2[R].a[i] = b2[u].a[i] + b2[v].a[i];
    }
    return R;
}
void merge3(us u, us v) {
    rep(i, 1, B3) {
        b3[u].a[i] += b3[v].a[i];
        b3[u].id[i] = merge2(b3[u].id[i], b3[v].id[i]);
    }
}

inline void add(us u, us v) { e[++et] = {v, H[u]}, H[u] = et; }
void dfs(us u, us fa) {
    us p = pos2[u], q = pos3[u - r2[p - 1]], r = u - r2[p - 1] - r3[q - 1];
    b3[u].id[p] = ++ind2;
    b2[ind2].id[q] = ++ind1;
    rep(i, p, B3) b3[u].a[i] = 1;
    rep(i, q, B3) b2[ind2].a[i] = 1;
    rep(i, r, B3) b1[ind1].a[i] = 1;
    for (us i = H[u]; i; i = e[i].nxt) {
        us v = e[i].v;
        if (v == fa) continue;
        dfs(v, u);
        merge3(u, v);
    }
}
us qry(us p, us l, us r) { return b3[p].qry(r) - b3[p].qry(l - 1); }

bool Med;

int main() {
    cerr << (&Med - &Mbe) / 1048576. << endl;
    rd(n), rd(q), rd(k);
    rep(i, 2, n) rd(u), rd(v), add(u, v), add(v, u);
    KFA::init();
    tot1 = (n - 1) / B1 + 1;
    rep(i, 1, tot1) {
        l1[i] = r1[i - 1] + 1, r1[i] = r1[i - 1] + B1;
        if (i == tot1) r1[i] = n;
        rep(j, l1[i], r1[i]) pos1[j] = i;
    }
    tot2 = (n - 1) / B2 + 1;
    rep(i, 1, tot2) {
        r2[i] = r2[i - 1] + B2;
        if (i == tot2) r2[i] = n;
        rep(j, r2[i - 1] + 1, r2[i]) pos2[j] = i;
    }
    tot3 = (n - 1) / B3 + 1;
    rep(i, 1, tot3) {
        r3[i] = r3[i - 1] + B3;
        if (i == tot3) r3[i] = n;
        rep(j, r3[i - 1] + 1, r3[i]) pos3[j] = i;
    }
    dfs(1, 0);
    rep(i, 1, tot1) {
        us anss = 1;
        rep(j, i, tot1) {
            rep(p, l1[j], r1[j]) {
                while (anss < dep[p] && qry(jmp(p, dep[p] - anss - 1), l1[i], r1[j]) >= k) anss++;
            }
            ans[i][j] = anss;
        }
    }
    while (q--) {
        us l, r; rd(l), rd(r);
        us p = pos1[l], q = pos1[r];
        siz = 0;
        us anss;
        if (p == q) {
            anss = 1;
            rep(i, l, r) tmp[++siz] = i;
        } else {
            anss = ans[p + 1][q - 1];
            rep(i, l, r1[p]) tmp[++siz] = i;
            rep(i, l1[q], r) tmp[++siz] = i;
        }
        rep(i, 1, siz) {
            us p = tmp[i];
            while (anss + B1 <= dep[p] && qry(jmp(p, dep[p] - anss - B1), l, r) >= k) anss += B1;
        }
        rep(i, 1, siz) {
            us p = tmp[i];
            while (anss < dep[p] && qry(jmp(p, dep[p] - anss - 1), l, r) >= k) anss++;
        }
        wrt(anss), putchar(10);
    }
}
```

Fun Facts：

这个题从 2log 到纯根号，每隔半个 log 都有一种或多种做法。

出题的时候想卡 $O(n\sqrt n)$ 空间，如今被迫赤石（

纯根号跑不过 1.5log。
