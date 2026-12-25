## 题目大意

给定长度为 $n$ 的数组 $x, y, h$ 和长度为 $m$ 的数组 $a, b, c$，对于所有 $1 \le j \le m$，求 $\sum\limits_{i = 1}^n h_i \cdot [a_jx_i + b_jy_i < c_j]$ 的值。

## 题解

由该[讨论](https://www.luogu.com.cn/discuss/186834)可以知道，如果数据不是随机，kd-tree 是可以被卡掉的。所以在这里我给出一个不用 kd-tree 的做法。

下面不妨设 $(x_i, y_i) \neq (x_j, y_j), \forall i \neq j$，$a_ib_i \neq 0, \forall i$。

看到 $ax + by$，首先想到向量点乘，因此设 $\bm{u_j} = (a_j, b_j)$，$\bm{v_i} = (x_i, y_i)$，则 $a_jx_i + b_jy_i = \bm{u_j} \cdot \bm{v_i}$。

考虑如下做法：

首先将 $\bm{v_i}$ 按照极角排序，从小到大遍历，同时维护 $\bm{u_i}$ 在 $\bm{v_i}$ 上的投影，希望投影的长度（有正负）按照从小到大排序。

这个是好维护的，首先将 $\bm{u_i}$ 按照在 $(1, 0)$ 上投影的长度（有正负）从小到大排序，如果相同就按照 $y_i$ 作为第二关键字从小到大排序。然后作每个向量 $\bm{u_i} - \bm{u_j}$ 两个方向相反的法向量。当遍历 $\bm{v_i}$ 时穿过了其中一个法向量，则可以交换 $\bm{u_i}$ 和 $\bm{u_j}$，来保证投影的长度是有序的。

于是我们需要一个数据结构维护：

- 单点改（加或者覆盖）

- 而每次需要查询一个前缀

所以这个做法的时间复杂度是 $O((n^2 + m) \log n)$ 或者 $O(n^2 + m \sqrt{n})$ 的。

此时考虑对 $\bm{u}$ 分块，用 $B$ 替换 $n$，对每 $B$ 个点做如上操作，可以得到 $O((B^2 + m) \log B)$ 或者 $O(B^2 + m \sqrt{B})$ 的时间复杂度。

于是得到总的时间复杂度为 $O((nB + \frac{nm}{B}) \log n)$ 或者 $O(nB + \frac{mn}{\sqrt{B}})$，前者取 $B = \sqrt{m}$，后者取 $B = m^{\frac 23}$，分别得到 $O(n\sqrt{m} \log m)$ 和 $O(nm^{\frac 23})$。

我选择了前者，但感觉后者也能过（$m \le 10^8$ 时，可以认为 $O(m^{\frac 16})$ 和 $O(\log m)$ 几乎一样）。

最后别忘了要对所有的 $(x_i, y_i)$ 去重，不然 $\bm{u_i} - \bm{u_j}$ 可能为 $\bm{0}$，使得其法向量的方向不唯一确定。

代码：

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long LL;
typedef pair <int, int> pii;
const int N = 5e4 + 5;
struct Point {
    int x, y; LL h;
} p[N];
struct Line {
    int id, a, b, c;
} L[N];
struct Vector {
    int x, y;
    Vector (int x = 0, int y = 0):x(x), y(y) {  }
    Vector operator - (const Vector A) {
        return Vector(x - A.x, y - A.y);
    }
    bool operator == (const Vector &A) const {
        return (LL)x * A.y == (LL)y * A.x && (x > 0) == (A.x > 0) && (y > 0) == (A.y > 0);
    }
    bool operator < (const Vector &A) const {
        if (y < 0 && A.y >= 0) return 0;
        if (y >= 0 && A.y < 0) return 1;
        if (y == 0 && A.y == 0) return x > A.x;
        return (LL)x * A.y > (LL)y * A.x;
    }
};
struct Insect {
    int u, v; Vector vec;
};
vector <Insect> ins;
LL Ans[N];
int id[N], idp[N];
LL tre[305];
inline void upd(int pos, LL val) { for (; pos < 305; pos += pos & (-pos)) tre[pos] += val; }
inline LL query(int pos) { LL ret = 0; for (; pos; pos &= (pos - 1)) ret += tre[pos]; return ret; }

int main() {
    int n, m; scanf("%d%d", &n, &m);
    for (int i = 1; i <= n; i++) scanf("%d%d%lld", &p[i].x, &p[i].y, &p[i].h);
    for (int i = 1; i <= m; i++) scanf("%d%d%d", &L[i].a, &L[i].b, &L[i].c), L[i].id = i;
    sort(p + 1, p + n + 1, [](const Point &A, const Point &B) { return pii(A.x, A.y) < pii(B.x, B.y); });
    for (int lst = 1, i = 2; i <= n; i++) {
        if (p[i].x == p[lst].x && p[i].y == p[lst].y) {
            p[lst].h += p[i].h; p[i].h = 0;
        } else lst = i;
    }
    int ptot = 0;
    for (int i = 1; i <= n; i++) if (p[i].h > 0) {
        if (++ptot < i) p[ptot] = p[i];
    }
    LL tsum = 0;
    for (int i = 1; i <= n; i++) tsum += p[i].h;
    int tm = 0;
    for (int i = 1; i <= m; i++) if (L[i].a == 0 && L[i].b == 0) {
        if (L[i].c < 0) Ans[i] = tsum;
    } else if (++tm < i) L[tm] = L[i];
    // cerr << tm << endl;
    sort(L + 1, L + tm + 1, [](const Line &A, const Line &B) {
        return Vector(A.a, A.b) < Vector(B.a, B.b);
    });
    // for (int i = 1; i <= tm; i++) cerr << L[i].id << ' ';
    // cerr << endl;
    int B = max(10, (int)sqrt(tm));
    for (int i = 1; i <= ptot; i += B) {
        ins.clear();
        int l = i, r = min(i + B - 1, ptot);
        for (int j = l; j <= r; j++) {
            for (int k = j + 1; k <= r; k++) {
                Vector tmp = Vector(p[j].x - p[k].x, p[j].y - p[k].y);
                tmp = Vector(tmp.y, -tmp.x);
                if (tmp.y == 0) ins.push_back({j, k, Vector(-abs(tmp.x), tmp.y)});
                else ins.push_back({j, k, tmp}), ins.push_back({j, k, Vector(-tmp.x, -tmp.y)});
            }
        }
        sort(ins.begin(), ins.end(), [&](const Insect &A, const Insect &B) {
            if (A.vec == B.vec) {
                int xa1 = min(p[A.v].x, p[A.u].x), xa2 = max(p[A.v].x, p[A.u].x), xb1 = min(p[B.u].x, p[B.v].x), xb2 = max(p[B.u].x, p[B.v].x);
                int ya1 = min(p[A.v].y, p[A.u].y), ya2 = max(p[A.v].y, p[A.u].y), yb1 = min(p[B.u].y, p[B.v].y), yb2 = max(p[B.u].y, p[B.v].y);
                if (xa1 == xa2) return pii(ya1, ya2) < pii(yb1, yb2);
                return pii(xa1, xa2) < pii(xb1, xb2);
            } else return A.vec < B.vec;
        });
        // for (auto v : ins) {
        //     cerr << v.u << ' ' << v.v << ' ' << v.vec.x << ' ' << v.vec.y << endl;
        // }

        for (int j = l; j <= r; j++) id[j] = j;
        sort(id + l, id + r + 1, [&](const int &A, const int &B) { return p[A].x == p[B].x ? p[A].y < p[B].y : p[A].x < p[B].x; });
            // for (int k = l; k <= r; k++) cerr << id[k] << ' ';
            // cerr << endl;
        memset(tre, 0, sizeof tre);
        for (int j = l; j <= r; j++) idp[id[j]] = j, upd(j - l + 1, p[id[j]].h);
        int now = 0;
        for (int j = 1; j <= tm; j++) {
            // opts.clear();
            while (now < ins.size() && ins[now].vec < Vector(L[j].a, L[j].b)) {
                // opts.emplace_back();
                assert(abs(idp[ins[now].u] - idp[ins[now].v]) == 1);
                upd(idp[ins[now].u] - l + 1, p[ins[now].v].h - p[ins[now].u].h);
                upd(idp[ins[now].v] - l + 1, p[ins[now].u].h - p[ins[now].v].h);
                swap(idp[ins[now].u], idp[ins[now].v]); swap(id[idp[ins[now].u]], id[idp[ins[now].v]]);
                now++;
            }
            // for (int k = l; k <= r; k++) cerr << id[k] << ' ';
            // cerr << endl;
            int tl = l, tr = r;
            while (tl <= tr) {
                int mid = (tl + tr) >> 1;
                if ((LL)L[j].a * p[id[mid]].x + (LL)L[j].b * p[id[mid]].y < (LL)L[j].c) tl = mid + 1;
                else tr = mid - 1;
            }
            Ans[L[j].id] += query(tr - l + 1);
        }
    }
    for (int i = 1; i <= m; i++) printf("%lld\n", Ans[i]);
    return 0;
}
```
