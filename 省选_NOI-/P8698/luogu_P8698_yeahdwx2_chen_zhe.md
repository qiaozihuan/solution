可以使用 **扩展 KMP（ExKMP）**，做到单次修改 $O(1)$、单次询问 $O(|t|)$，总时间复杂度为 $O(S+n)$。

本题的关键是：**每次询问只需要读取模板区间末尾至多 $|t|$ 个字符**。因此，可以直接维护字符串 $s$，在询问时重新进行线性匹配。

设当前询问中 $m=|t|$，$k=\min(m,r-l+1)$。因为 $t$ 的任何子串长度都不超过 $m$，它与 $s_{l\ldots r}$ 的最长公共后缀也不可能超过 $m$。所以，只保留 $s_{l\ldots r}$ 的最后 $k$ 个字符，就足以计算答案。将这部分反转得到字符串 $p$，再令 $u=\operatorname{reverse}(t)$，原来的最长公共后缀就变成了最长公共前缀。反转前后的子串按位置一一对应，因此可以改为统计 $u$ 的所有子串与 $p$ 的最长公共前缀长度之和。

下面的字符串下标均从 $0$ 开始。先固定子串的起点 $i$，设 $d_i$ 是 $u[i\ldots m-1]$ 与 $p$ 的最长公共前缀长度。从 $i$ 开始共有 $m-i$ 个非空子串，其中长度为 $h$ 的子串贡献为 $\min(h,d_i)$：长度不足 $d_i$ 时，整个子串都能匹配；长度达到 $d_i$ 后，继续延长子串也不会增加匹配长度。因此，起点 $i$ 的总贡献为

$$
\begin{aligned}
\sum_{h=1}^{m-i}\min(h,d_i)
&=\frac{d_i(d_i+1)}2+(m-i-d_i)d_i\\
&=d_i(m-i)-\frac{d_i(d_i-1)}2.
\end{aligned}
$$

每个子串恰好属于一个起点，所以将上述贡献对所有 $i$ 求和即可。现在只需要在线性时间内求出全部 $d_i$，这正是扩展 KMP 解决的问题。

首先，对 $p$ 求出 Z 数组，其中 $z[j]$ 表示 $p[j\ldots k-1]$ 与 $p$ 的最长公共前缀长度，约定 $z[0]=k$。然后从左到右扫描 $u$，维护一个已经匹配过、右端点最远的半开区间 $[L,R)$，满足 $u[L\ldots R-1]=p[0\ldots R-L-1]$。处理起点 $i$ 时：

- 如果 $i\ge R$，从匹配长度 $0$ 开始逐字符比较。
- 如果 $i<R$，区间内部的字符已经确定，可以利用 $z[i-L]$，将匹配长度初始化为 $\min(R-i,z[i-L])$，再尝试继续向后比较。

这里能够复用 Z 数组，是因为在 $[L,R)$ 内，从 $u[i]$ 开始的字符与从 $p[i-L]$ 开始的字符相同。若 $z[i-L]<R-i$，对应的失配也位于已知区间内，当前匹配长度已经确定；否则，已经确定的部分一直延伸到 $R$，只需检查 $R$ 及其右侧的字符。由此求出的就是准确的 $d_i$，计算后立即累加贡献，不必保存整个 $d$ 数组。

求 Z 数组和进行扩展匹配都采用上述区间复用方式：每个位置至多产生一次失配比较，成功的新扩展只会推动最右边界向右移动，因此两次扫描分别为 $O(k)$ 和 $O(m)$。构造 $p$、反转 $t$ 也只需 $O(m)$，所以单次询问为 $O(m)$。修改操作直接执行 `s[x - 1] = c`，后续询问构造的 $p$ 自然会使用修改后的字符。

设所有询问字符串的长度之和为 $\sum |t|$，最大长度为 $M$，则总时间复杂度为 $O(|s|+n+\sum |t|)=O(S+n)$，空间复杂度为 $O(|s|+M)$。答案及贡献计算使用 `long long`，乘法前先提升到 64 位整数。

```cpp
#include <bits/stdc++.h>
using namespace std;

// z[i] 表示 p[i...] 与 p 的最长公共前缀长度。
vector<int> get_z(const string &p) {
    int k = (int)p.size();
    vector<int> z(k);
    z[0] = k;

    int L = 0, R = 0;
    for (int i = 1; i < k; ++i) {
        if (i < R) z[i] = min(R - i, z[i - L]);

        while (i + z[i] < k && p[z[i]] == p[i + z[i]]) {
            ++z[i];
        }

        if (i + z[i] > R) {
            L = i;
            R = i + z[i];
        }
    }
    return z;
}

// t 已反转。计算每个起点的匹配长度，并立即累加贡献。
long long query(const string &p, const string &t) {
    int k = (int)p.size(), m = (int)t.size();
    vector<int> z = get_z(p);

    long long ans = 0;
    int L = 0, R = 0;
    for (int i = 0; i < m; ++i) {
        int d = 0;
        if (i < R) d = min(R - i, z[i - L]);

        while (d < k && i + d < m && p[d] == t[i + d]) {
            ++d;
        }

        if (i + d > R) {
            L = i;
            R = i + d;
        }

        ans += 1LL * d * (m - i) - 1LL * d * (d - 1) / 2;
    }
    return ans;
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    string s;
    cin >> s;

    int n;
    cin >> n;
    while (n--) {
        int op;
        cin >> op;

        if (op == 1) {
            int x;
            char c;
            cin >> x >> c;
            s[x - 1] = c;
        } else {
            string t;
            int l, r;
            cin >> t >> l >> r;

            int k = min((int)t.size(), r - l + 1);
            string p(k, ' ');
            for (int j = 0; j < k; ++j) {
                p[j] = s[r - 1 - j];
            }

            reverse(t.begin(), t.end());
            cout << query(p, t) << '\n';
        }
    }
    return 0;
}
```
