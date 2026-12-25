数位跟区间动态规划结合的想法还是好的，但是写的太史了。

把上下限制用差分拆开，变成 $[1,A-1]$ 和 $[1,B]。$

首先考虑单个询问怎么做，前后端增加，位数不多考虑 $dp$。

设 $f_{l,r,0}$ 为已经添加的合法操作中数的大小比 $[l,r]$ 小的方案数，同理，$f_{l,r,1}$，$f_{l,r,2}$ 分别表示等于和大于，则添加一个数的时候转移是显然的，直接分讨有好几条，逻辑简单不再赘述。

设 $g_i$ 表示当前长度为 $i$ 的合法的方案数量有多少，$g_0 = 1$，每加一个数都有转移：$g_{i+1}\leftarrow g_i\times 2$。

设限制的数一共有 $w$ 位，所以询问的答案就是从左往右把所有数加上之后的：

$$ans=(\sum^{w-1}_{i=0} g_i) + f_{1,w,0}+f_{1,w,1}$$

但是 $Q$ 很大这个做法过不去，所以考虑把询问离线，固定左端点往右扫即可，时间复杂度 $O(n^2w^2+Qw)$。

代码写的很狗实，见谅。

::::success[AC Code]
```cpp
#include <bits/stdc++.h>

bool MED;
#define debug(...) fprintf(stderr, ##__VA_ARGS__)
using i64 = long long;
using u64 = unsigned long long;
using u32 = unsigned int;
using db = double;
using ld = long double;
using uc = unsigned char;
using namespace std;

const int N = 305, W = 20, mod = 1e9 + 7, _Q = 50005;

int n, q, A[N], ca, cb, pa[W], pb[W], ans[_Q];
i64 a, b, f[W][W][3], g[N];
vector<int> Q[N][N];

void Main() {
    cin >> n >> a >> b, a--;
    i64 tmpa = a, tmpb = b;
    while(tmpa) {
        pa[++ca] = tmpa % 10;
        tmpa /= 10;
    }
    while(tmpb) {
        pb[++cb] = tmpb % 10;
        tmpb /= 10;
    }
    for(int i = 1; i <= n; i++)
        cin >> A[i];
    cin >> q;
    for(int i = 1, x, y; i <= q; i++) {
        cin >> x >> y;
        Q[x][y].push_back(i);
    }
    reverse(pa + 1, pa + 1 + ca);
    reverse(pb + 1, pb + 1 + cb);
    for(int L = 1; L <= n; L++) {
        memset(f, 0, sizeof f);
        memset(g, 0, sizeof g), g[0] = 1;
        for(int R = L; R <= n; R++) {
            for(int len = ca - 1; ~len; len--)
                g[len + 1] = (g[len + 1] + g[len] * 2ll) % mod;
            for(int len = ca - 2; ~len; len--) {
                for(int l = 1; l + len <= ca; l++) {
                    int r = l + len;
                    if(l > 1) {
                        if(A[R] == pa[l - 1]) {
                            f[l - 1][r][1] = (f[l - 1][r][1] + f[l][r][1]) % mod;
                            f[l - 1][r][0] = (f[l - 1][r][0] + f[l][r][0]) % mod;
                            f[l - 1][r][2] = (f[l - 1][r][2] + f[l][r][2]) % mod;
                        }
                        if(A[R] > pa[l - 1]) f[l - 1][r][2] = (f[l - 1][r][2] + f[l][r][0] + f[l][r][1] + f[l][r][2]) % mod;
                        if(A[R] < pa[l - 1]) f[l - 1][r][0] = (f[l - 1][r][0] + f[l][r][0] + f[l][r][1] + f[l][r][2]) % mod;
                    }
                    if(r < ca) {
                        f[l][r + 1][0] = (f[l][r + 1][0] + f[l][r][0]) % mod;
                        f[l][r + 1][2] = (f[l][r + 1][2] + f[l][r][2]) % mod;
                        int op = 1;
                        if(A[R] > pa[r + 1]) op = 2;
                        if(A[R] < pa[r + 1]) op = 0;
                        f[l][r + 1][op] = (f[l][r + 1][op] + f[l][r][1]) % mod;
                    }
                }
            }
            for(int i = 1; i <= ca; i++) {
                f[i][i][0] = (f[i][i][0] + 2ll * (A[R] < pa[i])) % mod;
                f[i][i][1] = (f[i][i][1] + 2ll * (A[R] == pa[i])) % mod;
                f[i][i][2] = (f[i][i][2] + 2ll * (A[R] > pa[i])) % mod;
            }
            i64 now = f[1][ca][0] + f[1][ca][1];
            for(int i = 0; i <= ca - 1; i++) now += g[i];
            for(auto v : Q[L][R]) ans[v] = mod - now % mod;
        }
    }
    swap(ca, cb);
    swap(pa, pb);
    for(int L = 1; L <= n; L++) {
        memset(f, 0, sizeof f);
        memset(g, 0, sizeof g), g[0] = 1;
        for(int R = L; R <= n; R++) {
            for(int len = ca - 1; ~len; len--)
                g[len + 1] = (g[len + 1] + g[len] * 2ll) % mod;
            for(int len = ca - 2; ~len; len--) {
                for(int l = 1; l + len <= ca; l++) {
                    int r = l + len;
                    if(l > 1) {
                        if(A[R] == pa[l - 1]) {
                            f[l - 1][r][1] = (f[l - 1][r][1] + f[l][r][1]) % mod;
                            f[l - 1][r][0] = (f[l - 1][r][0] + f[l][r][0]) % mod;
                            f[l - 1][r][2] = (f[l - 1][r][2] + f[l][r][2]) % mod;
                        }
                        if(A[R] > pa[l - 1]) f[l - 1][r][2] = (f[l - 1][r][2] + f[l][r][0] + f[l][r][1] + f[l][r][2]) % mod;
                        if(A[R] < pa[l - 1]) f[l - 1][r][0] = (f[l - 1][r][0] + f[l][r][0] + f[l][r][1] + f[l][r][2]) % mod;
                    }
                    if(r < ca) {
                        f[l][r + 1][0] = (f[l][r + 1][0] + f[l][r][0]) % mod;
                        f[l][r + 1][2] = (f[l][r + 1][2] + f[l][r][2]) % mod;
                        int op = 1;
                        if(A[R] > pa[r + 1]) op = 2;
                        if(A[R] < pa[r + 1]) op = 0;
                        f[l][r + 1][op] = (f[l][r + 1][op] + f[l][r][1]) % mod;
                    }
                }
            }
            for(int i = 1; i <= ca; i++) {
                f[i][i][0] = (f[i][i][0] + 2ll * (A[R] < pa[i])) % mod;
                f[i][i][1] = (f[i][i][1] + 2ll * (A[R] == pa[i])) % mod;
                f[i][i][2] = (f[i][i][2] + 2ll * (A[R] > pa[i])) % mod;
            }
            i64 now = f[1][ca][0] + f[1][ca][1];
            for(int i = 0; i <= ca - 1; i++) now += g[i];
            for(auto v : Q[L][R]) ans[v] = (ans[v] + now % mod) % mod;
        }
    }
    for(int i = 1; i <= q; i++) 
        cout << ans[i] << "\n";
}

bool MST;
signed main() {
    ios::sync_with_stdio(0);
    cin.tie(0), cout.tie(0);
    debug("%.3lf MB\n", (&MED - &MST) / 1048576.0);
    int TC = 1;
    while(TC--) Main();
    return 0;
}
```
::::
