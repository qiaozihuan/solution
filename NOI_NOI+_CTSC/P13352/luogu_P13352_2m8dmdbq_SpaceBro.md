### Solution

这里给出一种只需要前缀函数和 hash 的做法。

考虑这样一个算法：枚举 $i \in [1, n]$，再枚举 $0 \le len \le l_i$，若存在一个 $j$ 使得 $i$ 的 $len$ 前缀等于 $j$ 的 $len$ 后缀，则有 $B ^ {len}$ 的贡献，可以使用 unordered_map 和 hash 实现。

这样显然会算重，然后考虑如何去重，对于 $s_i, s_j$ 如果有多个合法的 $len$ 则前面的全部会被算重。具体地，我们统计的是 $ans_1 + ans_2 + ... + ans_k$ 的形式，但实际贡献是 $ans_k$。

引理：假如合法序列为 $len_1, len_2, ..., len_k$，那么对于任意 $1 \le x < y \le k$，则在 $s_i$ 上 $len_x$ 是 $len_y$ 的 border。推论：对于任意 $1 \le x < k$，$len_x$ 是 $len_{x + 1}$ 的最长 border.

所以对所有字符串处理前缀函数，由于 $ans_k = ans_1 + (ans_2 - ans_1) + ... + (ans_k - ans_{k - 1})$，故统计贡献时减去最大 border 的贡献即可，时间复杂度关于总长度线性。由于都是整数线性运算，故边运算边取模即可。

### Code

```cpp
#include <bits/stdc++.h>
#define to(c) (c - 'a' + 1)
using namespace std;
typedef long long ll;
typedef unsigned long long ull;

constexpr int N = 3000005;
constexpr ull Base = 1145147777ull;

int n, l[N], border[N];
ll b, mod, ans, pw[N], m[N];
string s[N];
unordered_map <ull, int> mp[N];

int main() {
    cin.tie(0) -> sync_with_stdio(false);
    cin >> n >> b >> mod;
    for (int i = 1; i <= n; ++i) cin >> s[i], l[i] = s[i].size(), s[i] = "#" + s[i];

    pw[0] = 1ll, m[0] = 1ull;
    for (int p = 1; p < N; ++p) pw[p] = pw[p - 1] * b % mod, m[p] = m[p - 1] * Base;
    for (int i = 1; i <= n; ++i) {
        ull hsh = 0ull;
        ++mp[0][hsh];
        for (int j = l[i], len = 1; j; --j, ++len) hsh += m[len - 1] * to(s[i][j]), ++mp[len][hsh];
    }

    for (int str = 1; str <= n; ++str) {
        border[1] = 0, border[0] = -1;
        for (int i = 2; i <= l[str]; ++i) {
            int j = border[i - 1];
            border[i] = 0;
            while (~j) if (s[str][i] == s[str][j + 1]) {
                border[i] = j + 1;
                break;
            }
            else j = border[j];
        }

        ull hsh = 0ull;
        for (int len = 0; len <= l[str]; ++len) {
            if (len) hsh = hsh * Base + to(s[str][len]);
            if (mp[len].count(hsh)) {
                ll cnt = mp[len][hsh];
                ans = (ans + pw[len] * cnt % mod) % mod;
                if (len) ans = (ans - pw[border[len]] * cnt % mod + mod) % mod;
            }
        }
    }

    cout << ans;

    return 0;
}
```

谢谢阅读！
