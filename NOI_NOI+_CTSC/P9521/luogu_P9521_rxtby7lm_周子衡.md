提供一个和其他做法不太一样的 DP 思路。

观察到：如果我们把所有的 $(i,A_i)(1\leq i\leq H)$ 标在二维平面上，构成一个点集 $S$，那么不在 $S$ 的下凸壳上的点所对应的权值是不会出现在最短路中的。换言之，我们可以只考虑所有下凸壳上的 $A_i$。下面记这些 $A_i$ 分别为 $A_{p_1},...,A_{p_k}$，其中 $1=p_1 < \cdots < p_k=H$。$B_j$ 同理。

不妨令 $f(i,j)$ 表示到达原图中路口 $(p_i,j)$ 的最短路。我们有 $f(i,j)=\min\{f(i-1,j)+A_i,f(i,j-1)+(p_i-p_{i-1})B_j\}$。考虑逐步增大 $j$，维护所有的 $f(i,j)$。接着上面凸包的想法，容易想到去维护相邻两项的斜率 $g(i,j)=\dfrac{f(i,j)-f(i-1,j)}{p_{i}-p_{i-1}}$。可以发现，转移的时候，相当于是 $g$ 每个位置各自加上一个固定的值 $k_i=\dfrac{A_{p_i}-A_{p_i-1}}{p_i-p_{i-1}}$，然后全体元素对 $B_j$ 取最小值。又由于取的是凸包上的点，$k_i$ 单调降，进而 $g(i,j)$ 也关于 $i$ 单调降。从而，我们可以在线段树上维护所有 $g$，进而求出最后答案。总时间复杂度 $O((H+W)\log H)$。实现时注意避免使用浮点数，以免造成精度误差。

```cpp
#include <cstdio>
#include <algorithm>
#include <vector>

using namespace std;

vector<int> V;
long long a[200000], b[200000];

long long calc(pair<long long, long long> D, int pos, long long cur) {
    return D.first * (V[pos + 1] - V[pos]) + (a[V[pos + 1]] - a[V[pos]]) * (cur - D.second);
}

struct SegmentTree {
    struct nd {
        int l, r;
        pair<long long, long long> lval, rval, tag;
    } t[1000000];
    void update(int k) {
        t[k].lval = t[k << 1].lval, t[k].rval = t[k << 1 | 1].rval;
    }
    void build(int l, int r, int k = 1) {
        t[k].l = l, t[k].r = r;
        t[k].lval = t[k].rval = t[k].tag = make_pair(0, 0);

        if (l == r)
            return;

        int mid = (l + r) >> 1;
        build(l, mid, k << 1), build(mid + 1, r, k << 1 | 1);
    }
    void add_tag(int k, pair<long long, long long> P) {
        t[k].lval = t[k].rval = t[k].tag = P;
    }
    void spread(int k) {
        if (t[k].tag.second) {
            add_tag(k << 1, t[k].tag), add_tag(k << 1 | 1, t[k].tag);
            t[k].tag.second = 0;
        }
    }
    void update(int tm, long long val, int k = 1) {
        if (val * (V[t[k].l + 1] - V[t[k].l]) <= calc(t[k].lval, t[k].l, tm)) {
            add_tag(k, make_pair(val, tm));
            return;
        }

        if (val * (V[t[k].r + 1] - V[t[k].r]) >= calc(t[k].rval, t[k].r, tm)) {
            return;
        }

        spread(k);
        update(tm, val, k << 1), update(tm, val, k << 1 | 1);
        update(k);
    }
    long long query(int tm, int pos, int k = 1) {
        if (t[k].l == t[k].r)
            return calc(t[k].lval, t[k].l, tm);

        spread(k);
        int mid = (t[k].l + t[k].r) >> 1;

        if (pos <= mid)
            return query(tm, pos, k << 1);

        return query(tm, pos, k << 1 | 1);
    }
} T;


int main() {
    int h = 0, w = 0;
    scanf("%d%d", &h, &w);

    for (int i = 1; i <= h; i++)
        scanf("%lld", &a[i]);

    for (int i = 1; i <= w; i++)
        scanf("%lld", &b[i]);

    V.push_back(1);

    for (int i = 2; i <= h; i++) {
        while (V.size() >= 2) {
            int u = V.back(), v = V[V.size() - 2];

            if ((a[u] - a[v]) * (i - u) >= (a[i] - a[u]) * (u - v))
                V.pop_back();
            else
                break;
        }

        V.push_back(i);
    }

    T.build(0, V.size() - 2);
    T.add_tag(1, make_pair(b[1], 1));

    for (int i = 2; i <= w; i++)
        T.update(i, b[i]);

    long long ans = (w - 1) * a[1];

    for (int i = 0; i < V.size() - 1; i++)
        ans += T.query(w, i);

    printf("%lld", ans);
}
```
