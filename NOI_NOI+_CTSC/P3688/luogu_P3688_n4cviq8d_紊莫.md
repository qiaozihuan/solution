其实 KDT 也可以做，不用卡空间。

---

首先容易把题意转化成 $l - 1, r$ 两个位置是否相等。

当 $l = 1$ 的时候有些区别，但是实际上还是在计算 $r$ 处为 $0/1$ 的概率，记 $a_{0/1}$ 表示最终 $l - 1$ 和 $r$ 异或和为 $0/1$ 的概率。

对于包含 $l, r$ 中 $k$ 个点的修改，造成的贡献是：

$$\begin{bmatrix}
a'_0  & a'_1
\end{bmatrix}=\begin{bmatrix}
a_0  & a_1
\end{bmatrix}
\begin{bmatrix}
 1 - \frac{k}{r - l + 1} & \frac{k}{r - l + 1}\\
 \frac{k}{r - l + 1} & 1 - \frac{k}{r - l + 1}
\end{bmatrix}$$

查询的时候发现需要用到的 $(l, r)$ 在一个矩形内，于是可以直接 KDT 查询。

此处矩阵比较特殊，有交换律，可以 $O(1)$ 乘法，那么就通过了此题，参考代码如下。


```cpp
#include <bits/stdc++.h>

#define F(i, a, b) for (int i = (a); i <= (b); i++)
#define dF(i, a, b) for (int i = (a); i >= (b); i--)
using namespace std;

typedef long long ll;
typedef pair<int, int> pii;

const int N = 200005, M = (N << 1), inf = 1e9, mod = 998244353;
int n, m;
struct Matrix {
    int a[2][2];
    Matrix () {memset(a, 0, sizeof a);}
    operator auto () { return a; }
    void init() { a[0][0] = a[1][1] = 1; }
    Matrix operator * (Matrix x) {
        Matrix res;
        res[0][0] = res[1][1] = ((ll)a[0][0] * x[0][0] + (ll)a[1][0] * x[1][0]) % mod;
        res[1][0] = res[0][1] = ((ll)a[0][1] * x[0][0] + (ll)a[1][1] * x[1][0]) % mod;
        return res;
    }
} I;
struct point { int x, y; Matrix v; };
bool cmpx(point a, point b) { return a.x < b.x; }
bool cmpy(point a, point b) { return a.y < b.y; }
struct KDT {
    int tot, top, rt, stk[N];
    struct node {
        int ls, rs, lx, rx, ly, ry, siz; point f; Matrix ml;
        node() : ls(0), rs(0), lx(inf), rx(-inf), ly(inf), ry(-inf), siz(0) {
            ml.init();
        }
    } t[N];
    void pushup(int p) {
        int L = t[p].ls, R = t[p].rs;
        t[p].lx = min({t[L].lx, t[R].lx, t[p].f.x});
        t[p].ly = min({t[L].ly, t[R].ly, t[p].f.y});
        t[p].rx = max({t[L].rx, t[R].rx, t[p].f.x});
        t[p].ry = max({t[L].ry, t[R].ry, t[p].f.y});
        t[p].ml = t[L].ml * t[R].ml * t[p].f.v;
        t[p].siz = t[L].siz + t[R].siz + 1;
    }
    inline int newnode() {
        if (top) return stk[top--];
        return ++tot;
    }
    inline int in(int x, int y, int x1, int x2, int y1, int y2) {
        return x >= x1 && x <= x2 && y >= y1 && y <= y2;
    }
    inline int out(int x, int y, int l, int r) {
        if (x > l) swap(x, l), swap(y, r);
        return y < l;
    }
    point vec[N];
    int m;
    void get(int p) {
        if (!p) return;
        get(t[p].ls), vec[++m] = t[p].f, get(t[p].rs);
        t[p] = node(); stk[++top] = p;
    }
    int build(int l, int r, int dep) {
        if (l > r) return 0;
        int mid = l + r >> 1, k = newnode();
        nth_element(vec + l, vec + mid, vec + r + 1, dep ? cmpx : cmpy);
        t[k].f = vec[mid];
        t[k].ls = build(l, mid - 1, dep ^ 1);
        t[k].rs = build(mid + 1, r, dep ^ 1);
        pushup(k);
        return k;
    }
    void check(int &p, int dep) {
        if (t[p].siz * 0.8 < max(t[t[p].ls].siz, t[t[p].rs].siz))
            m = 0, get(p), p = build(1, m, dep);
    }
    void ins(int &p, point v, int dep) {
        if (!p) {
            p = newnode();
            t[p].f = v;
            pushup(p);
            return;
        }
        auto cmp = dep ? cmpx : cmpy;
        if (!cmp(t[p].f, v)) ins(t[p].ls, v, dep ^ 1);
        else ins(t[p].rs, v, dep ^ 1);
        pushup(p), check(p, dep);
    }
    Matrix query(int p, int x1, int x2, int y1, int y2) {
        if (!p) return I;
        if (in(t[p].lx, t[p].ly, x1, x2, y1, y2) && 
            in(t[p].rx, t[p].ry, x1, x2, y1, y2)) 
            return t[p].ml;
        if (out(t[p].lx, t[p].rx, x1, x2) || 
            out(t[p].ly, t[p].ry, y1, y2)) return I;
        Matrix res = I;
        if (in(t[p].f.x, t[p].f.y, x1, x2, y1, y2))
            res = t[p].f.v;
        return res * query(t[p].ls, x1, x2, y1, y2) 
                * query(t[p].rs, x1, x2, y1, y2);
    }
} t1, t2;
int qpow(int a, int b = mod - 2) {
    int res = 1;
    for (; b; b >>= 1, a = 1ll * a * a % mod)
        if (b & 1) res = 1ll * res * a % mod;
    return res;
}
signed main() {
    ios_base::sync_with_stdio(0);
    cin.tie(0), cout.tie(0);
    cin >> n >> m;
    I.init();
    int all = 0;
    while (m--) {
        int op, l, r;
        cin >> op >> l >> r;
        if (op == 1) {
            all ^= 1;
            Matrix a;
            a[1][0] = a[0][1] = qpow(r - l + 1);
            a[0][0] = a[1][1] = (mod + 1 - a[1][0]) % mod;
            t1.ins(t1.rt, (point){l, r, a}, 0);

            a[1][0] = a[0][1] = 2 * qpow(r - l + 1) % mod;
            a[0][0] = a[1][1] = (mod + 1 - a[1][0]) % mod;
            t2.ins(t2.rt, (point){l, r, a}, 0);
        } else {
            l--;
            Matrix ans = I;
            ans = ans * t1.query(t1.rt, 0, l, l, r - 1);
            ans = ans * t1.query(t1.rt, l + 1, r, r, n);
            ans = ans * t2.query(t2.rt, 0, l, r, n);
            if (l == 0) {
                cout << ans[0][all] << '\n';
            } else {
                cout << ans[0][0] << '\n';
            }
        }
    }
    return 0;
}
```
