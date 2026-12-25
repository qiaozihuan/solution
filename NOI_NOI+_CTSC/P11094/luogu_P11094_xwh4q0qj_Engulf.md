### Transform the problem

Simulating the process of cutting trees for every query $[l, r]$ is too complex. Instead, we transform the problem.

Let's find some independent properties for each tree $i$, which allow us to determine whether tree $i$ contributes to a query $[l, r]$ based on certain conditions.

Consider $[L_i, R_i]$ for each tree $i$, where:

- $L_i$ denotes the maximum $l$ that allows tree $i$ to fall left. If tree $i$ cannot fall left, set $L_i = 0$.
- $R_i$ denotes the minimum $r$ that allows tree $i$ to fall right. If tree $i$ cannot fall right, set $R_i = n + 1$.

Note that $L_i \le i \le R_i$ always holds.

Tree $i$ contributes to query $[l, r]$ if and only if:
$$
l \le L_i \le i \le r
\quad\text{or}\quad
l \le i \le R_i \le r.
$$

---

### Calculate $L$ and $R$

To make tree $i$ fall left, all trees $j$ such that $x_i - h_i < x_j$ must be cut.

Consider a brute-force approach to compute $L_i$ for $i = 1$ to $n$ by simulating the process of cutting trees from $i$ to the left.  
Assume we are currently considering tree $j$ (initially $j = i - 1$):

- If $x_j + h_j \le x_i$, we can make tree $j$ fall right (trees in $(j, i - 1]$ have already been cut). This is optimal, since it will not affect trees further to the left. Then set $j \leftarrow j - 1$.
- Otherwise, if $x_j + h_j > x_i$, tree $j$ has to fall left. In this case, all trees in $[L_j, j - 1]$ have to be cut, and $L_j$ has already been computed. So set $j \leftarrow L_j - 1$.
- If $x_i - h_i \ge x_j$, the process stops, and $L_i = j + 1$.

Let $k$ be the first $j$ such that $x_j > x_i - h_i$.

This process runs in $O(n^2)$ time, which needs to be optimized.

Let's analyze what truly affects the result.

The process stops when $j < k$, so $L_i$ is at most $k$.

Note that if $x_j + h_j \le x_i$, the loop will continue decrementing $j$ down to $k - 1$, and thus $L_i = k$. 
Observe that only the transition $j \leftarrow L_j - 1$ can cause $L_i$ to be less than $k$. Moreover, once this update results in $j < k$, the process immediately stops.

Therefore:
$$
L_i = \min\left(k, \min\limits_{j \in [k, i)\wedge x_j + h_j > x_i} L_j\right).
$$

We maintain $L$ with a segment tree. You can see more details in the code below.

Calculating $R$ is quite similar to $L$.

$$
R_i = \max\left(k, \max\limits_{j \in (i, k]\wedge x_j - h_j < x_i} R_j\right).
$$

where $k$ is the last $j$ such that $x_j < x_i + h_i$.

---

### Calculate the answer

Recall that tree $i$ contributes to a query $[l, r]$ if and only if:
$$
l \le L_i \le i \le r
\quad\text{or}\quad
l \le i \le R_i \le r.
$$

Assume the answer to query $[l, r]$ is $A$:

$$
A = a + b - c,
$$

where:

- $a$ is the number of $i$ satisfying $i \le r$ and $L_i \ge l$.
- $b$ is the number of $i$ satisfying $i \ge l$ and $R_i \le r$.
- $c$ is the number of $i$ satisfying $L_i \ge l$ and $R_i \le r$.

This follows directly from the Inclusion-Exclusion Principle.

Computing $a$, $b$, and $c$ reduces to a 2D partial order counting problem.  
Consider a 2D Cartesian coordinate system and the points $(i, L_i)$, $(i, R_i)$, and $(L_i, R_i)$.

We process the problem offline by sorting both the points and the queries, and then apply a Binary Indexed Tree (Fenwick Tree) to efficiently answer the queries.

Overall complexity: $\Theta(n \log n)$.

---

:::success[Implementation]
```cpp line-numbers
#include <bits/stdc++.h>

using namespace std;

using ll = long long;
using pii = pair<int, int>;

#ifdef ONLINE_JUDGE
#define debug(...) 0
#else
#define debug(...) fprintf(stderr, __VA_ARGS__), fflush(stderr)
#endif

const int N = 5e5 + 5;

int n, m;
int a[N], h[N];

struct Query {
    int l, r, id, typ;
    Query() {}
    Query(int l, int r, int id, int typ) : l(l), r(r), id(id), typ(typ) {}
};
vector<Query> q;
int ans[N];

int lef[N], rig[N];

int lk[N], rk[N];
vector<int> del[N], der[N];

int mn[N << 2], mx[N << 2];

void build(int p, int l, int r) {
    mn[p] = n + 1;
    if (l == r) return;
    int mid = l + r >> 1;
    build(p << 1, l, mid);
    build(p << 1 | 1, mid + 1, r);
}

void modify(int p, int l, int r, int x, int v) {
    if (l == r) {mn[p] = v; return;}
    int mid = l + r >> 1;
    x <= mid ? modify(p << 1, l, mid, x, v) : modify(p << 1 | 1, mid + 1, r, x, v);
    mn[p] = min(mn[p << 1], mn[p << 1 | 1]);
}
void modify2(int p, int l, int r, int x, int v) {
    if (l == r) {mx[p] = v; return;}
    int mid = l + r >> 1;
    x <= mid ? modify2(p << 1, l, mid, x, v) : modify2(p << 1 | 1, mid + 1, r, x, v);
    mx[p] = max(mx[p << 1], mx[p << 1 | 1]);
}

int query(int p, int l, int r, int L, int R) {
    if (r < L || l > R) return n + 1;
    if (L <= l && r <= R) return mn[p];
    int mid = l + r >> 1;
    return min(query(p << 1, l, mid, L, R), query(p << 1 | 1, mid + 1, r, L, R));
}
int query2(int p, int l, int r, int L, int R) {
    if (r < L || l > R) return 0;
    if (L <= l && r <= R) return mx[p];
    int mid = l + r >> 1;
    return max(query2(p << 1, l, mid, L, R), query2(p << 1 | 1, mid + 1, r, L, R));
}

int bit[N];
void clear() {for (int i = 1; i <= n; i++) bit[i] = 0;}
void add(int i, int v) {if (!i || i > n) return; for (; i <= n; i += i & -i) bit[i] += v;}
int query(int i) {int res = 0; for (; i; i -= i & -i) res += bit[i]; return res;}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    cin >> n >> m;
    for (int i = 1; i <= n; i++)
        cin >> a[i] >> h[i];

    for (int i = 1; i <= n; i++) {
        lk[i] = upper_bound(a + 1, a + 1 + n, a[i] - h[i]) - a;
        rk[i] = lower_bound(a + 1, a + 1 + n, a[i] + h[i]) - a - 1;
        del[rk[i]].emplace_back(i), der[lk[i]].emplace_back(i);
    }

    build(1, 1, n);

    for (int i = 1; i <= n; i++) {
        if (a[i] - h[i] >= a[1]) {
            if (i == lk[i]) lef[i] = i;
            else lef[i] = min(lk[i], query(1, 1, n, lk[i], i - 1));
        }
        modify(1, 1, n, i, lef[i]);
        for (auto j: del[i])
            modify(1, 1, n, j, n + 1);
    }

    for (int i = 1; i <= n; i++) rig[i] = n + 1;
    for (int i = n; i; i--) {
        if (a[i] + h[i] <= a[n]) {
            if (i == rk[i]) rig[i] = i;
            else rig[i] = max(rk[i], query2(1, 1, n, i + 1, rk[i]));
        }
        modify2(1, 1, n, i, rig[i]);
        for (auto j: der[i])
            modify2(1, 1, n, j, 0);
    }

    for (int i = 1, l, r; i <= m; i++) {
        cin >> l >> r;
        q.emplace_back(l, r, i, 1);
    }

    sort(q.begin(), q.end(), [](const Query &x, const Query &y) {return x.r < y.r;});
    int cur = 1;
    for (auto [l, r, id, typ]: q) {
        while (cur <= r && cur <= n) {
            add(lef[cur], 1);
            cur++;
        }
        ans[id] += query(n) - query(l - 1);
    }

    sort(q.begin(), q.end(), [](const Query &x, const Query &y) {return x.l > y.l;});
    clear();
    cur = n;
    for (auto [l, r, id, typ]: q) {
        while (cur >= l && cur >= 1) {
            add(rig[cur], 1);
            cur--;
        }
        ans[id] += query(r);
    }

    for (int i = 1; i <= n; i++)
        q.emplace_back(lef[i], rig[i], i, 0);

    sort(q.begin(), q.end(), [](const Query &x, const Query &y) {return x.r != y.r ? x.r < y.r : x.typ < y.typ;});
    clear();
    for (auto [l, r, id, typ]: q) {
        if (typ) ans[id] -= query(n) - query(l - 1);
        else add(l, 1);
    }

    for (int i = 1; i <= m; i++)
        cout << ans[i] << "\n";

    return 0;
}
```
:::
