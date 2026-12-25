:::info[虚数简单运算]
$$(a + b i) + (c + d i) = a + c + (b + d) i$$
$$(a + b i) (c + d i) = a c - b d + (a d + b c) i$$
$$\frac {a + b i} {c + d i} = \frac {(a + b i) (c - d i)} {(c + d i) (c - d i)} = \frac {a c + b d + (b c - a d) i} {c ^ 2 + d ^ 2}$$
$$(a + b i) \bmod (c + d i) = a + b i - \lfloor \frac {a + b i} {c + d i} \rfloor (c + d i)$$
:::

先化简原式。
$$\begin{aligned} M & = \vert (a ^ 2 + b ^ 2) (p ^ 2 + q ^ 2) + (c ^ 2 + d ^ 2) (r ^ 2 + s ^ 2) + 2 (a c + b d) (p r - q s) + 2 (b c - a d) (p s + q r) \vert \\ & = \vert a ^ 2 p ^ 2 + a ^ 2 q ^ 2 + b ^ 2 p ^ 2 + b ^ 2 q ^ 2 + c ^ 2 r ^ 2 + c ^ 2 s ^ 2 + d ^ 2 r ^ 2 + d ^ 2 s ^ 2 + 2 a c p r - 2 a c q s + 2 b d p r - 2 b d q s + 2 b c p s + 2 b c q r - 2 a d p s - 2 a d q r \vert \\ & = (a p + b q + c r - d s) ^ 2 + (-a q + b p + c s + d r) ^ 2 \end{aligned}$$
注意到有 $\vert a + b i \vert = \sqrt {a ^ 2 + b ^ 2}$，因此 $\vert a + b i \vert ^ 2 = a ^ 2 + b ^ 2$，于是
$$\begin{aligned} M & = \vert (a p + b q + c r - d s) + (- a q + b p + c s + d r) i \vert \\ & = \vert (a p + b q + (b p - a q) i) + (c r - d s + (c s + d r) i) \vert  \\ & = \vert (a + b i) (p - q i) + (c + d i) (r + s i) \vert \end{aligned}$$
发现这是个 exgcd 的形式，考虑直接套板子，重载运算符即可。

:::success[Code]{open}
```cpp
#include <iostream>
#include <cmath>
using namespace std;
using ll = long long;
using ld = long double;

struct node {
    ll x, y;
    node (ll xx = 0, ll yy = 0) {x = xx, y = yy;}

    inline bool operator == (node b) {return x == b.x && y == b.y;}
    inline node operator - (node b) {return {x - b.x, y - b.y};}
    inline node operator * (node b) {return {x * b.x - y * b.y, x * b.y + y * b.x};}
    inline node operator / (node b) {
        ld x_ = (ld)(x * b.x + y * b.y) / (b.x * b.x + b.y * b.y), y_ = (ld)(y * b.x - x * b.y) / (b.x * b.x + b.y * b.y);
        return {round(x_), round(y_)};
    }
    inline node operator % (node b) {return *this - (*this / b) * b;}
};

node x, y;
ll m;

inline void exgcd(node a, node b) {
    if (b == node(0ll, 0ll)) return m = a.x * a.x + a.y * a.y, x = node(0ll, 1ll), y = node(0ll, 0ll), void();
    exgcd(b, a % b);
    node t = x;
    x = y, y = t - a / b * y;
}

int main() {
    ll a, b, c, d;
    cin >> a >> b >> c >> d;
    node a_ = {a, b}, b_ = {c, d};
    exgcd(a_, b_);
    cout << x.x << ' ' << -x.y << ' ' << y.x << ' ' << y.y << ' ' << m << '\n';
    return 0;
}
```
:::
