cute。

---

本质上可以将此题分成两个部分。

###  $\mathbf 1.$ 合并代价

代价为两种代价乘起来的并不好（或是不能）算生成树，我们考虑将两个代价之和转化为对每一条便来说的代价之和。

那么这一部分可以直接看作一个莫反，直接使用莫反老套路。

$$
\begin{align*}
&= \sum_{T \subseteq E, |T| = n - 1} \sum _{i \in T} w_i \times \gcd_{i \in T} w_i\\
&= \sum_{T \subseteq E, |T| = n - 1}\sum _{i \in T} w_i \times \sum_{d | \gcd_{i \in T} w_i} \varphi(d)\\
&= \sum_{d = 1} ^ {N} \varphi(d) \sum _ {T \subseteq E, |T| = n - 1} \left[ d \mid \gcd_{i \in T} w_i \right] \sum_{i \in T} w_i
\end{align*}\\
$$

就结束了，预处理 $\varphi$ 函数，枚举 $d$ 加入所有边权为 $d$ 的倍数的边，以 $w_i$ 为边权找所有最小生成树权值和。

### $\mathbf 2.$ 最小生成树权值和

**矩阵树算法**，一个高级的人发明的高级算法可以将线代和图论生成树结合起来，凡人不懂。

运用了机构老师讲的高妙的乘法转加法做法。

::::info[乘法转加法]{open}
记 $x(a_k, a_{k - 1}, \dots, a_0)$ 为多项式 $\sum_{i = 0} ^ {k} a_k \times x ^ k$。

那么：

$$
x(a, 1) \times x(b, 1) = x(a b, a + b, 1)
$$

忽略二次项答案就是 $x(a + b, 1)$，所以可以用仅保留常数项和一次项的多项式实现乘法转加法。
::::

正常的矩阵树算法是求解：

$$
\sum_{T \subseteq E, |T| = n - 1} \prod _ {i \in T} w_i
$$

实际上我们要求：

$$
\sum_{T \subseteq E, |T| = n - 1} \sum _ {i \in T} w_i
$$

区别就在累乘和累加，考虑把 $w_i$ 替换成多项式 $x(w_i, 1)$。

最后直接上矩阵树算法即可。

---

::::info[代码]

看的必要不大吧。

```cpp
#include <bits/stdc++.h>
#define int        long long
#define pii        pair< int, int >
#define L(i, a, b) for (register int i = (a); i <= (b); i++)
#define R(i, a, b) for (register int i = (a); i >= (b); i--)
#define FRE(x)     freopen(x ".in", "r", stdin), freopen(x ".out", "w", stdout)
#define ALL(x)     x.begin(), x.end()
using namespace std;

inline int cmax(int &x, int c) { return x = max(x, c); }
inline int cmin(int &x, int c) { return x = min(x, c); }

int _test_ = 1, cas;

namespace code {
    const int N = 35, M = 905, K = 1.6e5 + 5, P = 998244353;
    struct edge {
        int u, v, w;
    } e[M];
    int qpow(int x, int y) { // 快速幂
        if (y == 0) return 1;
        int t = qpow(x, y / 2);
        t = t * t % P;
        if (y & 1) return t * x % P;
        return t;
    }
    int inv(int x) { return qpow(x, P - 2); } // 逆元
    int n, m, phi[K], p[K], cedge[K], cnt; // 点数、边数、欧拉函数、质数、每一个d会加入多少边、质数个数
    bool ipr[K]; // 是否是质数
    struct poly { // 形如 x1 x + x0 的多项式
        int x0, x1;
        poly() { x0 = x1 = 0; }
        poly(int x, int y) { x0 = (x % P + P) % P, x1 = (y % P + P) % P; }
    };
    poly L[N][N];
    poly operator+(poly x, poly y) {
        return poly((x.x0 + y.x0) % P, (x.x1 + y.x1) % P);
    }
    poly operator-(poly x, poly y) {
        return poly((x.x0 - y.x0 + P) % P, (x.x1 - y.x1 + P) % P);
    }
    poly operator+=(poly &x, poly y) { return x = x + y; }
    poly operator-=(poly &x, poly y) { return x = x - y; }
    poly operator*(poly x, poly y) {
        return poly(x.x0 * y.x0 % P, (x.x1 * y.x0 % P + y.x1 * x.x0 % P) % P);
    }
    poly operator/(poly x, poly y) {
        int q = inv(y.x0);
        return poly(x.x0 * q % P, (x.x1 * y.x0 % P - x.x0 * y.x1 % P + P) % P *
                                      q % P * q % P);
    }
    poly gauss(int n) { // 高斯消元
        poly ans(1, 0);
        bool r = 0;
        L(i, 1, n) {
            if (! L[i][i].x0) {
                L(j, i + 1, n) if (L[j][i].x0) {
                    swap(L[i], L[j]), r = ! r;
                    break;
                }
            }
            L(j, i + 1, n) {
                poly r = L[j][i] / L[i][i];
                L(k, i, n) { L[j][k] = L[j][k] - (L[i][k] * r); }
            }
        }
        L(i, 1, n) ans = ans * L[i][i];
        return r ? poly(0, 0) - ans : ans;
    }

    void init() {
        phi[1] = ipr[1] = 1;
        L(i, 2, K - 5) {
            if (! ipr[i]) p[++cnt] = i, phi[i] = i - 1;
            for (int j = 1; j <= cnt && p[j] * i <= K - 5; j++) {
                ipr[p[j] * i] = 1;
                if (i % p[j] == 0) {
                    phi[p[j] * i] = phi[i] * p[j];
                    break;
                }
                phi[p[j] * i] = phi[i] * (p[j] - 1);
            }
        }
    }
    void clear() {}
    void solve() {
        cin >> n >> m;
        int t = 0;
        L(i, 1, m) cin >> e[i].u >> e[i].v >> e[i].w, cmax(t, e[i].w);
        L(i, 1, m) {
            int t = e[i].w, s = sqrt(t) + 1;
            L(j, 1, s) { // 处理
                if (t % j == 0) {
                    cedge[j]++;
                    if (j * j != t) cedge[t / j]++;
                }
            }
        }
        int ans = 0;
        L(d, 1, t) { // 枚举
            if (cedge[d] < n - 1) continue;
            memset(L, 0, sizeof(L));
            L(i, 1, m)
            if (e[i].w % d == 0)
                L[e[i].u][e[i].v] -= poly(1, e[i].w),
                    L[e[i].v][e[i].u] -= poly(1, e[i].w);
            L(i, 1, m)
            if (e[i].w % d == 0)
                L[e[i].u][e[i].u] += poly(1, e[i].w),
                    L[e[i].v][e[i].v] += poly(1, e[i].w);
            ans = (ans + phi[d] * gauss(n - 1).x1 % P) % P; // 统计
        }
        cout << ans << "\n";
    }
}  // namespace code

signed main() {
    ios::sync_with_stdio(0);
    cin.tie(0), cout.tie(0);
    //	cin >> _test_;
    code::init();
    while (++cas <= _test_) code::clear(), code::solve();
    return 0;
}

```

::::
