### 思路

原式中有大量乘法，不方便直接建立方程。由于所有价格、通货膨胀率和商品乘数都严格大于零，可以对所有量取自然对数，把乘法变成加法。

对于商品 $i$，定义：

- $A_i=\ln\operatorname{price}(i,1)$，即第一年的对数价格；
- $M_i=\ln\operatorname{modifier}(i)$，即该商品固定乘数的对数；
- $S_t=\sum_{j=1}^{t-1}\ln\operatorname{inflation}(j)$，即从第一年到第 $t$ 年的累计通胀对数，其中 $S_1=0$。

连续应用原递推式，可以得到商品 $i$ 在第 $t$ 年的对数价格：

$$
P_{i,t}=A_i+(t-1)M_i+S_t.
$$

因此，不需要把每一个未知价格都设成变量。真正需要的变量只有：

- $c$ 个 $A_i$；
- $c$ 个 $M_i$；
- $y-1$ 个 $S_2,S_3,\ldots,S_y$。

变量总数为

$$
V=2c+y-1\le 209.
$$

每个已知数据都能转化为一个线性方程。若商品 $i$ 在第 $t$ 年的价格 $p$ 已知，就加入

$$
A_i+(t-1)M_i+S_t=\ln p.
$$

其中 $t=1$ 时 $S_1=0$，不用加入对应变量。若第 $t$ 年到第 $t+1$ 年的通货膨胀率 $r_t$ 已知，就加入

$$
S_{t+1}-S_t=\ln r_t.
$$

同样地，$S_1=0$ 不需要设置变量。这样，题目给出的所有信息都被转化成了一个线性方程组。

这个转化没有丢失信息。一方面，原题中的任意合法价格、通货膨胀率和商品乘数，取对数后都满足上述线性方程。另一方面，如果找到了这个线性方程组的一组解，可以令商品乘数为 $e^{M_i}$，通货膨胀率为 $e^{S_{t+1}-S_t}$，价格为 $e^{A_i+(t-1)M_i+S_t}$，它们均为正数，并且满足原递推式。因此，原问题与这个线性方程组等价。

对方程组进行 Gauss-Jordan 消元，将每个主元变量表示成常数和自由变量的线性组合。消元后，一个主元行可以写成

$$
X_p+\sum_j c_jF_j=b,
$$

其中 $X_p$ 是主元变量，$F_j$ 是自由变量。也就是

$$
X_p=b-\sum_j c_jF_j.
$$

询问商品 $i$ 在第 $t$ 年的价格时，先考虑其对数

$$
Q=A_i+(t-1)M_i+S_t.
$$

把 $Q$ 看成所有变量的一个线性表达式，并用消元得到的主元行依次替换其中的主元变量。全部替换后，表达式会变成

$$
Q=C+\sum_j d_jF_j.
$$

此时有两种情况：

- 如果所有 $d_j$ 都为零，那么 $Q=C$，与自由变量如何取值无关，所以对数价格唯一，答案为 $e^C$；
- 如果至少有一个 $d_j\ne 0$，改变对应的自由变量就会改变 $Q$，所以价格不能唯一确定，应输出 $-1.0$。

由于指数函数是单射，对数价格唯一当且仅当原价格唯一。所有原变量都通过指数还原为正数，所以自由变量的小幅变化仍然对应合法的正数，不会因为取对数而产生额外限制。

实现查询替换时，维护一个系数向量 `v` 和已经确定的常数 `ans`。如果主元变量 $X_p$ 当前的系数为 $k$，就用对应主元行消去它：将 $kb$ 加入 `ans`，并从 `v` 中减去主元行系数的 $k$ 倍。最后检查所有自由变量的系数是否为零即可。

输入中的实数可能有小数误差，因此代码使用 `long double` 和误差值进行高斯消元。误差只影响方程右侧的对数数值；线性关系的系数均为很小的整数。题目的输出误差限制为 $10^{-4}$，足以覆盖输入数据本身的舍入误差。

### 复杂度分析

设已知信息形成的方程数为 $E$，则

$$
E\le yc+y-1,
\qquad
V=2c+y-1.
$$

Gauss-Jordan 消元的时间复杂度为 $O(EV^2)$。每个询问需要用主元行消去一个长度为 $V$ 的表达式，时间复杂度为 $O(V^2)$。

因此总时间复杂度为

$$
O\bigl((E+q)V^2\bigr),
$$

空间复杂度为 $O(EV)$。

在本题限制下，$V\le 209$，$E,q\le 1000$，可以轻松通过。

### 参考代码

```cpp
#include <bits/stdc++.h>
using namespace std;
using ld = long double;

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int y, c, q;
    cin >> y >> c >> q;

    int vars = 2 * c + y - 1;
    vector<vector<ld>> a;

    // S_t 表示前 t 次通胀率对数之和，S_0=0 不设变量。
    // 代码中的年份从 0 开始，因此 sid(t) 对应题解中的 S_{t+1}。
    auto sid = [&](int t) {
        return 2 * c + t - 1;
    };

    for (int t = 0; t + 1 < y; ++t) {
        ld r;
        cin >> r;
        if (r < 0) continue;

        vector<ld> row(vars + 1);
        row[sid(t + 1)] = 1;
        if (t) row[sid(t)] = -1;
        row[vars] = logl(r);
        a.push_back(move(row));
    }

    for (int t = 0; t < y; ++t) {
        for (int i = 0; i < c; ++i) {
            ld p;
            cin >> p;
            if (p < 0) continue;

            vector<ld> row(vars + 1);
            row[i] = 1;       // A_i
            row[c + i] = t;   // t*M_i
            if (t) row[sid(t)] = 1;
            row[vars] = logl(p);
            a.push_back(move(row));
        }
    }

    const ld EPS = 1e-12L;
    int m = a.size(), rank = 0;
    vector<int> pos(vars, -1);

    // Gauss-Jordan 消元，pos[col] 记录该主元所在行。
    for (int col = 0; col < vars && rank < m; ++col) {
        int p = rank;
        for (int i = rank + 1; i < m; ++i) {
            if (fabsl(a[i][col]) > fabsl(a[p][col]))
                p = i;
        }
        if (fabsl(a[p][col]) < EPS) continue;

        swap(a[p], a[rank]);
        ld d = a[rank][col];
        for (int j = col; j <= vars; ++j)
            a[rank][j] /= d;

        for (int i = 0; i < m; ++i) {
            if (i == rank || fabsl(a[i][col]) < EPS)
                continue;

            ld k = a[i][col];
            for (int j = col; j <= vars; ++j)
                a[i][j] -= k * a[rank][j];
        }

        pos[col] = rank++;
    }

    cout << fixed << setprecision(10);

    while (q--) {
        int id, t;
        cin >> id >> t;
        --id;
        --t;

        // 查询的对数价格 A_i+t*M_i+S_t。
        vector<ld> v(vars);
        v[id] = 1;
        v[c + id] = t;
        if (t) v[sid(t)] = 1;

        ld ans = 0;

        // 用主元行消去查询表达式中的所有主元变量。
        for (int col = 0; col < vars; ++col) {
            if (pos[col] < 0 || fabsl(v[col]) < EPS)
                continue;

            int r = pos[col];
            ld k = v[col];
            ans += k * a[r][vars];

            for (int j = col; j < vars; ++j)
                v[j] -= k * a[r][j];
        }

        bool unique = true;
        for (int col = 0; col < vars; ++col) {
            if (pos[col] < 0 && fabsl(v[col]) > EPS)
                unique = false;
        }

        if (unique)
            cout << expl(ans) << '\n';
        else
            cout << -1.0 << '\n';
    }

    return 0;
}
```
