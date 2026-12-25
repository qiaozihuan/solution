显然这题可以转化为三维偏序。

学生 $i$ 通过查询 $j$ 的条件是：
- $S_i \ge X_j$
- $T_i \ge Y_j$
- $S_i + T_i \ge Z_j$

定义：
- 学生点：$(a_i, b_i, c_i) = (10^9-S_i, 10^9-T_i, 2 \cdot 10^9-(S_i+T_i))$。
- 查询点：$(a_j, b_j, c_j) = (10^9-X_j, 10^9-Y_j, 2 \cdot 10^9-Z_j)$。

条件变为：
$$
a_i \le a_j \quad \text{且} \quad b_i \le b_j \quad \text{且} \quad c_i \le c_j
$$

把查询点和学生点一起做一次三维偏序，查询点单独做一次，容斥一下即可。

由于  $a_c$ 范围比较大，需要离散化。

```cpp
#include <bits/stdc++.h>
using namespace std;

const int MAXN = 200005;
int n, q, c[500005], ans[MAXN];
unsigned int p[MAXN];
#define lowbit(x) (x & -x)

inline void add(int x, int v)
{
    while (x <= 500001)
        c[x] += v, x += lowbit(x);
}

inline int sum(int x)
{
    int res = 0;
    while (x)
        res += c[x], x -= lowbit(x);
    return res;
}

struct node {
    unsigned int a, b, c, sz, res;
    vector<int> asks;

    bool operator<(const node& n2) const
    {
        if (a != n2.a)
            return a < n2.a;
        if (b != n2.b)
            return b < n2.b;
        return c < n2.c;
    }
    bool operator==(const node& n2) const
    {
        return a == n2.a && b == n2.b && c == n2.c;
    }
} input[MAXN], input2[MAXN], a[MAXN], b[MAXN];

void cdq(int l, int r)
{
    if (l == r)
        return;
    int mid = (l + r) >> 1;
    cdq(l, mid);
    cdq(mid + 1, r);
    int x = l, y = mid + 1, cnt = l;
    while (x <= mid && y <= r) {
        if (a[x].b <= a[y].b) {
            add(a[x].c, a[x].sz);
            b[cnt++] = a[x];
            x++;
        } else {
            a[y].res += sum(a[y].c);
            b[cnt++] = a[y];
            y++;
        }
    }
    while (x <= mid) {
        add(a[x].c, a[x].sz);
        b[cnt++] = a[x];
        x++;
    }
    while (y <= r) {
        a[y].res += sum(a[y].c);
        b[cnt++] = a[y];
        y++;
    }
    for (int i = l; i <= mid; i++)
        add(a[i].c, -a[i].sz);
    for (int i = l; i <= r; i++)
        a[i] = b[i];
}

int main()
{
    cin >> n >> q;
    for (int i = 1; i <= n; i++) {
        cin >> input[i].a >> input[i].b, input[i].c = input[i].a + input[i].b;
        input[i].a = 1e9 - input[i].a, input[i].b = 1e9 - input[i].b, input[i].c = 2e9 - input[i].c;
        p[i] = input[i].c;
        input[i].res = 0;
    }

    for (int i = 1; i <= q; i++){
        cin >> input2[i].a >> input2[i].b >> input2[i].c;
        input2[i].a = 1e9 - input2[i].a, input2[i].b = 1e9 - input2[i].b, input2[i].c = 2e9 - input2[i].c;
        input2[i].res = 0;
        input2[i].asks.push_back(i);
        input[i + n] = input2[i];
        p[i + n] = input2[i].c;
    }

    sort(p + 1, p + n + q + 1);
    int len = unique(p + 1, p + n + q + 1) - (p + 1);

    for (int i = 1; i <= n + q; i++)
        input[i].c = lower_bound(p + 1, p + len + 1, input[i].c) - p;
    for (int i = 1; i <= q; i++)
        input2[i].c = lower_bound(p + 1, p + len + 1, input2[i].c) - p;

    sort(input + 1, input + n + q + 1);

    int cnt = 0;
    for (int i = 1; i <= n + q; i++)
        if (i > 1 && input[i] == a[cnt])
            a[cnt].sz++, a[cnt].asks.insert(a[cnt].asks.end(), input[i].asks.begin(), input[i].asks.end());
        else
            a[++cnt] = input[i], a[cnt].sz = 1;

    cdq(1, cnt);
    for (int i = 1; i <= cnt; i++)
        for (int x: a[i].asks)
            ans[x] = a[i].res + a[i].sz - 1;

    sort(input2 + 1, input2 + q + 1);
    cnt = 0;
    for (int i = 1; i <= q; i++)
        if (i > 1 && input2[i] == a[cnt])
            a[cnt].sz++, a[cnt].asks.insert(a[cnt].asks.end(), input2[i].asks.begin(), input2[i].asks.end());
        else
            a[++cnt] = input2[i], a[cnt].sz = 1;

    cdq(1, cnt);
    for (int i = 1; i <= cnt; i++)
        for (int x: a[i].asks)
            ans[x] -= a[i].res + a[i].sz - 1;

    for (int i = 1; i <= q; i++)
        cout << ans[i] << endl;
    return 0;
}
```
