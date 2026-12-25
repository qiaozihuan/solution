> 这题最好想到、最好理解、最好写的做法当然是 $O(n^2)$ 的 dp 啦
>
> 然而前人的 dp 题解似乎都被两位用图论最短路算法的神犇 hack 了
>
> 于是我写了个能过 hack 数据的 dp（

首先，最短路径显然是一条折线，拐点只能是**相邻矩形重叠边的端点**（下称*关键点*）。

为方便起见，我们令起点在左、终点在右（如果数据不满足，直接交换起点和终点即可，因为最短路径是可逆的），那么智能车一定不能向左行驶，起点左侧与终点右侧的关键点可以忽略。

考虑从左到右依次算出起点到每个关键点的最短路径长度。我们需要用某一个关键点之前的每一个能**直接到达**（二者连线段完全在赛道区域内）的关键点来更新这一个关键点的答案，只要能做到平均 $O(1)$ 地判断能否直接到达，这个过程就是 $O(n^2)$ 的，能通过本题。

于是问题就转化为了如何在 dp 的过程中判断两个关键点之间能否直接到达。

画图可知，两个关键点的连线段完全在赛道区域内等价于其穿过它们之间的所有**相邻矩形重叠边**。这样一看，只要维护连线斜率的合法范围即可。固定右端点，从右到左枚举左端点，如果连线斜率介于之前斜率的最值之间，就可以用左端点来更新右端点的答案，接着更新合法范围的上下界。从左到右枚举完右端点后，我们就得到了终点处的答案。

然而遇到一些~~良心~~数据时还需要在起点或终点处上下移动，这时上面的方法就无法处理了（毕竟竖直方向的直线不存在斜率，$\Delta x=0$ 作除数会出问题），需要进行一定的特殊处理（起点与终点横坐标相同时，直接输出纵坐标差值；否则需要记录上下移动的距离并更改起点或终点的位置，详见代码）。

## $\text{Code}$
```cpp
#include <bits/stdc++.h>
int main() {
    int n;
    std::cin >> n;
    std::vector<std::array<int, 4>> rects(n); // {left, bottom, right, top}
    for (auto &v : rects)
        for (int &x : v)
            std::cin >> x;

    int xs, ys, xt, yt, ex = 0;
    double v;
    std::cin >> xs >> ys >> xt >> yt >> v;
    if (xs == xt)
        return printf("%.8lf\n", std::abs(ys - yt) / v), 0;
    if (xs > xt)
        std::swap(xs, xt), std::swap(ys, yt);

    std::vector<int> x, y, tp;
    auto add = [&](int _x, int _y, int _tp) { x.emplace_back(_x), y.emplace_back(_y), tp.emplace_back(_tp); };
    add(xs, ys, 0);
    for (int i = 1; i < n; i++) {
        if (rects[i][0] <= xs) {
            if (rects[i][0] == xs) { // 起点处可能需要上下移动
                if (ys > rects[i][3])
                    ex += ys - rects[i][3], y[0] = rects[i][3];
                if (ys < rects[i][1])
                    ex += rects[i][1] - ys, y[0] = rects[i][1];
            }
            continue;
        }
        if (rects[i][0] >= xt) {
            if (rects[i][0] == xt) { // 终点处可能需要上下移动
                if (yt > rects[i - 1][3])
                    ex += yt - rects[i - 1][3], yt = rects[i - 1][3];
                if (yt < rects[i - 1][1])
                    ex += rects[i - 1][1] - yt, yt = rects[i - 1][1];
            }
            break;
        }
        add(rects[i][0], std::min(rects[i - 1][3], rects[i][3]), 1);
        add(rects[i][0], std::max(rects[i - 1][1], rects[i][1]), 2);
    }
    add(xt, yt, 1);

    int m = x.size();
    std::vector<double> f(m, 1e9);
    f[0] = 0;
    for (int i = 1; i < m; i++) {
        double lower = -1e9, upper = 1e9;
        for (int j = i - tp[i]; j >= 0; j--) {
            double k = (double)(y[i] - y[j]) / (x[i] - x[j]);
            if (lower <= k && k <= upper)
                f[i] = std::min(f[i], f[j] + hypot(x[i] - x[j], y[i] - y[j]));
            if (tp[j] == 1 && k > lower)
                lower = k; // 更新斜率下界
            if (tp[j] == 2 && k < upper)
                upper = k; // 更新斜率上界
            if (lower > upper)
                break; // 效率优化
        }
    }

    printf("%.8lf\n", (f.back() + ex) / v);
    return 0;
}
```
