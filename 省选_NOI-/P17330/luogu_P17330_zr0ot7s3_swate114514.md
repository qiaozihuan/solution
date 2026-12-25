好题。

题意是在 $s$ 中找一个子串 $x$，并在 $t$ 中找一个前缀 $y$，满足 $x$ 与 $y$ 拼接起来是回文串，且 $|x|>|y|$。求满足的个数。

看到这里我们不妨做一个转化。把问题看成在 $s$ 中找 $s_!,s_3$，在 $t$ 中找 $s2$，使得 $s_1$ 刚好是 $s_2$ 的相反串，$s_3$ 也是回文串。

如图（黄色的那条是回文串的中心）：
![](https://cdn.luogu.com.cn/upload/image_hosting/7zfrt609.png)

其中 $s_1+s_3$ 是原来的 $x$，$s_2$ 是原来的 $y$。因为要满足 $|x|>|y|$，所以需要 $|s_3|>1$。

然后转化完以后就好做了，我们可以枚举 $s_1$ 的右端点，答案就是 $|s_1|$ 乘以 $s_3$ 起始点为左边界的回文串的数量累加起来。

原问题被拆解成了两个子问题。第一问求 $s_1$，第二问求**以每个点为左边界**的回文串的数量。

那么第一问只要先枚举右端点，再二分一下 $|s_1|$，用哈希判一下 $s_1$ 是不是 $s_2$ 的相反串。第二问，可以用 manacher 和差分。考虑点 $i$ 的最长回文半径是 $d_i$，那么 $[i-d_i+1,i]$ 区间的数为左边界都有回文串，给它们区间加一，用差分就行。

**注意**：如果你的 manacher 中间有分隔符，你要看一下 $[i-d_i+1,i]$ 在原串里对应的区间是啥。

### Code
```cpp
/*
Code by swate114514.
*/

#include <bits/stdc++.h>
#define ll long long
#define ull unsigned long long

using namespace std;

int _;

inline int read() {int s = 0, w = 1; char ch = getchar();while (ch < '0' || ch > '9') {if (ch == '-') w *= -1;ch = getchar();}while (ch >= '0' && ch <= '9') {s = (s << 3) + (s << 1) + (ch ^ 48);ch = getchar();}return s * w;}
inline void write(ll x) {if (x < 0) x = -x, putchar('-');if (x > 9) write(x / 10);putchar(x % 10 + '0');}

const int N = 1e6 + 5, M = 2e6 + 5, base = 1331;
int n, m, dp[M], d[N], match[N], sum[N];
ull hsh[2][N], b[N];
string s, t, rt;

inline void manacher() {
    string x = " #";
    for (auto c : s) x += c, x += '#';
    int sz = x.size();
    for (int i = 2, k = 0, mx = 0; i < sz; ++i) {
        dp[i] = min(mx - i, dp[2 * k - i]);
        while (i - dp[i] - 1 >= 1 && i + dp[i] + 1 <= sz && x[i - dp[i] - 1] == x[i + dp[i] + 1]) ++dp[i];
        if (i + dp[i] > mx) mx = i + dp[i], k = i;
    }
    for (int i = 2, l, r; i < sz; ++i) {
        if (!dp[i] || (i % 2 == 1 && dp[i] == 1)) continue;
        l = (i - dp[i] + 2) / 2;
        r = i / 2;
        if (l <= r) ++d[l], --d[r + 1];
    }
}

inline ull get(ull* h, int l, int r) {
    return h[r] - h[l - 1] * b[r - l + 1];
}

inline void solve() {
    cin >> s >> t;
    manacher();
    reverse(t.begin(), t.end());
    n = s.size(), m = t.size();
    s = " " + s, t = " " + t;
    int mx = max(n, m);
    b[0] = 1;
    for (int i = 1; i <= mx; ++i) b[i] = b[i - 1] * base;
    for (int i = 1; i <= n; ++i) hsh[0][i] = hsh[0][i - 1] * base + s[i];
    for (int i = 1; i <= m; ++i) hsh[1][i] = hsh[1][i - 1] * base + t[i];
    for (int i = 1, l, r; i <= n; ++i) {
        mx = min(m, i);
        l = 0, r = mx + 1;
        while (l + 1 < r) {
            int mid = l + r >> 1;
            if (get(hsh[0], i - mid + 1, i) == get(hsh[1], m - mid + 1, m)) l = mid;
            else r = mid;
        }
        match[i] = l;
    }
    for (int i = 1, dif = 0; i <= n; ++i) dif += d[i], sum[i] = dif;
    ll ans = 0;
    for (int i = 1; i < n; ++i) ans += 1ll * match[i] * sum[i + 1];
    write(ans);
}

signed main() {
    // _ = read();
    _ = 1;
    for (int i = 1; i <= _; ++i) solve();
    return 0;
}
```
