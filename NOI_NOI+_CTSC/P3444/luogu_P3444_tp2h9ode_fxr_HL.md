##### 题目翻译 
Byteasar 想耕种他那块矩形的田，他每次能耕种矩形的一边（上下左右都行），在他每次耕完后，剩下的田也一定是矩形，每块小区域边长为 $1$，耕地的长宽分别为 $m$ 和 $n$，不幸的是 Byteasar 只有一匹老弱的马，从马开始耕地开始，只有当它耕完了一边才会停下休息。但有些地会非常难耕以至于马会非常的累，因此 Byteasar 需要特别小心。当耕完了一边之后，马可以停下来休息恢复体力。每块地耕种的难度不一，但是 Byteasar 都非常清楚。我们将地分成 $m\times n$ 块单位矩形——我们用坐标 $(i,j)$ 来定义它们。每块地都有一个整数 $t_{i,j}$,来定义 $(i,j)$ 的耕种难度。所以每次马耕一边地时的难度就是所有它耕种的地的难度总和，对于这匹虚弱的马而言，这个值不能超过他的体力值。Byteasar 想知道在马不死掉的情况下最少需要耕多少次才能把地耕完。
##### 算法
###### 贪心
只需要做出在当前看来是最好的选择就能获得最好的结果，而不需要考虑整体上的最优，即使目光短浅也是没有关系的。
##### 分析
我们先从左到右枚举最小难度，就要以左——右——上——下的顺序来耕地（左到右耕地如果成功了就不用上下耕地了，使左右优先，上下尽量不耕地）。上下也是一样，以上——下——左——右的顺序来耕地（上到下耕地如果成功了就不用左右耕地了，使上下优先，左右尽量不耕地）。  
不过我们如果每一次都把这次耕地的难度求出来可能非常浪费时间，所以我们可以用两个前缀和数组———行和列，这样每次求难度就比较省时了。
##### 过程分析
1. 预处理每行和每列耕种难度的前缀和。
2. 纵向枚举最小难度。
3. 横向继续枚举最小难度。
1. 输出最终的最小难度。

———————————————————————————————
##### 代码
```
#include <cstdio>
#include <algorithm>
#include <iostream>
#include <cstring>
using namespace std;
const int max_n = 2005;
inline int k, m, n, t[max_n][max_n], u[max_n][max_n], l[max_n][max_n];
inline int xs, ys, xe, ye, ans = 1e9;
inline int zx(int x) {
    int s = 0;
    xs = ys = 1;
    xe = n;
    ye = m;
    for (int i = 1; xs <= xe && ys <= ye; ++i) {
        ++s;
        if (l[xe][ys] - l[xs - 1][ys] <= k) {
            ++ys;
            continue;
        }
        if (l[xe][ye] - l[xs - 1][ye] <= k) {
            ye--;
            continue;
        }
        if (u[xs][ye] - u[xs][ys - 1] <= k && xs < x) {
            ++xs;
            continue;
        }
        if (u[xe][ye] - u[xe][ys - 1] <= k) {
            xe--;
            continue;
        }
        s = 1e9;
        break;
    }
    return s;
}
inline int hx(int x) {
    int s = 0;
    xs = ys = 1;
    xe = n;
    ye = m;
    for (int i = 1; xs <= xe && ys <= ye; ++i) {
        ++s;
        if (u[xs][ye] - u[xs][ys - 1] <= k) {
            ++xs;
            continue;
        }
        if (u[xe][ye] - u[xe][ys - 1] <= k) {
            xe--;
            continue;
        }
        if (l[xe][ys] - l[xs - 1][ys] <= k && ys < x) {
            ++ys;
            continue;
        }
        if (l[xe][ye] - l[xs - 1][ye] <= k) {
            ye--;
            continue;
        }
        s = 0x3f3f3f3f;
        break;
    }
    return s;
}
int main() {
    scanf("%d%d%d", &k, &m, &n);
    for (int i = 1; i <= n; ++i)
        for (int j = 1; j <= m; ++j) scanf("%d", &t[i][j]);
    for (int i = 1; i <= n; ++i)
        for (int j = 1; j <= m; ++j) {
            u[i][j] = u[i][j - 1] + t[i][j];
            l[i][j] = l[i - 1][j] + t[i][j];
        }
    for (int i = 1; i <= n; ++i) ans = min(ans, zx(i));
    for (int i = 1; i <= m; ++i) ans = min(ans, hx(i));
    printf("%d\n", ans);
    return 0;
}
```
