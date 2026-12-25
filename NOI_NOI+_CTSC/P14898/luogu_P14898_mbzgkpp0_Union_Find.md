超级大份！

你会注意到，这个切割线最大的时候，其中一端一定是某个顶点，否则的话我稍微转一下长度就变大了。而切割线最小时，要么其中一端是顶点，要么就是两条线所成角角平分线的垂线，否则你也可以稍微转一下长度变小。

如果其中一端是顶点，可以直接枚举顶点，然后二分在哪里平分，复杂度 $O(n\log V)$。下面主要考虑求最小值。

首先枚举两条边。我们设分别是 $AB$ 和 $CD$。然后我们可以快速算出分割线的方向向量，稍微裁剪一下，也就是过角平分线做一下垂，截下来一个等腰梯形。考虑怎么算这个分割线长度。我们设 $B' \to C$ 中间的点形成的凸包大小为 $S'$，原凸包大小为 $S$，分割线长度为 $t$，$\angle AOD = \theta$，那么我们就可以列出下面的式子。然后设红色部分和蓝色部分面积分别为 $S1$ 和 $S2$。

$$S_{\triangle OGH} = \frac12\frac{\frac12t}{\tan \frac \theta 2}t = \frac{\frac14 t^2}{\tan \frac\theta2}$$
$$S_{\triangle OGH} = S_1 + S_2 = S_{\triangle OB'C} - S' + \frac S2$$

![捕获.PNG](https://cdn.luogu.com.cn/upload/image_hosting/o1s4bmfm.webp)

后者我们可以直接计算出来，这样就可以算出前者了。同时要注意会出现平行的情况，要特判。

但是你计算出来的 $GH$ 不一定在 $AB'$ 和 $CD'$ 线段上。判断方法就是你直接计算在 $B'C$ 切和在 $AD'$ 切回切出来的面积，前者小于 $\frac S2$，后者大于 $\frac S2$，就可以保证了。

按照上述方法计算，复杂度为 $O(n^2+n\log V)$，其实可以实现得更快一点，做到 $O(n)$，但是太难写了，反正 $O(n^2)$ 能过你就写吧。

::::info[Code]
```cpp
#include <bits/stdc++.h>
using namespace std;
#define ll long long
#define il inline
#define N 100005
#define db long double
il int rd(){
    int s = 0, w = 1;
    char ch = getchar();
    for (;ch < '0' || ch > '9'; ch = getchar()) if (ch == '-') w = -1;
    for (;ch >= '0' && ch <= '9'; ch = getchar()) s = ((s << 1) + (s << 3) + ch - '0');
    return s * w;
}
const db eps = 1e-12;
int n;
struct vec{
    db x, y;
    vec(db x = 0, db y = 0) : x(x), y(y) {}
}a[N];
il vec operator +(const vec &a, const vec &b){ return vec(a.x + b.x, a.y + b.y); }
il vec operator -(const vec &a, const vec &b){ return vec(a.x - b.x, a.y - b.y); }
il vec operator *(const db &x, const vec &a){ return vec(x * a.x, x * a.y); }
il vec operator /(const vec &a, const db &x){ return vec(a.x / x, a.y / x); }
il db operator *(const vec &a, const vec &b){ return a.x * b.y - a.y * b.x; }
il db operator %(const vec &a, const vec &b){ return a.x * b.x + a.y * b.y; }
il db sqrMod(const vec &a){ return a.x * a.x + a.y * a.y; }
il db Mod(const vec &a){ return sqrtl(a.x * a.x + a.y * a.y); }
il db Abs(db x){ return x < 0 ? -x : x; }
il db area(vec a, vec b, vec c){ return 0.5 * Abs((a - b) * (a - c)); }
il vec conj(vec p, vec dp, vec q, vec dq){
    db t = ((p - q) * dp) / (dq * dp);
    return q + t * dq;
}
il bool onseg(vec P, vec A, vec B){
    if ((P - A) % (B - A) < 0) return 0;
    if ((P - B) % (A - B) < 0) return 0;
    return 1;
}
il db work(vec A, vec B, vec C, vec D, db Sx, db S){
    vec u = A - B, v = D - C, X = (u / Mod(u)) - (v / Mod(v));
    if (Abs(u * v) < eps * Mod(u) * Mod(v)) X.x = -u.y, X.y = u.x;
    if ((A - D) * X > 0){
        vec Ap = conj(D, X, A, B - A);
        if (!onseg(Ap, A, B)) return 1e9;
        A = Ap;
    } else {
        vec Dp = conj(A, X, C, D - C);
        if (!onseg(Dp, C, D)) return 1e9;
        D = Dp;
    }
    vec Bp, Cp;
    if ((C - B) * X > 0){
        Bp = conj(C, X, B, A - B), Cp = C;
        if (!onseg(Bp, A, B)) return 1e9;
    } else {
        Cp = conj(B, X, C, D - C), Bp = B;
        if (!onseg(Cp, C, D)) return 1e9;
    }
    db S1 = Sx + area(B, Bp, Cp), S2 = Sx + area(B, A, D) + area(B, C, D);
    if (S1 - 0.5 * S > -eps * S || 0.5 * S - S2 > -eps * S) return 1e9;
    if (Abs(u * v) < eps * Mod(u) * Mod(v)) return Mod(A - D);
    db t = Abs(u * v) / (Mod(u) * Mod(v) + (u % v));
    vec d = C - B;
    db x = 2 * Abs(d * v) / (Mod(u) * Mod(v) + u % v) * Abs(d * u);
    db p = sqrtl(2 * t * (S - 2 * Sx) + x);
    return p;
}
signed main(){
    n = rd();
    for (int i = 1; i <= n; i++) a[i].x = rd(), a[i].y = rd(), a[i + n] = a[i];
    db mn = 1e9, mx = 0, S = 0;
    for (int i = 2; i < n; i++) S += area(a[1], a[i], a[i + 1]);
    for (int i = 1; i <= n; i++){
        db S1 = 0;
        for (int j = i + 1; j < i + n - 1; j++){
            db S2 = S1 + area(a[i], a[j], a[j + 1]);
            if (S2 * 2 - S > -eps){
                db l = 0, r = 1;
                while (r - l > eps){
                    db mid = 0.5 * (l + r);
                    vec x = (1 - mid) * a[j] + mid * a[j + 1];
                    db Sx = S1 + area(a[i], a[j], x);
                    if (Sx * 2 > S) r = mid;
                    else l = mid;
                }
                vec x = (1 - l) * a[j] + l * a[j + 1];
                mx = max(mx, Mod(x - a[i])), mn = min(mn, Mod(x - a[i]));
                break;
            }
            S1 = S2;
        }
    }
    for (int i = 1; i <= n; i++){
        db S1 = 0;
        for (int j = i + 2; j < n + n && (a[i + 1] - a[i]) * (a[j + 1] - a[j]) >= -eps; j++){
            mn = min(mn, work(a[i], a[i + 1], a[j], a[j + 1], S1, S));
            S1 += area(a[i + 1], a[j], a[j + 1]);
        }
        mn = min(mn, work(a[i], a[i + 1], a[i + 1], a[i + 2], 0, S));
    }
    printf ("%.18Lf\n%.18Lf\n", mn, mx);
    return 0;
}
/*

g++ .cpp -o t -std=gnu++14 -O2 -static -Wall

*/
```
::::
