把上界想明白了就会做了。

结论：发电效率的上限为 $25000 \lfloor\dfrac{n^2}{4}\rfloor$，即让前 $\lfloor\dfrac{n}{2}\rfloor$ 个 $v_i$ 为 $0$，剩余的 $v_i$ 为 $25000$。

怎么证明？首先，$f(i, j)$ 的上限为 $25000$，然后我们考虑在前半部分把 $1$ 个 $v_i$ 换成 $x$（这里更改 $v_0$），设被更改后的 $v_i$ 为 $v'_i$，那么这个贡献的变化为：

$$
\begin{aligned}
\sum_{i < j} f_{v'}(i, j) - \sum_{i < j} f_{v}(i, j) &= \sum_{j = 1} ^ {n - 1}f_{v'}(0, j) - \sum_{j = 1} ^ {n - 1} f_v(0, j) \\
&= x\left(\lfloor\frac{n}{2}\rfloor - 1\right) + \sum_{j = \lfloor\frac{n}{2} \rfloor} ^ {n - 1} \left(25000 - x\right) - \sum_{j = \lfloor\frac{n}{2} \rfloor} ^ {n - 1} 25000 \\
&= x\left(\lfloor\frac{n}{2}\rfloor - 1\right) - \sum_{j = \lfloor\frac{n}{2} \rfloor} ^ {n - 1} x \\
&= x\left(\lfloor\frac{n}{2}\rfloor - 1\right) - x\left(n - \lfloor \frac{n}{2}\rfloor\right) \\
&= x\left[2\lfloor\frac{n}{2}\rfloor - (n + 1)\right] < 0.
\end{aligned}
$$

容易发现更劣，当填充更多 $x$ 同理，证毕。

然后我们考虑设 $o_i$ 为排名为 $i$ 的下标，那么每次我们将编号为 $o_i$ 和 $o_{i + \lfloor \frac{n}{2}\rfloor}$ 的 $v_i$ 配对一下，让 $|v_{o_{i + \lfloor \frac{n}{2}\rfloor}} - v_{o_i}| = 25000$ 就行（为什么？因为这样子我们在配对 $(x, o_{{i + \lfloor \frac{n}{2}\rfloor}})$ 和 $(x, o_i)$ 的时候可以把 $v_x$ 消除，从而化成 $(o_{{i + \lfloor \frac{n}{2}\rfloor}}, o_i)$ 的情况），注意我们只需要调整左边，这样的操作次数为 $0.5n$。

```cpp
/*
 * author: LostKeyToReach
 * created time: 2025-05-19 12:22:13
 */
#include <bits/stdc++.h>
// #define int long long
#define vi vt<int>
using ll = long long; using pii = std::pair<int, int>;
template<typename T> using vt = std::vector<T>;
#define all(x) (x).begin(),(x).end()
#define sz(x) ((int)(x).size())
#define For(i, a, b) for(int i = (a); i <= (b); ++i)
#define Rof(i, a, b) for(int i = (a); i >= (b); --i)
#define S std::ios::sync_with_stdio(0), std::cin.tie(0), std::cout.tie(0)
template<typename T> T chkmax(T& x, T y) {
    return (x < y) ? (x = y, y) : x;
} template<typename T> T chkmin(T& x, T y) {
    return (x > y) ? (x = y, y) : x;
}int fio = (S, 0); constexpr int N = 5e5 + 5, mod = 5e4;
void rotate(vi, int);
void energy(int n, vi v) {
    vi ord(n); std::iota(all(ord), 0);
    std::sort(all(ord), [&](int a, int b) { return v[a] < v[b]; });
    For(t, 0, (n >> 1) - 1) { rotate({ord[t]}, 
        (v[ord[t + (n >> 1)]] - v[ord[t]] + 25000) % mod);
    }
}

```
