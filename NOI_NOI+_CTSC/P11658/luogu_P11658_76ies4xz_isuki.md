前面的 $\mathcal{O}\left(n^2\right)$ 部分简单提一下。

首先简化一下这个给定的~~司马~~条件，瞪眼不难看出，如果存在 $i\neq j$ 使得 $B_i\operatorname{xor}B_{i+1}=B_j\operatorname{xor}B_{j+1}$，那么这个 $A$，$H$ 一定是不合法的，特别注意样例 2 提醒我们对于 $H_i=1$ 的 $i$ 不会影响答案。所以不妨考虑如何用 $H$ 去生成 $A$，设 $dp\left(i,j,0/1\right)$ 表示前 $i$ 个中存在 $j$ 个有效的 $A_i\operatorname{xor}A_{i+1}$，$H_i=0/1$ 的方案数，容易写出转移方程：

$$dp\left(i+1,j+1,0\right)\gets dp\left(i,j,0\right)*\left(2^k-j\right)$$
$$dp\left(i+1,j,1\right)\gets dp\left(i,j,0\right)*2^k$$
$$dp\left(i+1,j,0\right)\gets dp\left(i,j,1\right)*2^k$$
$$dp\left(i+1,j,1\right)\gets dp\left(i,j,1\right)*2^k$$

然后观察到只有 $00$ 相连时转移比较特殊，不难看出，假设 $H$ 中有 $x$ 个 $00$ 相连，那么这个 $H$ 对总方案数的贡献就是 $\frac{2^{k\left(n-x-1\right)}\left(2^k!\right)}{\left(2^k-x\right)!}$，所以问题就转到对所有 $H$ 中的 $x$ 计数。

~~然后你会发现这东西司马难做~~，于是你想起了 [[ABC260Ex] Colorfulness](https://www.luogu.com.cn/problem/AT_abc260_h) 这道题，你发现如果把 $1$ 看成不同的数字，这两个东西几乎仅有 $0$ 的个数是不确定的一点区别，于是你尝试写了一下答案的至少有 $m$ 个位置为 $00$ 的方案数的生成函数生成函数，简单讲就是枚举一下 $0$ 的个数，就是这个东西：

$$F\left(x\right)=1+\sum\limits_{i=1}^n\sum_{j=0}^{i-1}\binom{n-j}{i-j}\binom{i-1}{j}x^j$$

你尝试变换一下求和顺序。

$$=1+\sum\limits_{j=0}^{n-1}\frac{\left(n-j\right)!x^j}{j!}\sum\limits_{i=j+1}^n\frac{\left(i-1\right)!}{\left(n-i\right)!}\frac{1}{\left(i-1-j\right)!\left(i-j\right)!}$$

然后你发现这个东西怎么看怎么可以卷积。

$$=1+\sum\limits_{j=0}^{n-1}\frac{\left(n-j\right)!x^j}{j!}\sum\limits_{x-y=j}\frac{x!}{\left(n-x-1\right)!y!(y+1)!}$$

然后经典套路。

$$=1+\sum\limits_{j=0}^{n-1}\frac{\left(n-j\right)!x^j}{j!}\sum\limits_{x+(n-y)=n+j }\frac{x!}{\left(n-x-1\right)!y!(y+1)!}$$

然后根据二项式定理得到恰好的生成函数 $G\left(x\right)$，然后就做完了，一共两次 $NTT$，还挺简单了，~~然而比赛中我推这个式子推了快 2 个小时，然后 T4 没时间调了，喜提 400pts~~。

~~~cpp
#include <bits/stdc++.h>

using namespace std;

inline int read()
{
    int res = 0, ch = getchar();
    for (; !isdigit(ch); ch = getchar())
        ;
    for (; isdigit(ch); ch = getchar())
        res = (res << 3) + (res << 1) + (ch & 15);
    return res;
}

typedef long long i64;

const int P = 998244353, inv2 = P + 1 >> 1;

inline int add(int x, int y)
{
    return x + y >= P ? x + y - P : x + y;
}

inline int sub(int x, int y)
{
    return x >= y ? x - y : x - y + P;
}

inline int mul(int x, int y)
{
    return (i64)x * y % P;
}

template<class ...Args>
inline int mul(int x, Args... args)
{
    return mul(x, mul(args...));
}

inline int qpow(int x, int y)
{
    int res = 1;
    while (y)
    {
        if (y & 1)
            res = mul(res, x);
        x = mul(x, x);
        y >>= 1;
    }
    return res;
}

namespace polynomial
{
    const int N = (1 << 21) + 5;
    typedef int poly_t[N];

    void NTT(int n, int on, int* F)
    {
        static int rev[N];
        for (int i = 1; i < n; ++i)
        {
            rev[i] = rev[i >> 1] >> 1 | (i & 1) * (n >> 1);
            if (i < rev[i])
                swap(F[i], F[rev[i]]);
        }
        for (int m = 2; m <= n; m <<= 1)
        {
            int wn = qpow(3, (P - 1) / m);
            for (int i = 0; i < n; i += m)
            {
                int w = 1;
                for (int j = i; j < i + m / 2; ++j)
                {
                    int x = F[j], y = mul(F[j + m / 2], w);
                    F[j] = add(x, y);
                    F[j + m / 2] = sub(x, y);
                    w = mul(w, wn);
                }
            }
        }
        if (on == -1)
        {
            int inv = qpow(n, P - 2);
            reverse(F + 1, F + n);
            for (int i = 0; i < n; ++i)
                F[i] = mul(F[i], inv);
        }
    }
};

typedef vector<int> poly;

inline int upper(int n)
{
    int m = 1;
    while (m < n)
        m <<= 1;
    return m;
}

poly operator*(const poly& F, const poly& G)
{
    static polynomial::poly_t A, B;
    int n = F.size() + G.size() - 1, m = upper(n);
    fill(A, A + m, 0);
    fill(B, B + m, 0);
    copy(F.begin(), F.end(), A);
    copy(G.begin(), G.end(), B);
    polynomial::NTT(m, 1, A);
    polynomial::NTT(m, 1, B);
    for (int i = 0; i < m; ++i)
        B[i] = mul(A[i], B[i]);
    polynomial::NTT(m, -1, B);
    return poly(B, B + n);
}

const int N = 1e6 + 5;

int n, k, fac[N], ifac[N];

int main()
{
    n = read(), k = qpow(2, read());
    fac[0] = 1;
    for (int i = 1; i <= n; ++i)
        fac[i] = mul(fac[i - 1], i);
    ifac[n] = qpow(fac[n], P - 2);
    for (int i = n; i >= 1; --i)
        ifac[i - 1] = mul(ifac[i], i);
    poly A(n), B(n + 1), C(n), D(n + 1);
    for (int i = 0; i < n; ++i)
        A[i] = mul(fac[i], ifac[n - i - 1]);
    for (int i = 0; i < n; ++i)
        B[n - i] = mul(ifac[i], ifac[i + 1]);
    A = A * B;
    for (int i = 0; i < n; ++i)
        C[i] = mul(A[i + n], fac[n - i], ifac[i]);
    C[0] = add(C[0], 1);
    for (int i = 0; i < n; ++i)
        C[i] = mul(C[i], fac[i]);
    for (int i = 0; i <= n; ++i)
        D[n - i] = mul((i & 1) ? P - 1 : 1, ifac[i]);
    C = C * D;
    int ans = 0;
    for (int i = 0, w = 1; i < n; ++i)
    {
        ans = add(ans, mul(C[i + n], qpow(k, n - i), ifac[i], w));
        w = mul(w, k - i);
    }
    printf("%d\n", mul(ans, qpow(qpow(k, P - 2), n)));
    return 0;
}
~~~
