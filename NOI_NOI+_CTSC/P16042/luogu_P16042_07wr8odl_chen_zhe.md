### 思路

把选择的一块看成正方形与某个半平面的交。若当前半平面中包含碎粒，可以保持直线方向不变，向内平移切割线，直到它第一次碰到一颗被保留的碎粒。这个过程中碎粒数不变，面积不会增加。因此，只要最优值大于 $0$，一定存在一条最优切割线经过某颗碎粒。若最优值等于 $0$，将答案初始为 $0$ 即可。

枚举切割线经过的碎粒 $P$，接下来只需考虑直线绕 $P$ 旋转时，哪些方向可能使面积达到局部最小。设有向直线的方向角为 $\theta$，选择它的左半平面。记 $\rho(\varphi)$ 为从 $P$ 沿方向 $\varphi$ 出发，到正方形边界的距离。左半平面中的部分正好对应方向区间 $[\theta,\theta+\pi]$，所以面积为

$$
A(\theta)=\frac12\int_{\theta}^{\theta+\pi}\rho(\varphi)^2\,\mathrm d\varphi.
$$

在两个端点都没有经过正方形顶点时，可以求导得到

$$
A'(\theta)
=\frac12\left(\rho(\theta+\pi)^2-\rho(\theta)^2\right).
$$

因此，固定左半平面中包含哪些碎粒后，面积极小值只可能出现在以下位置：

- 切割线经过另一颗碎粒，此时半平面中的碎粒集合发生变化；
- 切割线经过正方形顶点，此时切割弦的端点转移到另一条边；
- $\rho(\theta)=\rho(\theta+\pi)$，即 $P$ 是切割弦的中点。

第一类方向共有 $O(m)$ 个，可以对所有向量 $P_i-P$ 按极角排序后，用双指针统计每条直线两侧的碎粒数。对于同一方向上的向量，需要放在同一组处理；与它反向共线的向量也在切割线上。由于切割线上的碎粒可以自由分配，评价任意一侧时都把这些碎粒计入该侧。

后两类方向每个 $P$ 只有常数个。设 $P=(x,y)$ 到正方形左、右、下、上四条边的距离分别为

$$
L=x,\qquad R=n-x,\qquad B=y,\qquad T=n-y.
$$

经过四个顶点的方向分别为

$$
(-L,-B),\quad(R,-B),\quad(R,T),\quad(-L,T).
$$

若 $P$ 是切割弦中点，设从 $P$ 到弦一个端点的向量为 $d$，则两个端点为 $P+d$ 和 $P-d$。当两个端点分别位于一条横边和一条竖边时，可能的方向只有

$$
\begin{aligned}
&(R,-T),(R,B),(-L,-T),(-L,B),\\
&(-R,T),(L,T),(-R,-B),(L,-B).
\end{aligned}
$$

枚举这些方向后，只保留 $P+d$ 和 $P-d$ 都位于正方形内的情况。当弦的两个端点位于一对平行边上时，只有 $x=n/2$ 或 $y=n/2$ 才可能等距；此时对应角度区间内面积不变，区间端点已经属于“经过碎粒”或“经过正方形顶点”的候选，不需要额外处理。

对于每个候选方向，用半平面裁剪正方形。正方形只有四个顶点，因此裁剪和鞋带公式求面积都是 $O(1)$。若某条有向直线左侧有 $l$ 颗碎粒、线上有 $c$ 颗碎粒，左侧可以取得 $l+c$ 颗；选择右侧时，可以取得其余碎粒以及线上的碎粒，共 $m-l$ 颗。于是两个候选答案分别为

$$
\frac{l+c}{m}-\frac{A}{n^2}
$$

和

$$
\frac{m-l}{m}-\frac{n^2-A}{n^2}.
$$

上述候选是完整的：平移切割线后可以令它经过一颗碎粒；固定这颗碎粒旋转时，碎粒集合只会在经过另一颗碎粒时改变，面积表达式只会在经过正方形顶点时改变，而每一段可微区间内的面积极值都满足切割弦两端到 $P$ 等距。因此，每个最优方案都被枚举到。代码又对每条候选线的两侧都进行了评价，所以最终最大值就是答案。

### 复杂度分析

对于每颗碎粒，需要将另外 $m-1$ 颗碎粒按极角排序，时间复杂度为 $O(m\log m)$；排序后的双指针扫描为 $O(m)$。

另外，每个基点只有常数条与正方形有关的候选线，每条线扫描所有碎粒统计两侧数量，总计仍为 $O(m)$。

因此总时间复杂度为 $O(m^2\log m)$，空间复杂度为 $O(m)$。

### 参考代码

```cpp
#include <bits/stdc++.h>
using namespace std;

using ll = long long;
using ld = long double;

struct Pt {
    ll x, y;
};

struct DPt {
    ld x, y;
};

int n, m;
vector<Pt> a;
ld ans;

ll cross(Pt u, Pt v) {
    return u.x * v.y - u.y * v.x;
}

ll dot(Pt u, Pt v) {
    return u.x * v.x + u.y * v.y;
}

Pt operator-(Pt u, Pt v) {
    return {u.x - v.x, u.y - v.y};
}

int half(Pt v) {
    return v.y > 0 || (v.y == 0 && v.x > 0) ? 0 : 1;
}

bool cmpAngle(Pt u, Pt v) {
    int hu = half(u), hv = half(v);
    if (hu != hv) return hu < hv;
    return cross(u, v) > 0;
}

ld side(Pt o, Pt v, DPt p) {
    return (ld)v.x * (p.y - o.y) - (ld)v.y * (p.x - o.x);
}

// 正方形与有向直线左半平面的交面积。
ld areaLeft(Pt o, Pt v) {
    DPt p[4] = {
        {0, 0}, {(ld)n, 0}, {(ld)n, (ld)n}, {0, (ld)n}
    }, q[8];
    int sz = 0;

    for (int i = 0; i < 4; ++i) {
        DPt x = p[i], y = p[(i + 1) & 3];
        ld sx = side(o, v, x), sy = side(o, v, y);

        if (sx >= 0 && sy >= 0) {
            q[sz++] = y;
        } else if (sx >= 0 && sy < 0) {
            ld t = sx / (sx - sy);
            q[sz++] = {
                x.x + (y.x - x.x) * t,
                x.y + (y.y - x.y) * t
            };
        } else if (sx < 0 && sy >= 0) {
            ld t = sx / (sx - sy);
            q[sz++] = {
                x.x + (y.x - x.x) * t,
                x.y + (y.y - x.y) * t
            };
            q[sz++] = y;
        }
    }

    ld area = 0;
    for (int i = 0; i < sz; ++i) {
        DPt x = q[i], y = q[(i + 1) % sz];
        area += x.x * y.y - x.y * y.x;
    }
    return fabsl(area) / 2;
}

// left 为严格在左侧的碎粒数，on 为切割线上的碎粒数。
void relax(Pt o, Pt v, int left, int on) {
    ld area = areaLeft(o, v), all = (ld)n * n;
    ans = max(ans, (ld)(left + on) / m - area / all);
    ans = max(ans, (ld)(m - left) / m - (all - area) / all);
}

void checkLine(Pt o, Pt v) {
    int left = 0, on = 0;
    for (Pt p : a) {
        ll c = cross(v, p - o);
        if (c > 0) ++left;
        else if (c == 0) ++on;
    }
    relax(o, v, left, on);
}

bool inside(Pt p) {
    return 0 <= p.x && p.x <= n && 0 <= p.y && p.y <= n;
}

void solvePivot(int id) {
    Pt o = a[id];
    vector<Pt> v;
    v.reserve(m - 1);

    for (int i = 0; i < m; ++i) {
        if (i != id) v.push_back(a[i] - o);
    }
    sort(v.begin(), v.end(), cmpAngle);

    int sz = v.size(), j = 0;
    for (int l = 0; l < sz; ) {
        int r = l + 1;
        while (r < sz && cross(v[l], v[r]) == 0
               && dot(v[l], v[r]) > 0) {
            ++r;
        }

        j = max(j, r);
        while (j < l + sz && cross(v[l], v[j % sz]) > 0) ++j;

        int k = j;
        while (k < l + sz && cross(v[l], v[k % sz]) == 0
               && dot(v[l], v[k % sz]) < 0) {
            ++k;
        }

        int left = j - r;
        int on = 1 + (r - l) + (k - j);
        relax(o, v[l], left, on);
        l = r;
    }

    ll L = o.x, R = n - o.x;
    ll B = o.y, T = n - o.y;

    vector<Pt> cand = {
        {-L, -B}, {R, -B}, {R, T}, {-L, T}
    };

    vector<Pt> mid = {
        {R, -T}, {R, B}, {-L, -T}, {-L, B},
        {-R, T}, {L, T}, {-R, -B}, {L, -B}
    };

    for (Pt d : mid) {
        Pt p1 = {o.x + d.x, o.y + d.y};
        Pt p2 = {o.x - d.x, o.y - d.y};
        if (inside(p1) && inside(p2)) cand.push_back(d);
    }

    for (Pt d : cand) checkLine(o, d);
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    cin >> n >> m;
    a.resize(m);
    for (Pt &p : a) cin >> p.x >> p.y;

    for (int i = 0; i < m; ++i) solvePivot(i);

    cout << fixed << setprecision(15) << ans << '\n';
    return 0;
}
```
