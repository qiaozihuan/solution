~~感觉题解区反射容斥讲得都不是很清楚啊，我来发一篇。~~

考虑这道题的简化版，即序列 $a_0,a_1,\dots,a_n$ 满足 $a_0 \ne -1,a_n \ne -1,\forall i \in [1,n-1],a_i = -1$ 的序列题目，题面中限制等价于 $\forall i \in [0,n-1],a_i + 1 \ge a_{i + 1}$。设差分序列 $b_i = a_i - a_{i-1} \le 1$，那么等价于：

$$
a_0 + \sum_{i=1}^n b_i = a_n
$$

设 $c_i = 1 - b_i$，如此则满足 $c_i \ge 0$ 方便处理，再设 $s_i = \sum_{j=1}^i c_i$ 化为前缀和形式作为反射容斥的纵坐标，上式等价于：

$$
a_0 + \sum_{i=1}^n (1 - c_i) = a_n\\
a_0 + n - s_n = a_n\\
s_n = a_0 - a_n + n
$$

我们考虑推一下 $s_i$ 有何限制条件，有：
$$
a_i = a_0 + \sum_{j=1}^i b_j \ge 1\\
a_0 + i - s_{i-1} \ge 1\\
s_i \le a_0 + i - 1
$$

可视为在网格图中从 $(0,0)$ 开始游走，每次操作为先向右走一格再向上走 $c_i$ 格，最后走到 $(n,s_n)$ 的位置，不能碰到斜线 $y = x + a_0$。

:::info[经典反射容斥回顾]
反射容斥的基本模型是：你在一个网格图里走路，从 $(0,0)$ 走到 $(x,y)$，每次只能向上或向右走一步，有若干条直线不能触碰，问你有几种方案数。这里我们只考虑有一条直线 $y = x + b$ 的情况。

如果我们不考虑限制条件，答案就是 $\binom{x+y}{x}$。

考虑限制条件，想想看怎么把不合法的（也就是碰到直线 $y = x + b$ 的情况）容斥掉。

我们构造这样一种映射：

![](https://cdn.luogu.com.cn/upload/image_hosting/xjgmn02h.png)

看上面的图，橙色路线是不合法的，我们找到它与红色的线 $y = x + b$（图中 $b = 2$）第一个交点，然后把后面的路径全部沿 $y = x + b$ 对称过去，这样就转化为了从 $(0,0)$ 到 $(x,y)$ 关于 $y = x + b$ 的对称点 $(x',y')$ 的路径。容易证明这样的构造是一个双射。

因此，答案即为 $\binom{x+y}{x} - \binom{x'+y'}{x'}$

由解析几何知识，可以知道 $x' = y - b,y' = x + b$。

卡特兰数的容斥求法就是这样得到的。
:::

设原终点 $(x,y) = (n,s_n) = (n,a_0-a_n+n)$，反射后终点 $(x',y') = (-a_n + n,n + a_0)$。

这里与经典反射容斥不同的是，你第一步一定要向右走。因此以走到 $(x,y)$ 为例，相当于将 $y$ 个相同的球放进 $x$ 个不同的盒子里，允许空盒。运用隔板法，方案数应为 $\binom{x+y-1}{x-1} - \binom{x'+y'-1}{x'-1}=\binom{a_0-a_n+2n-1}{n-1} - \binom{a_0-a_n+2n-1}{n-a_n-1}$。



对于原问题而言，分段考虑即可。注意特判最后一个数没填的情况，直接枚举这个数即可。注意特判相邻两个数都填了的情况。

时间复杂度 $O(n)$。

:::success[CODE]
```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
const int maxn = 3e+6 + 6, mod = 1e+9 + 7, N = 3e+6;
int n;
int fac[maxn], inv[maxn], a[maxn];
inline int qpow(int x, int y) {
    int res = 1;
    while (y) {
        if (y & 1) res = res * x % mod;
        x = x * x % mod;
        y >>= 1;
    }
    return res;
}
inline int C(int n, int m) {
    if (n < m || m < 0) return 0;
    return fac[n] * inv[n - m] % mod * inv[m] % mod;
}
inline int calc(int x, int y, int d) {
    return (C(x - y + 2 * d - 1, d - 1) - C(x - y + 2 * d - 1, d - 1 - y) + mod) % mod;
}
signed main() {
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    cin >> n;
    fac[0] = 1;
    for (int i = 1; i <= N; i++) fac[i] = fac[i - 1] * i % mod;
    inv[N] = qpow(fac[N], mod - 2);
    for (int i = N; i; i--) inv[i - 1] = inv[i] * i % mod;
    for (int i = 1; i <= n; i++) cin >> a[i];
    if (a[1] == -1) a[1] = 0;
    else if (a[1]) {
        cout << 0;
        return 0;
    }
    int lst = 1, ans = 1;
    for (int i = 2; i <= n; i++) {
        if (a[i] != -1) {
            if (lst + 1 == i && a[i] > a[lst] + 1) {
                cout << 0;
                return 0;
            }
            ans = ans * calc(a[lst], a[i], i - lst) % mod;
            lst = i;
        }
    }
    if (lst != n) {
        int res = 0;
        for (int i = 0; i <= n; i++) {
            res = (res + calc(a[lst], i, n - lst)) % mod;
        }
        ans = ans * res % mod;
    }
    cout << ans;
    return 0;
}
```

:::

欢迎找错，欢迎 hack。
