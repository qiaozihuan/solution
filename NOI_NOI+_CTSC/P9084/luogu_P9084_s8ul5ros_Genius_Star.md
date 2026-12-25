挺有意思的题，爆标了，可以做到 $O(n \log^2 n)$。

### 思路：

首先你需要注意到每次操作剩下的数至少减半（这是因为考虑剩下的那些数，它左右两边的数一定被干掉了），于是最多操作 $\log n$ 次。

考虑在笛卡尔树上分析，显然根结点不会被删，要求左右儿子结点被删空；而一个子树 $u$ 被删空的时间实际上是跟 $\max(tim_{lson_u}, tim_{rson_u})$ 相关的，如果直接定义 $f_{n, k}$ 表示恰好 $k$ 次操作的话，会涉及到 $\max(x, y) = k'$ 这种相关问题，其实是不太好处理的。

考虑定义 $dp_{n, k, 0/1}$ 表示长度为 $n$ 的序列（只有一个端点旁边/左右两个端点旁边大于这个序列最大值）经过 $\le k$ 次操作后删完的序列数。

再定义 $f_{n, k}$ 表示长度为 $n$ 的序列，经过 $\le k$ 次操作，剩下最大值的方案数，枚举最大值位置后分成左右两边，然后每边都是有一个端点旁边有限制，此时操作数等于左右儿子的操作数的 $\max$，于是：

$$f_{n, k} = \sum_{i = 1}^n \binom{n - 1}{i - 1} dp_{i - 1, k, 0} dp_{n - i, k, 0}$$

然后再考虑如何转移 $dp$？

一样枚举最大值 $i$，对于 $dp_{n, k, 0}$ 的转移，考虑钦定这个限制在左端点，于是最大值被删掉只有在左边删空之后才会出现且左边的两个端点都会有限制，所以操作数是 $\max(tim_{lson_u} + 1, tim_{rson_u}) \le k$，所以对 $tim_{lson_u}$ 的限制是 $\le k - 1$，得到转移：

$$dp_{n, k, 0} = \sum_{i = 1}^n \binom{n - 1}{i - 1} dp_{i - 1, k - 1, 1} dp_{n - i, k, 0}$$

然后对于 $dp_{n, k, 1}$，因为两段都有限制，需要对端点处特判，对于中间的 $i$，显然左右两边都会有两个端点的限制，删最大值只有当左右两边其中一个为空时才会出现，所以操作数是 $\max(tim_{lson_u}, tim_{rson_u}) + [tim_{lson_u} = tim_{rson_u}]$，于是它俩不能同时 $=k$，即要满足 $min(tim_{lson_u}, tim_{rson_u}) \le k - 1$，可以容斥一下，两边分别 $\le k - 1$ 的方案数减去都 $\le k - 1$ 的方案数（算了两次），得到：

$$\begin{aligned} dp_{n, k, 1} &= (1 + [n > 1]) dp_{n - 1, k, 1} \\ &+ \sum_{i = 2}^{n - 1}\binom{n - 1}{i - 1} (dp_{i - 1, k - 1, 1} dp_{n - i, k, 1} + dp_{i - 1, k, 1} dp_{n - i, k - 1, 1} - dp_{i - 1, k - 1, 1} dp_{n - i, k - 1, 1})\end{aligned}$$

可以直接转移；时间复杂度为 $O(n^2 \log n)$，可以轻松通过。

### 爆标做法：

注意模数要是质数。

显然上面式子看着就很能生成函数，定义指数生成函数：

$$F_{k, 0}(x) = \sum_{n = 0}^{+\infty} 
\frac{x^n}{n!} dp_{n, k, 0}, F_{k, 1}(x) = \sum_{n = 0}^{+\infty} 
\frac{x^n}{n!} dp_{n, k, 1}$$

根据上面的递推式子：

$$\frac{dp_{n, k, 0}}{n!} = \frac{1}{n} \sum_{i = 1}^n \frac{dp_{i - 1, k - 1, 1}}{(i - 1)!} \frac{dp_{n - i, k, 0}}{(n - i)!}$$

后面那个卷积可以看作 $xF_{k - 1, 1}(x) F_{k, 0}(x)$，但是带了个 $\frac{1}{n}$ 的系数怎么办？你发现求积分就行了，于是：

$$F_{k, 0}(x) = 1 + \int F_{k - 1, 1}(x) F_{k, 0}(x)$$

两边同时求导：

$$F'_{k, 0}(x) = F_{k - 1, 1}(x) F_{k, 0}(x)$$

于是：

$$\frac{F'_{k, 0}(x)}{F_{k, 0}(x)} = F_{k - 1, 1}(x)$$

因为 $\ln(F_{k, 0}(x))' = \frac{F'_{k, 0}(x)}{F_{k, 0}(x)} = F_{k - 1, 1}(x)$，所以再积分一下取 exp 就是对的，即：

$$F_{k, 0}(x) = \exp\left(\int F_{k - 1, 1}(x)\right)$$

然后对于 $dp_{n, k, 1}$ 的转移，也是类似的，可以写成：

$$F_{k, 1}(x) = 1 + \int\left( 2F_{k, 1} (x) F_{k - 1, 1}(x) - F_{k - 1, 1}(x)^2 \right)$$

一样求导：

$$F'_{k, 1}(x) = 2F_{k, 1}(x) F_{k - 1, 1}(x) - F_{k - 1, 1}(x)^2$$

化成一阶线性非齐次方程标准形式：

$$F'_{k, 1}(x) - 2F_{k - 1, 1}(x) F_{k, 1}(x) = -F_{k - 1, 1}(x)^2$$

令：

$$P(x) = \int F_{k - 1, 1}(x)$$

于是解出：

$$F_{k, 1}(x) = e^{2P(x)} \left(1 - \int\left(F_{k - 1, 1}(x)^2 e^{-2P(x)}\right) \right)$$

而 $e^{P(x)} = F_{k, 0}(x)$，所以：

$$F_{k, 1}(x) = F_{k, 0}(x)^2 \left( 1 - \int \left( \left(\frac{F_{k - 1, 1}(x)}{F_{k, 0}(x)} \right)^2 \right)\right)$$

于是用 NTT 支持上面的卷积和 $\ln$ 和 $\exp$ 相关操作，积分求导是简单，可以做到 $O(n \log^2 n)$。

常数极大；我没有写代码，感兴趣的可以字节写一下。

### 完整代码：

```cpp
#include<bits/stdc++.h>
#define ls(k) k << 1
#define rs(k) k << 1 | 1
#define fi first
#define se second
#define popcnt(x) __builtin_popcount(x)
#define open(s1, s2) freopen(s1, "r", stdin), freopen(s2, "w", stdout);
using namespace std;
typedef __int128 __;
typedef long double lb;
typedef double db;
typedef unsigned long long ull;
typedef long long ll;
const int N = 1010, M = 11;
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
int mod;
inline int add(int x, int y){
    return (x + y >= mod) ? (x + y - mod) : (x + y);
}
inline void getadd(int &x, int y){
    x = (x + y >= mod) ? (x + y - mod) : (x + y);;
}
inline int dec(int x, int y){
    return (x < y) ? (x - y + mod) : (x - y);
}
inline void getdec(int &x, int y){
    x = (x < y) ? (x - y + mod) : (x - y);
}
int n, K;
int C[N][N];
int dp[N][M][2]; // 1, 2
inline int get(int n, int k){
    int sum = 0;
    for(int i = 1; i <= n; ++i)
      getadd(sum, 1ll * C[n - 1][i - 1] * dp[i - 1][k][0] % mod * dp[n - i][k][0] % mod);
    return sum;
}
int main(){
    n = read(), K = read(), mod = read();
    if(K > 10){
        puts("0");
        return 0;
    }
    for(int i = 0; i <= n; ++i){
        C[i][0] = 1;
        for(int j = 1; j <= i; ++j)
          C[i][j] = add(C[i - 1][j], C[i - 1][j - 1]);
    }
    for(int i = 0; i <= K; ++i)
      dp[0][i][0] = dp[0][i][1] = 1;
    for(int len = 1; len <= n; ++len){
        for(int k = 1; k <= K; ++k){
            for(int i = 1; i <= len; ++i)
              getadd(dp[len][k][0], 1ll * C[len - 1][i - 1] * dp[i - 1][k - 1][1] % mod * dp[len - i][k][0] % mod);
            for(int i = 2; i < len; ++i){
                int sum = add(1ll * dp[i - 1][k - 1][1] * dp[len - i][k][1] % mod, 1ll * dp[i - 1][k][1] * dp[len - i][k - 1][1] % mod);
                getdec(sum, 1ll * dp[i - 1][k - 1][1] * dp[len - i][k - 1][1] % mod);
                getadd(dp[len][k][1], 1ll * sum * C[len - 1][i - 1] % mod);
            }
            getadd(dp[len][k][1], 1ll * dp[len - 1][k][1] * (1 + (len > 1)) % mod);
        }
    }
    // cerr << dp[n][1][0] << '\n';
    write(dec(get(n, K), get(n, K - 1)));
	return 0;
}
```
