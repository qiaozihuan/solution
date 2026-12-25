ez，IOI 24 D2 签到。

打个表，发现很快就出现规律了！看起来很像是一些像右下延申的斜线。

我们证明一下这个事情是对的：

![](https://cdn.luogu.com.cn/upload/image_hosting/1cw95kib.png)

- 若 $A$ 黑，那么 $B, C$ 白，则 $D$ 黑，$A = D$。
- 若 $A$ 白，假设 $D$ 黑。那么 $B, C$ 白，蓝色阴影是黑色，橙色阴影是白色，那么 $A$ 应当是黑，矛盾。

因此只要左上角有一个 $3\times 3$，对角线就都是同色的。

我们暴力跑出前三行三列的结果，找到所有的斜线。把询问差分成四个 2 - side 矩形。

以左边界出发的斜线为例。如果有一个 $(i, 3)$ 出发的全黑斜线，那么对询问 $(x, y)$ 的贡献为 $\min(x - i +  1, y - 2)$。显然是个分段函数，维护一下前缀和就好了。

时间复杂度 $\mathcal O(n)$。~~这里一开始幽默写了个树状数组，但是问题显然是静态的。相信是个人类都会反应过来，除了我。~~

```cpp
#include <bits/stdc++.h>
#include "mosaic.h"
using ll = long long;
using ld = long double;
using ull = unsigned long long;
using namespace std;
template <class T>
using Ve = vector<T>;
#define pii pair<ll, ll>
#define rep(i, a, b) for(ll i = (a); i <= (b); ++i)
#define per(i, a, b) for(ll i = (a); i >= (b); --i)
#define pb push_back
const int maxN = 2e5 + 9;
int N, v1[3][maxN], v2[maxN][3], s1[3][maxN], s2[maxN][3];
int calc(int x, int y) {
    return (x + y == 0);
}
ll row1[maxN], row2[maxN], col1[maxN], col2[maxN];
ll Query(int x, int y) {
    if(x < 0 || y < 0) return 0;
    if(x <= 2) return s1[x][y];
    if(y <= 2) return s2[x][y];
    ll ans = s1[2][y] + s2[x][2] - s1[2][2];
    int lim = x - y + 2, cnt = (lim >= 0 ? row1[lim] : 0);
    ans += 1ll * cnt * (y - 2);
    cnt = row1[x] - cnt;
    ll sum = row2[x] - (lim >= 0 ? row2[lim] : 0);
    ans += 1ll * cnt * (x + 1) - sum;
    lim = y - x + 2, cnt = (lim >= 0 ? col1[lim] : 0);
    ans += 1ll * cnt * (x - 2);
    cnt = col1[y] - cnt;
    sum = col2[y] - (lim >= 0 ? col2[lim] : 0);
    ans += 1ll * cnt * (y + 1) - sum;
    return ans;
}
Ve<ll> mosaic(Ve<int> X, Ve<int> Y, Ve<int> T, Ve<int> B, Ve<int> L, Ve<int> R) {
    N = X.size();
    memset(v1, -1, sizeof(v1));
    memset(v2, -1, sizeof(v2));
    rep(i, 0, N - 1) {
        v1[0][i] = X[i], v2[i][0] = Y[i];
        if(i <= 2) v2[0][i] = X[i], v1[i][0] = Y[i];
    }
    rep(i, 0, 2) {
        rep(j, 0, N - 1) {
            if(~v1[i][j]) continue;
            v1[i][j] = calc(v1[i - 1][j], v1[i][j - 1]);
        }
    }
    rep(i, 0, N - 1) {
        rep(j, 0, 2) {
            if(~v2[i][j]) continue;
            v2[i][j] = calc(v2[i - 1][j], v2[i][j - 1]);
        }
    }
    rep(i, 0, 2) {
        rep(j, 0, N - 1) {
            s1[i][j] = v1[i][j];
            if(i) s1[i][j] += s1[i - 1][j];
            if(j) s1[i][j] += s1[i][j - 1];
            if(i && j) s1[i][j] -= s1[i - 1][j - 1];
        }
    } 
    rep(i, 0, N - 1) {
        rep(j, 0, 2) {
            s2[i][j] = v2[i][j];
            if(i) s2[i][j] += s2[i - 1][j];
            if(j) s2[i][j] += s2[i][j - 1];
            if(i && j) s2[i][j] -= s2[i - 1][j - 1];
        }
    }
    if(N >= 4) {
        rep(i, 3, N - 1) {
            if(!v2[i - 1][2]) continue;
            ++row1[i], row2[i] += i;
        }
        rep(i, 4, N - 1) {
            if(!v1[2][i - 1]) continue;
            ++col1[i], col2[i] += i;
        }
        rep(i, 1, N - 1) {
            row1[i] += row1[i - 1], row2[i] += row2[i - 1];
            col1[i] += col1[i - 1], col2[i] += col2[i - 1];
        }
    }
    int Q = T.size();
    Ve<ll> ans(Q);
    rep(i, 0, Q - 1) ans[i] = Query(B[i], R[i]) - Query(T[i] - 1, R[i]) - Query(B[i], L[i] - 1) + Query(T[i] - 1, L[i] - 1);
    return ans;
}
```
