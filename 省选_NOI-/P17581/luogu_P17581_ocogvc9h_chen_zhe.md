横向出现就是原串中的普通出现，只是不能跨越行尾。先用 KMP 找到全部匹配起点，再从后向前计算 $next[l]$：从下标 $l$ 开始，最早的匹配起点在哪里。采用从零开始的下标，宽度为 $d$ 时，一行是 $[l,\min(l+d,N))$，只要 $next[l]+M\le\min(l+d,N)$，这一行就包含模式串。枚举每个宽度的各行，检查总量是调和级数 $\sum_d O(N/d+1)=O(N\log N)$。

纵向匹配对应等差下标。若从下标 $p$ 开始，宽度为 $d$，就要同时满足 $S_{p+jd}=T_j$，其中 $0\le j<M$。这些位置天然位于同一列的连续各行。对于 $M>1$，合法起点必须满足 $0\le p<N-(M-1)d$，因此只需考虑 $(M-1)d<N$ 的宽度。

为了同时检查一批起点，对每个字符建立位集，第 $i$ 位表示文本第 $i$ 个字符是否等于它。固定 $d$ 后，将字符 $T_j$ 的位集右移 $jd$ 位，这个位集的第 $p$ 位便表示第 $j$ 项是否匹配。把所有这些位集按位与，结果中的任意一个一，都代表一个完整的纵向匹配。

代码用 `unsigned long long` 数组保存位集，一次处理 $64$ 个起点。移位后的一个字由原数组至多两个相邻字拼接，位移恰好是 $64$ 的倍数时单独处理。每个块的交集变成零就提前停止，找到非零块就结束当前宽度；最后一块再清掉范围外的高位。已经被横向匹配判为一的宽度无需重复检查。若 $M=1$，问题退化为某个字符是否出现，所有宽度的答案相同，直接处理即可。

### 复杂度分析

记机器字长为 $w=64$。横向检查耗时 $O(N\log N)$。纵向有 $O(N/M)$ 个候选宽度，每个宽度最多处理 $M\lceil N/w\rceil$ 个字操作，总计 $O(N^2/w+N)$。因此每组总时间为 $O(N\log N+N^2/w)$，空间为 $O(N)$；多组数据分别求和。

### 参考代码

```cpp
#include <bits/stdc++.h>
using namespace std;
using ull = unsigned long long;

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    int cases;
    cin >> cases;
    while (cases--) {
        int n, m;
        string s, t;
        cin >> n >> m >> s >> t;
        if (m == 1) {
            cout << string(n, s.find(t[0]) == string::npos ? '0' : '1') << '\n';
            continue;
        }
        vector<int> pi(m), next(n + 1, n);
        for (int i = 1, j = 0; i < m; ++i) {
            while (j && t[i] != t[j]) j = pi[j - 1];
            if (t[i] == t[j]) ++j;
            pi[i] = j;
        }
        for (int i = 0, j = 0; i < n; ++i) {
            while (j && s[i] != t[j]) j = pi[j - 1];
            if (s[i] == t[j]) ++j;
            if (j == m) next[i - m + 1] = i - m + 1, j = pi[j - 1];
        }
        for (int i = n - 1; i >= 0; --i) next[i] = min(next[i], next[i + 1]);
        string ans(n, '0');
        for (int d = m; d <= n; ++d) {
            for (int l = 0; l < n; l += d) if (next[l] + m <= min(l + d, n)) {
                ans[d - 1] = '1';
                break;
            }
        }
        int words = (n + 63) / 64;
        vector<vector<ull>> pos(26, vector<ull>(words + 1));
        for (int i = 0; i < n; ++i) pos[s[i] - 'a'][i / 64] |= 1ULL << (i % 64);
        for (int d = 1; 1LL * (m - 1) * d < n; ++d) {
            if (ans[d - 1] == '1') continue;
            int count = n - (m - 1) * d;
            for (int b = 0; b * 64 < count; ++b) {
                ull cur = pos[t[0] - 'a'][b];
                for (int j = 1; j < m && cur; ++j) {
                    int shift = j * d, at = b + shift / 64, rem = shift % 64;
                    ull v = pos[t[j] - 'a'][at] >> rem;
                    if (rem) v |= pos[t[j] - 'a'][at + 1] << (64 - rem);
                    cur &= v;
                }
                if (b * 64 + 64 > count) cur &= (1ULL << (count - b * 64)) - 1;
                if (cur) {
                    ans[d - 1] = '1';
                    break;
                }
            }
        }
        cout << ans << '\n';
    }
}
```
