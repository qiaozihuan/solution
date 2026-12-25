很妙的题。

分类讨论一下。

第一种情况，若 $s$ 存在最小整周期，则每进行一次操作，$s$ 的 border 便翻一倍，举个例子（括号内为 border，红色为新增部分）：

$$\texttt{abcabcabc}(6)$$
$$\texttt{abcabcabc\color{red}abcabc\color{black}}(12)$$

如果要证明一下，就记最小整周期字符串是 $t$，$s = \underbrace{t+t+\cdots + t}_{m 个}$，加号表示连接，border 是 $(m-1)|t|$，$|t|$ 是字符串 $t$ 的长度。那么操作一次后字符串变为 $s = \underbrace{t+t+\cdots + t}_{2m -1 个}$，border 是 $(2m-2)|t| = 2 \cdot (m-1)|t|$，得证。

形式化地记 $\pi$ 为 $s$ 的 border，那么第 $i$ 次操作要添加 $\pi^{i-1}$ 个字符，这是公比为 $2$ 的等比数列，直接套求和公式，$a_n = \dfrac{a_1(1-q^n)}{1 - q}$，那么答案为 $n + \dfrac{1-2^k}{1-2} = n+2^k-1$。

第二种情况，$s$ 不存在最小整周期，border 会增大 $O(\log n)$ 次停止，之后一直恒为一个数，这个证明有点复杂，可以参考一下[出题人的证明](https://www.luogu.com.cn/article/wvmppdu5)，我这篇题解的目的是提供一个详细的实现步骤。

知道了这个，我们思考一下 border 如何会增长。举个例子：

$$\texttt{abababcab}(2)$$
$$\texttt{abababcab\color{red}ab}(4)$$
$$\texttt{abababcabab\color{red}abab}(6)$$
$$\texttt{abababcabababab\color{red}ababab}(6)$$

发现了一些规律？如果 border 增长，$s$ 一定是形如这样，记 $T$ 是 $s$ 的 border，$X$ 是任意字符串。

$$s = \underbrace{TT\cdots T}_{若干个 T}XT$$

同样的，每操作一次，border 就会翻一倍，似乎最终 border 就恒为 $2^{\left\lfloor\log_2c\right\rfloor}|T|$ 了。

这是不对的，反例是 $\texttt{aaabaa}$，最终 border 是 $3$。

若 $X$ 的前缀是 $T$ 的一个最小整周期，这个 border 会再变大一点，不是翻倍。

这个咋求呢？设 $Y$ 是初始状态下 $s$ 的 border 的最小整周期。如果 $Y$ 不存在，border 不会变大了。否则就往后判断 $X$ 的前缀有多少个 $Y$。记那若干个 $T$ 中和 $X$ 的前缀中一共有 $c$ 个 $Y$，最终的 border 就是 $c|Y|$。

最后看看怎么实现这些步骤。
- 求 border 用 kmp。另外这题多次运用周期 $p$ 和 border $\pi$ 的关系 $p + \pi = |s|$，若 $|s| \bmod (|s| - \pi)=0$，那么 $p = |s| - \pi$ 就是 $s$ 的最小整周期，证明去网上找吧，不是重点。
- 往后找连续相等字符串，即快速判断两区间字符串是否相等，使用字符串哈希解决。

时间复杂度 $O(n + \log k)$。

```cpp
#include <bits/stdc++.h>

using namespace std;

using ll = long long;
using pii = pair<int, int>;
using ull = unsigned long long;

#ifdef ONLINE_JUDGE
#define debug(...) 0
#else
#define debug(...) fprintf(stderr, __VA_ARGS__), fflush(stderr)
#endif

const int N = 2e6 + 5;
const int mod = 998244353;
const int base = 233;

int n; ll k;

char str[N];

ull hs[N], pw[N];
ull query(int l, int r) {return hs[r] - hs[l - 1] * pw[r - l + 1];}

int ne[N];

int qpow(int a, ll b) {
    int res = 1;
    while (b) {
        if (b & 1) res = 1ll * res * a % mod;
        a = 1ll * a * a % mod;
        b >>= 1;
    }
    return res;
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    cin >> n >> k >> str + 1;

    pw[0] = 1;
    for (int i = 1; i <= n; i++) {
        hs[i] = hs[i - 1] * base + str[i];
        pw[i] = pw[i - 1] * base;
    }

    for (int i = 2, j = 0; i <= n; i++) {
        while (j && str[j + 1] != str[i]) j = ne[j];
        if (str[j + 1] == str[i]) j++;
        ne[i] = j;
    }

    int period = n - ne[n];
    int ans = n;
    if (n % period == 0) {
        ans = (ans + 1ll * ne[n] * (qpow(2, k) - 1) + mod) % mod;
    } else if (ne[n]) {
        int cnt = 1;
        for (int i = ne[n] + 1; i + ne[n] - 1 <= n; i += ne[n])
            if (query(i, i + ne[n] - 1) == query(1, ne[n]))
                cnt++;
            else break;

        int add = 1;
        while (k && add <= cnt) {
            ans = (ans + 1ll * ne[n] * add) % mod;
            add <<= 1;
            k--;
        }

        int len = 1ll * cnt * ne[n] % mod;

        if (ne[ne[n]] && ne[n] % (ne[n] - ne[ne[n]]) == 0) {
            int cyc = ne[n] - ne[ne[n]];
            int t = 1;
            for (int i = cyc + 1; i + cyc - 1 <= n; i += cyc)
                if (query(i, i + cyc - 1) == query(1, cyc))
                    t++;
                else break;

            len = 1ll * t * cyc % mod;
        }

        ans = (ans + 1ll * k % mod * len) % mod;
    }
    cout << ans << "\n";

    return 0;
}
```
