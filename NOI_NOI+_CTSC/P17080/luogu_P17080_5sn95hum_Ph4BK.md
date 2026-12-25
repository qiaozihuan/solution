这是本蒟蒻的第一篇题解，望各位dalao多加指教orz

提供一种基于**线性递推数列通项公式**与**二次扩域上的四则运算**的做法。相比转移矩阵的做法，个人认为这种思路或许更加直接。~~至于 bostan-mori，本蒟蒻闻所未闻。~~

---

那么，首先让我们愉快地推导公式。

根据题意，对于数列$\{f_i\}_{i \geq 0}$，有递推公式
$$
f_{i + 2} = pf_{i + 1} + qf_i
$$
于是，我们可以列出该递推式对应的特征方程：
$$
x^2 - px - q = 0
$$
由于$p, q \geq 1$，该特征方程不会有重根。我们可以解出它的两个特征根$x_{1, 2} = \frac{p \pm \sqrt{p^2+4q}}{2}$。

于是，可以写出数列通项公式：
$$
f_i = Ax_1^i + Bx_2^i,\ \forall i \geq 0
$$
其中，$A$和$B$可以用数列前两项解出：
$$
\begin{cases}
A + B = a\\
Ax_1 + Bx_2 = b
\end{cases}
$$
解得$A = \frac{-x_2a+b}{x_1-x_2},\ B = \frac{x_1a-b}{x_1-x_2}$。

本题需要计算$pq\sum_{0 \leq i, j, i+j \leq n}f_if_j$，其中$\sum_{0 \leq i, j, i+j \leq n}f_if_j = \sum_{k=0}^{n}\sum_{i+j=k}f_if_j$。

我们先固定$k$，计算内层求和：
$$
\begin{align}
\nonumber \sum_{i+j=k}f_if_j &= \sum_{i+j=k}(Ax_1^i+Bx_2^i)(Ax_1^j+Bx_2^j)\\
\nonumber &= \sum_{i+j=k}(A^2x_1^k+B^2x_2^k+ABx_1^ix_2^j+ABx_1^jx_2^i)\\
\nonumber &= A^2(k+1)x_1^k+B^2(k+1)x_2^k+2AB\sum_{i+j=k}x_1^ix_2^j\\
\nonumber &= A^2(k+1)x_1^k+B^2(k+1)x_2^k+2AB\frac{x_1^{k+1}-x_2^{k+1}}{x_1-x_2}
\end{align}
$$
接着进行外层求和：
$$
\begin{align}
\nonumber \sum_{k=0}^{n}\sum_{i+j=k}f_if_j &= \sum_{k=0}^{n}A^2(k+1)x_1^k+B^2(k+1)x_2^k+2AB\frac{x_1^{k+1}-x_2^{k+1}}{x_1-x_2}\\
\nonumber &= A^2\sum_{k=0}^{n}(k+1)x_1^k+B^2\sum_{k=0}^{n}(k+1)x_2^k\\
\nonumber &+\frac{2AB}{x_1-x_2}(\frac{x_1^{n+2}-x_1}{x_1-1}-\frac{x_2^{n+2}-x_2}{x_2-1})
\end{align}
$$
这里碰到了一个有点棘手的求和$\sum_{k=0}^{n}(k+1)x^k$，可以通过错位相减解决。将这个求和记为S：
$$
\begin{align}
\nonumber S &= x^0 + &2x^1 &+ 3x^2 &+ \cdots &+ (n+1)x^n\\
\nonumber xS &= &x^1 &+2x^2 &+ \cdots &+ nx^n + (n+1)x^{n+1}
\end{align}
$$
两式相减，可得：
$$
\begin{align}
\nonumber (x-1)S &= (n+1)x^{n+1} - \sum_{i=0}^{n}x^i\\
\nonumber &= (n+1)x^{n+1} - \frac{x^{n+1}-1}{x-1}
\end{align}
$$
带入原式，可得：
$$
\begin{align}
\nonumber \sum_{k=0}^{n}\sum_{i+j=k}f_if_j &= A^2\frac{(n+1)x_1^{n+2}-(n+2)x_1^{n+1}+1}{(x_1-1)^2}\\
\nonumber &+B^2\frac{(n+1)x_2^{n+2}-(n+2)x_2^{n+1}+1}{(x_2-1)^2}\\
\nonumber &+\frac{2AB}{x_1-x_2}(\frac{x_1^{n+2}-x_1}{x_1-1}-\frac{x_2^{n+2}-x_2}{x_2-1})
\end{align}
$$
上式乘以$pq$即为最终答案。

---

接下来，考虑如何计算这个式子。之前特征根$x_{1,2}$引入了无理数，如果直接进行浮点运算会带来无法接受的误差。不过，如果将$p^2+4q$记为$\Delta$，可以发现本题的所有计算都在模域$F_{998244353}$的二次扩域$F_{998244353}(\sqrt{\Delta})$上进行。直观地说，就是$\{a+b\sqrt{\Delta}|a, b\in\mathbb{Q}\}$对四则运算封闭。本题要求对$998244353$取模也没关系，计算系数$a, b$时，加减法和乘法直接进行整数上的加减法和乘法，再模$998244353$即可；进行除法时，转化为计算被除数与除数乘法逆元之积即可。

具体实现时，首先算出 `Delta`，然后实现$F_{998244353}(\sqrt{\Delta})$上的四则运算以及快速幂，最后代入那一坨式子即可，时间复杂度为$O(\lg{n})$。代码如下：

```cpp
#include <iostream>
using namespace std;
const int MOD = 998244353;
typedef long long ll;
typedef pair<ll, ll> alg;
ll Delta;

inline alg algReg(alg x) {
    return {((x.first % MOD) + MOD) % MOD, ((x.second % MOD) + MOD) % MOD};
}

inline alg algAdd(alg x, alg y) {
    return algReg({x.first + y.first, x.second + y.second});
}

inline alg algSub(alg x, alg y) {
    return algReg({x.first - y.first, x.second - y.second});
}

inline alg algMult(alg x, alg y) {
    x = algReg(x), y = algReg(y);
    alg ans;
    ans.first = (x.first * y.first) % MOD;
    ans.first += (((x.second * y.second) % MOD) * Delta) % MOD;
    ans.first %= MOD;
    ans.second = ((x.first * y.second) % MOD + (x.second * y.first) % MOD) % MOD;
    return ans;
}

ll llQpow(ll x, ll power) {
    x %= MOD;
    ll ans = 1;
    for (; power; power >>= 1, (x *= x) %= MOD)
    	if (power & 1) (ans *= x) %= MOD;
    return ans;
}

ll llInv(ll x) {
    return llQpow(x, MOD - 2);
}

alg algDiv(alg x, alg y) {
    x = algReg(x), y = algReg(y);
    alg ans = algMult(x, {y.first, -y.second});
    ll tmp = (y.first * y.first % MOD - ((y.second * y.second) % MOD * Delta) % MOD + MOD) % MOD;
    tmp = llInv(tmp);
    ans = algMult(ans, {tmp, 0});
    return ans;
}

alg algQpow(alg x, ll power) {
    x = algReg(x);
    alg ans = {1, 0};
    for (; power; power >>= 1, x = algMult(x, x))
        if (power & 1) ans = algMult(ans, x);
    return ans;
}

int main() {
    ll T, a, b, p, q, n;
    cin >> T;
    while (T--) {
        cin >> a >> b >> p >> q >> n;
        Delta = ((p * p) % MOD + (4 * q) % MOD) % MOD;
        alg x1 = algDiv({p, 1}, {2, 0});
        alg x2 = algDiv({p, -1}, {2, 0});
        alg A = algDiv(algAdd(algMult(x2, {-a, 0}), {b, 0}), {0, 1});
        alg B = algDiv(algAdd(algMult(x1, {a, 0}), {-b, 0}), {0, 1});
        alg x1_pow_na1 = algQpow(x1, n + 1);
        alg x2_pow_na1 = algQpow(x2, n + 1);
        alg ans1 = algMult(algQpow(A, 2), algDiv(algAdd(algMult(x1_pow_na1, algSub(algMult({n + 1, 0}, x1), {n + 2, 0})), {1, 0}), algQpow(algSub(x1, {1, 0}), 2)));
        alg ans2 = algMult(algQpow(B, 2), algDiv(algAdd(algMult(x2_pow_na1, algSub(algMult({n + 1, 0}, x2), {n + 2, 0})), {1, 0}), algQpow(algSub(x2, {1, 0}), 2)));
        alg ans3 = algSub(algDiv(algMult(x1, algSub(x1_pow_na1, {1, 0})), algSub(x1, {1, 0})),
                          algDiv(algMult(x2, algSub(x2_pow_na1, {1, 0})), algSub(x2, {1, 0})));
        ans3 = algMult(ans3, algDiv(algMult(algMult(A, B), {2, 0}), {0, 1}));
        alg ans = algAdd(algAdd(ans1, ans2), ans3);
        ans = algMult(ans, {p * q, 0});
        cout << ans.first << '\n';
    }
    return 0;
}
```

该做法常数比转移矩阵中$5\times5$矩阵乘法更小，不会被卡常，所有测试点均在600ms以内。Subtask #3 和 Subtask #4 的评测结果如下：

![评测结果](https://cdn.luogu.com.cn/upload/image_hosting/yma9hf9s.png)

---

p.s. 本题公式推导计算量巨大，本蒟蒻月赛时不小心写错了一个符号，苦呀西_(:3 」∠)_
