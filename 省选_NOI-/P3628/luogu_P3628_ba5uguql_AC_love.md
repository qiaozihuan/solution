题解很多，然而都是比较千篇一律的斜率优化。不过这道题其实也是个决策单调性优化的板子题，可以用 cdq 分治来做。

我们设 $f(i)$ 表示前 $i$ 个士兵的最大收益。

不难得到转移：

$$f(i) = \max_{j = 0}^{i - 1}\{f(j) + w(j + 1, i)\}$$

其中：

$$w(i, j) = F(\sum_{k = i} ^ {j}x_k)$$

其中：

$$F(x) = ax^2 + bx + c$$

因为我们要做的是取 $\max$ 而不是取 $\min$，因此我们需要证明 $w(i, j)$ 是否满足反过来的四边形不等式。

令 $A \le B \le C \le D$：

$$w(A, C) + w(B, D) = a(s_C - s_{A - 1}) ^ 2 + b(s_C - s_{A - 1}) + c + a(s_D - s_{B - 1}) ^ 2 + b(s_D - s_{B - 1}) + c$$

$$w(A, D) + w(B, C) = a(s_D - s_{A - 1}) ^ 2 + b(s_D - s_{A - 1}) + c + a(s_C - s_{B - 1}) ^ 2 + b(s_C - s_{B - 1}) + c$$

发现 $b$ 和 $c$ 都可以消掉，那么我们只保留带 $a$ 的项即可。

式子展开得到：

$$w(A, C) + w(B, D) = a(s_C^2 - 2s_Cs_{A - 1} + s_{A - 1} ^ 2) + a(s_D^2 - 2s_Ds_{B - 1} + s_{B - 1}^2) + ?$$

$$w(A, D) + w(B, C) = a(s_D^2 - 2s_Ds_{A - 1} + s_{A - 1} ^ 2) + a(s_C^2 - 2s_Cs_{B - 1} + s_{B - 1}^2) + ?$$

相减。

$$w(A, C) + w(B, D) - w(A, D) - w(B, C) = 2a(s_Ds_{A - 1} + s_Cs_{B - 1} - s_Cs_{A - 1} - s_Ds_{B - 1})$$

不难发现：$0 < s_{A - 1} \le s_{B - 1} < s_C \le s_D$，我们分别令其为 $s_1, s_2, s_3, s_4$。

对于等式右面，我们变形为：

$$2a(s_1s_4 + s_2s_3 - s_1s_3 - s_2s_4)$$

因式分解：

$$2a(s_1 - s_2)(s_4 - s_3)$$

三个数相乘，其中一个数大于等于 $0$，一个数小于等于 $0$，一个数严格小于 $0$，因此乘积大于等于 $0$。

但是 $a < 0$，因此：

$$w(A, C) + w(B, D) - w(A, D) - w(B, C) \ge 0$$

也就是：

$$w(A, C) + w(B, D) \ge w(A, D) + w(B, C)$$

我们发现这玩意是满足反方向的四边形不等式的，而题目刚好要求取 $\max$，因此可以直接决策单调性优化 DP。

决策单调性优化 DP 常见的方法有：单调栈和分治。此题是同一维度内从左向右转移，无法使用一般的分治法通过，不过可以使用 cdq 分治处理。

代码实现：

```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;

const int N = 1e6 + 100;
int n;
int a, b, c;
int x[N];
int f[N];

int F(int x) { return a * x * x + b * x + c; }
int w(int i, int j) { return F(x[j] - x[i - 1]); }
int calc(int i, int j) { return f[i] + w(i + 1, j); }

void solve(int l, int r, int L, int R)
{
    if(l > r)
        return;
    int mid = (l + r) / 2;
    int maxn = -1e18;
    int w = 0;
    for(int i = L; i <= R && i < mid; i = i + 1)
    {
        if(calc(i, mid) > maxn)
            w = i, maxn = calc(i, mid);
    }
    f[mid] = max(f[mid], maxn);
    solve(l, mid - 1, L, w);
    solve(mid + 1, r, w, R);
}

void cdq(int l, int r)
{
    if(l == r)
        return;
    int mid = (l + r) / 2;
    cdq(l, mid);
    solve(mid + 1, r, l, mid);
    cdq(mid + 1, r);
}

signed main()
{
    cin >> n;
    cin >> a >> b >> c;
    for(int i = 1; i <= n; i = i + 1)
    {
        cin >> x[i];
        x[i] += x[i - 1];
    }
    memset(f, -0x3f, sizeof(f));
    f[0] = 0;
    cdq(0, n);
    cout << f[n] << "\n";
    return 0;
}
```
