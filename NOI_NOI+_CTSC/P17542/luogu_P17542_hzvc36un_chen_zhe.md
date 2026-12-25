### 思路

先判断避难所的位置是否真的需要优化。把多边形沿来袭方向投影，设最大投影坐标为 $h(\theta)$，避难所的位置为 $Q=(a,b)$。波前到达避难所的时间为 $h(\theta)-a\cos\theta-b\sin\theta$。在所有方向上取平均时，正弦项和余弦项都变成零。因此，避难所放在严格内部的任何位置，得到的期望完全相同；只需要求 $h(\theta)$ 的平均值。

直接求每个方向上由哪个顶点取得最大投影会比较麻烦。我们改看多边形的投影宽度 $w(\theta)$。正向的最远投影与反向的最远投影相加，正好是宽度，所以 $w(\theta)=h(\theta)+h(\theta+\pi)$。两个 $h$ 在整个周期上的积分相同，因此 $h$ 的平均值等于宽度平均值的一半。

宽度又可以用各条边的长度计算。设第 $i$ 条边的向量为 $e_i$。由于多边形凸，沿边界绕一周时，投影从最小值走到最大值，再从最大值走回最小值。于是各条边投影长度的和恰好为 $2w(\theta)$，即 $w(\theta)=\frac12\sum_i|e_i\cdot u(\theta)|$，其中 $u(\theta)=(\cos\theta,\sin\theta)$。长度为 $|e_i|$ 的线段，其投影长度在全部方向上的平均值为 $2|e_i|/\pi$，这是因为 $|\cos\theta|$ 在 $[0,2\pi)$ 上的积分为 $4$。

将各条边相加，宽度的平均值就是周长除以 $\pi$；再除以 $2$，得到答案为周长除以 $2\pi$。因此程序只需累加相邻顶点的距离，记得加入首尾顶点之间的那条边。使用 `long double` 计算距离、周长和圆周率，并保留足够的小数位。

### 复杂度分析

设本组测试的顶点数为 $N$，时间复杂度为 $O(N)$，代码存储全部顶点，空间复杂度为 $O(N)$。所有测试的总时间为 $O(\sum N)$。

### 参考代码

```cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    int t;
    cin >> t;
    cout << fixed << setprecision(15);
    while (t--) {
        int n;
        cin >> n;
        vector<pair<long double, long double>> p(n);
        for (auto &[x, y] : p) cin >> x >> y;
        long double len = 0;
        for (int i = 0; i < n; ++i) {
            auto [x, y] = p[i];
            auto [u, v] = p[(i + 1) % n];
            len += hypotl(x - u, y - v);
        }
        cout << len / (2 * acosl(-1.0L)) << '\n';
    }
}
```
