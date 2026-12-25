该题解使用 ChatGPT 生成，已经通过测试数据评测验证

# 题意简述

设想逐一输出原串的每个不同非空子串，并在每个子串后输出它在原串中的出现次数。求这份输出中每种英文字母和十进制数字各出现了多少次，按字符的 ASCII 值从小到大输出。

# 思路

字母来自不同子串本身，数字来自每个子串的出现次数。两者都可以用后缀自动机（SAM）统计。SAM 从初始状态出发的每条非空路径代表一个子串，路径上转移所标记的字符连起来，就是这个子串。因为同一状态对同一字符至多有一条转移，每个子串也只对应一条路径。

先数数字。对于非初始状态 $u$，到达它的子串共享同一组结束位置，因此出现次数相同。同一状态的所有子串都是其中最长子串的后缀。给这个最长子串依次删去首字母，结束位置集合只会扩大，第一次发生变化时便跳到后缀链接指向的状态 $f_u$。因此留在 $u$ 内的长度恰好从 $\operatorname{len}_{f_u}+1$ 到 $\operatorname{len}_u$，每个长度对应一个子串。把状态 $u$ 的出现次数拆成十进制数字，其中每一位就应计入 $\operatorname{len}_u-\operatorname{len}_{f_u}$ 次。

计算出现次数时，插入一个新前缀就给这个前缀所在的新状态记一次。某个子串在这一位结束，等价于它是当前前缀的后缀。沿后缀链接移动恰好依次访问这些后缀所属的状态，因此按最大长度从大到小，把每个状态的计数加到其后缀链接指向的状态上，就能聚合所有结束位置。复制出来的状态没有对应这次插入的前缀，初始计数为 $0$。

再数字母。固定一条标记为 $c$ 的转移 $u\to v$。一条经过它的子串路径，可以拆成从初始状态走到 $u$ 的前半段、这条转移，以及从 $v$ 继续走的后半段。记两段的方案数分别为 $p_u$ 和 $q_v$，其中后半段允许为空。这两段可以独立选择，因而这条转移为字母 $c$ 贡献 $p_uq_v$。同一个子串若多次含有 $c$，路径上相应的多条转移会各贡献一次。

转移总是走向最大长度更大的状态，所以按最大长度计数排序即可得到拓扑序。每个 $q$ 从 $1$ 开始，再按逆序累加后继的 $q$。初始状态不会是任何转移的终点，因此代码跳过它的 $q$。从初始状态的 $p_0=1$ 开始正序传播 $p$，同时用边两端的 $p$ 和 $q$ 统计字母。任一字母的答案至多为所有子串区间的长度和，即 $n(n+1)(n+2)/6$。经过固定转移的路径数也不会超过所有不同子串的数量，所以用有符号 64 位整数保存中间乘积与总数。

# 复杂度分析

设 $n$ 为原串长度，$A=52$ 为字母表大小。SAM 的状态数为 $O(n)$，初始化及复制一份转移表需要 $O(A)$。拓扑排序与两次 DP 在 $O(nA)$ 的时间上界内，按十进制拆分每个状态的出现次数需要 $O(n\log n)$ 时间。因此总时间复杂度为 $O(n(A+\log n))$，空间复杂度为 $O(nA)$。

# 参考代码

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

constexpr int A = 52;
const string alphabet = "ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz";

struct State {
    array<int, A> to{};
    unsigned long long mask = 0;
    int len = 0, link = -1, occ = 0;
};

struct SAM {
    vector<State> st;
    int last = 0;

    explicit SAM(int n) {
        st.reserve(2 * n);
        st.emplace_back();
    }

    void extend(int c) {
        int u = st.size(), p = last;
        st.emplace_back();
        st[u].len = st[last].len + 1;
        st[u].occ = 1;
        while (p != -1 && !st[p].to[c]) {
            st[p].to[c] = u;
            st[p].mask |= 1ULL << c;
            p = st[p].link;
        }
        if (p == -1) {
            st[u].link = 0;
        } else {
            int q = st[p].to[c];
            if (st[p].len + 1 == st[q].len) {
                st[u].link = q;
            } else {
                // 拆出短的一组子串，转移继承自 q，结束位置随后统一累加。
                int clone = st.size();
                st.push_back(st[q]);
                st[clone].len = st[p].len + 1;
                st[clone].occ = 0;
                while (p != -1 && st[p].to[c] == q) {
                    st[p].to[c] = clone;
                    p = st[p].link;
                }
                st[q].link = st[u].link = clone;
            }
        }
        last = u;
    }
};

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    string s;
    cin >> s;
    int n = s.size();
    SAM sam(n);
    for (char c : s)
        sam.extend(c <= 'Z' ? c - 'A' : c - 'a' + 26);

    auto& st = sam.st;
    int sz = st.size();
    vector<int> cnt(n + 1), order(sz);
    for (const State& u : st) ++cnt[u.len];
    for (int i = 1; i <= n; ++i) cnt[i] += cnt[i - 1];
    for (int u = sz - 1; u >= 0; --u) order[--cnt[st[u].len]] = u;

    vector<ll> p(sz), q(sz, 1);
    array<ll, 10> digits{};
    array<ll, A> letters{};
    for (int i = sz - 1; i > 0; --i) {
        int u = order[i], v = st[u].link;
        st[v].occ += st[u].occ;
        int ways = st[u].len - st[v].len;
        for (int x = st[u].occ; x > 0; x /= 10)
            digits[x % 10] += ways;

        // mask 只枚举实际存在的转移。
        for (auto mask = st[u].mask; mask; mask &= mask - 1) {
            int c = __builtin_ctzll(mask);
            q[u] += q[st[u].to[c]];
        }
    }

    p[0] = 1;
    for (int u : order) {
        for (auto mask = st[u].mask; mask; mask &= mask - 1) {
            int c = __builtin_ctzll(mask);
            int v = st[u].to[c];
            p[v] += p[u];
            letters[c] += p[u] * q[v];
        }
    }

    for (int i = 0; i < 10; ++i)
        if (digits[i]) cout << i << ' ' << digits[i] << '\n';
    for (int i = 0; i < A; ++i)
        if (letters[i]) cout << alphabet[i] << ' ' << letters[i] << '\n';
    return 0;
}
```
