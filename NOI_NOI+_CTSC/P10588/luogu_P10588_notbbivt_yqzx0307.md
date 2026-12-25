指数生成函数入门题，挺有趣的。
## 题目分析
当我们改变坐标上的一位时，实际上就是将这意味异或 $1$。在最终坐标中，若有一个维数为 $1$，则说明它被异或了奇数次；若其为 $0$，则是偶数次。  

显然，每在边上走一次，就会对坐标上的一个维数进行一次异或操作。

### 所以，题意可简化为：
若有一个长度为 $n$ 的 bool 数组，进行 $m$ 次操作，每次对其中一个元素异或 $1$。使最终数组中，有 $l$ 个为 $1$。

## 数学推导
前面提到，共 $m$ 次操作，有 $l$ 个元素受到了奇数次操作，剩下的偶数次。由于每次的操作顺序都是有区别的，考虑到用指数生成函数而非普通生成函数。  

先写出一个 EGF：
$$
G_1(x)=\sum_{n=0}^{\infty}a_n\cdot\frac{x^n}{n!}
$$

由于第奇数次为 $1$，偶数次为 $0$。可以定义：
$$
\begin{cases}
a_i=1,i \text{为奇数}\\
a_i=0,i \text{为偶数},
\end{cases}
$$
又众所周知，$e^x$ 的麦克劳林展开形式是与其略有相似的：
$$
e^x=\sum_{n=0}^{\infty}\frac{x^n}{n!}
$$
并且还有：
$$
e^{-x}=\sum_{n=0}^{\infty}\frac{(-1)^nx^n}{n!}
$$
可以发现：
$$
\begin{aligned}
G_1(x)&=\sum_{n=0}^{\infty}a_n\cdot\frac{x^n}{n!}\\
&=\frac{e^x-e^{-x}}{2}\\
&=\sh x
\end{aligned}
$$
同理，偶数次的生成函数为：
$$
G_2(x)=\ch x
$$
最后得到总的生成函数：
$$
\begin{aligned}
F(x)&=G_1^l(x)\cdot G_2^{n-l}(x)\\
&=\sh^l x\cdot \ch^{n-l}x
\end{aligned}
$$
总答案就是：
$$
\text{ans}=m!\cdot[x^m]F(x)
$$

### 现在考虑化简：
$$
F(x)=(\frac{e^x-e^{-x}}{2})^l(\frac{e^x+e^{-x}}{2})^{n-l}
$$
尝试二项式定理展开：
$$
\begin{aligned}
F(x)&=(\frac{e^x-e^{-x}}{2})^l(\frac{e^x+e^{-x}}{2})^{n-l}\\
&=\frac{1}{2^l}\sum_{i=0}^lC_l^i(e^x)^{l-i}(-e^{-x})^i\cdot\frac{1}{2^{n-l}}\sum_{j=0}^{n-l}C_{n-l}^j(e^x)^{n-l-j}(e^{-x})^j\\
&=\frac{1}{2^l}\sum_{i=0}^lC_l^i(-1)^i(e^{l-2i})^x\cdot\frac{1}{2^{n-l}}\sum_{j=0}^{n-l}C_{n-l}^j(e^{n-l-2j})^x\\
&=\frac{1}{2^n}\sum_{i=0}^l\sum_{j=0}^{n-j}C_l^iC_{n-l}^j(-1)^ie^{(n-2i-2j)x}
\end{aligned}
$$
现在尝试提取系数。已知：
$$
e^{\lambda x}=\sum_{i=0}^{\infty}\lambda^i\frac{x^i}{i!}
$$
固有：
$$
[x^i]e^{\lambda x}=\frac{\lambda^i}{i!}
$$

$$
[x^m]F(x)=\frac{1}{2^n}\sum_{i=0}^l\sum_{j=0}^{n-l}C_l^iC_{n-l}^j(-1)^i\frac{(n-2i-2j)^m}{m!}
$$

$$
\begin{aligned}
\text{ans}&=m!\cdot\frac{1}{2^n}\sum_{i=0}^l\sum_{j=0}^{n-l}C_l^iC_{n-l}^j
(-1)^i\frac{(n-2i-2j)^m}{m!}\\\
&=\frac{1}{2^n}\sum_{i=0}^l\sum_{j=0}^{n-l}C_l^iC_{n-l}^j
(-1)^i\cdot(n-2i-2j)^m\\
&=\frac{1}{2^n}\sum_{i=0}^l\sum_{j=0}^{n-l}C_l^iC_{n-l}^j
(-1)^i\cdot(n-2i-2j)^m\\
&=\frac{1}{2^n}\sum_{i=0}^l\sum_{j=0}^{n-l}C_l^iC_{n-l}^j
(-1)^i\cdot(n-2(i+j))^m
\end{aligned}
$$
貌似已经到极限了，但时间复杂度还是不优，且无法通过 NTT 优化。  

### 退一步想：
$2^n$ 显然是极易求出的，难点在于后半部分。  

令：$u=i+j$
$$
\text{ans} = \frac{1}{2^n} \sum_{u=0}^{n} \left[\sum_{i+j=u}C_l^i(-1)^i C_{n-l}^j\right] (n-2u)^m
$$
貌似有一点头绪了。只要中括号里能优化出用 NTT 解的形式，即多项式相乘，便能解决该题。  

令：
$$c_u=\sum_{i+j=u}\left[C_l^i(-1)^i\right]C_{n-l}^j$$

回忆一下多项式乘法的定义：
$$
A(x)=\sum_{i=0}^l a_i x^i\\
B(x)=\sum_{j=0}^{n-l} b_j x^j\\
C(x)=\sum_{i+j=u}a_ib_j
$$

现在定义两个多项式：

第一个多项式 $A(x)$：
$$A(x)=\sum_{i=0}^l C_l^i (-1)^i x^i = (1 - x)^l$$
其中 $a_i=C_l^i (-1)^i$。
 
第二个多项式 $B(x)$：
 $$B(x)=\sum_{j=0}^{n-l} C_{n-l}^j x^j = (1 + x)^{n-l}$$
其中 $b_j=C_{n-l}^j$。

这里用了二项式定理，大家应该都会。  

显然可以用 NTT 做卷积优化了。这样可以得到系数 $c_0, c_1, \dots, c_n$ 了。答案为：
$$
\large{\text{ans}=\frac{1}{2^n}\sum_{u=0}^nc_u(n-2u)^m}
$$
## 代码
```cpp line-numbers
#include <bits/stdc++.h>
using namespace std;
#define int long long
constexpr int maxn = (2 << 22) + 10;
constexpr int mod = 998244353;
int t; unsigned long long n, m, l;
int inv[maxn];

void sieve() {
    inv[1] = 1;
    for(int i = 2; i <= maxn - 8; ++i)
        inv[i] = (mod - mod / i) * inv[mod % i] % mod;
}

int qpow(int base, unsigned long long exp) {
    base = (base % mod + mod) % mod;
    if (!base) return (!exp) ? 1 : 0;
    if (!exp) return 1;
    exp = (exp % (mod - 1) + (mod - 1)) % (mod - 1);
    int res = 1;
    while (exp) {
        if (exp & 1) res = res * base % mod;
        base = base * base % mod;
        exp >>= 1;
    }
    return res;
}

void NTT(int *f, int n, int rev = 1) {
    if (n == 1) return;
    int limit = __lg(n);
    int* trm = (int*)malloc((n + 3) * sizeof(int));
    trm[0] = 0;
    for(int i = 0; i < n; ++i) {
        trm[i] = (trm[i >> 1] >> 1) | ((i & 1) << (limit - 1));
        if (i < trm[i]) swap(f[i], f[trm[i]]);
    }
    for(int p = 2; p <= n; p <<= 1) {
        int half = p >> 1;
        int g_n = qpow(3, (mod - 1) / p);
        if (rev == -1) g_n = qpow(g_n, mod - 2);
        for(int k = 0; k < n; k += p) {
            int g = 1;
            for(int l = k; l < k + half; ++l) {
                int t = g * f[l + half] % mod, u = f[l] % mod;
                f[l] = (u + t) % mod;
                f[l + half] = (u - t + mod) % mod;
                g = g * g_n % mod;
            }
        }
    }
    free(trm);
}

void INTT(int* f, int n) {
    NTT(f, n, -1);
    int inv_n = qpow(n, mod - 2);
    for(int i = 0; i < n; ++i) f[i] = f[i] * inv_n % mod;
}

void mul(int* f, int* g, int* res, int hlen) {
    NTT(f, hlen, 1); NTT(g, hlen, 1);
    for(int i = 0; i < hlen; ++i) res[i] = f[i] * g[i] % mod;
    INTT(res, hlen);
}

void calc() {
    int hlen = (1 << (__lg(n + 1) + 1));
    int* f = (int*)calloc(hlen + 3, sizeof(int));
    int* g = (int*)calloc(hlen + 3, sizeof(int));
    int* c = (int*)calloc(hlen + 3, sizeof(int));
    f[0] = g[0] = 1;
    for(int i = 1; i <= l; ++i) f[i] = (mod - f[i - 1] * (l - i + 1) % mod * inv[i] % mod) % mod;
    for(int i = 1; i <= n - l; ++i) g[i] = (g[i - 1] * (n - l - i + 1) % mod * inv[i] % mod) % mod;
    mul(f, g, c, hlen);
    unsigned long long sum = 0;
    for(int k = 0; k <= n; ++k) sum = (sum + c[k] * qpow(n - (k << 1), m)) % mod;
    int tmp = qpow(qpow(2, n), mod - 2);
    sum = sum * tmp % mod;
    free(f); free(g); free(c);
    printf("%lld\n", (int)((sum % mod + mod) % mod));
}

signed main() {
    sieve();
    scanf("%lld", &t);
    while(t--) {
        scanf("%llu%llu%llu", &n, &m, &l);
        calc();
    }
    return 0;
}
```
