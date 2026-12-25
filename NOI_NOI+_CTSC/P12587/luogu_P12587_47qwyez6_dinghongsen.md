### [P12587 「KTSC 2019 R2」外星仙人掌](https://www.luogu.com.cn/problem/P12587)

双倍经验来的。

### 解题思路

经典单侧递归线段树。

设 $h_1,\dots,h_n$ 为高度，对于区间 $[l,r]$，第 $i$ 棵上方的水高为：

$$\min\Bigl(\max\limits_{l\le j\le i}h_j,\ \max\limits_{i\le j\le r}h_j\Bigr)-h_i$$

此区间内总蓄水量就是：

$$\sum_{i=l}^{r} \min\left( \max_{l \leq j \leq i} h_j,\ \max_{i \leq j \leq r} h_j \right) - h_i$$

由很经典的 trick：$\min(a,b)=a+b-\max(a,b)$ 我们可以得到：
$$
\begin{align*}
\sum_{i=l}^{r} \min\left( \max_{l \leq j \leq i} h_j,\ \max_{i \leq j \leq r} h_j \right)
&=\sum_{i=l}^{r} \max_{\substack{l \leq j \leq i}} h_j + \max_{\substack{i \leq j \leq r}} h_j - \max\left( \max_{\substack{l \leq j \leq i}} h_j,\ \max_{\substack{i \leq j \leq r}} h_j \right)
\\
&= \sum_{i=l}^{r} \max_{\substack{l \leq j \leq i}} h_j + \max_{\substack{i \leq j \leq r}} h_j - \max_{\substack{l \leq j \leq r}} h_j
\end{align*}
$$

维护前后缀 $\max$、区间 $\max$、区间和即可。

查询的答案就是前缀 $\max$ 之和加上后缀 $\max$ 之和减去区间和再减去 $(r-l+1)\times\max_{\substack{l \leq i \leq r}} h_i$。


时间复杂度 $O(n\log^2 n)$。

:::success[Code]
```cpp
# include <bits/stdc++.h>
using namespace std;
const int N = 5e5 + 10;
int a[N], n;
long long add[N << 2];
struct node {
    long long mx, ls, rs, s;
} t[N << 2];
void init(std::vector<int> H);
long long query(int S, int E);
long long pushls(int now, long long x, int l, int r) {
    if (t[now].mx <= x) {
        return (r - l + 1) * x;
    }
    if (l == r) {
        return t[now].mx;
    }
    int mid = (l + r) >> 1;
    if (t[now << 1].mx < x) {
        return pushls(now << 1 | 1, x, mid + 1, r) + (mid - l + 1) * x;
    } else if (t[now << 1].mx == x) {
        return (mid - l + 1) * x + t[now].ls - t[now << 1].ls;
    } else {
        return pushls(now << 1, x, l, mid) + t[now].ls - t[now << 1].ls;
    }
}
long long pushrs(int now, long long x, int l, int r) {
    if (t[now].mx <= x) {
        return (r - l + 1) * x;
    }
    if (l == r) {
        return t[now].mx;
    }
    int mid = (l + r) >> 1;
    if (t[now << 1 | 1].mx < x) {
        return pushrs(now << 1, x, l, mid) + (r - mid) * x;
    } else if (t[now << 1 | 1].mx == x) {
        return (r - mid) * x + t[now].rs - t[now << 1 | 1].rs;
    } else {
        return pushrs(now << 1 | 1, x, mid + 1, r) + t[now].rs - t[now << 1 | 1].rs;
    }
}
void pushup(int now, int l, int r) {
    t[now].s = t[now << 1].s + t[now << 1 | 1].s;
    if (t[now << 1].mx > t[now << 1 | 1].mx) {
        t[now].mx = t[now << 1].mx;
    } else if (t[now << 1].mx < t[now << 1 | 1].mx) {
        t[now].mx = t[now << 1 | 1].mx;
    } else {
        t[now].mx = t[now << 1].mx;
    }
    int mid = (l + r) >> 1;
    t[now].ls = t[now << 1].ls + pushls(now << 1 | 1, t[now << 1].mx, mid + 1, r);
    t[now].rs = t[now << 1 | 1].rs + pushrs(now << 1, t[now << 1 | 1].mx, l, mid);
}
void build(int now, int l, int r) {
    if (l == r) {
        t[now].ls = t[now].rs = t[now].mx = t[now].s = a[l];
        return;
    }
    int mid = (l + r) >> 1;
    build(now << 1, l, mid);
    build(now << 1 | 1, mid + 1, r);
    pushup(now, l, r);
}
void update(int now, int l, int r, int x, int y, long long z) {
    if (l >= x && r <= y) {
        t[now].mx += z;
        t[now].ls += (r - l + 1) * z;
        t[now].rs += (r - l + 1) * z;
        t[now].s += (r - l + 1) * z;
        add[now] += z;
        return;
    }
    int mid = (l + r) >> 1;
    if (x <= mid) {
        update(now << 1, l, mid, x, y, z);
    }
    if (y > mid) {
        update(now << 1 | 1, mid + 1, r, x, y, z);
    }
    pushup(now, l, r);
}
struct Node {
    int u, l, r;
};
vector<Node> g;
void Query(int now, int l, int r, int x, int y) {
    if (l >= x && r <= y) {
        g.push_back({now, l, r});
        return;
    }
    int mid = (l + r) >> 1;
    if (x <= mid) {
        Query(now << 1, l, mid, x, y);
    }
    if (y > mid) {
        Query(now << 1 | 1, mid + 1, r, x, y);
    }
}
long long query1(int now, int l, int r, int x, int y) {
    Query(now, l, r, x, y);
    long long ret = 0, mx = -1e18;
    for (Node v : g) {
        int u = v.u;
        ret += pushls(u, mx, v.l, v.r);
        ret -= t[u].s;
        mx = max(mx, t[u].mx);
    }
    long long cnt = mx * (y - x + 1);
    mx = -1e18;
    for (auto it = g.rbegin(); it != g.rend(); it++) {
        Node v = *it;
        int u = v.u;
        ret += pushrs(u, mx, v.l, v.r);
        mx = max(mx, t[u].mx);
    }
    g.clear();
    return ret - cnt;
}

void init(std::vector<int> H) {
    n = H.size();
    for (int i = 0; i < n; i++) {
        a[i + 1] = H[i];
    }
    build(1, 1, n);
    return;
}
long long query(int S, int E) {
    return query1(1, 1, n, S, E);
}
```

:::
