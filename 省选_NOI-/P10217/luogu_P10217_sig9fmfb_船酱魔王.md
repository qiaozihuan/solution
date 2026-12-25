# P10217 [省选联考 2024] 季风 题解

## 结合背景的题意

汪洋大海可以视为一个无限大的平面直角坐标系 $ xOy $，初始时你在 $ (0,0) $ 坐标。

从 $ 0 $ 时刻开始，永恒的季风吹起，周期长度为 $ n $，在周期的第 $ i $ 时刻，你的小船会被洋流在 $ x,y $ 轴上分别偏移 $ x_i,y_i $ 距离，注意偏移量可以是负数则为向负方向偏移。

你划船很慢，每时每刻只能在两个轴上偏移加起来不超过 $ k $ 个单位长度，注意你只能竖直或水平移动，你不能直接斜着走。

已知船速、风速、终点坐标，请问你划到 $ (x,y) $ 至少需要到第几个时刻？

## 分析

心路历程参见 [我的省选赛游记](https://www.luogu.com/article/nbd3lobz) 对应部分，这里直接给出正解思路与做法。

因为季风是一个周期，所以我们可以考虑过了几个周期，对于所有 $ i $，设过了 $ t $ 个完整周期后下一个周期的第 $ i $ 时刻我们到达终点。

枚举 $ i $ 之后，如果我们想判断一个 $ t $ 是否合法的话，显然对于坐标的贡献有两部分：刮风和划船。我们可以理解为划船操作全是在积攒势能，没有真的动。即在第 $ tn+i $ 个时刻前小船无助地被风刮着走，在 $ tn+i $ 个时刻风刮完后把积攒的势能全放出来。我们只需要判断只被风刮着走的坐标到目标坐标的距离是否不超过 $ (tn+i)k $ 即可。

排除掉周期外时刻的影响，记 $ (x,y) $ 减去前 $ i $ 个坐标后为 $ (a_x,a_y) $，则需要解的方程是 $ \operatorname{dis}\{(a_x,a_y),(tS_x,tS_y)\} \le (tn+i)k $，$ \operatorname{dis} $ 表示两个点的曼哈顿距离，写成绝对值形式为 $ |tS_x-a_x|+|tS_y-a_y| \le (tn+i)k $，零点分段拆绝对值后讨论四种正负号情况把零点分段条件和 $ t $ 的求解都转化成 $ ax+b \le 0 $ 的方程形式即可。

实现很恶心，怎么办？考虑封装 $ ax+b \le 0 $ 方程的求解函数，封装解集为一个结构体，重载或设计函数封装两个解集取交集、对于最大值无穷或最小值负无穷或空集求补集和拿非空解集更新答案的操作即可，这样分类讨论过程就很简洁清新了！

注意因为周期是整数且你划船可能很慢，可能你被风刮到很远时才有机会在若干个周期正好抵达终点而不是与终点擦肩而过，所以 $ t $ 的范围可能取到 $ 3 \times 10^{13} $，这里为了保险我把答案的 `inf` 设置为 $ 9 \times 10^{18} $。

## AC 代码

```cpp
#include <iostream>
#include <cstdio>
#include <algorithm>
#include <cmath>
#define ll long long
#define ld long double
using namespace std;
const int N = 1e5 + 5;
int T;
int n, k, x, y;
inline int read() {
    int w, f;
    w = 1, f = 0;
    char ch = '#';
    while(ch < '0' || ch > '9') {
        ch = getchar();
        if(ch == '-') w = -1;
    }
    while(ch >= '0' && ch <= '9') {
        f *= 10;
        f += ch - '0';
        ch = getchar();
    }
    return f * w;
}
int xx[N], yy[N];
struct range {
    long long l, r;
};
range make(long long lx, long long rx) {
    range res;
    res.l = lx, res.r = rx;
    return res;
}
const range all = make(0, 3e13);
const range zero = make(2, 1);
range operator+(range p1, range p2) {
    return make(max(p1.l, p2.l), min(p1.r, p2.r));
}
range inv(range x) {
    if(x.l <= 0 && x.r >= (ll)3e13) return zero;
    if(x.l > x.r) return all;
    if(x.r >= (ll)3e13) return make(0, x.l - 1);
    if(x.l <= 0) return make(x.r + 1, (ll)3e13);
    cout << "ERROR" << endl;
    return zero;
}
long long operator+(long long p1, range p2) {
    if(p2.l <= p2.r) return min(p1, p2.l);
    return p1;
}
range prep(long long k, long long b) {
    if(k == 0) return (b <= 0) ? all : zero;
    if(k > 0) return make(0, floor((ld)(-b) / k));
    return make(ceil((ld)(-b) / k), 3e13);
}
void out(range x) {
    printf("{%lld<=x<=%lld}\n", x.l, x.r);
}
int main() {
    //freopen("wind.in", "r", stdin);
    //freopen("wind.out", "w", stdout);
    T = read();
    ll sx, sy, px, py, ax, ay, bd1, bd2;
    range smx, bgx, smy, bgy;
    for(int ti = 1; ti <= T; ti++) {
        n = read(), k = read(), x = read(), y = read();
        sx = 0, sy = 0;
        for(int i = 0; i < n; i++) {
            xx[i] = read(), yy[i] = read();
            sx += xx[i], sy += yy[i];
        }
        px = 0, py = 0;
        ll ans = (ll)9e18 + 5;
        long long nk = (long long)n * k;
        for(int i = 0; i < n; i++) {
            ax = x - px, ay = y - py;
            smx = prep(sx, -ax);
            bgx = inv(smx);
            smy = prep(sy, -ay);
            bgy = inv(smy);
            long long ik = (long long)i * k;
            long long now = 3e13 + 7;
            now = now + (bgx + bgy + prep(sx + sy - nk, -(ik + ax + ay)));
            now = now + (bgx + smy + prep(sx - sy - nk, -(ik + ax - ay)));
            now = now + (smx + bgy + prep(-sx + sy - nk, -(ik - ax + ay)));
            now = now + (smx + smy + prep(-sx - sy - nk, -(ik - ax - ay)));
            if(now < (ll)3e13 + 7) ans = min(ans, (long long)now * n + i);
            px += xx[i], py += yy[i];
        }
        if(ans <= (ll)9e18) {
            printf("%lld\n", ans);
        } else {
            printf("-1\n");
        }
    }
    return 0;
}
```
