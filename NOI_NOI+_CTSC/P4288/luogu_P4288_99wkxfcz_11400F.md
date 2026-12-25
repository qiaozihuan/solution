这道题表面上是让我们求最小椭圆覆盖，但是实际上我们可以把他转移成最小圆覆盖。

首先我们有一堆点和一个即将要求的最小椭圆覆盖：

![](https://s21.ax1x.com/2024/12/12/pAbNIYD.png)

为了方便计算，我们将其顺时针旋转 $a°$ 使这个椭圆的长轴与 $x$ 轴平行：

![](https://s21.ax1x.com/2024/12/12/pAbNofe.png)

最后因为它这个椭圆是本来的圆向 $x$ 轴的范围向外延伸到原来的 $p$ 倍，于是我们把所有点的 $x$ 坐标全部除以 $p$（请忽略下图中坐标轴上的数字）：

![](https://s21.ax1x.com/2024/12/12/pAbN7SH.png)

于是就变化为了最小圆覆盖问题了！然后直接套用模板即可求出圆的半径，即最小椭圆的半短轴长。

为了方便，我们把顺时针旋转 $a°$ 转化为逆时针旋转 $(360-a)°$，然后再把它转化为弧度。

那么如何求出某个点 $(x,y)$ 逆时针绕原点旋转 $\alpha$ 所得的坐标 $(x^{\prime}, y^{\prime})$ 呢？

![](https://s21.ax1x.com/2024/12/12/pAbUP6s.md.png)

假设 $AB = AC = r$，则：
$$
\left\{
\begin{aligned}
&x = r \cdot \cos \theta_1 \\
&y = r \cdot \sin \theta_1
\end{aligned}
\right.
$$

于是可以求出：

$$
\left\{
\begin{aligned}
x^{\prime} &= r\cdot\cos\theta_2 = r\cos(\alpha+\theta_1) = r(\cos \alpha \cos \theta_1 - \sin\alpha\sin\theta_1) \\
 &= r\cos\theta_1\cdot\cos\alpha - r\sin\theta_1\cdot\sin\alpha = x\cos\alpha-y\sin\alpha\\
y^{\prime} &= r\cdot\sin\theta_2 = r\sin(\alpha+\theta_1) = r(\sin \alpha \cos \theta_1 + \cos\alpha\sin\theta_1) \\
 &= r\cos\theta_1\cdot\sin\alpha + r\sin\theta_1\cdot\cos\alpha = x\sin\alpha+y\cos\alpha
\end{aligned}
\right.
$$

于是这道题就被完美地解决了！

Code:

```cpp
#include<bits/stdc++.h>
using namespace std;

const int N = 5e4+4;
const double eps = 1e-9;
const double Pi = 3.1415926535897932384626433832795;
int comp(double x){
    if(fabs(x) < eps) return 0;
    if(x < 0) return -1;
    return 1;
}
struct Point{
    double x, y;
    Point operator + (const Point &b){
        return {x+b.x, y+b.y};
    }
    Point operator - (const Point &b){
        return {x-b.x, y-b.y};
    }
    Point operator / (const double &b){
        return {x/b, y/b};
    }
}p[N];

Point O;
double r;

double Dist(Point u, Point v){
    return sqrt((u.x-v.x)*(u.x-v.x)+(u.y-v.y)*(u.y-v.y));
}

bool incircle(Point x){
    return comp(Dist(x, O) - r) <= 0;
}

Point getO(Point u, Point v, Point w){
    double a = 2*(u.x-v.x), b = 2*(u.y-v.y), c = (u.x*u.x+u.y*u.y-v.x*v.x-v.y*v.y);
    double d = 2*(v.x-w.x), e = 2*(v.y-w.y), f = (v.x*v.x+v.y*v.y-w.x*w.x-w.y*w.y);
    double fm = a*e-b*d;
    double x = (c*e-b*f)/fm, y = (a*f-c*d)/fm;
    return {x,y};
}

Point Rotate(Point u, double ang){
    double newx = u.x*cos(ang)-u.y*sin(ang);
    double newy = u.x*sin(ang)+u.y*cos(ang);
    return {newx, newy};
}

int n;
void solve(){
    O = p[1], r = 0;
    for(int i=1;i<=n;i++){
        if(incircle(p[i])) continue;
        O = p[i];
        for(int j=1;j<i;j++){
            if(incircle(p[j])) continue;
            O = (p[i]+p[j])/2;
            r = Dist(O,p[i]);
            for(int k=1;k<j;k++){
                if(incircle(p[k])) continue;
                O = getO(p[i], p[j], p[k]);
                r = Dist(O, p[i]);
            }
        }
    }
}


int main(){
    scanf("%d", &n);
    for(int i=1;i<=n;i++){
        scanf("%lf%lf", &p[i].x, &p[i].y);
    }
    double ang, times;
    scanf("%lf%lf", &ang, &times);
    ang = double(360-ang)/180.0*Pi;
    for(int i=1;i<=n;i++){
        p[i] = Rotate(p[i], ang);
        p[i].x /= times;
    }
    random_shuffle(p+1, p+1+n);
    solve();
    printf("%.3lf", r);
    return 0;
}
```

~~选自[根神基础之最小圆覆盖](https://www.luogu.com.cn/article/w8kcegmm)~~
