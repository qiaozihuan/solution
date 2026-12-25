考虑钦定最后剩下的序列后合法的操作序列有多少种，发现操作序列满足条件时当且仅当只剩最后一个数没删时这个数列不是一个不降序列，其余操作顺序可以随便，即若操作序列不合法，它在最后一次操作前是一个长度比钦定序列长度大一的不降序列，尝试把不合法的操作序列减掉，不合法的操作序列数等于操作出一个比钦定序列长度大一的序列的方案数乘上有可能被最后一个删除的数的数量，因为该序列每个数被最后一个删都不合法，可能被最后一个删除的数的数量就是该序列的长度，用树状数组算出每种长度的不降序列有多少个再直接计算即可。


```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
const int kMaxN = 2005, mod = 1e9 + 7;
int n;
int a[kMaxN], b[kMaxN], c[kMaxN], fac[kMaxN];
int dp[kMaxN][kMaxN];
int sum[kMaxN];
int lowbit(int x) { return x & (-x); }
void updata(int i, int k) {
    while (i <= n) {
        c[i] += k;
        c[i] %= mod;
        i += lowbit(i);
    }
}
int getsum(int i) {
    long long ans = 0;
    while (i) {
        ans += c[i];
        ans %= mod;
        i -= lowbit(i);
    }
    return ans;
}
map<int, int> m;
signed main() {
    cin >> n;
    fac[0] = 1;
    for (int i = 1; i <= n; i++) {
        cin >> a[i];
        fac[i] = (fac[i - 1] * i) % mod;
        b[i] = a[i];
    }
    sort(b + 1, b + 1 + n);
    for (int i = 1; i <= n; i++) {
        if (m[b[i]] == 0) {
            m[b[i]] = i;
        }
    }
    for (int i = 1; i <= n; i++) {
        a[i] = m[a[i]];
    }
    for (int i = 1; i <= n; i++) {
        dp[1][i] = 1;
        sum[1] = (sum[1] + dp[1][i]) % mod;
    }
    for (int i = 2; i <= n; i++) {
        fill(c, c + 1 + n, 0);
        for (int j = 1; j <= n; j++) {
            dp[i][j] = getsum(a[j]);
            sum[i] = (sum[i] + dp[i][j]) % mod;
            updata(a[j], dp[i - 1][j]);
        }
    }
    int ans = 0;
    for (int i = 1; i <= n; i++) {
        ans += sum[i] * fac[n - i];
        ans %= mod;
        ans -= (sum[i + 1] * fac[n - i - 1]) % mod * (i + 1) % mod;
        ans += mod;
        ans %= mod;
    }
    cout << ans;
    return 0;
}
```
