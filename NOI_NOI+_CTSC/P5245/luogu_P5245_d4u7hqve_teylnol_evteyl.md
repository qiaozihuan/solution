# 前置知识 FFT

## 复数与单位根

定义 $i^2=-1$，复数是形如 $a+bi$（$a,b\in R$）的数，其中 $a$ 是实部（$Re(a+bi)=a$），$b$ 是虚部（$Im(a+bi)=b$）。

运算：

- $(a+bi) \pm (c+di)=(a\pm c)+(b\pm d)i$。
- $(a+bi)(c+di)=(ac-bd)+(ad+bc)i$。
- $\dfrac{a+bi}{c+di}=\dfrac{(ac-bd)+(ad+bc)i}{c^2-d^2}$。

一个复数对应一个复平面上的点，所以也可以用幅角 $\theta$ 和模长 $r$ 确定一个复数。

欧拉公式 $e^{i\theta}=\cos\theta+i\sin\theta$。所以也可以用 $re^{i\theta}$ 表示一个复数。

此时复数加减可以看作向量加减，复数乘法可以看作模长相乘、幅角相加。

当 $r=1$ 构成复平面上单位圆，$\omega_n=\cos\left(\dfrac{2\pi}{n}\right)+i\sin\left(\dfrac{2\pi}{n}\right)$ 是单位根，表示单位圆上第一个 $n$ 等分点。

单位根性质：

- $\omega_{2n}^{2k}=\omega_n^k$。
- $\omega_{2n}^k=-\omega_{2n}^{n+k}$。

## 思想

基于乘法分配律的算法优化是比较困难的，但是如果用点值表示多项式，乘法运算只需要对应横坐标的点值相乘即可，所以可以考虑使用一组特殊的横坐标，快速进行求值和插值。FFT 中，我们选择 $n=2^m$ 的单位根 $\omega_n^{k}$。

## 求值

把多项式奇偶分组，则 $A(x)=A_0(x)+xA_1(x)$，根据单位根的性质，对 $0\le k<n$：

- $A(\omega_{2n}^k)=A_0(\omega_n^k)+\omega_{2n}^kA_1(\omega_n^k)$。
- $A(\omega_{2n}^{k+n})=A_0(\omega_n^k)-\omega_{2n}^kA_1(\omega_n^k)$。

可以分治进行，时间复杂度 $O(n\log n)$。

## 插值

$$b_i=\sum_{j=0}^{n-1}a_j\omega_n^{ij}\Longleftrightarrow a_i=\dfrac 1 n\sum_{j=0}^{n-1}b_j\omega_n^{-ij}$$

证明：

$$
\begin{aligned}
\dfrac 1 n\sum_{j=0}^{n-1}b_j\omega_n^{-ij} &= \dfrac 1 n\sum_{j=0}^{n-1}\sum_{k=0}^{n-1}a_k\omega_n^{jk-ij} \\
&= \dfrac 1 n\sum_{k=0}^{n-1}a_k\sum_{j=0}^{n-1}\omega_n^{j(i-k)}
\end{aligned}
$$

当 $i=k$，$\omega_n^0=1$，则贡献为 $a_k$。

当 $i\ne k$，相当于若干个单位圆上点求和，可以抵消。

另一方面同理。

所以只需要把求值的 $\omega_n$ 换成 $\omega_n^{-1}$ 即可。

## 优化

- 递归：相当于是将 $a_i$ 填到 $a_{f(i)}$，且 $f(i)$ 其实是将 $i$ 的二进制位反过来。
- 回溯：从小到大，蝶形变换。
- 储存单位根：把单位根预处理出来，并且类似快速幂的过程。
- 循环性质。单位根是循环的。

## 模板

```cpp
inline void FFT(Complex a[], int n, int m, int ty)
{
    for(int i = 0, j = 0; i < n; i ++ )
    {
        if(i < j) swap(a[i], a[j]);
        for(int k = 1 << (m - 1); (j ^= k) < k; k >>= 1) ;
    }
    static Complex w[N];
    w[0] = {1, 0};
    for(int i = 1; i < n; i <<= 1)
    {
        Complex wi = {cos(PI / i), sin(PI / i) * ty};
        for(int j = i - 2; j >= 0; j -= 2)
        {
            w[j] = w[j >> 1];
            w[j + 1] = w[j] * wi;
        }
        for(int j = 0; j < n; j += i << 1)
            for(int k = j; k < j + i; k ++ )
            {
                Complex t1 = a[k], t2 = a[k + i] * w[k - j];
                a[k] = t1 + t2, a[k + i] = t1 - t2;
            }
    }
    if(ty == -1)
    {
        double t = 1.0 / n;
        for(int i = 0; i < n; i ++ ) a[i].a *= t;
    }
}
```

# 前置知识 NTT

当模数 $P=t2^k+1$，当 $k$ 比较大时，设其中一个原根为 $g$，则 $w_n=g^{\frac{P - 1} n}$，可以进行 FFT。

一般，如果可以 NTT 也可以 FFT，FFT 会比较快（取模很慢）。

```cpp
inline LL ksm(LL a, LL n)
{
    LL res = 1;
    while(n)
    {
        if(n & 1) res = res * a % P;
        a = a * a % P;
        n >>= 1;
    }
    return res;
}
inline void NTT(LL a[], int n, int ty)
{
    for(int i = 0, j = 0; i < n; i ++ )
    {
        if(i < j) a[i] ^= a[j] ^= a[i] ^= a[j];
        for(int k = (n >> 1); (j ^= k) < k; k >>= 1) ;
    }
    static LL w[N];
    w[0] = 1;
    for(int i = 1; i < n; i <<= 1)
    {
        LL wi = ksm(G, P - 1 + ty * (P - 1) / (i << 1));
        for(int j = i - 2; j >= 0; j -= 2)
        {
            w[j] = w[j >> 1];
            w[j | 1] = w[j] * wi % P;
        }
        for(int j = 0; j < n; j += (i << 1))
        {
            for(int k = j; k < j + i; k ++ )
            {
                LL t0 = a[k], t1 = a[k + i] * w[k - j] % P;
                (a[k] = t0 + t1) >= P && (a[k] -= P), (a[k + i] = t0 - t1 + P) >= P && (a[k + i] -= P);
            }
        }
    }
    if(ty == -1)
    {
        LL inv = ksm(n, P - 2);
        for(int i = 0; i < n; i ++ ) a[i] = a[i] * inv % P;
    }
}
```

# 前置知识 半在线卷积

给定序列 $g$，求 $h_n=\sum\limits_{i=1}^n g_if_{n-i}$，且 $f_i$ 需要在计算出 $h_i$ 之后才能知道。

比较常用的方法是分治 FFT，类似于 CDQ 分治优化 DP 的思路：

- 如果 $l=r$，则根据 $h_l$ 计算 $f_l$。
- 分治 $[l,mid]$。
- 用 $f_{[l,mid]}$ 与 $g_{[1,r-l+1]}$ 做乘法，贡献到 $h_{[mid+1,r]}$。
- 由于只需用到后半部分，所以不需要保证前半部分结果正确，于是 FFT 的长度只需要开到 $r-l+1$。
- 分治 $[mid+1,r]$。

时间复杂度 $O(n\log^2n)$，NTT 的规模是 $3\log n\times n$（表示进行 $3\log n$ 次长度为 $n$ 的 NTT，后同）。

```cpp
inline void Mul(LL f[], LL g[], int n, int m)
{
    int k = 0;
    while((1 << k) < m) k ++ ;
    for(int i = 0; i < 1 << k; i ++ ) a[i] = b[i] = 0;
    for(int i = 0; i < n; i ++ ) a[i] = f[i];
    for(int i = 0; i < m; i ++ ) b[i] = g[i];
    NTT(a, 1 << k, 1), NTT(b, 1 << k, 1);
    for(int i = 0; i < (1 << k); i ++ ) a[i] = a[i] * b[i] % P;
    NTT(a, 1 << k, -1);
}
inline void Solve(int l, int r)
{
    if(l == r)
    {
        f[l] += !l;
        return ;
    }
    int mid = l + r >> 1;
    Solve(l, mid);
    Mul(f + l, g, mid - l + 1, r - l + 1);
    for(int i = mid + 1; i <= r; i ++ ) f[i] = (f[i] + a[i - l]) % P;
    Solve(mid + 1, r);
}
```

# 前置知识 多项式求逆

对多项式 $F(x)$ 求 $G(x)$，使得 $(F\cdot G)(x)=1$。

由定义易得存在逆当且仅当常数项不为 $0$，且有递推式：

$$
g_n=
\begin{cases}
f_0^{-1} & n=0 \\
-f_0^{-1}\sum\limits_{i=1}^nf_ig_{n-i} & n>0
\end{cases}
$$

时间复杂度 $O(n^2)$，可以用半在线卷积优化为 $O(n\log^2n)$。

考虑倍增，已知 $(F\cdot G_m)(x)\equiv 1\pmod {x^m}$，求 $(F\cdot G_{2m})(x)\equiv 1\pmod {x^{2m}}$：

$$
\begin{aligned}
G_{2m}-G_{m} &\equiv 0 &\pmod{x^m} \\
G_{2m}^2-2G_{m}G_{2m}+G_{m}^2 &\equiv 0 &\pmod{x^{2m}} \\
G_{2m}-2G_m+G_m^2F&\equiv 0&\pmod {x^{2m}} \\
G_{2m}&\equiv 2G_m-G_m^2F&\pmod {x^{2m}}
\end{aligned}
$$

对 $G_m,F_m$ 分别进行 NTT，计算点值之后逆 NTT 即可。

时间复杂度 $O(n\log n)$，NTT 规模 $6\times 2n$。

```cpp
inline void Inv(LL f[], LL g[], int m)
{
    static LL a[N], b[N];
    int k = 1;
    g[0] = ksm(f[0], P - 2), g[1] = 0;
    while(k < m)
    {
        k <<= 1;
        for(int i = 0; i < k; i ++ ) a[i] = f[i], b[i] = g[i];
        for(int i = k; i < k << 1; i ++ ) a[i] = b[i] = g[i] = 0;
        NTT(a, k << 1, 1), NTT(b, k << 1, 1);
        for(int i = 0; i < k << 1; i ++ ) g[i] = (2 - b[i] * a[i] % P + P) * b[i] % P;
        NTT(g, k << 1, -1);
        for(int i = k; i < k << 1; i ++ ) g[i] = 0;
    }
}
```

# 前置知识 多项式求对数

若 $f_0=1$，求 $\ln F$，对其进行求导，有

$$(\ln F)'=\dfrac{F'}{F}$$

多项式求导有 $F'=\sum\limits_{i=1}if_ix^{i-1}$。

求导，求逆，相乘，积分（求导逆运算）。

时间复杂度 $O(n\log n)$，NTT 规模 $9\times 2n$。

```cpp
inline void Ln(LL f[], LL g[], int m)
{
    static LL a[N];
    Inv(f, a, m);
    for(int i = 0; i < m; i ++ ) g[i] = f[i + 1] * (i + 1) % P;
    int k = 1;
    while(k < (m << 1)) k <<= 1;
    NTT(g, k, 1), NTT(a, k, 1);
    for(int i = 0; i < k; i ++ ) g[i] = g[i] * a[i] % P;
    NTT(g, k, -1);
    for(int i = m - 1; i > 0; i -- ) g[i] = g[i - 1] * inv[i] % P;
    g[0] = 0;
}
```

# 前置知识 多项式求指数函数

对 $f_0=0$，设 $G=e^F$ 或 $G=\exp(F)$，则

$$
\begin{aligned}
F&=\ln G \\
(F)'&= \dfrac{G'}G \\
xGF'&=xG'
\end{aligned}
$$

这里有 $f'_i=if_i$，所以有

$$
g_n=
\begin{cases}
1 & n=1 \\
\dfrac 1 n\sum\limits_{i=1}^n if_ig_{n-i} & n>1
\end{cases}
$$

可以用半在线卷积优化到 $O(n\log^2n)$。

引入牛顿迭代和多项式牛顿迭代。

关于实数 $x$ 的函数 $f(x)$ 若在 $[a,b]$ 中连续且单调，求其中方程 $f(x)=0$ 的根。

设当前的值为 $x$，找到一个更接近根的实数 $x'$，有 $x'=x-\dfrac{f(x)}{f'(x)}$。

扩展到多项式，每进行一次迭代，有效项数翻倍。

可以用牛顿迭代求解逆元和开根。

设 $f(X)=\ln X-F$，则 $f'(X)=\dfrac 1 X$，所以 $G_{2m}=G_m(1-\ln G_m+F)$。

时间复杂度 $O(n\log n)$，NTT 规模 $24\times 2n$。

洛谷模板题中，牛顿迭代法以 $30ms$ 的优势险胜半在线卷积。

```cpp
inline void Exp(LL f[], LL g[], int m)
{
    static LL a[N];
    g[0] = 1;
    int k = 1;
    while(k < m)
    {
        k <<= 1;
        Ln(g, a, k);
        for(int i = 0; i < k; i ++ )(a[i] = f[i] - a[i] + P) >= P && (a[i] -= P);
        a[0] ++ ;
        for(int i = k; i < k << 1; i ++ ) a[i] = 0;
        NTT(a, k << 1, 1), NTT(g, k << 1, 1);
        for(int i = 0; i < k << 1; i ++ ) g[i] = g[i] * a[i] % P;
        NTT(g, k << 1, -1);
        for(int i = k; i < k << 1; i ++ ) g[i] = 0;
    }
}
```

# 进入正题 快速幂

这题 $f_0=1$，直接求对数、乘、求指数即可，其中乘之后仍然对 $P$ 取模，因为与欧拉定理无关。

对于一般情况，把 $F$ 拆成 $x^st(F')$ 的形式使得 $f'_0=1$，此时有 $F^k=x^{sk}t^kF'^k$，具体需要判断 $sk$ 与 $m$ 大小并且 $t^k$ 的指数对 $P-1$ 取模。

时间复杂度 $O(n\log n+\log k)$，NTT 规模 $33\times 2n$。

```cpp
inline void Read()
{
    scanf("%s", s);
    for(; s[l]; l ++ ) s[l] ^= 48;
}
inline LL Mod(LL P)
{
    LL res = 0;
    for(int i = 0; i < l; i ++ ) res = (res * 10 + s[i]) % P;
    return res;
}
inline LL Cmp(LL k)
{
    LL res = 0;
    for(int i = 0; i < l; i ++ )
    {
        res = res * 10 + s[i];
        if(res > k) return -1;
    }
    return res;
}

inline void Power1(LL f[], int m)
{
    static LL a[N];
    while(m != (m & -m)) m ++ ;
    Ln(f, a, m);
    LL t = Mod(P);
    for(int i = 0; i < m; i ++ ) a[i] = a[i] * t % P;
    for(int i = 0; i < m; i ++ ) f[i] = 0;
    Exp(a, f, m);
}
inline void Power(LL f[], int m)
{
    int s = 0;
    while(!f[s]) s ++ ;
    LL t = f[s], invt = ksm(t, P - 2);
    for(int i = s; i < m; i ++ ) f[i] = f[i] * invt % P;
    Power1(f + s, m - s);
    t = ksm(t, Mod(P - 1));
    for(int i = s; i < m; i ++ ) f[i] = f[i] * t % P;
    if(s)
    {
        LL d = Cmp(m / s);
        if(d == -1)
        {
            for(int i = 0; i < m; i ++ ) f[i] = 0;
        }
        else
        {
            d = (d - 1) * s;
            for(int i = m - 1; i >= d; i -- ) f[i] = f[i - d];
            for(int i = 0; i < d; i ++ ) f[i] = 0;
        }
    }
}
```
