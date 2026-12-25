## 整体思路

发现只要求出一个周期内哪些时间能造成伤害即可．

对于每个点，我们求出它开始受伤和结束受伤的时间，对所有点的开始受伤时间取最小值，结束受伤时间取最大值，就是所求区间．

但是这样会带来一个问题：时间（角度）是用 `atan2` 求的，它的值域是 $[-\pi, \pi]$．解决方法是先把所有凸包上的点旋转到 $x \ge 0$ 的区域．

第一个和最后一个不完整的周期要特判，其余周期直接加上即可．

## 实现细节

不妨设 $d=1$，这可以通过拉伸所有点实现．

注意到给出的凸包的点是按顺序的，则只要找到逆时针方向第一个点即可，这可以通过叉积实现．找到这个点之后将它旋转并拉伸到 $(0, -1)$ 上，其余点做同样变换．

对于圆外的点，求开始和结束受伤时间，即求与圆的两条切线对应切点．

熟知高中数学结论：设圆外点为 $(x_0, y_0)$，则两切点连线为 $x_0 x + y_0 y = 1$，与 $x^2 + y^2 = 1$ 联立即可．

但是用实数做就要特判 $x_0 = 0$ 或 $y_0 = 0$ 的情况．因此我们使用复数．

设圆外点为 $z$，则两切点分别为 $\dfrac{1 \pm \sqrt{1 - z \bar z}}{\bar z}$．用叉积判断一下哪个是开始哪个是结束，用 `std::arg` 求出对应的角度．

## 代码

```cpp
#include <iostream>
#include <cmath>
#include <cassert>
#include <complex>
#define UP(i,s,e) for(auto i=s; i<e; i++)
using std::cin; using std::cout;
namespace m{ // }{{{
using CC = std::complex<double>;
double operator^(CC a, CC b){ return a.real() * b.real() + a.imag() * b.imag(); }
double operator%(CC a, CC b){ return a.real() * b.imag() - a.imag() * b.real(); }
constexpr double eps = 1e-9;
constexpr int N = 100;
constexpr double pi = std::acos(-1);
int in, ix0, iy0, it, id;
CC pts[N], facing;
void work(){
    cin >> in >> ix0 >> iy0 >> id >> it;
    facing.real(ix0); facing.imag(iy0);
    UP(i, 0, in){
        int ix, iy; cin >> ix >> iy;
        pts[i].real(ix);
        pts[i].imag(iy);
    }
    do {
        int rid = -1; // the rightmost point
        UP(i, 0, in){
            if(pts[i] % pts[(i+in-1)%in] > -eps 
                    && pts[i] % pts[(i+1)%in] > -eps){
                rid = i;
                break;
            }
        }
        assert(rid != -1);
        CC z = pts[rid] / std::abs(pts[rid]) * CC(id, 0);
        z = CC(0, -1) / z;
        facing *= z;
        UP(i, 0, in){
            pts[i] *= z;
        }
    } while(0);
    double starg = pi + eps, edarg = -starg;
    UP(i, 0, in){
        CC st, ed, delta, len;
        delta = std::sqrt(CC(1, 0) - pts[i] * std::conj(pts[i]));
        st = (CC(1, 0) + delta) / std::conj(pts[i]);
        ed = (CC(1, 0) - delta) / std::conj(pts[i]);
        if(st % ed > 0) std::swap(st, ed); 
        starg = std::min(starg, std::arg(pts[i] - st));
        edarg = std::max(edarg, std::arg(pts[i] - ed));
    }
    assert(starg < pi/2 && edarg > -pi/2);
    double facarg = std::arg(facing);
    double ans = 0;
    if(it < pi - facarg + eps){
        ans = std::max(0.0, std::min(facarg + it, edarg) - std::max(starg, facarg));
    } else {
        ans = std::max(0.0, edarg - std::max(starg, facarg));
        double t = it - (pi - facarg);
        int cyc = std::floor(t / (2 * pi));
        t -= cyc * 2 * pi;
        ans += cyc * (edarg - starg);
        ans += std::max(0.0, std::min(-pi + t, edarg) - starg);
    }
    printf("%.9lf\n", ans);
}
} // {}}}
int main(){m::work(); return 0;}
```
