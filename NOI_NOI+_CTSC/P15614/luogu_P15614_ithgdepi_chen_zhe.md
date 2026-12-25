**这是官方题解的 AI 中文翻译。**

设 $f(i)$ 为如果我们从城市 $i$ 出发到达城市 $N$ 所能获得的最大总快乐值。以下递推关系定义了 $f(i)$。

$$
f(i)= H_i+ \max_{i<j\le i+T_i}\{ f(j)- \lfloor\frac{j - i}{K} \rfloor \times D\}
$$

直接如上计算 $f(i)$ 需要 $O(N)$ 的时间复杂度，导致整体解决方案为 $O(N^2)$；速度不够快，无法通过。我们需要加速计算。

注意到在计算 $\lfloor (j - i) / K \rfloor$ 时，$i$ 和 $j$ 分量可以单独拆分，这为加速 $f(i)$ 的计算提供了可能性。然而，我们首先需要考虑两种情况。

(a) 如果 $j < i \pmod K$，则 $\lfloor (j - i) / K \rfloor = \lfloor j/K \rfloor - \lfloor i/K \rfloor - 1$。

(b) 如果 $j \ge i \pmod K$，则 $\lfloor (j - i) / K \rfloor = \lfloor j/K \rfloor - \lfloor i/K \rfloor$。

在这里，我们将讨论一种处理这些情况的可能方法。具体来说，我们可以使用二维坐标来存储数据，并使用一种数据结构来处理二维数据中的查询。

每个坐标 $(j, j \bmod K)$ 存储值 $f(j) - \lfloor j/K \rfloor \cdot D$。注意只使用了这些坐标。为了计算 $f(i)$，我们需要考虑所有满足 $i < j \le i + T_i$ 的坐标 $(j, j \bmod K)$。虽然数据仅存在于“对角线”上，但如果我们简单地执行矩形查询并将不存在的元素视为存储 $-\infty$，将会容易得多。因此，为了计算 $f(i)$，我们只需要找到这两个矩形中的最大值。

- $(i+ 1, 0)$ 到 $(i+ T_i,(i \bmod K)- 1)$ 之间的最大值，并加上 $\lfloor i/K \rfloor \cdot D+ D \to$ 情况 (a)。
- $(i+ 1, i \bmod K)$ 到 $(i+ T_i, K - 1)$ 之间的最大值，并加上 $\lfloor i/K \rfloor \cdot D \to$ 情况 (b)。

使用合适的数据结构（例如，二维线段树），$f(i)$ 的计算可以在 $O(\log^2 N)$ 内完成。

因此，该解决方案的总时间复杂度为 $O(N \log^2 N)$。

```cpp
#include <algorithm>
#include <cmath>
#include <iostream>
#include <vector>
using namespace std;

typedef long long ll;

const int N       = 2e5;
const ll MIN_INT = -1e18;

struct node {
    ll val;
    node *left, *right;
};

node *ST[4 * N + 5];

int _k, _d;
int bn;
ll offset;
int happiness[N + 5];
int t[N + 5];

node *make_node() {
    node *cur = new node();
    cur->left = cur->right = nullptr;
    cur->val               = MIN_INT;
    return cur;
}

node *build2D(node *cur, int l, int r) {
    cur = make_node();
    if (l == r) return cur;
    int mid    = (l + r) / 2;
    cur->left  = build2D(cur->left, l, mid);
    cur->right = build2D(cur->right, mid + 1, r);
    return cur;
}

void build(int idx, int l, int r) {
    ST[idx] = build2D(ST[idx], 0, _k - 1);
    if (l == r) return;
    int mid = (l + r) / 2;
    build(2 * idx, l, mid);
    build(2 * idx + 1, mid + 1, r);
}

void setValue2D(node *cur, int l, int r, int tar, ll val) {
    if (l == r) {
        cur->val = max(cur->val, val);
        return;
    }
    int mid = (l + r) / 2;
    if (tar <= mid)
        setValue2D(cur->left, l, mid, tar, val);
    else
        setValue2D(cur->right, mid + 1, r, tar, val);
    cur->val = max(cur->left->val, cur->right->val);
    return;
}

void setValue(int idx, int l, int r, int tar_x, int tar_y, int val) {
    setValue2D(ST[idx], 0, _k - 1, tar_y, val);
    if (l == r) return;
    int mid = (l + r) / 2;
    if (tar_x <= mid)
        setValue(2 * idx, l, mid, tar_x, tar_y, val);
    else
        setValue(2 * idx + 1, mid + 1, r, tar_x, tar_y, val);
}

ll query2D(node *cur, int l, int r, int xl, int xr) {
    if (r < xl || xr < l) return MIN_INT;
    if (xl <= l && r <= xr) return cur->val;
    int mid = (l + r) / 2;
    return max(query2D(cur->left, l, mid, xl, xr), query2D(cur->right, mid + 1, r, xl, xr));
}

ll query(int idx, int l, int r, int xl, int xr, int yl, int yr) {
    if (r < xl || xr < l || xl > xr || yl > yr) return MIN_INT;
    if (xl <= l && r <= xr) return query2D(ST[idx], 0, _k - 1, yl, yr);
    int mid = (l + r) / 2;
    return max(query(2 * idx, l, mid, xl, xr, yl, yr),
               query(2 * idx + 1, mid + 1, r, xl, xr, yl, yr));
}

ll querySquare(int l, int t) {
    ll res = MIN_INT;
    int r  = l + t;

    int pl = (l + _k) / _k * _k;
    pl--;
    if (pl > r) pl = r;
    // query first column
    res = query(1, 0, bn, l / _k, pl / _k, l % _k, pl % _k) - offset;

    if (pl != r) {
        int pr = r / _k * _k;
        // query last column
        if(r % _k >= l % _k) {
            ll rl = query(1, 0, bn, pr / _k, r / _k, 0, l % _k - 1) - offset + _d;
            ll rr = query(1, 0, bn, pr / _k, r / _k, l % _k, r % _k) - offset;
            res   = max(res, max(rl, rr));
        } else {
            ll rl = query(1, 0, bn, pr / _k, r / _k, 0, r % _k) - offset + _d;
            res = max(res, rl);
        }
        pr--;
        pl++;
        if (pl <= pr) {
            // query rectangle
            ll rl = query(1, 0, bn, pl / _k, pr / _k, 0, l % _k - 1) - offset + _d;
            ll rr = query(1, 0, bn, pl / _k, pr / _k, l % _k, _k - 1) - offset;
            res   = max(res, max(rl, rr));
        }
    }
    return res;
}

int main() {
    ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);

    int n, k, d;
    cin >> n >> k >> d;
    _k = k;
    _d = d;
    for (int i = 0; i < n; i++) cin >> happiness[i];
    for (int i = 0; i < n - 1; i++) cin >> t[i];

    int new_n = n;
    while (new_n % k != 0) new_n++;

    bn = new_n / k - 1;

    build(1, 0, bn);

    offset = 0;
    setValue(1, 0, bn, (n - 1) / k, (n - 1) % k, happiness[n - 1] + offset);
    if ((n - 1) % k == 0) offset += d;

    ll res;
    for (int i = n - 2; i >= 0; i--) {
        res = querySquare(i, t[i]) + happiness[i];
        setValue(1, 0, bn, i / k, i % k, res + offset);
        if (i % k == 0) offset += d;
    }
    cout << res << endl;
}
```
