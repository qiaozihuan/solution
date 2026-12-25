### 思路

记 $f_{i,0/1}$ 表示前 $i$ 个数能得到的最小值（$0$）和次小值（$1$），$\displaystyle s_i=\sum_{j=1}^i a_j$，有：

$$f_{i,0}=\max_{j=0}^{i-1}\{f_j+(s_i-s_j-L)^2\}$$

令 $pos$ 为 $f_{i,0}$ 的任意一个最优转移点，即 $f_{i,0}=f_{pos}+(s_i-s_{pos}-L)^2$，有：

$$f_{i,1}=\max\Big(\max_{j=0}^{i-1}\{f_{j,1}+(s_i-s_j-L)^2\},\max_{j=0,j\ne pos}^{i-1}\{f_{j,0}+(s_i-s_j-L)^2\}\Big)$$

先考虑转移 $f_{i,0}$ 令 $t_i=s_i-L$，有：

$$\begin{aligned}
f_{i,0}&=f_{pos,0}+(s_i-s_{pos}-L)^2\\
&=f_{pos,0}+(t-s_{pos})^2\\
&=f_{pos,0}+t^2-2t\times s_{pos}+{s_{pos}}^2
\end{aligned}$$

开始斜率优化，令 $b_i=f_{i,0}-t^2,y_{pos}=f_{pos}+{s_{pos}}^2,k_i=2t,x_{pos}=s_{pos}$，有：

$$b_i=y_{pos}-k_ix_{pos}$$

将转移点 $i$ 看作平面直角坐标系上的一点，坐标 $(s_i,f_i+{s_i}^2)$，斜率优化转移即可。

考虑次大值可以从哪些地方转移。

如果直接转移需要实时维护一个除 $pos$ 之外所有点的凸壳，这很麻烦，考虑将其分为几部分：

1. 维护一个 $1\sim i-1$ 的次小值凸壳，类似最小值转移。

1. 求出最小值之后得到其在最小值凸壳上的最优转移点 $pos$，除了该点之外最优转移点便是 $pos$ 在凸壳上的前驱或后继，分别转移一遍即可。

   ![](https://cdn.luogu.com.cn/upload/image_hosting/jvqmdqr4.png)

1. 对于不在最小值凸壳上的所有点（在维护最小值凸壳过程中出栈的点），如果没有 $pos$ 它们也可能在凸壳上。
  
    以下图为例，如果没有 H 那么 C 就会在凸壳上。

    ![](https://cdn.luogu.com.cn/upload/image_hosting/jdzsx0ov.png)

   另外再维护一个这些点的凸壳，类似地在上面找最优转移点即可。

### 代码

```cpp
#include <bits/stdc++.h>
using namespace std;
int n, m, top[4];
long long s[200005];
struct point {
    long long x, y;
} st[4][200005];
//st[0] f1 min
//st[1] f1 min -> f1 out
//st[2] f1 out
//st[3] f2 min
double slope(point p1, point p2) {
    return (double)(p1.y - p2.y) / (p1.x - p2.x);
}
void push(int g, point p) {
    while (top[g] > 1) {
        point p1 = st[g][top[g] - 1], p2 = st[g][top[g]];

        if (p2.x >= p.x || slope(p1, p2) >= slope(p2, p)) {
            if (!g)
                st[1][++top[1]] = p2;

            top[g]--;
        } else
            break;
    }

    st[g][++top[g]] = p;

    if (!g)
        while (top[1])
            push(2, st[1][top[1]--]);
}
int get(int g, double k) {
    int l = 1, r = top[g] - 1, mid, ret = top[g];

    while (l <= r) {
        mid = l + r >> 1;

        if (slope(st[g][mid], st[g][mid + 1]) >= k)
            ret = mid, r = mid - 1;
        else
            l = mid + 1;
    }

    return ret;
}
int main() {
    cin >> n >> m;

    for (int i = 1, x; i <= n; i++) {
        cin >> x;
        s[i] = s[i - 1] + x;
    }

    push(0, {0, 0});

    for (int i = 1, pos; i <= n; i++) {
        long long t, k, f1, f2;
        t = s[i] - m, k = 2 * t;
        pos = get(0, k);
        point j1 = st[0][pos];
        f1 = j1.y - k * j1.x + t * t;
        cout << f1;

        if (i > 1) {
            point j2;
            f2 = 1e18;

            if (top[2]) {
                j2 = st[2][get(2, k)];
                f2 = min(f2, j2.y - k * j2.x + t * t);
            }

            if (top[3]) {
                j2 = st[3][get(3, k)];
                f2 = min(f2, j2.y - k * j2.x + t * t);
            }

            if (pos > 1) {
                j2 = st[0][pos - 1];
                f2 = min(f2, j2.y - k * j2.x + t * t);
            }

            if (pos < top[0]) {
                j2 = st[0][pos + 1];
                f2 = min(f2, j2.y - k * j2.x + t * t);
            }

            cout << ' ' << f2;
            push(3, {s[i], f2 + s[i]*s[i]});
        }

        cout << '\n';
        push(0, {s[i], f1 + s[i]*s[i]});
    }

    return 0;
}
```
