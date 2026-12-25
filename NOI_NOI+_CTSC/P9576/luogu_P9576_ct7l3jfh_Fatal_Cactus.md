tag：二分、哈希、二维数点。

玩柚子社玩的。

下文中 $n=|s|$，$m=|t|$。

分两种情况计数：$t$ 在 $s$ 中的整段、$t$ 在 $s$ 中的一对前缀后缀拼起来。

对于整段用哈希或 KMP 找到所有与 $t$ 匹配的子串就可以直接计数了。

对于另外一种情况，先对于所有 $i$ 找到以其为左端点的最长与 $t$ 匹配的前缀长度 $f(i)$，和以其为右端点的最长与 $t$ 匹配的后缀长度 $g(i)$。可以二分加哈希求得。

对于一对 $i,j$，我们要做的是删除它们之间的某一个连续段，并使得 $i$ 到 $j$ 的距离为 $m$ 且 $t=s[i:j]$。不难发现如果 $i,j$ 可以计数，需要满足 $i+m< j,f(i)+g(j)\ge m$ 的二维偏序关系。

关于具体如何计数：先预处理出 $\forall i\in [m,n]$ 的 $g(i)$ 并将 $[1,g(i)]$ 整体 $+1$，然后再对每个 $i$ 求 $f(i)$，为了满足 $i+m< j$，每次将 $[1,g(i+m-1)]$ 整体 $-1$，再每次求 $[m-f(i),m-1]$ 的区间和即可。

时间复杂度 $O(n\log n)$。我使用单哈希先辈模数通过了，先辈好闪拜谢先辈！

Code：

```cpp
#include <bits/stdc++.h>
using namespace std;
#define rep(i, x, y) for (int i = (x); i <= (y); i++)
#define per(i, x, y) for (int i = (x); i >= (y); i--) 
// #define int long long
using ll = long long; using ull = unsigned long long;
constexpr int N = 4e5 + 5, mod = 1011451423, bs = 29;
int n, m, g[N]; char s[N], t[N];
ll pw[N], hs[N], ht[N];
inline int gets(int l, int r) {
    return (hs[r] - hs[l - 1] + mod) * pw[n - r] % mod; 
}
inline int gett(int l, int r) {
    return (ht[r] - ht[l - 1] + mod) * pw[n - r] % mod;
}
namespace BIT {
    #define int long long
    int c[N], d[N];
    inline void add(int p, int x) {
        for (int i = p; i <= n; i += i & -i)
            c[i] += x, d[i] += x * (p - 1);
    }
    inline void upd(int l, int r, int x) {add(l, x), add(r + 1, -x);}
    inline int ask(int p) {
        int r = 0; 
        for (int i = p; i; i -= i & -i) r += c[i] * p - d[i];
        return r;
    }
    inline int qry(int l, int r) {return ask(r) - ask(l - 1);}
} 
signed main() {
    ios::sync_with_stdio(false), cin.tie(0), cout.tie(0);
    cin >> (s + 1) >> (t + 1); n = strlen(s + 1), m = strlen(t + 1);
    if (n < m) return cout << '0', 0;
    pw[0] = 1; rep (i, 1, N - 5) pw[i] = pw[i - 1] * bs % mod;
    rep (i, 1, n) {
        hs[i] = (hs[i - 1] + (s[i] - 'a' + 1) * pw[i - 1]) % mod;
    }
    rep (i, 1, m) {
        ht[i] = (ht[i - 1] + (t[i] - 'a' + 1) * pw[i - 1]) % mod;
    } ll ans = 0;
    rep (i, m, n) {
        int L = 0, R = m - 1, p = 0;
        while (L <= R) {
            int mid = (L + R) >> 1;
            if (gets(i - mid, i) == gett(m - mid, m)) L = mid + 1, p = mid + 1;
            else R = mid - 1;
        } 
        if (g[i] = p) BIT::upd(1, p, 1);
        if (g[i] == m) {
            L = i - m + 1, R = i; g[i] = m - 1;
            ans += 1ll * (L - 1) * L / 2 + 1ll * (n - R) * (n - R + 1) / 2;
        }
    } 
    rep (i, 1, n - m) {
        if (g[i + m - 1]) BIT::upd(1, g[i + m - 1], -1);
        int L = 0, R = m - 2, p = 0;
        while (L <= R) {
            int mid = (L + R) >> 1;
            if (gets(i, i + mid) == gett(1, mid + 1)) L = mid + 1, p = mid + 1;
            else R = mid - 1;
        } 
        ans += BIT::qry(m - p, m - 1);
    } cout << ans;
    return 0;
}
```
