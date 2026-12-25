明天就是期末考试 Day2 了，写篇题解 ++RP。

贝西和杀手都在动很难处理，考虑**相对运动**，假设贝西位于原点，则将杀手的起点坐标减去贝西的坐标，速度减去贝西的速度，完成转化。

而由于射程为 $r$，也就是杀手进入以原点为圆心，半径为 $r$ 的圆时计数加一，出时计数减一。这个圆的方程为 $x^2+y^2=r^2$，杀手在 $t$ 时刻的位置为 $(x_i+vx_i \times t, y_i + vy_i \times t)$。

![](https://cdn.luogu.com.cn/upload/image_hosting/qn2pozsd.png)

将这个坐标代入圆的方程，可以解出两个交点，也就是入和出射程范围的点。

$$
(x_i+vx_i \times t)^2+(y_i + vy_i \times t)^2=r^2
$$

化简得：

$$
(vx_i^2+vy_i^2) \times t^2 + (2x_i \times vx_i + 2y_i \times vy_i) \times t + x^2+y^2-r^2=0
$$

使用一元二次方程的求根公式

$$
x=\frac{-b \pm \sqrt{b^2-4ac}}{2a}
$$

即可解出，判根和解的过程不再赘述。

按照这些入出事件发生的事件升序排序，统计当前有多少点在圆内，求最大值即可。注意对于同时发生的，要先处理出的事件再处理进的事件，避免多算。（[hack 所有题解](https://www.luogu.com.cn/discuss/1311378)）

```cpp line-numbers
#include <bits/stdc++.h>
using namespace std;
#define int long long

const double eps = 1e-8;

int n, r;
double bx, by, bvx, bvy, x[50005], y[50005], vx[50005], vy[50005], x1, x2;
struct event{
    double tim;
    int type;
    bool operator<(event c) const{return (tim == c.tim ? type < c.type : tim < c.tim);}
} e[100005];

void work(double a, double b, double c){
    if(fabs(a) < eps){
        if(c <= 0) x1 = 0, x2 = 1e9;
        else x1 = x2 = -1;
        return;
    }
    double delta = b * b - 4 * a * c;
    if(delta < 0){
        x1 = x2 = -1;
        return;
    }
    x1 = (-b - sqrt(delta)) / (2 * a);
    x2 = (-b + sqrt(delta)) / (2 * a);
    if(x1 < 0) x1 = 0;
    if(x2 < 0) x2 = -1;
}

signed main(){
    ios::sync_with_stdio(0); cin.tie(0); cout.tie(0);

    cin >> n >> r >> bx >> by >> bvx >> bvy;
    for(int i = 1; i <= n; ++ i){
        cin >> x[i] >> y[i] >> vx[i] >> vy[i];
        vx[i] -= bvx, vy[i] -= bvy;
        x[i] -= bx, y[i] -= by;
    }
    int cnt = 0;
    for(int i = 1; i <= n; ++ i){
        work(vx[i] * vx[i] + vy[i] * vy[i], 2 * x[i] * vx[i] + 2 * y[i] * vy[i], x[i] * x[i] + y[i] * y[i] - r * r);
        if(x2 != -1) e[++ cnt] = {x1, 1}, e[++ cnt] = {x2, -1};
    }
    sort(e + 1, e + cnt + 1);
    int now = 0, ans = 0;
    for(int i = 1; i <= cnt; ++ i){
        now += e[i].type;
        ans = max(ans, now);
    }
    cout << ans;

    return 0;
}
```
