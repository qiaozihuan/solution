## 题意
给定 $n,m,w$ 求长度为 $n$ 的 $01$ 串 $s$ 和长度为 $m$ 的 $01$ 串 $t$ 共有多少个。
## 做法
规定：下文的 $\&$ 表示按位与，$|$ 表示按位或。

可以非常敏锐地察觉到 $w$ 的长度有点非常过分的小，所以可以从这里下手。

首先，可以把限制规约为两个：
- $s,t$ 包含 $w$ 这个子串。
- $s,t$ 不包含长度大于 $|w|$ 的最长公共子串。

显然，如果存在长度大于 $|w|$ 的最长公共子串，则一定会有长度为 $|w| + 1$ 的公共子串，限制可以转化为：

- $s,t$ 包含 $w$ 这个子串。
- $s,t$ 不包含长度等于 $|w| + 1$ 的公共子串。

接下来考虑如何处理，$|w| + 1 \leq 4$，所以可以发现长度为 $|w| + 1$ 的不同子串只有 $2^{|w| + 1}$ 个，这个数是很小的，可以考虑状压。

记 $dp_{i,j,k,0/1}$ 表示 $01$ 串长度为 $i$，第 $i$ 位的前 $|w| $位是 $j$，目前出现了 $k$ 种子串，是否出现了 $w$ 这个子串。

记 $w$ 长度为 $t$，$w$ 的十进制表示为 $wt$，枚举 $i,j,k$ 之后直接转移到以下值即可：
$$
dp_{i,(j \times 2) \mod 2^{t},k | ([i \geq t] \times 2^{j \times 2}),[i \geq t][(j \times 2) \mod 2^{t} = wt]}
$$
$$
dp_{i,(j \times 2 + 1) \mod 2^{t},k | ([i \geq t] \times 2^{j \times 2 + 1}),[i \geq t][(j \times 2 + 1) \mod 2^{t} = wt]}
$$
$$
dp_{i,(j \times 2) \mod 2^{t},k | ([i \geq t] \times 2^{j \times 2}),1}
$$
$$
dp_{i,(j \times 2 + 1) \mod 2^{t},k | ([i \geq t] \times 2^{j \times 2 + 1}),1}
$$

接下来令 $f_i$ 代表 $s$ 出现的子串集合是 $i$ 和 $w$ 的方案数，$g_i$ 代表 $t$ 出现的子串集合是 $i$ 和 $w$ 的方案数，我们只要求：

$$
\sum_{i \& j = 0} f_ig_j
$$

就是答案。

考虑如何求出，发现这个形式就是可以用 `FWT` 维护的与卷积，直接套高维后缀和与高维后缀差分后即可。

时间复杂度 $O(n2^{2^{|w| + 1}+|w|+1})$，足以通过本题。

代码如下：
```cpp
//code by xuanxuanmeow
#include <bits/stdc++.h>
using namespace std;
const int mod = 998244353;
const int L = (1 << 16);
int T,n,m,k,dp[2][8][L][2],f[L],g[L],cl,cls,wr,t,p,x,y,a,b,ps,qs;
string w;
inline void solve(){
    cin >> n >> m >> k >> w;
    if (n < w.size() || m < w.size()){
        cout << "0\n";
        return;
    }
    wr = 0,cl = (1 << (w.size() + 1)),cls = (1 << w.size()),t = min(n,m),p = max(n,m);
    for (int i = 0;i < w.size();++i) wr = (wr << 1) + (w[i] == '1');
    memset(dp[0],0,sizeof(dp[0])),memset(f,0,sizeof(f)),memset(g,0,sizeof(g));
    dp[0][0][0][0] = 1;
    for (int i = 1;i <= w.size() + 1;++i){
        memset(dp[i & 1],0,sizeof(dp[i & 1]));
        for (int j = 0;j < cls;++j){
            x = (j << 1) % cls,y = ((j << 1) | 1) % cls,ps = ((j << 1) % cls) == wr,qs = (((j << 1) | 1) % cls) == wr;
            for (int k = 0;k < (1 << cl);++k){
                if (i >= w.size()){
                    a = (i >= w.size() + 1?k | (1 << (j << 1)):k),b = (i >= w.size() + 1?k | (1 << ((j << 1) | 1)):k);
                    dp[i & 1][x][a][ps] = (1ll * dp[i & 1][x][a][ps] + dp[!(i & 1)][j][k][0]) % mod;
                    dp[i & 1][y][b][qs] = (1ll * dp[i & 1][y][b][qs] + dp[!(i & 1)][j][k][0]) % mod;
                    dp[i & 1][x][a][1] = (1ll * dp[i & 1][x][a][1] + dp[!(i & 1)][j][k][1]) % mod;
                    dp[i & 1][y][b][1] = (1ll * dp[i & 1][y][b][1] + dp[!(i & 1)][j][k][1]) % mod;
                }else{
                    x = (j << 1) % cls,y = ((j << 1) | 1) % cls;
                    dp[i & 1][x][k][0] = (1ll * dp[i & 1][x][k][0] + dp[!(i & 1)][j][k][0]) % mod;
                    dp[i & 1][y][k][0] = (1ll * dp[i & 1][y][k][0] + dp[!(i & 1)][j][k][0]) % mod;
                }
            }
        }
    }
    for (int i = w.size() + 2;i <= t;++i){
        memset(dp[i & 1],0,sizeof(dp[i & 1]));
        for (int j = 0;j < cls;++j){
            x = (j << 1) % cls,y = ((j << 1) | 1) % cls,ps = ((j << 1) % cls) == wr,qs = (((j << 1) | 1) % cls) == wr;
            for (int k = 0;k < (1 << cl);++k){
                a = k | (1 << (j << 1)),b = k | (1 << ((j << 1) | 1));
                dp[i & 1][x][a][ps] = (1ll * dp[i & 1][x][a][ps] + dp[!(i & 1)][j][k][0]) % mod;
                dp[i & 1][y][b][qs] = (1ll * dp[i & 1][y][b][qs] + dp[!(i & 1)][j][k][0]) % mod;
                dp[i & 1][x][a][1] = (1ll * dp[i & 1][x][a][1] + dp[!(i & 1)][j][k][1]) % mod;
                dp[i & 1][y][b][1] = (1ll * dp[i & 1][y][b][1] + dp[!(i & 1)][j][k][1]) % mod;
            }
        }
    }
    for (int i = 0;i < (1 << cl);++i) for (int j = 0;j < cls;++j) f[i] = (1ll * f[i] + dp[t & 1][j][i][1]) % mod;
    for (int i = t + 1;i <= p;++i){
        memset(dp[i & 1],0,sizeof(dp[i & 1]));
        for (int j = 0;j < cls;++j){
            x = (j << 1) % cls,y = ((j << 1) | 1) % cls,ps = ((j << 1) % cls) == wr,qs = (((j << 1) | 1) % cls) == wr;
            for (int k = 0;k < (1 << cl);++k){
                a = k | (1 << (j << 1)),b = k | (1 << ((j << 1) | 1));
                dp[i & 1][x][a][ps] = (1ll * dp[i & 1][x][a][ps] + dp[!(i & 1)][j][k][0]) % mod;
                dp[i & 1][y][b][qs] = (1ll * dp[i & 1][y][b][qs] + dp[!(i & 1)][j][k][0]) % mod;
                dp[i & 1][x][a][1] = (1ll * dp[i & 1][x][a][1] + dp[!(i & 1)][j][k][1]) % mod;
                dp[i & 1][y][b][1] = (1ll * dp[i & 1][y][b][1] + dp[!(i & 1)][j][k][1]) % mod;
            }
        }
    }
    for (int i = 0;i < (1 << cl);++i) for (int j = 0;j < cls;++j) g[i] = (1ll * g[i] + dp[max(n,m) & 1][j][i][1]) % mod;
    for (int i = 0;i < cl;++i) for (int sta = 0;sta < (1 << cl);++sta) if (!(sta & (1 << i))) f[sta] = (1ll * f[sta] + f[sta ^ (1 << i)]) % mod,g[sta] = (1ll * g[sta] + g[sta ^ (1 << i)]) % mod;
    for (int i = 0;i < (1 << cl);++i) f[i] = 1ll * f[i] * g[i] % mod;
    for (int i = 0;i < cl;++i) for (int sta = 0;sta < (1 << cl);++sta) if (!(sta & (1 << i))) f[sta] = (1ll * f[sta] - f[sta ^ (1 << i)] + mod) % mod;
    cout << f[0] << "\n";
}
int main(){
    // freopen("substring.in","r",stdin);
    // freopen("substring.out","w",stdout);
    // cin >> T;
    T = 1;
    while (T--) solve();
}
```
