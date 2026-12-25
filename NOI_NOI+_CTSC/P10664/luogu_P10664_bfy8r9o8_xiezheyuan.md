## 简要题意

给定 $n,k,p$，计算：

$$
\sum_{i=0}^{\lfloor\frac{n}{k}\rfloor} \binom{n}{ik} \mathrm{fib}(i) \pmod{p}
$$

其中 $\mathrm{fib}(i)$ 表示 Fibonacci 数列，定义为 $\mathrm{fib}(0)=\color{red}\mathbf{1}\color{default}, \mathrm{fib}(1)=1, \mathrm{fib}(n)=\mathrm{fib}(n-1)+\mathrm{fib}(n-2)$。

$T$ 组数据，$1\leq T\leq 20,1\leq n\leq 10^{18},1\leq k\leq 2\times 10^4,1\leq p\leq 10^9,p\in\mathbb{P},k\mid p-1$。

## 思路

考虑我们如何求 Fibonacci 数列的，经典求法是矩阵快速幂：

$$
\mathrm{fib}(n)=\left(\begin{bmatrix}1&1\end{bmatrix}\cdot \begin{bmatrix}1&1\\1&0\end{bmatrix}^n\right)_{12}
$$

那么我们可以改为求：

$$
\sum_{i=0}^{\lfloor\frac{n}{k}\rfloor}\binom{n}{ik}\left(\begin{bmatrix}1&1\end{bmatrix}\cdot \begin{bmatrix}1&1\\1&0\end{bmatrix}^i\right)=\begin{bmatrix}1&1\end{bmatrix}\sum_{i=0}^{\lfloor\frac{n}{k}\rfloor} \binom{n}{ik}\begin{bmatrix}1&1\\1&0\end{bmatrix}^i
$$

接下来就是平凡的推式子了：

$$
\begin{aligned}
&\sum_{i=0}^{\lfloor\frac{n}{k}\rfloor} \binom{n}{ik}\begin{bmatrix}1&1\\1&0\end{bmatrix}^i\\
=&\sum_{i=0}^{n}\binom{n}{i}\begin{bmatrix}1&1\\1&0\end{bmatrix}^i[k\mid i]\\
=&\frac{1}{k}\sum_{i=0}^{n}\binom{n}{i}\begin{bmatrix}1&1\\1&0\end{bmatrix}^i\sum_{j=0}^{k-1} \omega_k^{ij}\\
=&\frac{1}{k}\sum_{j=0}^{k-1}\sum_{i=0}^{n}\binom{n}{i}\left(\omega_k^{j}\begin{bmatrix}1&1\\1&0\end{bmatrix}\right)^i\\
=&\frac{1}{k}\sum_{j=0}^{k-1}\left(\begin{bmatrix}1&0\\0&1\end{bmatrix}+\omega_k^{j}\begin{bmatrix}1&1\\1&0\end{bmatrix}\right)^n
\end{aligned}
$$

使用矩阵快速幂实现，时间复杂度 $O(k\log n)$。最后我们还需要找出有限域 $\mathbb{Z}/p\mathbb{Z}$ 中的本原单位根 $\omega_k$。只需要找到一个模 $p$ 意义下原根 $g$，就可以计算 $g^{\frac{p-1}{k}}$ 并用它替代 $k$ 次本原单位根。寻找原根的时间复杂度是 $O(\sqrt{p}+g_{\min}(p)\omega(p-1)\log p)$。

- 根据 [Hardy–Ramanujan Theorem](https://en.wikipedia.org/wiki/Hardy%E2%80%93Ramanujan_theorem)，$\omega(p-1)$ 平均规模为 $O(\log \log p)$，值得注意点是，最大值为 $O(\frac{\log p}{\log\log p})$。
- 如果你承认 GRH，那么根据 [Shoup, V. (1992). Searching for primitive roots in finite fields. Mathematics of Computation, 58(197), 369-380](https://www.ams.org/journals/mcom/1992-58-197/S0025-5718-1992-1106981-9/S0025-5718-1992-1106981-9.pdf) 的结果，$g_{\min}(p)\sim o(\log^6 p)$。
- [Kevin J. McGown, Jonathan P. Sorenson Computation of the least primitive root](https://arxiv.org/abs/2206.14193) 给出了当 $1\leq p\leq 10^9$ 时，$g_{\min}(p)\leq 151$。

## 代码

```cpp
#include <bits/stdc++.h>
#define _all(x) std::begin(x), std::end(x)
using std::cin, std::cout;

int mod;
int A(int x, int y){ return (x + y) >= mod ? (x + y - mod) : (x + y); }
int S(int x, int y){ return (x - y) < 0 ? (x - y + mod) : (x - y); }
int M(int x, int y){ return 1ll * x * y % mod; }
int P(int x, int y){ int ans = 1; for(;y;x=M(x,x),y>>=1) if(y & 1) ans = M(ans, x); return ans; }

template<int N>
struct matrix {
    int a[N][N], n, m;
    matrix(int n, int m) : n(n), m(m) { memset(a, 0, sizeof(a)); }
    int* operator[](int i){ return a[i]; }
    const int* operator[](int i) const { return a[i]; }
    matrix operator+(const matrix& b){
        matrix c(n, m);
        for(int i=0;i<n;i++) for(int j=0;j<m;j++) c[i][j] = A(a[i][j], b[i][j]);
        return c;
    }
    matrix operator*(int b){
        matrix c(n, m);
        for(int i=0;i<n;i++) for(int j=0;j<m;j++) c[i][j] = M(a[i][j], b);
        return c;
    }
    matrix operator*(const matrix& b){
        matrix c(n, b.m);
        for(int i=0;i<n;i++){
            for(int k=0;k<m;k++) for(int j=0;j<b.m;j++) c[i][j] = A(c[i][j], M(a[i][k], b[k][j]));
        }
        return c;
    }
    static matrix idt(int n){ matrix I(n, n); for(int i=0;i<n;i++) I[i][i] = 1; return I; }
    template<class T> matrix operator^(T x){
        matrix ans = idt(n), a = *this;
        for(;x;x>>=1,a=a*a) if(x & 1) ans = ans * a;
        return ans;
    }
};

namespace solution {
    using i64 = int64_t;
    i64 n; int k;
    std::basic_string<int> mp;
    using matrix = ::matrix<2>;
    void solve(){
        cin >> n >> k >> mod; int tmp = mod - 1, g = 2;
        for(int i=2;i*i<=tmp;i++) if(!(tmp % i)){ mp += i; while(!(tmp % i)) tmp /= i; }
        if(tmp > 1) mp += tmp;
        for(;;g++) if(std::all_of(_all(mp), [=](int x){ return P(g, (mod - 1) / x) != 1; })) break;
        matrix ret(2, 2), idt = matrix::idt(2), mat(2, 2);
        mat[0][0] = mat[0][1] = mat[1][0] = 1;
        int omega = P(g, (mod - 1) / k);
        for(int i=0;i<k;i++){
            matrix tmp = idt + mat * P(omega, i);
            ret = ret + (tmp ^ n);
        }
        cout << M(A(ret[0][1], ret[1][1]), P(k, mod - 2)) << '\n';
    }
    void clear(){ mp.clear(); }
}

signed main(){
    std::ios::sync_with_stdio(false);
    cin.tie(nullptr), cout.tie(nullptr);
    int T = 1; cin >> T;
    while(T--) solution::solve(), solution::clear();
    return 0;
}

// [P_10664_BZOJ_3328_PYXFIB.cpp] Think twice, code once.
// Written by xiezheyuan
```
