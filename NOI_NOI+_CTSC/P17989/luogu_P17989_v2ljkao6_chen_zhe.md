该题解使用 ChatGPT 生成，已经通过测试数据评测验证。

# 题意简述

给定长度均为 $n$ 的密文 $s$ 和猜测的明文 $t$。加密时，对 $t$ 的全部字母做同一个凯撒偏移，再将整个串循环移位。选择这两种偏移量，使加密结果与 $s$ 的不同位置数最少。

# 思路

先固定循环右移量 $r$，暂时不做凯撒偏移。在这一对齐方式下，每一对字母都能**独立给出使它们匹配所需的凯撒偏移量**。记字母编号为 $0$ 到 $K-1$，其中 $K=26$，字符串下标从 $0$ 开始。若明文下标 $j$ 对齐密文下标 $i$，则 $i-j\equiv r\pmod n$，这一对字母要求的偏移量就是 $s_i-t_j$ 模 $K$ 的值。令 $M_r[d]$ 为要求偏移量 $d$ 的位置数，最少错误数便是 $n-\max_{r,d}M_r[d]$。

直接枚举对齐方式的瓶颈在于，每种方式都要重新比较 $n$ 对位置。卷积能按位置差批量汇总，而这里还要按字母编号之差分类。为同时处理两种差值，可以先用一个与字母差有关的权值替代每一对字母，让这个权值拆成密文与明文各自的因子。具体来说，取质数模数 $P=13631489$ 及原根 $15$。试除到 $3692$ 可验证 $P$ 为质数。由于 $P-1$ 的质因数只有 $2,13$，再检查 $15^{(P-1)/2}\not\equiv 1\pmod P$ 和 $15^{(P-1)/13}\not\equiv 1\pmod P$，即可验证 $15$ 是原根。由于 $P-1=13\cdot2^{20}$，既能做所需长度的 NTT，也能取到一个 $K$ 次本原单位根 $\omega=15^{(P-1)/K}\bmod P$。考虑把 $M_r$ 看成一个长度为 $K$ 的序列，对它做正变换。其第 $k$ 项为

$$
F_r[k]
=\sum_{d=0}^{K-1}M_r[d]\omega^{kd}
=\sum_{i-j\equiv r\pmod n}\omega^{k s_i}\omega^{-k t_j}.
$$

右边每项已经是两个位置各自权值的乘积，所以对每个 $k$ 做一次卷积即可同时得到所有 $r$ 的结果。令 $A_i=\omega^{k s_i}$、$B_{n-1-j}=\omega^{-k t_j}$。明文权值按反序放入 $B$，因此卷积 $C=A*B$ 中，一对下标 $(i,j)$ 的乘积会落到第 $n-1+i-j$ 项。位置差 $i-j$ 的范围是 $[-(n-1),n-1]$。对 $r>0$，与 $r$ 同余的差值恰好有 $r$ 和 $r-n$，所以 $F_r[k]=C_{n-1+r}+C_{r-1}$。当 $r=0$ 时直接取 $C_{n-1}$。此外，$k=0$ 对应所有权值都为 $1$，故 $F_r[0]=n$，无需做卷积。

现在对每个 $r$ 做一次长度为 $K$ 的逆变换，按式 $M_r[d]=K^{-1}\sum_{k=0}^{K-1}F_r[k]\omega^{-kd}$ 恢复匹配数。这里可以直接枚举求和，因为字母表很小。若某对字母要求的偏移量恰为 $d$，它在逆变换的求和中产生 $K$ 个 $1$，乘 $K^{-1}$ 后贡献 $1$。若偏移量为 $d'\ne d$，它产生的是以 $\omega^{d'-d}$ 为公比的 $K$ 项等比数列，和为 $0$。因此最终得到的正是各个偏移量下的匹配数。由于匹配数至多是 $n<P$，逆变换返回的模 $P$ 余数就是原来的非负整数。实现时，把 $K^{-1}\omega^{-kd}$ 预处理进权值。求和时最多有 $26$ 个小于 $P^2$ 的乘积，可以先用 64 位整数累加，最后只取模一次。

# 复杂度分析

设 NTT 的长度 $L$ 为不小于 $2n-1$ 的最小二的幂。对 $K-1$ 个频率求卷积的总时间复杂度为 $O(KL\log L)$，恢复匹配数需要 $O(nK^2)$ 时间。总时间复杂度为 $O(KL\log L+nK^2)$，空间复杂度为 $O(nK+L)$。其中 $K=26$，$L\le 2^{19}$。

# 参考代码

```cpp
#include <algorithm>
#include <array>
#include <cstdint>
#include <iostream>
#include <string>
#include <vector>
using namespace std;

constexpr int K = 26;
constexpr int MOD = 13631489;  // 13 * 2^20 + 1
constexpr int ROOT = 15;

int mul(int a, int b) {
    return static_cast<int>(1LL * a * b % MOD);
}

int add(int a, int b) {
    int sum = a + b;
    return sum < MOD ? sum : sum - MOD;
}

int power(int a, int b) {
    int ans = 1;
    while (b > 0) {
        if (b & 1) {
            ans = mul(ans, a);
        }
        a = mul(a, a);
        b >>= 1;
    }
    return ans;
}

class NTT {
    int len;
    vector<int> rev, roots;

public:
    explicit NTT(int size) : len(size), rev(size), roots(size) {
        for (int i = 1; i < len; ++i) {
            rev[i] = (rev[i >> 1] >> 1) | ((i & 1) * (len >> 1));
        }
        for (int half = 1; half < len; half <<= 1) {
            int w = power(ROOT, (MOD - 1) / (2 * half));
            roots[half] = 1;
            for (int j = 1; j < half; ++j) {
                roots[half + j] = mul(roots[half + j - 1], w);
            }
        }
    }

    void transform(vector<int>& a, bool inverse = false) const {
        for (int i = 0; i < len; ++i) {
            if (i < rev[i]) {
                swap(a[i], a[rev[i]]);
            }
        }
        for (int half = 1; half < len; half <<= 1) {
            for (int i = 0; i < len; i += 2 * half) {
                for (int j = 0; j < half; ++j) {
                    int x = a[i + j];
                    int y = mul(a[i + half + j], roots[half + j]);
                    a[i + j] = add(x, y);
                    a[i + half + j] = x >= y ? x - y : x - y + MOD;
                }
            }
        }
        if (inverse) {
            // 逆变换的第 i 项来自正变换的第 -i 项，再除以长度。
            reverse(a.begin() + 1, a.end());
            int inv_len = power(len, MOD - 2);
            for (int& x : a) {
                x = mul(x, inv_len);
            }
        }
    }
};

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    string s, t;
    cin >> n >> s >> t;
    int len = 1;
    while (len < 2 * n - 1) {
        len <<= 1;
    }
    NTT ntt(len);
    int w = power(ROOT, (MOD - 1) / K);
    array<int, K> wp;
    wp[0] = 1;
    for (int i = 1; i < K; ++i) {
        wp[i] = mul(wp[i - 1], w);
    }

    vector<array<int, K>> freq(n);
    vector<int> a(len), b(len);
    for (auto& row : freq) {
        row[0] = n;
    }
    for (int k = 1; k < K; ++k) {
        fill(a.begin(), a.end(), 0);
        fill(b.begin(), b.end(), 0);
        for (int i = 0; i < n; ++i) {
            a[i] = wp[k * (s[i] - 'a') % K];
            b[n - 1 - i] = wp[k * (K - (t[i] - 'a')) % K];
        }
        ntt.transform(a);
        ntt.transform(b);
        for (int i = 0; i < len; ++i) {
            a[i] = mul(a[i], b[i]);
        }
        ntt.transform(a, true);
        // 固定循环位移 r 时，位置之差可能是 r 或 r-n。
        for (int r = 0; r < n; ++r) {
            freq[r][k] = r == 0 ? a[n - 1] : add(a[n - 1 + r], a[r - 1]);
        }
    }

    int best = 0;
    int inv_k = power(K, MOD - 2);
    for (int d = 0; d < K; ++d) {
        array<int, K> weight;
        for (int k = 0; k < K; ++k) {
            weight[k] = mul(wp[(K - d) * k % K], inv_k);
        }
        for (const auto& row : freq) {
            uint64_t sum = 0;
            for (int k = 0; k < K; ++k) {
                sum += static_cast<uint64_t>(row[k]) * weight[k];
            }
            best = max(best, static_cast<int>(sum % MOD));
        }
    }
    cout << n - best << '\n';
    return 0;
}
```
