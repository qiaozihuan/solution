### 思路

Champernowne 字符串中的任意位置，都可以唯一表示为“从整数 $x$ 的第 $o$ 位开始”，其中 $0\le o<\operatorname{len}(x)$。因此可以枚举 $x$ 的十进制长度 $L$，以及起始偏移 $o$，然后求满足模式串的最小 $x$。

设模式串长度为 $m$。只需要枚举 $1\le L\le m+1$。这是因为，无论模式串是什么，都可以先将问号任意替换，再构造一个十进制表示为 `1` 加上该模式串的 $(m+1)$ 位整数，并从偏移 $1$ 开始匹配。这个匹配完全位于一个整数内部，所以一定存在长度不超过 $m+1$ 的答案。

固定 $L,o$ 后，先考虑模式经过的所有整数都是 $L$ 位数，即没有经过

$$
99\ldots9\longrightarrow100\ldots0
$$

这个位数增长点。

模式串的第 $p$ 个字符对应总偏移 $o+p$。于是它属于整数 $x+r$，并对应这个整数从左往右数的第 $j$ 位，其中

$$
r=\left\lfloor\frac{o+p}{L}\right\rfloor,\qquad
j=(o+p)\bmod L.
$$

设模式最多经过 $x,x+1,\ldots,x+R$，则 $R=\lfloor(o+m-1)/L\rfloor$。问题变成：求最小的 $L$ 位整数 $x$，使每个 $x+r$ 的指定数位满足模式串中的固定数字。

可以从低位到高位同时计算所有 $x+r$。设当前处理 $x$ 的某一位，该位数字为 $d$；对于每个 $r$，设这一列的进位为 $c_r$，那么 $x+r$ 在这一位的数字为 $(d+c_r)\bmod 10$，传向下一位的进位为 $\lfloor(d+c_r)/10\rfloor$。

在最低位开始处理前，相当于还要把整个 $r$ 加到 $x$ 上，因此初始进位向量为

$$
(c_0,c_1,\ldots,c_R)=(0,1,\ldots,R).
$$

每一位枚举 $d=0,\ldots,9$，检查所有固定数字约束，再计算新的进位向量。最高位不能为 $0$；处理完 $L$ 位后，所有进位必须为 $0$，这同时保证 $x+R<10^L$，即没有跨越位数增长点。

DP 状态只需要记录进位向量。对于同一个进位向量，只保留当前已经处理的低位部分中数值最小的一个。原因是，之后的高位转移只与进位向量有关；若未来选择相同的高位，较小的低位一定得到较小的完整整数。

进位向量的状态数很少。处理了 $k$ 个低位后，设这 $k$ 位组成的数为 $u$，则第 $r$ 个进位为

$$
\left\lfloor\frac{u+r}{10^k}\right\rfloor.
$$

当 $k\ge2$ 时，由于 $r\le25$，每个进位只能是 $0$ 或 $1$，而且整个向量只由一个分界位置决定。因此每一层只有 $O(m)$ 种不同状态。

剩下还要处理经过位数增长点的情况。如果模式从某个 $L$ 位整数 $x$ 开始，并在之后到达 $10^L$，那么必有

$$
x=10^L-q.
$$

长度为 $m$ 的模式最多经过 $m$ 个整数，所以只需枚举 $1\le q\le m$。对于这些至多 $m$ 个特殊候选，直接生成从 $x$ 开始的一小段 Champernowne 字符串并检查即可。

找到候选整数 $x$ 和偏移 $o$ 后，还要计算它对应的全局位置。所有位数小于 $L$ 的正整数总共贡献

$$
D_L=\sum_{d=1}^{L-1}9\cdot10^{d-1}\cdot d
$$

个字符。因此起始位置为

$$
D_L+(x-10^{L-1})L+o+1.
$$

枚举所有 $L,o$，取这个值的最小值，最后再对 $998244353$ 取模。

因为 $L\le26$ 且 $x<10^{26}$，所有候选位置均小于 $27\cdot10^{26}$，远小于有符号 `__int128` 的上界，所以无需大整数库。

### 复杂度分析

设模式串长度为 $m\le25$。

共有 $O(m^2)$ 组 $(L,o)$。不跨越位数增长点的数位 DP 每层有 $O(m)$ 个进位状态，每次转移最多检查 $O(m)$ 个进位。结合不同 $L$ 下实际经过整数数目的变化，总开销不超过 $O(m^3\log m)$。

跨越位数增长点的部分，对每组 $(L,o)$ 枚举 $O(m)$ 个候选，每次花费 $O(m)$ 检查，因此时间复杂度为 $O(m^4)$。

总时间复杂度为 $O(m^4)$，空间复杂度为 $O(m^2)$。在 $m\le25$、$t\le10$ 和 $10$ 秒时限下余量充足。

### 参考代码

```cpp
#include <bits/stdc++.h>
using namespace std;

using i128 = __int128_t;

constexpr int MOD = 998244353;

bool match(char a, char b) {
    return a == '?' || a == b;
}

i128 parse_int(const string &s) {
    i128 x = 0;
    for (char c : s) {
        x = x * 10 + c - '0';
    }
    return x;
}

string to_string(i128 x) {
    if (x == 0) return "0";

    string s;
    while (x) {
        s += char('0' + x % 10);
        x /= 10;
    }
    reverse(s.begin(), s.end());
    return s;
}

// 不跨越 99...9 -> 100...0 时，求固定 L、o 下最小的 x。
optional<string> get_min_x(const string &s, int len, int off) {
    int m = s.size();
    int R = (off + m - 1) / len;

    // need[k][r]：x+r 从右往左第 k 位的固定数字。
    vector need(len, vector<int>(R + 1, -1));

    for (int p = 0; p < m; ++p) {
        if (s[p] == '?') {
            continue;
        }

        int t = off + p;
        int r = t / len;
        int k = len - 1 - t % len;
        int d = s[p] - '0';

        if (need[k][r] != -1 && need[k][r] != d) {
            return nullopt;
        }
        need[k][r] = d;
    }

    vector<int> init(R + 1);
    iota(init.begin(), init.end(), 0);

    // 对每个进位向量，仅保留最小的已处理低位。
    map<vector<int>, string> dp{{init, ""}};

    for (int k = 0; k < len; ++k) {
        map<vector<int>, string> ndp;

        for (const auto &[carry, suf] : dp) {
            int low = (k + 1 == len);

            for (int d = low; d <= 9; ++d) {
                vector<int> nxt(R + 1);
                bool ok = true;

                for (int r = 0; r <= R; ++r) {
                    int v = d + carry[r];

                    if (need[k][r] != -1 &&
                        need[k][r] != v % 10) {
                        ok = false;
                        break;
                    }

                    nxt[r] = v / 10;
                }

                if (!ok) {
                    continue;
                }

                string cur = char('0' + d) + suf;
                auto it = ndp.find(nxt);

                if (it == ndp.end() || cur < it->second) {
                    ndp[nxt] = cur;
                }
            }
        }

        dp.swap(ndp);
    }

    vector<int> zero(R + 1);
    auto it = dp.find(zero);

    if (it == dp.end()) {
        return nullopt;
    }
    return it->second;
}

bool check_cross(const string &s, i128 x, int off) {
    string cur = to_string(x);

    if (off >= (int)cur.size()) {
        return false;
    }

    string t = cur.substr(off);
    while (t.size() < s.size()) {
        ++x;
        t += to_string(x);
    }

    for (int i = 0; i < (int)s.size(); ++i) {
        if (!match(s[i], t[i])) {
            return false;
        }
    }
    return true;
}

int solve(const string &s) {
    int m = s.size();

    vector<i128> pw(m + 2);
    vector<i128> before(m + 2);

    pw[0] = 1;
    for (int i = 1; i <= m + 1; ++i) {
        pw[i] = pw[i - 1] * 10;
    }

    for (int len = 1; len <= m; ++len) {
        before[len + 1]
            = before[len] + 9 * pw[len - 1] * len;
    }

    i128 best = -1;

    auto relax = [&](i128 x, int len, int off) {
        i128 pos = before[len]
                 + (x - pw[len - 1]) * len
                 + off + 1;

        if (best < 0 || pos < best) {
            best = pos;
        }
    };

    for (int len = 1; len <= m + 1; ++len) {
        for (int off = 0; off < len; ++off) {
            if (auto x = get_min_x(s, len, off)) {
                relax(parse_int(*x), len, off);
            }

            // 跨过位数增长点时，x 只能是 10^len-q。
            for (int q = 1; q <= m; ++q) {
                i128 x = pw[len] - q;

                if (x < pw[len - 1]) {
                    break;
                }

                if (check_cross(s, x, off)) {
                    relax(x, len, off);
                }
            }
        }
    }

    return best % MOD;
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int t;
    cin >> t;

    while (t--) {
        string s;
        cin >> s;
        cout << solve(s) << '\n';
    }

    return 0;
}
```
