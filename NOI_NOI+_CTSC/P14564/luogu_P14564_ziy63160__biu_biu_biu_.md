[detail](https://www.luogu.com.cn/discuss/1416356)，自爆自爆。

[重拾 DP 还在追我](https://www.luogu.com.cn/article/4oy6skve)，这个系列已经压中 $3$ 次原题了。但是没写出来。

我们先不考虑环和一秒内多次转移的情况。

考虑 $f_{i,j}$ 表示时刻 $i$ 结束时一个点在 $j$ 另一个点在 $y_i$ 的最小操作。

则有转移 $f_{i,j}=\min f_{i-1,j}+|y_i-y_{i-1}|,f_{i,y_{i-1}}=\min f_{i-1,j}+|j-y_i|$。

第一个操作是一种区间加法，另一个是区间最值查询和单点最值。我们考虑将 $f$ 的第二维拍到线段树上，则第一个操作很好解决。

考虑第二个操作，根据经典 trick，考虑拆掉绝对值，变为 $f_{i,y_{i-1}}=\min(\min\limits_{1\le j\le y_i}f_{i-1,j}+y_i-j,\min\limits_{y_i\le j\le n}f_{i-1,j}+j-y_i)$，这个东西维护一下 $f_j-j$ 和 $f_j+j$ 即可。

时间复杂度 $O(m\log n)$。

然后考虑环的问题。

首先第一个转移区间加 $|y_i-y_{i-1}|$ 显然可以去计算实际的代价，这个很好计算。

然后对于 $[1,y_i]$ 的部分，有两种移动方法，一种是直接走，另一种是绕一圈走，则最小的移动是 $\min(f_j+y_i-j,f_j+n-y_i+j)$，对于 $[y_i,n]$ 的部分是 $\min(f_j+j-y_i,f_j+n-j+y_i)$。

我们发现仍然维护 $f_j+j,f_j-j$ 即可。

然后考虑时间相同的问题。

由于保证了同样时间的音符不会超过两个，而且由于时间相同的特殊性，所以在两次操作 $i,i+1$ 后一定是一个在 $y_i$ 一个在 $y_{i+1}$，无后效性，考虑分讨当前的状态 $f_{i-1,j}$ 是 $y_{i-1}\to y_i,j\to y_{i+1}$ 还是 $y_{i-1}\to y_{i+1},j\to y_i$。

对于 $y_{i-1}\to y_i,j\to y_{i+1}$ 的情况，$y_{i-1}\to y_{i}$ 的贡献可以 $O(1)$ 算出，$j\to y_{i+1}$ 同上。$j\to y_i,y_{i-1}\to y_{i+1}$ 同理。

因此就做完了，时间复杂度 $O(n\log n)$，但由于常数太大了导致跑不过暴力。我也不知道暴力咋跑过的。

:::info[代码]
```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
#define ls (p<<1)
#define rs (p<<1|1)
#define mid ((l+r)>>1)
#define lb(p) (p&(-p))
#define IOS ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
const int N = 1e6 + 5;
const int inf = 1e18;
int c[N], n, m, k;
struct node {
    int x, y;
};
bool cmp (node x, node y) {
    return x.x < y.x;
}
node a[N];
struct seg {
    int tag, f, g, h;
};
seg t[N << 2];

void pushup(int p) {
    t[p].f = min(t[ls].f, t[rs].f);
    t[p].g = min(t[ls].g, t[rs].g);
    t[p].h = min(t[ls].h, t[rs].h);
}

void build(int p, int l, int r) {
    t[p].tag = 0;
    t[p].f = t[p].g = t[p].h = inf;
    if (l == r) {
        if (l == n) {
            t[p].f = 0;
            t[p].g = n;
            t[p].h = -n;
        }
        return;
    }
    build(ls, l, mid);
    build(rs, mid + 1, r);
    pushup(p);
}

void pushdown(int p) {
    if (t[p].tag != 0) {
        t[ls].f += t[p].tag;
        t[ls].g += t[p].tag;
        t[ls].h += t[p].tag;
        t[ls].tag += t[p].tag;

        t[rs].f += t[p].tag;
        t[rs].g += t[p].tag;
        t[rs].h += t[p].tag;
        t[rs].tag += t[p].tag;

        t[p].tag = 0;
    }
}

void upd(int p, int l, int r, int qx, int x) {
    if (l == r) {
        t[p].f = min(t[p].f, x);
        t[p].g = t[p].f + l;
        t[p].h = t[p].f - l;
        return;
    }
    pushdown(p);
    if (qx <= mid) upd(ls, l, mid, qx, x);
    else upd(rs, mid + 1, r, qx, x);
    pushup(p);
}

seg qry(int p, int l, int r, int ql, int qr) {
    if (ql <= l && r <= qr) {
        return t[p];
    }
    pushdown(p);
    seg ans = {0, inf, inf, inf};
    if (ql <= mid) {
        seg tmp = qry(ls, l, mid, ql, qr);
        ans.f = min(ans.f, tmp.f);
        ans.g = min(ans.g, tmp.g);
        ans.h = min(ans.h, tmp.h);
    }
    if (mid < qr) {
        seg tmp = qry(rs, mid + 1, r, ql, qr);
        ans.f = min(ans.f, tmp.f);
        ans.g = min(ans.g, tmp.g);
        ans.h = min(ans.h, tmp.h);
    }
    return ans;
}

int calc(int A, int B) {
    return min(min(abs(A - B), A + n - B), B + n - A);
}

int getMin(int target) {
    seg L = qry(1, 1, n, 1, target);
    seg R = qry(1, 1, n, target, n);
    int ans = inf;
    ans = min(ans, L.h + target);
    ans = min(ans, L.g + n - target);
    ans = min(ans, R.g - target);
    ans = min(ans, R.h + target + n);
    return ans;
}

signed main() {
    IOS;
    cin >> c[0] >> n >> m;
    for (int i = 1, x, y; i <= m; i++) cin >> a[i].x >> a[i].y;
    sort(a + 1, a + m + 1, cmp);

    build(1, 1, n);
    a[0].y = 1;

    for (int i = 1; i <= m; i++) {
        if (i == m || a[i].x != a[i + 1].x) {
            int prev = a[i - 1].y;
            int target = a[i].y;

            int x = getMin(target);

            int add = calc(prev, target);
            t[1].tag += add;
            t[1].f += add;
            t[1].g += add;
            t[1].h += add;

            upd(1, 1, n, prev, x);
        } else {
            int y1 = a[i].y;
            int y2 = a[i + 1].y;
            int prev = a[i - 1].y;

            int v1 = calc(prev, y1) + getMin(y2);
            int v2 = calc(prev, y2) + getMin(y1);
            int val = min(v1, v2);

            t[1].tag += 1000000000000LL;
            t[1].f += 1000000000000LL;
            t[1].g += 1000000000000LL;
            t[1].h += 1000000000000LL;

            upd(1, 1, n, y1, val);

            i++;
        }
    }

    cout << t[1].f << '\n';
    return 0;
}
```
:::

一些要点：
- 在时间相同的时候要把除 $f_{i+1,y_i}$ 的状态以外的所有状态置为极大值。
- 为了方便，在初始化时，我们默认有一次操作 $x_0=0,y_0=n$。
