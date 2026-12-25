首先前面的部分和其他题解是相同的，即找到最小的 $j>i$ 使得 $[i,j]$ 中存在一个零段。

设 $f_{i,j}$ 表示从 $i$ 开始找 $2^j$ 个不交零和区间的最小下标。直接倍增。

空间复杂度 $O(n\log n)$，不可接受。

考虑时间换空间，我们只算出 $j\le9$，剩下的每次询问暴力跑。发现每次询问至多跑 $2^{\log_2 n-9}$ 次，也就是 $2^{10}$ 次，可以接受。实则跑的飞快。

发现空间还是爆了。考虑把 $a$ 数组存在 $p_{9,i}$ 中重复利用空间。

花费了 18.93MB，有点极限。写的超级无敌乱。

```cpp
#include <bits/stdc++.h>
#define all(x) x.begin(), x.end()
#define pb push_back
#define mkp make_pair
#define dbg cerr << "LINE " << __LINE__ << ":"
using namespace std;
typedef long long ll;
const ll linf = 1e18;
const int N = 400009, inf = 1e9, mod = 998244353;
int n, p[10][N];
int main() {
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    cin >> n;
    for (int i = 1; i <= n; i++) {
        cin >> p[9][i];
    }
    vector<ll> b(p[9], p[9] + n + 1);
    partial_sum(b.begin(), b.end(), b.begin());
    sort(b.begin(), b.end());
    b.erase(unique(b.begin(), b.end()), b.end());
    ll tmp = 0;
    for (int i = 0; i <= n; tmp += p[9][++i])
        p[9][i] = lower_bound(b.begin(), b.end(), tmp) - b.begin() + 1;
    b.clear();
    b.shrink_to_fit();
    b.resize(n + 1, n + 1);
    for (int j = 0; j <= 8; j++)
        for (int i = 1; i <= n + 1; i++)
            p[j][i] = inf;
    for (int i = 0; i <= n; i++) {
        if (b[p[9][i]])
            p[0][b[p[9][i]]] = i + 1, b[p[9][i]] = i + 1;
    }
    for (int i = 1; i <= n + 1; i++)
        p[9][i] = inf;
    p[0][n + 1] = inf;
    for (int i = 0; i <= 9; i++) {
        if (i) {
            for (int j = 1; j <= n; j++) {
                if (p[i - 1][j] != inf)
                    p[i][j] = p[i - 1][p[i - 1][j]];
            }
        }
        for (int j = n - 1; j >= 1; j--) {
            p[i][j] = min(p[i][j], p[i][j + 1]);
        }
    }
    int q;
    cin >> q;
    while (q--) {
        int l, r;
        cin >> l >> r;
        int ret = 0;
        for (int i = 9; i >= 0; i--) {
            while (p[i][l] <= r + 1) {
                ret += (1 << i);
                l = p[i][l];
            }
        }
        cout << ret << "\n";
    }
    return 0;
}
```
