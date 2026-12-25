### 前言
这篇题解没什么好的地方，只是作者看了出题人题解之后写的。

下面记 $V = \max l_i$。
### 两个重要结论
1. $f(a)$ 为 $a$ 排序后相邻两数异或的最小值。
证明：考虑 01trie 求解的过程易证。
2. $f(a) \le \dfrac{2\max a_i}{n-1}$。
证明：若 $f(a) \ge 2^k$, 则 $\lfloor\dfrac{a_i}{2^k}\rfloor$ 两两不同（如果相同会使 $f(a)$ 二进制下 $\ge 2^k$ 的位置全部都是 $0$），且这个条件是充分的。所以 $\max a_i \ge (n - 1)2^k, 2^k \le \dfrac{\max a_i}{n-1}$, 令 $k$ 为符合条件的最大的 $k$，则 $f(a) \le 2^{k + 1} \le \dfrac{2\max a_i}{n-1}$。
这个结论的用处下面再说。
### 正解
令 $g(k)$ 为 $f(a) > k$ 的 $a$ 个数，因为 $f(a)$ 会在 $g(0), g(1), \cdots, g(f(a) - 1)$ 中都算一遍，共 $f(a)$ 遍，所以 $\sum\limits_a f(a) = \sum\limits_{k=0}^{\max f(a)} g(k)$。且根据结论 $2$, $k$ 的范围是 $\mathcal{O}(\dfrac{V}{n})$ 的。

考虑计算 $g(k)$。令 $c_i = \sum\limits_{j=1}^{n} [l_j \ge i]$。$a$ 没有一个好的性质，难以处理，考虑到结论 $1$, 我们可以令一个从大到小（和从小到大是一样的，但是方便下面计数）排序的序列 $b$, 满足 $f(b) > 0$（$f(b) = 0$ 没有意义），所以 $b$ 中元素两两不同。那么这个 $b$ 对应了多少个 $a$ 呢？（即多少个 $a$ 降序排序后等于 $b$），我们从大到小考虑每一位，对于 $b_i$, 它所能选的 $a_j$ 的位置只能是 $l_j \ge b_i$ 的 $j$ 且没有被 $b_1, b_2, \cdots, b_{i - 1}$ 选过，这样的 $j$ 有 $c_{b_i} - (i - 1)$ 个。所以总方案数为 $\prod\limits_{i=1}^n (c_{b_i} - i + 1)$。

考虑 dp, 设 $f_{i, j}$ 为考虑到 $b_1, \cdots, b_i$, 且 $b_i = j$ 的方案数，则转移
$$f_{i, j} = (c_j - i + 1)\sum\limits_{x=j}^V [j \oplus x > k]f_{i - 1, x}$$
对于每个 $k$ 复杂度都为 $\mathcal{O}(nV^2)$ 所以总复杂度为 $\mathcal{O}(V^3)$。

状态应该比较对，考虑优化转移，同时转移所有 $j$。

枚举 $j \oplus x$ 从高位到低位第一个和 $k$ 不同的位 $h$, 且 $k$ 这一位为 $0$, 这样 $j \oplus x$ 肯定大于 $k$ 且不会算重。
将 $j, x, k$ 同时除以 $2^h$ 并向下取整，得到 $j', x', k'$, 即只考虑第 $h$ 位及以上。则 $j' \oplus x' = (k' + 1)$。枚举 $j'$ 得到 $x' = (k' + 1) \oplus j'$，由于 $k' + 1 \neq 0$, 所以 $j \neq x$, 就通过 $j', x'$ 得到了 $j, x$ 的大小关系，$x' < j'$ 在前面已经算过了，不管。$j, x$ 在二进制下后 $h$ 位任意填。所以转移为将 $f_{i, j}, j \in [j'2^h, (j' + 1)2^h)$ 加上 $\sum\limits_{t=x'2^h}^{(x'+1)2^h-1}f_{i - 1,t}$。使用差分和前缀和即可。

时间复杂度 $\mathcal{O}(V^2)$。

~~~cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
typedef pair<int, int> pii;
const int N = 1.7e4 + 10, mod = 998244353;
template<typename T>
void dbg(const T &t) { cout << t << endl; }
template<typename Type, typename... Types>
void dbg(const Type& arg, const Types&... args) {
    #ifdef ONLINE_JUDGE
        return ;
    #endif
    cout << arg << ' ';
    dbg(args...);
}   
int n, mx, l[N], c[N], f[N], g[N];
int main() {
    // freopen("data.in", "r", stdin);
    // freopen("data.out", "w", stdout);
    ios::sync_with_stdio(false); cin.tie(0); cout.tie(0);
    cin >> n;
    for (int i = 1; i <= n; i++) cin >> l[i], mx = max(mx, l[i]);
    for (int i = 0; i <= mx; i++) for (int j = 1; j <= n; j++) c[i] += (l[j] >= i);
    int up = mx * 2 / (n - 1), ans = 0;
    for (int k = 0; k < up; k++) {
        for (int i = 0; i <= mx; i++) f[i] = c[i];
        for (int i = 2; i <= n; i++) {
            for (int j = mx; j >= 0; j--) f[j] = (f[j] + f[j + 1]) % mod;
            for (int h = __lg(mx); h >= 0; h--) if (!(k >> h & 1)) {
                int t = k >> h | 1;
                for (int j = 0; j <= (mx >> h); j++) {
                    int l = j << h, r = (t ^ j) << h;
                    if (l <= r) {
                        int val = (f[r] - f[r + (1 << h)] + mod) % mod;
                        g[l] = (g[l] + val) % mod; g[l + (1 << h)] = (g[l + (1 << h)] - val + mod) % mod;
                    }
                }
            }
            for (int j = 1; j <= mx; j++) g[j] = (g[j] + g[j - 1]) % mod;
            for (int j = 0; j <= mx; j++) f[j] = (ll)g[j] * (c[j] - i + 1) % mod, g[j] = 0; 
        }
        for (int i = 0; i <= mx; i++) ans = (ans + f[i]) % mod;
    }
    cout << ans << '\n';
    return 0;
}
~~~
