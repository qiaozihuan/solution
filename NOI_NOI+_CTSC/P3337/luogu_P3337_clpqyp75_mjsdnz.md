+ [原题连接](https://www.luogu.com.cn/problem/P3337)

## 思路

为数不多的线性规划大裸题，只需要一个小小的对偶变换。

下面是题目的线性规划模型：

目标：

$$
	\min{\sum_{i=1}^{n}c_i x_i}
$$

要求：

$$
	\sum_{j=l_i}^{r_i}x_{i,j} \ge d_i \ \ \ \ (i=1,2,3,\dots ,m)
$$

很明显这样没法直接套线性规划板子，因此我们要将其转换为对偶型。

### 什么是对偶型

通俗的理解其实就是将约束条件和目标互换，形成一个新的约束关系。绝大部分线性规划问题都存在一个与之对应的对偶型。模型如下：

原问题：

$$

\max z=\sum_{j=1}^n c_jx_j

$$

$$

\begin{aligned}
  s.t.&\\
  &\left\{\begin{matrix}
  	\sum_{j=1}^na_{i,j}x_j\le b_i &\ \ \ (i=1,2,3,\dots,m)\\
    x_j\ge0 &\ \ \ (j=1,2,3,\dots,n)
	\end{matrix}\right.
\end{aligned}

$$
对偶问题：

$$

\min w = \sum_{i=1}^m b_{i}y_i

$$

$$

\begin{aligned}
  s.t.&\\
  &\left\{\begin{matrix}
  	\sum_{i=1}^ma_{i,j}y_i\ge c_j &\ \ \ (j=1,2,3,\dots,n)\\
    y_i\ge0 &\ \ \ (i=1,2,3,\dots,m)
	\end{matrix}\right.
\end{aligned}

$$

## 转化

通过对偶性转化，我们可以得到一下模型：

目标：
$$

\max \sum_{i=1}^md_iy_i

$$

要求：
$$

\sum_{j=l_i}^{r_i}y_{i,j}\le c_i \ \ \ (i=1,2,3,\dots,n)

$$

这样我们就可以快乐的背板子了

## Code
```cpp
#include <bits/stdc++.h>
using namespace std;
const double eps = 1e-8;
const double inf = 1e9 + 7;
const int N = 1010;
const int M = 1e4 + 10;
double a[N][M];
int m, n;
double ans;
double lim[M];
double c[M];
int cmp(double x)
{
    if (x < -eps)
        return -1;
    if (x > eps)
        return 1;
    return 0;
}
void work(int e, int l)
{
    lim[l] /= a[l][e];
    double t = a[l][e];
    a[l][e] = 1;
    for (int i = 1; i <= n; i++)
        if (i != e)
            a[l][i] /= t;
    for (int i = 1; i <= m; i++)
    {
        if (i != l && cmp(a[i][e]) != 0)
        {
            lim[i] -= a[i][e] * lim[l];
            for (int j = 1; j <= n; j++)
                if (j != e)
                    a[i][j] -= a[i][e] * a[l][j];

            a[i][e] = -a[i][e] * a[l][e];
        }
    }
    ans += c[e] * lim[l];
    for (int i = 1; i <= n; i++)
        if (i != e)
            c[i] -= c[e] * a[l][i];
    c[e] = -c[e] * a[l][e];
}
int main()
{
    cin >> m >> n;
    for (int i = 1; i <= m; i++)
        cin >> lim[i];
    for (int i = 1; i <= n; i++)
    {
        int l, r;
        cin >> l >> r >> c[i];
        for (int j = l; j <= r; j++)
            a[j][i] = 1;
    }
    while (1)
    {
        double mn = inf;
        int j = 0, k = 0;
        for (j = 1; j <= n; j++)
            if (cmp(c[j]) == 1)
                break;
        if (j > n)
            break;
        for (int i = 1; i <= m; i++)
        {
            if (cmp(a[i][j]) == 1 && mn > lim[i] / a[i][j])
                k = i, mn = lim[i] / a[i][j];
        }
        work(j, k);
    }
    cout << (int)(ans + 0.55);
}
```
