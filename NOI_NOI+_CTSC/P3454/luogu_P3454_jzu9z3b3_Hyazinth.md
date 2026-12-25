## 题意

$T$ 组数据，每组按边界顺序给出一个 $n$ 边形的 $n$ 个顶点坐标，求该多边形的对称轴条数。其中 $1\leq T \leq 10, 3\leq n \leq 10^5, |x_i|, |y_i| \leq 10^8$。

## 分析

首先，我们需要找到一种办法描述这个多边形，才有办法去判断它有多少条对称轴。考虑沿边界走一圈，设第 $i$ 条边为 $\vec{e_i} = \overrightarrow{v_iv_{i + 1}}$，记 $L_i = |\vec{e_i}|^2$， $\theta$ 表示从 $\vec{e}_{i - 1}$ 到 $\vec{e_{i}}$ 的**有向**转角。

  此处 $L_i$ 存边长的平方，可以避开根号的精度问题。用点积和叉积一块表示转角，这样每个分量都还是整数，避免了有关三角函数的运算。这样，序列 $s = (L_i, \cdot_i, \times_i)$ 就共同描述了这个多边形的形状。 

::::info[为什么不能单独用边长平方、点积和叉积中的一个来描述多边形？]{open}
观察点积、叉积的定义：

$$
\begin{aligned}
\vec{a}\cdot\vec{b} = |\vec{a}||\vec{b}|\cos\theta \\
\vec{a}\times\vec{b} = |\vec{a}||\vec{b}|\sin\theta
\end{aligned}
$$

显然长度不能与叉积、点积相互表示，长度是必须的信息；

注意到，题目未规定多边形的凸凹性，$\theta$ 可能在 $(0, 2\pi)$ 范围内，而可能有多个角度对应相同的三角函数值。这时就必须同时保存 $\sin, \cos$ 值，才能唯一确定一个 $\theta$。因此，叉积和点积也都是必须的。

综上，为了描述一个多边形的形状，边长、叉积和点积都是必须的。
::::

考虑把所有边角信息总计 $2n$ 个排成一个环，边 $e_i$ 后面跟着它通向的那个顶点的转角：

$$
L_0, \theta_1, L_1, \theta_2, ..., L_{n - 1}, \theta_0
$$

多边形关于某条直线对称，等价于“反着走一圈”和“正着走一圈”是同一个序列，也就是这个环关于某个位置回文。考虑将 $s$ 复制为 $3$ 份然后跑 manacher，最后取中间那份的连续 $n$ 个位置作为回文中心，答案即为这些位置中回文半径大于等于 $n$ 的位置的数量。注意求点积叉积的时候要做归一化，同时除去它们的**最大公约数的绝对值**，这样防止两个角的点积叉积成比例但是被错判为两个不同的角。（除去绝对值防止改变方向）

## 代码

::::success[AC]{open}
```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;
using pll = pair<ll, ll>;
const int N = 1e5 + 5;
int T, n, idx, pi[N * 6];
pll s[N * 6];
ll x[N * 3], y[N * 3];
ll gcd(ll a, ll b) {
    if (!b)
        return a;
    return gcd(b, a % b);
}
ll getd(int a, int b) {
    ll dx = x[a] - x[b], dy = y[a] - y[b];
    return dx * dx + dy * dy;
}
pll getdc(int a) {
    ll ax = x[a] - x[a - 1], ay = y[a] - y[a - 1],
       bx = x[a + 1] - x[a], by = y[a + 1] - y[a];
    ll dot = ax * bx + ay * by, crs = ax * by - ay * bx;
    ll d = gcd(llabs(dot), llabs(crs));
    dot /= d, crs /= d;
    return (pll){dot, crs};
}
void manacher(int l) {
    int r = 0, mid = 0;
    for (int i = 1; i <= l; i++) {
        int k = i > r ? 1 : min(pi[2 * mid - i], r - i + 1);
        while (i - k >= 1 && i + k <= l && s[i - k] == s[i + k])
            k++;
        pi[i] = k;
        if (i + k - 1 > r)
            r = i + k - 1, mid = i;
    }
    return;
}
template <class T>
inline void read(T& x) {
    T s = 0, w = 1; char ch = getchar();
    while (!isdigit(ch))
        w = (ch == '-' ? -1 : 1), ch = getchar();
    while (isdigit(ch))
        s = s * 10 + ch - '0', ch = getchar();
    x = s * w;
    return;
}
inline void rd() { return; }
template<class T, class... Args>
inline void rd(T& x, Args&... args) {
    read(x);
    rd(args...);
    return;
}
int main() {
    rd(T);
    while (T--) {
        rd(n);
        for (int i = 1; i <= n; i++) {
            rd(x[i], y[i]);
            x[i + n] = x[i + 2 * n] = x[i], 
            y[i + n] = y[i + 2 * n] = y[i];
        }
        for (int i = n + 1; i <= 2 * n; i++) {
            s[++idx] = {getd(i - 1, i), 0};
            s[++idx] = getdc(i);
        }
        int m = 2 * n;
        for (int i = 1; i <= m; i++)
            s[i + m] = s[i + 2 * m] = s[i];
        int l = 3 * m;
        manacher(l);
        int ans = 0;
        for (int i = m + 1; i <= m + n; i++)
            ans += (pi[i] >= n);
        printf("%d\n", ans);
        idx = 0;
    }
    return 0;
}
```
::::
