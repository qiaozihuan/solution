令 $c = b - a$，则：

$$
(a + c) \oplus a > c
$$

所以 $a \& c \ne 0$，否则的话 $a + c = a \oplus c, (a \oplus c) \oplus a = c$， 不等式不成立。

代回去就是 $a \& (b - a) \neq 0$，可得 $a \& \sim b \neq 0$。

推到这其实还是无从下手，先打一个小一点的表：

```
0000000000000000000000000000000
0010101010101010101010101010101
0000110011001100110011001100110
0000111011101110111011101110111
0000000011110000111100001111000
0000001011111010111110101111101
0000000011111100111111001111110
0000000011111110111111101111111
0000000000000000111111110000000
0000000000101010111111111010101
0000000000001100111111111100110
0000000000001110111111111110111
0000000000000000111111111111000
0000000000000010111111111111101
0000000000000000111111111111110
0000000000000000111111111111111
0000000000000000000000000000000
0000000000000000001010101010101
0000000000000000000011001100110
0000000000000000000011101110111
0000000000000000000000001111000
0000000000000000000000101111101
0000000000000000000000001111110
0000000000000000000000001111111
0000000000000000000000000000000
0000000000000000000000000010101
0000000000000000000000000000110
0000000000000000000000000000111
0000000000000000000000000000000
0000000000000000000000000000001
0000000000000000000000000000000
```

可以看到它是由若干个高为 $2^k - 1$ 的等腰直角三角形和 $0$ 构成的，且所有 $0$ 都在同一连通块。

如果 $e_{x, y} = 0$ 的话，那么答案就是一整个 $0$ 连通块的大小：

$$
\begin{aligned}
2^{n - 1}(2^n - 1) + \sum_{b = 0} ^ {2^n - 1} \sum_{a \subseteq b} 1 &= 2^{n - 1}(2^n - 1) + \sum_{b = 0} ^ {2 ^ n - 1} 2^{\text{popcount}(b)} \\
&= 2^{n - 1}(2^ n - 1) + 3^n.
\end{aligned}
$$

否则我们需要求出这个三角形的高 $2^k - 1$，答案就是$\sum_{i = 1} ^ {2^k - 1} i = 2^{k - 1}(2^k - 1)$。

设 $v = \max\{i \mid a_i = 1 \text{ and } b_i = 0\}$，这意味着我们需要找一个更高的位满足 $a_i = 0$ 且 $b_i = 1$ 来维持 $a \le b$ 的大小关系。

记它为 $w$，那么 $k = w$。考虑怎么证明呢？首先四连通等价于对 $a$ 和 $b$ 做加一和减一的操作，如果我们进位的时候让 $a_k = 1$ 了，那么它们的大小关系就会破坏，导致变成 $0$，所以 $k$ 总是取最小的 $w$。

参考代码如下：

```cpp
/*
 * author: LostKeyToReach
 * created time: 2025-12-31 21:14:34
 */
#include <bits/stdc++.h>
#define int long long
#define vi std::vector<int>
#define eb emplace_back
using ll = long long;
using pii = std::pair<int, int>;
#define all(x) (x).begin(),(x).end()
#define sz(x) ((int)(x).size())
#define chkmax(x, y) x = std::max(x, y)
#define chkmin(x, y) x = std::min(x, y)
int fio = (std::cin.tie(0)->sync_with_stdio(0), 0);
constexpr int N = 5e5 + 5, mod = 998244353, inv = (mod + 1) / 2;
// (a + c) xor a > c
// a & c = 0 不可能进位
// a & c != 0
// a & ~b != 0
constexpr int B = 31595;
int small2[B + 1], big2[B + 1];
int small3[B + 1], big3[B + 1], has;
void prepare() {
    if (has) return ;
    small2[0] = big2[0] = 1;
    small3[0] = big3[0] = 1;
    for (int i = 1; i <= B; ++i) {
        small2[i] = small2[i - 1] * 2 % mod;
        small3[i] = small3[i - 1] * 3 % mod;
    }
    for (int i = 1; i <= B; ++i) {
        big2[i] = big2[i - 1] * small2[B] % mod;
        big3[i] = big3[i - 1] * small3[B] % mod;
    }
    has = 1;
}
int qpow2(int x) {
    x %= mod - 1;
    return big2[x / B] * small2[x % B] % mod;
} 
int qpow3(int x) {
    x %= mod - 1;
    return big3[x / B] * small3[x % B] % mod;
} 
extern "C" int work(long long n,long long x,long long y){
 	prepare();
    if (y < x || (x & ~y) == 0) {
        return (qpow2(n) * (qpow2(n) - 1 + mod) % mod * inv % mod
            + qpow3(n)) % mod;
    }
    int lg = log2(x & -y);
    lg = (1ll << (lg + 1)) - 1;
    int k = __builtin_ctzll((y & ~x) & ~lg);
    // std::cout << k << "\n";
	return ((1ll << k) - 1 + mod) * (1ll << (k - 1)) % mod;
}

// int32_t main() {
//     std::cout << work(2, 1, 2);
// }
```
