好题，题目名提示很好。

### 思路：


你发现值域在变化，先考虑规定值域是 $m$ 时怎么做？

直接算 $\sum (\gcd A)^2$ 不太好做，考虑枚举 $\gcd$，即令 $g(n, m, x)$ 表示长度为 $n$ 的序列中值域为 $m$ 且 $\gcd = x$ 的序列数量，那么显然有：

$$f(n, m) = \sum_{i = 1}^m i^2 g(n, m, i)$$

对于 $g$ 可以直接莫凡推：

$$\begin{aligned} g(n, m, x) &= \sum_{a_1 = 1}^m \cdots \sum_{a_n = 1}^m [\gcd(a_1, \cdots, a_n) = x] \\ &= \sum_{a_1 = 1}^{\lfloor \frac{m}{x} \rfloor} \cdots \sum_{a_n = 1}^{\lfloor \frac{m}{x} \rfloor} [\gcd(a_1, \cdots, a_n) = 1] \\ &= \sum_{d = 1}^{\lfloor \frac{m}{x} \rfloor} \mu(d) \sum_{a_1 = 1}^{\lfloor \frac{m}{x} \rfloor} \cdots \sum_{a_n = 1}^{\lfloor \frac{m}{x} \rfloor} [d \mid a_1] \cdots [d \mid a_n] \\ &= \sum_{d = 1}^{\lfloor \frac{m}{x} \rfloor} \mu(d) (\lfloor \frac{m}{xd} \rfloor)^n\end{aligned}$$

带入之前的式子，有：

$$\begin{aligned} f(n, m) &= \sum_{x = 1}^m x^2 g(n, x) \\ &= \sum_{x = 1}^m x^2 \sum_{d = 1}^{\lfloor \frac{m}{x} \rfloor} \mu(d) (\lfloor \frac{m}{xd} \rfloor)^n \\ &= \sum_{T = 1}^m (\lfloor \frac{m}{T} \rfloor)^n \sum_{x \mid T} x^2 \mu(\frac{T}{x}) \\ &= \sum_{T = 1}^m (\lfloor \frac{m}{T} \rfloor)^n F(T)\end{aligned}$$

这里令 $F(T) = \sum_{x \mid T} x^2 \mu(\frac{T}{x})$，这是两个积性函数的卷积，也是积性函数，可以直接线性筛预处理：

- 对于素数 $p$，有 $F(p) = p^2 - 1$。
- 对于 $p^k$，有 $F(p^k) = \sum_{x = 0}^k (p^x)^2 \mu(p^{k - x}) = p^{2k} - p^{2(k - 1)}$。

前面还要算 $(\lfloor \frac{m}{T} \rfloor)^n$，而 $n$ 是固定的，所以也可以在线性筛的时候把所有数的 $n$ 次幂预处理出来。

这样就可以 $O(m)$ 线性算出一个 $f(n, m)$，但是你发现上面式子可以直接整除分块，于是预处理一下 $F$ 的前缀和就可以 $O(\sqrt m)$ 算出来；这样时间复杂度是 $O(\sum_{i = 1}^m \sqrt i) = O(m \sqrt m)$ 的，无法通过。

考虑怎么优化一下，每次 $m \to m + 1$ 时变化是在 $(\cdots)^n$ 这里面变化的，根据题目，我们考虑差分算一下，令 $G(x) = x^n - (x - 1)^n$，那么 $a^n = \sum_{i = 1}^a G(i)$，带入式子里面：

$$\begin{aligned} f(n, m) &=  \sum_{T = 1}^m (\lfloor \frac{m}{T} \rfloor)^n F(T) \\ &= \sum_{T = 1}^m F(T) \sum_{i = 1}^{\lfloor \frac{m}{T} \rfloor} G(i) \\ &= \sum_{T = 1}^m F(T) \sum_{iT \le m} G(i) \\ &= \sum_{d = 1}^m \sum_{i \mid d} G(i) F(\frac{d}{i}) \\ &= \sum_{d = 1}^m (F * G)_i\end{aligned}$$

本质上，如果遇到：

$$A(n) = \sum_{i = 1}^n X(i)Y(\lfloor \frac{n}{i} \rfloor)$$

那么：

$$\Delta A = X * \Delta Y$$

那么这就转化成 $F$ 与 $G$ 的迪利克雷卷积的前缀和，于是我们就只需要算出 $F * G$ 就行了，但是 $F$ 是积性函数，$G$ 不是积性函数，不能线性筛那样去做；考虑用 [P5495 【模板】Dirichlet 前缀和](https://www.luogu.com.cn/problem/P5495) 的思想，因为 $F$ 是极性函数，所以它的值可以拆成它质因数分解后每一项的乘积，于是可以对每个质数类似高维前缀和的去做。

时间复杂度为 $O(n \log \log n)$。

### 完整代码：

```cpp
 #include<bits/stdc++.h>
#define lowbit(x) x & (-x)
#define ls(k) k << 1
#define rs(k) k << 1 | 1
#define fi first
#define se second
#define ctz(x) __builtin_ctz(x)
#define popcnt(x) __builtin_popcount(x)
#define open(s1, s2) freopen(s1, "r", stdin), freopen(s2, "w", stdout);
using namespace std;
typedef __int128 __;
typedef long double lb;
typedef double db;
typedef unsigned int uint;
typedef unsigned long long ull;
typedef long long ll;
const int N = 2e7 + 10, mod = 998244353, p = 1e9 + 7;
inline ll read(){
    ll x = 0, f = 1;
    char c = getchar();
    while(c < '0' || c > '9'){
        if(c == '-')
          f = -1;
        c = getchar();
    }
    while(c >= '0' && c <= '9'){
        x = (x << 1) + (x << 3) + (c ^ 48);
        c = getchar();
    }
    return x * f;
}
inline void write(ll x){
	if(x < 0){
		putchar('-');
		x = -x;
	}
	if(x > 9)
	  write(x / 10);
	putchar(x % 10 + '0');
}
int n, m, cnt;
int pw[N], pri[N], f[N], g[N];
bool vis[N];
inline int qpow(int a, int b){
    int ans = 1;
    while(b){
        if(b & 1)
          ans = 1ll * ans * a % mod;
        a = 1ll * a * a % mod;
        b >>= 1;
    }
    return ans;
}
inline void init(){
    pw[1] = f[1] = 1;
    for(int i = 2; i <= m; ++i){
        if(!vis[i]){
            pri[++cnt] = i;
            pw[i] = qpow(i, n);
            f[i] = 1ll * i * i % mod - 1;
        }
        for(int j = 1; j <= cnt && i * pri[j] <= m; ++j){
            vis[i * pri[j]] = 1;
            pw[i * pri[j]] = 1ll * pw[i] * pw[pri[j]] % mod;
            if(i % pri[j] == 0){
                f[i * pri[j]] = 1ll * f[i] * pri[j] % mod * pri[j] % mod;
                break;
            }
            else
              f[i * pri[j]] = 1ll * f[pri[j]] * f[i] % mod;
        }
    }
}
int main(){
    n = read(), m = read();
    init();
    for(int i = 1; i <= m; ++i)
      g[i] = (pw[i] - pw[i - 1] + mod) % mod/*, cerr << g[i] << ' '*/;
    // cerr << '\n';
    // for(int i = 1; i <= m; ++i)
    //   cerr << f[i] << ' ';
    // cerr << '\n';
    for(int i = 2; i <= m; ++i){
        if(vis[i])
          continue;
        for(int j = (m / i) * i; j; j -= i){
            int k = j;
            while(k % i == 0){
                k /= i;
                g[j] = (g[j] + 1ll * f[j / k] * g[k] % mod) % mod;
            }
        }
    }
    for(int i = 1; i <= m; ++i)
      /*cerr << g[i] << '\n', */g[i] = (g[i - 1] + g[i]) % mod;
    int base = 1, ans = 0;
    for(int i = m; i >= 1; --i){
        // printf("f(%d, %d) = %d\n", m, i, g[i]);
        ans = (ans + 1ll * base * g[i] % p) % p;
        base = 1ll * base * mod % p;
    }
    write(ans);
    return 0;
}
```
