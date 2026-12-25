# P13335 \[GCJ 2012 Finals] Twirling Towards Freedom の题解

又是邪恶计算几何。。。

牵制知识：闵可夫斯基和。

注：以下行向量和列向量懒得区分，由于作者文化水平低，所以公式可能不符合标准。

---

考虑形式化顺时针旋转。

设顺时针 $90^\circ$ 旋转矩阵 $R=\begin{pmatrix}0 & 1\\ -1 & 0\end{pmatrix}$。

绕位置为 $S_i=(X_i,Y_i)$ 的星把点 $P$ 顺时针旋转一次：$P'=S_i+R(P-S_i)=RP+(I-R)S_i$。

记向量 $S'_i=(I-R)S_i$ 为原来 $S_i$ 的贡献。

所以一次旋转可以表示为线性变换 $P\mapsto RP+S'$。

设总共旋转了 $m\le M$ 次，依次对点 $T_1,T_2,\cdots,T_m$ 进行旋转。

同时记 $P_i$ 表示第 $i$ 次旋转后的点，则有：

$$
\begin{aligned}
P_i&=RP_{i-1}+T'_i\\
&=R(RP_{i-2}+T'_{i-1})+T'_i\\
&=R^2P_{i-2}+RT'_{i-1}+T'_i\\
&=\vdots\\
&=\sum_{j=1}^mR^{m-j}T'_j.
\end{aligned}
$$

由于 $R^4=I$，可以按 $m-j\bmod4$ 分成四个剩余类。

假设分成了 $T'_{[0]},T'_{[1]},T'_{[2]},T'_{[3]}$，则有：$T'_{[k]}=\{R^kS'_i\mid1\le i\le N\}$（可重），并且 $|T'_{[k]}|=\left\lfloor\frac{m+3-k}{4}\right\rfloor$。

于是就有：$P_m\in\text{conv}(T'_{[0]}) \times |T'_{[0]}|+\text{conv}(T'_{[1]}) \times |T'_{[1]}|+\text{conv}(T'_{[2]}) \times |T'_{[2]}|+\text{conv}(T'_{[3]}) \times |T'_{[3]}|$。

其中的 $+$ 表示闵可夫斯基和，数乘表示多重闵可夫斯基和（等价于缩放）。

因为要离原点尽可能远，所以只用存凸包上的点即可，可以减少状态数。

---

实现维护凸包的闵可夫斯基和即可。

:::info[丑死人的 Code]
很 AI，因为是码风（命名法）过渡期。

```cpp
#include <bits/stdc++.h>
using namespace std;
using db = double;

const int N = 1e6 + 10;
const db EPS = 1e-9;
using it2 = array<int, 2>;

inline bool eq(const db &a, const db &b) { return fabs(a - b) < EPS; }
inline db sq(const db &x) { return x * x; }

using Pnt = array<db, 2>;
using Vec = array<db, 2>;
const Pnt O = {0, 0};
ostream &operator<<(ostream &os, const Pnt &p) { return os << '(' << p[0] << ',' << p[1] << ')'; }
ostream &operator<<(ostream &os, const vector<Pnt> &p)
{
    os << '[';
    for (auto &x : p)
    {
        os << x << ',';
    }
    os << ']';
    return os;
}
Vec operator+(const Vec &a, const Vec &b) { return {a[0] + b[0], a[1] + b[1]}; }
Vec operator-(const Pnt &a, const Pnt &b) { return {a[0] - b[0], a[1] - b[1]}; }
Vec operator*(const Pnt &a, const db &b) { return {a[0] * b, a[1] * b}; }
db operator^(const Vec &a, const Vec &b) { return a[0] * b[1] - a[1] * b[0]; }
db dist(const Pnt &a, const Pnt &b) { return sqrt(sq(a[0] - b[0]) + sq(a[1] - b[1])); }
vector<Pnt> convex_hull(vector<Pnt> p)
{
    sort(p.begin(), p.end());
    p.erase(unique(p.begin(), p.end()), p.end());
    if (p.size() <= 1)
    {
        return p;
    }
    vector<Pnt> u{p[0]}, d{p.back()};
    for (unsigned i = 1; i < p.size(); ++i)
    {
        while (u.size() >= 2 && ((u.back() - u[u.size() - 2]) ^ (p[i] - u.back())) > 0)
        {
            u.pop_back();
        }
        u.push_back(p[i]);
    }
    for (unsigned i = p.size() - 2; ~i; --i)
    {
        while (d.size() >= 2 && ((d.back() - d[d.size() - 2]) ^ (p[i] - d.back())) > 0)
        {
            d.pop_back();
        }
        d.push_back(p[i]);
    }
    u.insert(u.end(), d.begin() + 1, d.end());
    reverse(u.begin(), u.end());
    return u;
}
vector<Pnt> minkowski_sum(vector<Pnt> a, vector<Pnt> b)
{
    if (a.empty())
    {
        return b;
    }
    if (b.empty())
    {
        return a;
    }
    vector<Pnt> c{a[0] + b[0]};
    for (unsigned i = 0; i + 1 < a.size(); ++i)
    {
        a[i] = a[i + 1] - a[i];
    }
    for (unsigned i = 0; i + 1 < b.size(); ++i)
    {
        b[i] = b[i + 1] - b[i];
    }
    a.pop_back(), b.pop_back();
    c.resize(a.size() + b.size() + 1);
    merge(a.begin(), a.end(), b.begin(), b.end(), c.begin() + 1, [](const Pnt &a, const Pnt &b)
          { return (a ^ b) > 0; });
    for (unsigned i = 1; i < c.size(); ++i)
    {
        c[i] = c[i] + c[i - 1];
    }
    return c;
}

int n, m;
Vec p[N];

signed main()
{
    cin.tie(0)->sync_with_stdio(false), cout.setf(ios::fixed), cout.precision(10);

    int T;
    cin >> T;
    for (int _ = 1; _ <= T; ++_)
    {
        cin >> n >> m;
        for (int i = 0; i < n; ++i)
        {
            cin >> p[i][0] >> p[i][1];
            p[i] = {p[i][0] - p[i][1], p[i][0] + p[i][1]};
        }
        db res = 0;
        for (int w = 0; w <= 3 && w <= m; ++w)
        {
            int l = m - w, k0 = (l + 3) / 4, k1 = (l + 2) / 4, k2 = (l + 1) / 4, k3 = l / 4;
            vector<Vec> A, B, C, D;
            if (k0 == 0)
            {
                A.push_back(O);
            }
            else
            {
                for (int i = 0; i < n; ++i)
                {
                    A.push_back(p[i] * k0);
                }
            }
            if (k1 == 0)
            {
                B.push_back(O);
            }
            else
            {
                for (int i = 0; i < n; ++i)
                {
                    B.push_back(Vec{p[i][1], -p[i][0]} * k1);
                }
            }
            if (k2 == 0)
            {
                C.push_back(O);
            }
            else
            {
                for (int i = 0; i < n; ++i)
                {
                    C.push_back(Vec{-p[i][0], -p[i][1]} * k2);
                }
            }
            if (k3 == 0)
            {
                D.push_back(O);
            }
            else
            {
                for (int i = 0; i < n; ++i)
                {
                    D.push_back(Vec{-p[i][1], p[i][0]} * k3);
                }
            }
            A = convex_hull(A), B = convex_hull(B), C = convex_hull(C), D = convex_hull(D);
            auto AB = minkowski_sum(A, B), CD = minkowski_sum(C, D);
            auto ABCD = minkowski_sum(AB, CD);
            for (auto pt : ABCD)
            {
                res = max(res, dist(pt, O));
            }
        }
        cout << "Case #" << _ << ": " << res << '\n';
    }

    return 0;
}
```
:::
