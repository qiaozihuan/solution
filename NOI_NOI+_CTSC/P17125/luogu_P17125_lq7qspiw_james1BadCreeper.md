仍想起去年场上我是模拟 + 做 $k$ 轮字符串哈希加二分。多 $\log$，倒闭了。

就是说我们怎么检查两个字符串只相差 $k$ 个字符。全放在一起求两个后缀的 LCP，然后就可以找到失配的位置。

压成 `ulong`，这样后缀数组的大小只有 $\dfrac{n\times m} {64}$，$10^6$ 多一点。后面的时间复杂度是 $O(n^2 k)$。

```cpp
#include <bits/stdc++.h>
using namespace std;
constexpr int P = 998'244'353;
constexpr int N = 2e6 + 5;

int K;

namespace SA {

int n, len;
ulong a[N], b[N];

int sa[N], ork[N], id[N], cnt[N], rk[N];
inline int grk(int x) { return x <= n ? rk[x] : 0; }
inline int gork(int x) { return x <= n ? ork[x] : 0; }
int ht[21][N];
inline int query(int l, int r) {
    int k = __lg(r - l + 1);
    return min(ht[k][l], ht[k][r - (1 << k) + 1]);
}

inline int lcp(int i, int j) {
    if (rk[i] > rk[j]) swap(i, j);
    return query(rk[i] + 1, rk[j]);
}

inline bool trans(int i, int j) {
    int p = (i - 1) * len + 1, q = (j - 1) * len + 1;
    int t = 0, res = 0;
    while (t < len) {
        int l = min(lcp(p, q), len);
        p += l, q += l; t += l;
        if (t >= len) break;
        res += __builtin_popcountl(a[p] ^ a[q]);
        if (res > K) return false;
        ++p; ++q; ++t;
    }
    return true;
}

void init() {
    for (int i = 1; i <= n; ++i) sa[i] = i, b[i] = a[i];
    sort(b + 1, b + n + 1);
    int p = unique(b + 1, b + n + 1) - (b + 1);
    for (int i = 1; i <= n; ++i) rk[i] = lower_bound(b + 1, b + p + 1, a[i]) - b;
    
    for (int w = 1; w < n; w <<= 1) {
        // 现在需要求得 w * 2 时的 SA
        // (rk[x], rk[x + w])
        
        if (w > 1) {
            // 已知的 sa 是 w 时的 sa
            int cur = 0;
            for (int i = n - w + 1; i <= n; ++i) id[++cur] = i;
            for (int i = 1; i <= n; ++i) if (sa[i] > w) id[++cur] = sa[i] - w;
        } else {
            for (int i = 0; i <= p + 1; ++i) cnt[i] = 0;
            for (int i = 1; i <= n; ++i) id[i] = sa[i], ++cnt[grk(i + w) + 1];
            for (int i = 1; i <= p + 1; ++i) cnt[i] += cnt[i - 1];
            for (int i = 1; i <= n; ++i) sa[++cnt[grk(id[i] + w)]] = id[i];
            for (int i = 1; i <= n; ++i) id[i] = sa[i];
        }

        for (int i = 0; i <= p; ++i) cnt[i] = 0;
        for (int i = 1; i <= n; ++i) ++cnt[rk[i]];
        for (int i = 1; i <= p; ++i) cnt[i] += cnt[i - 1];
        for (int i = 1; i <= n; ++i) sa[++cnt[rk[id[i]] - 1]] = id[i];

        swap(ork, rk); p = 0;
        for (int i = 1; i <= n; ++i) {
            if (i && ork[sa[i]] == ork[sa[i - 1]] && gork(sa[i] + w) == gork(sa[i - 1] + w)) rk[sa[i]] = p;
            else rk[sa[i]] = ++p;
        }
        if (p == n) break;
    }

    ht[0][1] = 0;
    for (int p = 1; p <= n; ++p) {
        const int i = rk[p];
        ht[0][i] = max(0, ht[0][rk[p - 1]] - 1);
        if (i == 1) continue;
        while (a[sa[i - 1] + ht[0][i]] == a[p + ht[0][i]]) ++ht[0][i];
    }
    for (int i = 1; (1 << i) <= n; ++i)
        for (int j = 1; j + (1 << i) - 1 <= n; ++j)
            ht[i][j] = min(ht[i - 1][j], ht[i - 1][j + (1 << i - 1)]);
}

}

using SA::trans;

int n, m, f[5005];
char s[5005];
vector<ulong> a[5005];

int main(void) {
    ios::sync_with_stdio(false); cin.tie(nullptr);
    cin >> n >> m >> K;
    SA::len = (m + 63) / 64;
    int len = (m + 63) / 64;

    int tot = 0;
    for (int i = 1; i <= n; ++i) {
        cin >> s; a[i].resize(len);
        for (int j = 0; j < m / 4; ++j) {
            ulong val = (isdigit(s[j]) ? s[j] - '0' : s[j] - 'A' + 10);
            a[i][j / 16] = (a[i][j / 16] * 16 + val);
        }
        for (size_t j = 0; j < len; ++j)
            SA::a[++tot] = a[i][j];
    }
    SA::n = tot;
    SA::init();

    f[1] = 1;
    int ans = 1;
    for (int i = 2; i <= n; ++i) {
        for (int j = 1; j < i; ++j)
            if (trans(i, j)) f[i] += 1;
        ans = 1l * ans * f[i] % P;
    }
    cout << ans << '\n';

    return 0;
}
```
