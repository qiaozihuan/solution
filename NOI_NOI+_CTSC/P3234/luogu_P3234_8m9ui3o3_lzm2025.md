## 题意简述

给定 $n$ 个带通配符的字符串。定义 $s_1$ 和 $s_2$ 匹配当且仅当可以将两个字符串内的通配符替换为任意字符串（可以为空串）后 $s_1 = s_2$。问这 $n$ 个字符串是否两两匹配。

多测，$t \le 10$，$n \le 10^5$，输入文件大小不超过 $10 \text{MB}$（即 $\sum |s_i| \le 10 \times 2^{20}$），$n \max |s_i| \le 2 \times 10^8$。

## 思路

### 存在字符串没有通配符

设一个没有通配符的字符串为 $s_x$。剩下的字符串一定需要通过替换通配符的方式来得到 $s_x$，而由于所有的字符串现在都变成了 $s_x$，故它们之间也是两两匹配的。现在只需要判断一个字符串 $s_i$ 能否变为 $s_x$。

考虑按照 $s_i$ 中通配符的位置，将 $s_i$ 划分成多个子串 $s'_1, s'_2, \dots, s'_k$。由于相邻两个字符串内可以插入无限多个字符，所以：

- $s'_1$ 一定匹配 $s_x$ 的某一个前缀。
- $s'_k$ 一定匹配 $s_x$ 的某一个后缀。
- 对于 $s'_2, s'_3, \dots, s'_{k - 1}$，其一定按照顺序依次匹配 $s_x$ 的某一个子串。
- 没有任何一个匹配的位置有交。

先把 $k = 1$ 的情况和 $s'_1$ 和 $s'_k$ 判掉。对于中间的部分，考虑贪心地匹配，每一个字符串尽量匹配 $s_x$ 中下标最小的相同子串。这个过程可以使用双指针维护。

用字符串哈希优化双指针中的字符串判断相等过程可以做到 $O(|s_x| + |s_i|)$，总时间复杂度为 $O(\sum |s_i| + n \max |s_i|)$，空间线性。

### 所有字符串都有通配符

首先，我们提取出第一个通配符前面的前缀和最后一个通配符后面的后缀。如果这些前缀（或后缀）两两之间没有前缀（或后缀）关系，那么一定不合法。否则，我们可以按如下流程构造出一组合法解：

1. 先利用 $s_i$ 最左侧和最右侧的通配符，将所有字符串的前缀后缀补至相等。此时，我们可以忽略掉相等的前缀后缀，$s_i$ 现在都形如通配符拼接一个字符串再拼接一个通配符或者单个通配符。
2. 设将所有字符串的通配符全部去除得到 $t_1, t_2, \dots t_n$。拼接得到字符串 $T = t_1t_2 \dots t_n$。
3. 若 $s_i$ 为单个通配符，直接替换为 $T$ 即可。否则将 $s_i$ 除了首尾部分的通配符之外替换为空串，并通过 $s_i$ 两侧的通配符使得 $s_i$ 变为 $T$。由于 $t_i$ 为 $T$ 的子串，这一步一定可以完成。

也就是说我们只需要判断每个字符串前缀后缀是否存在前缀后缀关系，不难做到时空线性。

综上所述，该算法时间复杂度为 $O(\sum |s_i| + n \max |s_i|)$，空间复杂度为 $O(\sum |s_i|)$，可以通过。

## 代码

```cpp
#include <bits/stdc++.h>
using namespace std;
using u64 = unsigned long long;
constexpr u64 base = 131;
void store_hash(string &s, u64 *h) {
    h[0] = (u64)s[0];
    for (int i = 1; i < s.size(); i++)
        h[i] = h[i - 1] * base + (u64)s[i];
}
u64 pw[10485767];
void pre_work(int v) {
    pw[0] = 1;
    for (int i = 1; i <= v; i++)
        pw[i] = pw[i - 1] * base;
}
int t, n;
string s[100007];
u64 h[10485767];
u64 range_hash(int l, int r) {
    if (l > r)
        return 0;
    else
        return l == 0 ? h[r] : h[r] - h[l - 1] * pw[r - l + 1];
}
int id;
bool flag;
signed main() {
    cin.tie(nullptr);
    cout.tie(nullptr);
    ios::sync_with_stdio(false);
    pre_work(10485760);
    cin >> t;
    while (t--) {
        cin >> n;
        id = -1;
        for (int i = 1; i <= n; i++) {
            cin >> s[i];
            if (id == -1 && s[i].find('*') == string::npos)
                id = i;
        }
        flag = true;
        if (id != -1) {
            store_hash(s[id], h);
            u64 cur;
            int pt, len;
            for (int i = 1, j; i <= n; i++)
                if (i != id) {
                    cur = 0;
                    for (j = 0; j < s[i].size(); j++)
                        if (s[i][j] == '*')
                            break;
                        else
                            cur = cur * base + (u64)s[i][j];
                    if (range_hash(0, j - 1) != cur) {
                        flag = false;
                        break;
                    }
                    pt = j;
                    len = cur = 0;
                    for (; j < s[i].size(); j++)
                        if (s[i][j] == '*') {
                            while (pt + len - 1 < s[id].size() && range_hash(pt, pt + len - 1) != cur)
                                pt++;
                            if (pt + len - 1 >= s[id].size()) {
                                flag = false;
                                break;
                            }
                            pt += len;
                            len = cur = 0;
                        } else {
                            cur = cur * base + s[i][j];
                            len++;
                        }
                    if (!flag)
                        break;
                    if (len > s[id].size() || range_hash(s[id].size() - len, s[id].size() - 1) != cur) {
                        flag = false;
                        break;
                    }
                }
        } else {
            string pre, suf;
            for (int i = 1; i <= n; i++) {
                for (int j = 0; j < s[i].size(); j++) {
                    if (s[i][j] == '*')
                        break;
                    else if (j >= pre.size())
                        pre.push_back(s[i][j]);
                    else if (pre[j] != s[i][j]) {
                        flag = false;
                        break;
                    }
                }
                if (!flag)
                    break;
                for (int j = s[i].size() - 1; j >= 0; j--) {
                    if (s[i][j] == '*')
                        break;
                    else if (s[i].size() - 1 - j >= suf.size())
                        suf.push_back(s[i][j]);
                    else if (suf[s[i].size() - 1 - j] != s[i][j]) {
                        flag = false;
                        break;
                    }
                }
                if (!flag)
                    break;
            }
        }
        cout << (flag ? "Y\n" : "N\n");
    }
}
```
