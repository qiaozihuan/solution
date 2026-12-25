:::info[前置知识：单位距离猜想]

![](bilibili:BV1G7jJ6nEbV)

如果你看懂这个视频，那么这道题你就能迎刃而解了。

不过我们下面来讲一讲视频里所说的东西：

平面上放 $n$ 个点，最多能有多少对点的距离恰好等于 1？

曾经的很多学者认为，单位线段的条数只有 $n^{1+o(1)}$ 条，可在不久前，有数学家协同 GPT 在此问题上进行了突破。

我们考虑 $D$ 维立方体 $\{\pm1\}^D$（每个坐标取 $\pm1$）。它有 $2^D$ 个顶点，而且**每个顶点到原点的距离都是 $\sqrt D$**，整体缩放一下它们就全变成单位长度。

$D$ 维立方体里“只差一个坐标”的两个相邻顶点，它们的距离永远相等。

这样的相邻顶点对一共有 $D\cdot 2^{D-1}$ 条。

「只不过这种做法在单位距离猜想里肯定不算数，因为单位距离猜想从一开始就限定在平面上。」

「解决这个问题的方法很简单，那就是投影，原来三维空间的三个基底方向同样变成了平面上的三个向量，我们可以缩放一下每个基底的长度让它们都等于单位长度，那么原来的三维空间中每个点相邻的节点在平面上投影之后彼此的距离也是一。」

（节选自视频字幕，有删改）

虽然这只不过是整个视频的 $sqrt{1}{2}$，但是看到这里，你就能完全解决本题了：

- 把第 $j$ 个坐标轴方向 $e_j$ 投影成平面上的一个**单位向量** $v_j$；
- 那么高维空间里“只差第 $j$ 个坐标”的两个点，投影到平面上之后的距离就是 $|v_j| = 1$。

本题就是把“投影”那一条朴素路线写成代码。

:::

## 题意

构造 $n$ 个点，满足：

- $|x_i|,|y_i|\le 10^5$；
- 坐标是 $10^{-13}$ 的整数倍（输出 $X_i,Y_i$，真实坐标 $X_i/10^{13}$）。
- 任意两点距离 $\ge 10^{-4}$；
- 至少 $\left\lfloor\frac12 n\log_2 n - n\right\rfloor$ 对点的距离落在 $[1-10^{-9},\,1+10^{-9}]$。

不难发现，当取 $m=\lceil\log_2 n\rceil$，则 $n\le 2^m$。当 $n=2^m$ 时：

$$\frac12 n\log_2 n = m\cdot 2^{m-1}$$

而 $m$ 维立方体的棱数正是 $m\cdot 2^{m-1}$（每个顶点 $m$ 个邻居，共 $2^m$ 个顶点）。

因此，题目要求的条数，就是“$m$ 维立方体的棱数再减掉 $n$”（$-n$ 是给 $n$ 不是 2 的幂时留的余量），只要把 $m$ 维立方体的棱投影成平面上的单位线段，就做完了。

## 实现

固定一个角度步长 $\alpha=1$（弧度）。令

$$v_j = (\cos(j\alpha),\ \sin(j\alpha)),\qquad j=0,1,\dots,m-1$$

$v_0,v_1,\dots,v_{m-1}$ 就是“$m$ 个坐标轴方向投影到平面上、并且已经缩放成单位长度”的向量（$|v_j|=1$）。

把 $m$ 维立方体的顶点 $\{0,1\}^m$ 用下标 $i\in[0,2^m)$ 表示，投影定义为：

$$P_i=\sum_{j:\,i\text{ 的第 }j\text{ 位为 }1} v_j $$

题意要求取前 $n$ 个顶点，那么输出 $P_0,P_1,\dots,P_{n-1}$，第 $i$ 个点的整数坐标就是：

$$X_i=\operatorname{round}\big(10^{13}\cdot (P_i)_x\big)\qquad Y_i=\operatorname{round}\big(10^{13}\cdot (P_i)_y\big)$$

有了这个思路，代码就能很轻松的实现了。

:::success[Code]

> 代码来自同队队友 kongxin22，有删改。

```cpp line-numbers
#include <bits/stdc++.h>
using namespace std;
const long long SCALE = 10000000000000LL;  // 10^13
const double ALPHA = 1.0;

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    int T;
    cin >> T;
    while (T--) {
        int n;
        cin >> n;
        int m = 0, p = 1;
        while (p < n) p <<= 1, m++;          // m = ceil(log2 n)
        vector<double> cx(m), cy(m);
        for (int j = 0; j < m; j++) {         // 第 j 个坐标轴方向 -> 平面上一个单位向量
            double theta = j * ALPHA;
            cx[j] = cos(theta);
            cy[j] = sin(theta);
        }
        for (int i = 0; i < n; i++) {         // 取立方体的前 n 个顶点
            double x = 0, y = 0;
            for (int j = 0; j < m; j++)
                if (i >> j & 1) {             // 只差一个坐标的两个下标，投影后距离恰好是 1
                    x += cx[j];
                    y += cy[j];
                }
            long long X = (long long)round(x * SCALE);
            long long Y = (long long)round(y * SCALE);
            cout << X << " " << Y << "\n";
        }
    }
    return 0;
}
```
