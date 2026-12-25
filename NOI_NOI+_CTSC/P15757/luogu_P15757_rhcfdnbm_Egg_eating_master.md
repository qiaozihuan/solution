首先特判 $k\le 2$ 的情况。

对长度为 $3n$ 的字符串 $W=S+S+S$ 跑一遍后缀排序。那么 $T$ 中后缀 $i+pn$ 和 $j+qn$（$p<k,q<k,i+pn<j+qn$）的大小关系，就是 $W$ 中后缀 $i$ 和 $j+n$ 的大小关系；$T$ 中后缀 $i+pn$ 和 $j+kn$（$p<k$）的大小关系，就是 $W$ 中后缀 $i$ 和 $j+2n$ 的大小关系。

然后直接二维数点就结束了。复杂度 $O(n\log n)$。

::::info[代码]
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int maxn = 1200005, mod = 998244353;
int n, k, m;
string s;
int rk[maxn], sa[maxn], tmp[maxn], c[maxn];
int ans;
struct BIT {
    int s[maxn];
    int lowbit(int x) {return x & -x;}
    void clear() {for (int i = 1; i <= m; i++) s[i] = 0;}
    void update(int x, int v) {for (; x <= m; x += lowbit(x)) s[x] += v;}
    int query(int x) {int res = 0; for (; x; x -= lowbit(x)) res += s[x]; return res;}
} T;
void ssort(int n) {
    for (int i = 1; i <= n; i++) c[rk[i] = s[i]]++;
    for (int i = 1; i <= 300; i++) c[i] += c[i - 1];
    for (int i = n; i >= 1; i--) sa[c[rk[i]]--] = i;
    for (int i = 1; i <= n; i++) tmp[i] = rk[i];
    for (int p = 0, i = 1; i <= n; i++)
        if (tmp[sa[i]] == tmp[sa[i - 1]]) rk[sa[i]] = p;
        else rk[sa[i]] = ++p;
    for (int w = 1; w < n; w <<= 1) {
        for (int i = 1; i <= n; i++) c[i] = 0, tmp[i] = sa[i];
        for (int i = 1; i <= n; i++) c[rk[tmp[i] + w]]++;
        for (int i = 1; i <= n; i++) c[i] += c[i - 1];
        for (int i = n; i >= 1; i--) sa[c[rk[tmp[i] + w]]--] = tmp[i];
        for (int i = 1; i <= n; i++) c[i] = 0, tmp[i] = sa[i];
        for (int i = 1; i <= n; i++) c[rk[tmp[i]]]++;
        for (int i = 1; i <= n; i++) c[i] += c[i - 1];
        for (int i = n; i >= 1; i--) sa[c[rk[tmp[i]]]--] = tmp[i];
        for (int i = 1; i <= n; i++) tmp[i] = rk[i];
        for (int p = 0, i = 1; i <= n; i++)
            if (tmp[sa[i]] == tmp[sa[i - 1]] && tmp[sa[i] + w] == tmp[sa[i - 1] + w]) rk[sa[i]] = p;
            else rk[sa[i]] = ++p;
    }
}
int solve() {
    int res = 0;
    for (int i = m; i >= 1; i--) {
        res = (res + T.query(rk[i] - 1)) % mod;
        T.update(rk[i], 1);
    }
    return res;
}
signed main() {
    ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
    cin >> n >> k >> s; m = min(k, 3ll) * n;
    if (k == 2) s = s + s;
    else if (k >= 3) s = s + s + s;
    s = " " + s;
    ssort(m);
    if (k <= 2) {cout << solve() << '\n'; return 0;}
    int s1 = (__int128)k * (k - 1) / 2 % mod, s2 = (__int128)(k - 1) * (k - 2) / 2 % mod;
    for (int i = n; i >= 1; i--) {
        ans = (ans + T.query(rk[i] - 1) * s1) % mod;
        T.update(rk[i + n], 1);
    }
    T.clear();
    for (int i = 1; i <= n; i++) {
        T.update(rk[i + n], 1);
        ans = (ans + T.query(rk[i] - 1) * s2) % mod;
    }
    T.clear();
    for (int i = 1; i <= n; i++) T.update(rk[i + n + n], 1);
    for (int i = 1; i <= n; i++) ans = (ans + T.query(rk[i] - 1) * (k - 1)) % mod;
    T.clear();
    for (int i = n; i >= 1; i--) {
        ans = (ans + T.query(rk[i + n + n] - 1)) % mod;
        T.update(rk[i + n + n], 1);
    }
    cout << ans << '\n';
    return 0;
}
```
