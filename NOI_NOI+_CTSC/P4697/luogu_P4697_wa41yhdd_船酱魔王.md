# P4697 [CEOI2011] Balloons 题解

## 题意回顾

有 $ n $ 个 X 轴上的不重合的点，从左面的点开始每个点依次构造一个圆使得底端在点位置与 X 轴相切，且不与之前的点构造的圆相交，且不超过这个点初始给定的半径上限，在此基础上半径最大。求出最后每个圆的半径。

$ 1 \le n \le 2 \times 10^5 $，点的坐标在 $ [0, 10^9] $ 范围内，半径上限在 $ [1, 10^9] $ 范围内。

## 分析

考虑 $ O(n^2) $ 的朴素暴力，如果有圆初始点在 $ x_1 $ 半径为 $ r_1 $，则初始点在 $ x_2 $ 的圆的半径受第一个圆的影响为与 $ \frac{(x_2-x_1)^2}{4r_1} $ 取最小值。

可以发现，一个圆的半径为上限与之前所有圆按照上式计算的影响的最小值。

我们发现，如果一个圆在另一个圆之后且半径更大，这个圆对于后面的圆的影响的值一定小于前面的圆，因为是取最小值所以前面那个圆就没有用了。考虑使用单调栈维护。

我们发现，如果一个圆受到了另一个圆的影响导致半径小于影响的发出圆的话，这个圆不再会受到更前面圆的影响，因为受到发出圆阻隔无法继续和前面相交，否则可以在单调栈里代替发出圆，再考虑下一个发出圆对其的影响，直到半径小于某一个发出圆。

因为每个圆只会被加入一次，删除一次，因此时间复杂度线性。

## AC 代码

```
#include <iostream>
#include <cstdio>
#include <algorithm>
#include <stack>
using namespace std;
const int N = 2e5 + 5;
int n;
struct node {
    int x;
    double r;
};
node make(int x2, double r2) {
    node res;
    res.x = x2;
    res.r = r2;
    return res;
}
stack<node> sta;
int main() {
    scanf("%d", &n);
    int x, r;
    for(int i = 1; i <= n; i++) {
        scanf("%d%d", &x, &r);
        double now = r;
        while(!sta.empty()) {
            node tmp = sta.top();
            now = min(now, (double)(x - tmp.x) * (x - tmp.x) / 4 / tmp.r);
            if(now > tmp.r) {
                sta.pop();
            } else {
                break;
            }
        }
        sta.push(make(x, now));
        printf("%.6lf ", now);
    }
    return 0;
}

```
