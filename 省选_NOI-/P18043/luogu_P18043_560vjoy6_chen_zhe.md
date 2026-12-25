该题解使用 ChatGPT 生成，已经通过测试数据评测验证。

# 题意简述

从 $n$ 个互异字符中选出若干个。选字符 $i$ 得到 $d_{i,i}$ 分，同时选字符 $i,j$（$i<j$）还会得到 $d_{i,j}$ 分。每项分数都可能为负，允许选择空集，输出任意一个得分最高的子集。

# 思路

字符数最多为 $30$，可以枚举所有子集，但要尽量让每个子集只花很少的时间。先把字符从中间切成左右两组。一个选法由左组子集 $A$ 和右组子集 $B$ 决定。记 $f(A)$ 和 $g(B)$ 分别为两组的组内分数，单个字符的对角项也计入本组。剩下的都是跨组的成对项。固定 $A$ 后，右组字符 $i$ 一旦被选中，就会产生 $w_i(A)=\sum_{x\in A}d_{x,i}$ 分，取值与右组还选了谁无关。于是总分为 $f(A)+g(B)+\sum_{i\in B}w_i(A)$，每项贡献恰好出现一次。

为了快速查出最后一项，把右组掩码再拆成低位掩码 $l$ 和高位掩码 $h$。每换一个 $A$，分别算这两小段的跨组子集和，记作 $u(l)$ 和 $v(h)$。取这两张表各查一次，原式就变成 $f(A)+v(h)+g(B)+u(l)$。其中 $g(B)$ 由完整掩码查询，已经包含右组低位字符和高位字符之间的成对项。

接下来按 $A,h,l$ 的顺序枚举。固定 $A,h$ 时，待枚举的 $g(B)$ 是一段连续的数组，只有 $g(B)$ 与 $u(l)$ 随 $l$ 改变。可以先把两者各自的最大值相加作上界，再加上固定的 $f(A)+v(h)$。两项最大值即使要在不同的 $l$ 上才能取到，这个上界也仍然成立。若上界至多等于已经找到的分数，这批候选都可以跳过。否则扫描这一段，发现更好的分数就记下对应的完整掩码。

这几张表都按整数掩码顺序计算。非空掩码删掉最低位后，对应表项已经算过。求组内分数时，在旧分数上加回最低位字符的对角项及它与其余已选字符的成对项。求 $w_i(A)$、$u(l)$ 和 $v(h)$ 时，加回最低位字符的单项贡献即可。枚举时每个子集恰好对应一组 $A,h,l$。被跳过的子集都无法改善当前解，最后保存的子集因此达到全局最大值。初始分数为 $0$，掩码为空，当所有非空集合都得负分时自然输出空集。

# 复杂度分析

设左组有 $a=\lfloor n/2\rfloor$ 个字符，右组有 $b=\lceil n/2\rceil$ 个字符。预处理组内分数和 $w_i(A)$ 用 $O(n2^b)$ 时间。每个 $A$ 计算低位与高位的跨组子集和，并至多扫描 $2^b$ 个右组子集，最坏时间复杂度为 $O(n2^b+2^n)$。空间复杂度为 $O(n2^a+2^b)$。全部成对项与对角项的绝对值之和不超过 $10^6 n(n+1)/2$，可以使用 `int`。

# 参考代码

```cpp
#include <bits/stdc++.h>
using namespace std;

int d[30][30];

// 处理 first 开始的连续一组，记录每个子集来自组内的分数。
vector<int> group_score(int first, int size) {
    vector<int> f(1 << size);
    for (int mask = 1; mask < (1 << size); ++mask) {
        int x = first + __builtin_ctz(mask);
        int rest = mask & (mask - 1);
        int value = f[rest] + d[x][x];
        for (int bits = rest; bits; bits &= bits - 1) {
            value += d[x][first + __builtin_ctz(bits)];
        }
        f[mask] = value;
    }
    return f;
}

int subset_sums(vector<int>& f, const int* w) {
    int best = 0;
    for (int mask = 1; mask < int(f.size()); ++mask) {
        f[mask] = f[mask & (mask - 1)] + w[__builtin_ctz(mask)];
        best = max(best, f[mask]);
    }
    return best;
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    string s;
    cin >> s;
    int n = int(s.size());
    for (int i = 0; i < n; ++i) {
        for (int j = i; j < n; ++j) cin >> d[i][j];
    }
    int a = n / 2, b = n - a;
    int p = b / 2, q = b - p;
    int low_size = 1 << p, high_size = 1 << q;
    vector<int> left = group_score(0, a), right = group_score(a, b);
    vector<array<int, 15>> cross(1 << a);
    for (int mask = 1; mask < (1 << a); ++mask) {
        int x = __builtin_ctz(mask), rest = mask & (mask - 1);
        for (int i = 0; i < b; ++i) cross[mask][i] = cross[rest][i] + d[x][a + i];
    }
    vector<int> mx(high_size), low(low_size), high(high_size);
    for (int h = 0; h < high_size; ++h) {
        int start = h * low_size;
        mx[h] = *max_element(right.begin() + start, right.begin() + start + low_size);
    }

    int best = 0, ans_a = 0, ans_b = 0;
    for (int A = 0; A < (1 << a); ++A) {
        int max_low = subset_sums(low, cross[A].data());
        subset_sums(high, cross[A].data() + p);
        for (int h = 0; h < high_size; ++h) {
            int base = left[A] + high[h];
            if (base + mx[h] + max_low <= best) continue;
            int start = h * low_size;
            // 先单独扫描分值，只有刷新最优值时才回溯选法。
            int val = numeric_limits<int>::min();
            for (int l = 0; l < low_size; ++l) val = max(val, right[start + l] + low[l]);
            if (base + val <= best) continue;
            best = base + val;
            ans_a = A;
            for (int l = 0; l < low_size; ++l) {
                if (right[start + l] + low[l] == val) {
                    ans_b = start + l;
                    break;
                }
            }
        }
    }
    int mask = ans_a | (ans_b << a);
    cout << __builtin_popcount(unsigned(mask)) << '\n';
    for (int i = 0; i < n; ++i) {
        if ((mask >> i) & 1) cout << s[i];
    }
    cout << '\n';
    return 0;
}
```
