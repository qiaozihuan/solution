## Analysis

设拼接串为 $W = s[i \dots j] + t[1 \dots k]$。因为 $j - i + 1 > k$，可将 $s[i \dots j]$ 在位置 $p = i + k - 1$ 处拆为两段：

1. 左段 $s[i \dots p]$：长度为 $k$，需满足 $s[i \dots p] = (t[1 \dots k])^R$；
2. 右段 $s[p + 1 \dots j]$：非空，且自身必须是回文串。

两部分在分界点 $p$ 处**完全独立**，由乘法原理，总答案即：

$$
\sum_{p=1}^{|s|-1} (\text{以 } p \text{ 结尾且与 } t^R \text{ 匹配的 } k \text{ 的数量}) \times (\text{以 } p + 1 \text{ 开头的回文子串数量})
$$

## Details

1. 预处理以每个位置开头的回文串个数：
   
   - 分别枚举奇回文和偶回文的对称中心，二分求出最大回文半长 $R$。
   - 若中心为 $i$、最大半长为 $R$，则半径可取 $1 \sim R$，对应的回文左端点覆盖区间 $[i - R + 1, i]$。
   - 用差分数组进行区间加 $1$，最后做一次前缀和，得到以 $x$ 为起点的回文串总数。

2. 二分求各分界点的合法 $k$ 数量：
   
   - 枚举分界点 $p$，二分最大的匹配长度。

## Code

```cpp
#include <iostream>
#include <algorithm>
#include <string>

using ll = long long;
constexpr int MAXN = 1e6 + 10;
constexpr int mod = 998244353;
constexpr int base = 131;

int exp[MAXN];
int hsh1[MAXN], hsh2[MAXN];
int rhsh1[MAXN], rhsh2[MAXN];

inline int get(int l, int r, int* hsh) { return l > r ? 0 : (hsh[r] - 1ll * hsh[l - 1] * exp[r - l + 1] % mod + mod) % mod; }
inline int rget(int l, int r, int* hsh) { return l > r ? 0 : (hsh[l] - 1ll * hsh[r + 1] * exp[r - l + 1] % mod + mod) % mod; }

int st[MAXN];

int main() {
    std::ios::sync_with_stdio(false);
    std::cin.tie(nullptr);

    int n, m;
    std::string s, t;

    std::cin >> s >> t;

    n = s.size(), s = " " + s;
    m = t.size(), t = " " + t;

    exp[0] = 1;
    for (int i = 1; i <= n; i++) { exp[i] = 1ll * exp[i - 1] * base % mod; }

    for (int i = 1; i <= n; i++) { hsh1[i] = (1ll * hsh1[i - 1] * base + (s[i] - 'a' + 1)) % mod; }
    for (int i = 1; i <= n; i++) { hsh2[i] = (1ll * hsh2[i - 1] * base + (t[i] - 'a' + 1)) % mod; }
    for (int i = n; i; i--) { rhsh1[i] = (1ll * rhsh1[i + 1] * base + (s[i] - 'a' + 1)) % mod; }
    for (int i = n; i; i--) { rhsh2[i] = (1ll * rhsh2[i + 1] * base + (t[i] - 'a' + 1)) % mod; }

    for (int i = 1; i <= n; i++) {
        auto check = [&](int pos, int len) {
            int l = pos - len + 1;
            int r = pos + len - 1;
            if (l < 1 || r > n) return false;
            return get(l, pos, hsh1) == rget(pos, r, rhsh1);
        };
        int low = 1, high = std::min(n - i + 1, i);
        while (low <= high) {
            int mid = (low + high) >> 1;
            if (check(i, mid)) low = mid + 1;
            else high = mid - 1;
        }
        st[i - high + 1]++;
        st[i + 1]--;
    }

    for (int i = 1; i < n; i++) {
        auto check = [&](int pos, int len) {
            int l = pos - len + 1;
            int r = pos + len;
            if (l < 1 || r > n) return false;
            return get(l, pos, hsh1) == rget(pos + 1, r, rhsh1);
        };
        if (s[i] != s[i + 1]) continue;
        int low = 1, high = std::min(n - i, i);
        while (low <= high) {
            int mid = (low + high) >> 1;
            if (check(i, mid)) low = mid + 1;
            else high = mid - 1;
        }
        st[i - high + 1]++;
        st[i + 1]--;
    }

    for (int i = 1; i <= n; i++) { st[i] = st[i - 1] + st[i]; }

    ll res = 0;

    for (int i = 1; i < n; i++) {
        auto check = [&](int pos, int len) {
            int l = pos - len + 1;
            int r = pos;
            if (l < 1) return false;
            return get(l, r, hsh1) == rget(1, len, rhsh2);
        };
        if (s[i] != t[1]) continue;
        int low = 1, high = std::min(m, i);
        while (low <= high) {
            int mid = (low + high) >> 1;
            if (check(i, mid)) low = mid + 1;
            else high = mid - 1;
        }

        res += 1ll * st[i + 1] * high;
    }

    std::cout << res << std::endl;

    return 0;
}
```
