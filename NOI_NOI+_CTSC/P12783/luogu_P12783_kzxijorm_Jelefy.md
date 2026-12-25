如图所示，假设我们的目标点在上表面的情况下，求解最远距离。设其坐标为 $(x,y)$。位于其余表面的情况可以置换一下 $a$，$b$，$c$ 就可以转换为求解上表面从而复用代码。

![1.png](https://cdn.luogu.com.cn/upload/image_hosting/fwq7tpul.webp)

最优（即最短）的路径显然有四种可能走法：其中两种经过两个表面，距离平方分别是
$$
d_1^2=x^2+(y+c)^2\\
d_2^2=y^2+(x+c)^2
$$
还有两种是经过三个表面，有一种已经在题目中展示。这两种的方程如下：
$$
d_3^2=(a+c-x)^2+(a+y)^2\\
d_4^2=(b+c-y)^2+(b+x)^2
$$

对于这两种情况而言，注意到不需要特判走出边界的情况，比如下图所示的红线。因为 $r_2$（红色线的上半段）大于蓝色线大于绿色线，从而 $r_2+r_1>\text{绿色}+r_1>\text{紫色}$，所以总是会被 $d_1$、$d_2$ 兜底。
![2.png](https://cdn.luogu.com.cn/upload/image_hosting/unpaltfo.webp)


最终的距离为四种距离求最小值。

为了使得四种距离的最小值最大，一个数学上直观的想法是我们应该让其中三种距离相等，此时若另外一种距离 $\ge$ 这三种距离，则这个距离是合法答案中的一个。

这样做是正确的，通过展开图可以发现等价于求四边形内部到四个顶点距离最小值最大的点，也就是求某个三角形的外心，必然存在某个三角形的外接圆使得第四个顶点不在外接圆内。如下图所示是展开图上求三角形外心（此图来自官方题解）

![3.png](https://cdn.luogu.com.cn/upload/image_hosting/c01jmybj.webp)

于是我们分四种情况求解 $(x,y)$ 即可。其中，联立前两条方程可得
$$
y=x
$$
再多联立一个方程，可以解得 $x=y=\frac{a^2+ac}{2c}$ 或 $x=y=\frac{b^2+bc}{2c}$。

联立后两条方程得
$$
y=x-a+b
$$

再多联立一条方程，解得 $x=\frac{ab+ac}{2c},y=x-a+b$ 或 $y=\frac{ab+bc}{2c},x=y-b+a$。

还需要处理一些退化的情况，即外心不在上表面矩形内。我的代码中直接通过卡上下界 $x\in[0,a]$，$y\in[0,b]$ 处理。

参考代码：
```cpp
#include <bits/stdc++.h>
using namespace std;

double solve(double a, double b, double c) {
    auto f1 = [&](double x, double y) {
        return sqrt(x * x + (y + c) * (y + c));
    };
    auto f2 = [&](double x, double y) {
        return sqrt(y * y + (x + c) * (x + c));
    };
    auto f3 = [&](double x, double y) {
        return sqrt((a + c - x) * (a + c - x) + (a + y) * (a + y));
    };
    auto f4 = [&](double x, double y) {
        return sqrt((b + c - y) * (b + c - y) + (b + x) * (b + x));
    };
    auto f = [&](double x, double y) {
        x = max(0., x);
        x = min(a, x);
        y = max(0., y);
        y = min(b, y);
        return min({f1(x, y), f2(x, y), f3(x, y), f4(x, y)});
    };
    double x1 = (a * a + a * c) / (2 * c);
    double s1 = f(x1, x1);

    double x2 = (b * b + b * c) / (2 * c);
    double s2 = f(x2, x2);

    double y3 = (a * b + b * c) / (2 * c);
    double x3 = y3 + a - b;
    double s3 = f(x3, y3);

    double x4 = (a * b + a * c) / (2 * c);
    double y4 = x4 + b - a;
    double s4 = f(x4, y4);

    return max({s1, s2, s3, s4});
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    int a, b, c;
    cin >> a >> b >> c;
    double ans = max({solve(a, b, c), solve(b, c, a), solve(c, a, b)});
    cout << fixed << setprecision(15) << ans;
}
```
