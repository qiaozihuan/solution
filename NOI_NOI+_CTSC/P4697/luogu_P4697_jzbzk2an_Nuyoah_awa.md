### 题目大意

$n$ 个圆依次扩大，扩大到与其它圆相交或大于规定半径时无法再扩大，问最后所有圆的半径。

### 题目分析

#### 暴力

依次考虑每个圆，将其与已定的圆计算半径，取最小。

对于两个圆，我们将两圆心连线，两圆心与 $x$ 轴作垂线，将线段平移得到直角三角形，设两圆坐标差为 $\Delta$，一圆半径为 $R$，另一圆半径为 $r$。

根据勾股定理可得 $(R - r) ^ 2 + \Delta^2 = (R + r) ^ 2$。

展开得 $R^2 - 2 \times R \times r + r^2 + \Delta^2 = R^2 + 2 \times R \times r + r^2$

化简移项得 $r = \dfrac{\Delta^2}{4 \times R}$。

于是可以 $\mathcal O(1)$ 求 $r$。

暴力的时间复杂度为 $\mathcal O(n^2)$。

#### 正解

考虑优化暴力，我们发现每个圆需要与其他所有圆求半径。

我们可以考虑如何省略一些圆，当 $\Delta > R + r$ 时，我们知道 $r$ 只会更小，于是这两个圆就不会相交了。

如果两个圆右边圆的半径大于左边圆的半径，则左边这个圆对后面的圆没有贡献，于是可以考虑单调栈。

我们用当前圆去计算最小 $r$，计算完后，如栈顶圆的半径小于该圆，弹栈，继续计算左边的圆。

否则说明栈顶圆的 $R > r$ 所以这个圆不会再向左延伸了，直接结束计算。

总的时间复杂度是线性的。

### code
```cpp
#include <iostream>
#include <cstdio>
#include <stack>
#define int long long
#define double long double

using namespace std;

const int N = 2e5 + 5;
int n, x[N];
double r[N];
stack <int> q, p;

inline double get_r(int u, int v)
{
    double D = (x[u] - x[v]);
    return (D * D) / (4 * r[u]);
}

signed main()
{
    scanf("%lld", &n);
    for(register int i = 1;i <= n;i++)
    {
        scanf("%lld%Lf", &x[i], &r[i]);
        while(!q.empty())
        {
            r[i] = min(get_r(q.top(), i), r[i]);
            if(r[i] >= r[q.top()])
                q.pop();
            else
                break;
        }
        q.push(i);
        printf("%.3Lf\n", r[i]);
    }
    return 0;
}

```
