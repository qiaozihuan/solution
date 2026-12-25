很好的思维+板题。啊虽然不知道是不是很板，但是知道做法后这么一想感觉确实挺板的，还是见识太少。

题意可以转化为在 $1\sim n$ 中奇数个数条链上进行跳石子博弈，具体的：

1. 每一条链长度为 $\lfloor\log \lfloor\frac{n}{i}\rfloor\rfloor +1$；
2. 每次可以选择某个位置上的结点向后跳到任意位置；
3. 也可以每次选择两个位置上的结点消掉；

于是就有个大概的思路，找到对于某个 $n$ 的 SG 值，对其分析；要么推式子直接算答案，要么推前缀式子二分答案。

简单观察就能发现 3 中的操作无需考虑，其实本质上就是将某个节点向后跳到一个有石子的节点上。实际上将两个石子跳在一起，相当于两者 SG 值相等，于是抵消，与两者直接删去的 SG 值相同，方案等价。感性上也很好理解，反证即可。

于是可以转换为简单 Nim 游戏，链上某点位置的 SG 值为当前是链的倒数第几个位置 $rk - 1$；

比如 $n=10$，有 $sg(n=10)=[(sg_{\text{nim}}(3) \oplus sg_{\text{nim}}(2) \oplus sg_{\text{nim}}(1)]\oplus [sg_{\text{nim}}(1)]\oplus [sg_{\text{nim}}(1)]$

因为 $[1\to 2\to 4\to 8],\ [3\to 6],\ [5\to 10],\ [7],\ [9]$

于是就有式子：

$$
sg(n) =\bigoplus\limits_{i=0}^{n/2}\bigoplus\limits_{j = 1} ^ {\lfloor\log_2 {\lfloor\frac{n}{2i+1}\rfloor}\rfloor} j
$$

赛时卡在这里，这里已经有了 $O(n\log n) - O(1)$ 的做法了。

考虑交换求和顺序，对式子分析：

$$
\log_2 \frac{n}{2i+1}\ge j\\\ \\
\frac{n}{2i+1}\ge 2^j\\\ \\
t=\frac{n}{2i+1}\le \lfloor\frac{n}{2^j}\rfloor
$$

同时打表注意到对于整数 $k$ 有 $f(2k-1)=0\iff f(2k) = 0$，于是考虑只统计偶数的情况，

于是就发现可以对不同 $j$ 统计奇偶性来加速计算。发现式子中右式含义即为二进制下第 $j$ 位的值。对奇偶差分便能得到结论：对 $n$ 二进制拆分 $n=\sum_{x\in S} 2^x$，设 $S_k$ 表示 $S$ 中 $\operatorname{lowbit}=k$ 的 $x$ 个数。

$$
f(n)=0 \iff \bigoplus\limits_{x\in S}x =\bigoplus\limits_{x\in S} (x - 1) \iff \forall k,\ S_k \text{ is odd}
$$

于是对最后一个结论数位 dp 即可，设 $f_{i,j}$ 表示考虑了 $x< 2^{i+1}$（考虑了前 $i$ 位），$\operatorname{lowbit}$ 异或和当前为 $j$ 的个数。

统计的时候对 $n$ 按位统计，感觉做法很厉害，在此拜谢 masterhuang 大神对我的帮助。

要注意考虑分奇偶的贡献统计，一些要考虑清楚的边界。

时间复杂度 $O(\log^2 n)-O(\log^2 n)$。

_可能有用的东西：https://oeis.org/A253315_ 

```cpp
// Copyright 2024 Lotuses
#include <bits/stdc++.h>

template<typename T>
void read(T &r) { r = 0; static char ch, last; ch = getchar(), last = 'z'; while (ch < '0' || ch > '9') last = ch, ch = getchar(); while (ch >= '0' && ch <= '9') r = (r << 1) + (r << 3) + (ch ^ 48), ch = getchar(); r = (last == '-') ? -r : r; }
template<typename T, typename...Ts>
void read(T &arg, Ts&...arg_left) { read(arg); read(arg_left...); }

// #define int long long
typedef long long ll;
typedef unsigned long long ull;
typedef std::vector<int> vi;
typedef std::pair<int, int> pii;
#define sint static int

ll f[64][64];
#define lowbit(x) ((x) & -(x))
void init() {
    f[0][0] = 1;
    for (int i = 1; i < 64; i++) {
        for (int j = 0; j < 64; j++) {
            if (f[i - 1][j]) {
                f[i][j] += f[i - 1][j];
                f[i][j ^ lowbit(i)] += f[i - 1][j];
            }
        }
    }
}

ll query(ll r) {
    ll t = 0, bw = 0; r += 2;
    for (int b = std::__lg(r); b > 0; b--)
        if ((r >> b) & 1) t += f[b - 1][bw], bw ^= lowbit(b);
    return t;
}

int main() {
    init(); int T;
    read(T);
    while (T--) {
        ll n, odd, l = 0, r = 1e18;
        read(n); odd = n & 1; (n += 2) /= 2;
        while (l < r) {
            ll mid = (l + r) >> 1;
            if (query(mid) >= n) {
                r = mid;
            } else {
                l = mid + 1;
            }
        }
        printf("%lld\n", (r + odd));
    }
    return 0;
}
```
