**前置芝士：斜率优化**

先考虑朴素 dp。设 $f_i$ 为将从工厂 $1$ 至工厂 $i$ 的所有物品运至仓库的最小代价，不难得出朴素状态转移方程：
$$
f_i = \min_{0 \le j < i}(f_j + \sum_{k = j + 1} ^i(x_i - x_k) \times p_k) + c_i
$$
考虑将上述式子拆开：
$$
f_i = \min_{0 \le j < i}(f_j + \sum_{k = j + 1} ^ix_i \times p_k - x_k \times p_k) + c_i
$$
$$
f_i = \min_{0 \le j < i}(f_j + x_i \times \sum_{k = j + 1} ^i p_k - \sum_{k = j + 1} ^i x_k \times p_k) + c_i
$$
注意到 $\sum_{k = j + 1} ^i p_k$ 和 $\sum_{k = j + 1} ^i x_k \times p_k$ 是可以前缀和搞一搞的，设 $a_i = \sum_{k = 1} ^i p_k$，$b_i = \sum_{k = 1} ^i x_k \times p_k$，原 dp 式子可化为：
$$
f_i = \min_{0 \le j < i}(f_j + x_i \times (a_i - a_j) - (b_i - b_j)) + c_i
$$
$$
f_i = \min_{0 \le j < i}(f_j + x_i \times a_i - x_i \times a_j - b_i + b_j) + c_i
$$
把式子中的 $\min$ 去掉，移项可得：
$$
f_j + b_j = x_i \times a_j + f_i - x_i \times a_i + b_i - c_i 
$$
令 $f_j + b_j = y$，$x_i = k$，$a_j = x$，$f_i - x_i \times a_i + b_i - c_i = b$，利用斜率优化维护下凸包即可。

时间复杂度 $O(n)$。

记得特判 $p_i = 0$ 的情况。
# CODE
代码的变量命名与上文略有不同。建议自己独立完成。
```cpp
#include<bits/stdc++.h>
#define int long long
#define void inline void
using namespace std;
const int maxn = 1e+6 + 6, inf = 1e18;
int n, head, tail;
int x[maxn], p[maxn], c[maxn], f[maxn], a[maxn], q[maxn];
int dx(int xa, int xb)
{
    return p[xb] - p[xa];
}
int dy(int ya, int yb)
{
    return f[yb] + a[yb] - (f[ya] + a[ya]);
}
signed main()
{
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    cin >> n;
    for (int i = 1; i <= n; i++)
    {
        cin >> x[i] >> p[i] >> c[i];
        a[i] = a[i - 1] + x[i] * p[i];
        p[i] += p[i - 1];
    }
    for (int i = 1; i <= n; i++)
    {
        while (head < tail && dx(q[tail - 1], q[tail]) * dy(q[tail], i - 1) <= dx(q[tail], i - 1) * dy(q[tail - 1], q[tail]))
        {
            tail--;
        }
        q[++tail] = i - 1;
        while (head < tail && dy(q[head], q[head + 1]) <= dx(q[head], q[head + 1]) * x[i])
        {
            head++;
        }
        int j = q[head];
        f[i] = f[j] + c[i] + a[j] - a[i] + x[i] * (p[i] - p[j]);
        if (p[i] == p[i - 1])
        {
            f[i] = min(f[i - 1], f[i]);
        }
    }
    cout << f[n];
    return 0;
}
```
