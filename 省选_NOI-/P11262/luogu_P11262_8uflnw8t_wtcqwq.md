我们充分发扬人类智慧，发现你会 $a_i\le 30$ 的分。你可以对每个数分别前缀和，然后找是否恰好有两个数满足，区间内这个数的个数相差 $1$。

所以我们把每一个 $a_i$ 都模上前 $30$ 个质数，然后如果其中有至少 $20$ 个质数做出来是 `DA`，那么答案就是 `DA`，要不然答案就是 `NE`。可能需要一些卡常。

为什么不要求全对呢？因为我们判的是“恰好一对”。如果这对数都是当前模的数的倍数，可能这对就没有了。所以我们给一些错的机会。具体地说，我们允许 $10$ 个质数不同，就难以区分前九个质数的积及其倍数。即 $2\times 3\times 5\times 7 \times 11\times 13 \times 17\times 19 \times 23=223092870$。他不在值域内所以这样的哈希不会冲突。如果改成前八个，这个数就是 $9699690$，你就无法区分他的他的倍数，就会哈希冲突。

```cpp
#include <bits/stdc++.h>
#define all(x) x.begin(), x.end()
#define pb push_back
#define mkp make_pair
#define dbg cerr << "LINE " << __LINE__ << ":"
using namespace std;
typedef unsigned long long ll;
const ll linf = 1e18;
const int N = 100009, inf = 1e9, mod = 998244353;
// void solve() {}
__int128 s[N][127];
const int pr[50] = {...};
mt19937_64 rng(time(0));
inline int read() {
    int x = 0, f = 1;
    char ch = getchar();
    while (ch < '0' || ch > '9') {
        if (ch == '-')
            f = -1;
        ch = getchar();
    }
    while (ch >= '0' && ch <= '9')
        x = x * 10 + ch - '0', ch = getchar();
    return x * f;
}
int a[N], b[N], la[N], ra[N], lb[N], rb[N], f[N];
int main() {
    //freopen(".in","r",stdin);
    //freopen(".out","w",stdout);
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    int n, m;
    n = read();
    m = read();
    for (int i = 1; i <= n; i++) {
        b[i] = read();
    }
    for (int i = 1; i <= m; i++) {
        la[i] = read();
        ra[i] = read();
        lb[i] = read();
        rb[i] = read();
    }
    for (int k = 0; k < 28; k++) {
        if (!pr[k])
            break;
        vector<vector<int>> cnt(n + 1, vector<int>(pr[k] + 1, 0));
        for (int i = 1; i <= n; i++) {
            a[i] = b[i] % pr[k];
            cnt[i][a[i]]++;
            for (int j = 0; j < pr[k]; j++)
                cnt[i][j] += cnt[i - 1][j];
        }
        // cerr << "sb\n";
        for (int i = 1; i <= m; i++) {
            if (f[i] < 0 || f[i] > 20)
                continue;
            int ret = 0;
            for (int j = 0; j < pr[k]; j++) {
                int f1 = cnt[ra[i]][j] - cnt[la[i] - 1][j];
                int f2 = cnt[rb[i]][j] - cnt[lb[i] - 1][j];
                if (max(f1 - f2, f2 - f1) == 1)
                    ret++;
                else if (max(f1 - f2, f2 - f1) > 1) {
                    f[i] = -inf;
                    break;
                }
            }
            if (ret == 2)
                f[i]++;
        }
    }
    for (int i = 1; i <= m; i++) {
        // cerr << f[i] << "\n";
        if (f[i] > 20)
            cout << "DA\n";
        else
            cout << "NE\n";
    }
    return 0;
}
```
