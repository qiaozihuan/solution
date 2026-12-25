被击杀了。

首先如果 $i$ 下一步跳到 $x$ 我们就称 $i$ 的父亲是 $x$，这样建一棵树你会发现一定存在最优解使得每个子树都是一段区间，这是为什么呢？因为有交错的部分一定是不优的，距离更长也没有减少次数。

这就启发我们做区间 DP 了。最暴力的思想当然是设计 $f[l][r][x][d]$ 表示区间 $[l, r]$ 根是 $x$ 并且深度小于等于 $d$ 的最小代价。根据我们刚刚说的 $x$ 的左右两边一定是不会交错的，所以他们是独立的，那么我们拆开来做就行了。

设计 $gl[l][r][d]$ 唯一区别 $f$ 的定义是此时根就是 $l$，类似还有 $gr$。

那么有 $f[l][r][x][d] = gl[x][r][d] + gr[l][x][d]$。

转移 $gl$ 就是枚举最后一个区间，$gr$ 就是枚举最前面一个区间。

$$gl[l][r][d] = \min_{p = l}^{r-1} \min_{rt = p + 1}^{r}(gl[l][p][d] + f[p+1][r][rt][d-1] + (x_{rt} - x_l) ^ 2)$$

另一个就不写了同理的。

现在是五次方那咋办。

$$o[l][rt][d] = \min_{p = l}^{rt-1} (gl[l][p][d] + gr[p+1][rt][d-1])$$

这样就确定了最后一颗子树的根，但是右边界还是没有，转移可以变成这样。

$$gl[l][r][d] = \min_{rt = l + 1}^r (o[l][rt][d] + gl[rt][r][d-1] + (x_{rt} - x_l) ^ 2)$$


另一个同理复杂度 $O(n^4)$。

```cpp
#include <bits/stdc++.h>
void stations(std::vector<int> X);
void answer(std::vector<long long> Ans);
using namespace std;
#define rep(i, a, b) for(int i = (a); i <= (b); i ++ )
#define repf(i, a, b) for(int i = (a); i >= (b); i -- )
typedef long long ll;
const int N = 152;
ll s[N];
ll gl[N][N][N], gr[N][N][N], o[N][N][N], h[N][N][N];
void chmi(ll &x, ll y) { if(x > y) x = y; }

void answer(std::vector<long long> Ans);
void stations(std::vector<int> X)
{
    int n = X.size(); rep(i, 1, n) s[i] = X[i - 1];
    memset(gl, 0x3f, sizeof gl); memset(gr, 0x3f, sizeof gr); memset(o, 0x3f, sizeof o); memset(h, 0x3f, sizeof h);
    rep(d, 0, n - 1) rep(i, 1, n) gl[d][i][i] = gr[d][i][i] = 0;
    rep(d, 1, n - 1)
    { 
        rep(len, 1, n)
        {
            rep(l, 1, n - len + 1)
            {
                int r = l + len - 1;
                rep(p, l, r - 1) chmi(o[d][l][r], gl[d][l][p]+gr[d-1][p+1][r]);
                rep(k, l + 1, r) chmi(gl[d][l][r], gl[d-1][k][r] + (s[k]-s[l])*(s[k]-s[l]) + o[d][l][k]);
                rep(p, l, r - 1) chmi(h[d][l][r], gl[d-1][l][p] + gr[d][p+1][r]);
                rep(k, l, r - 1) chmi(gr[d][l][r], gr[d-1][l][k] + h[d][k][r] + (s[k]-s[r])*(s[k]-s[r]));
            }
        }
    }
    vector<ll> res(n - 1);
    rep(d, 1, n - 1)
    {
        //ll res = 1e18;
        res[d-1]=1e18;
        rep(i, 1, n) res[d-1] = min(res[d-1], gr[d][1][i] + gl[d][i][n]);
        //cout << res << ' ';
    }
    //cout << '\n';
    answer(res);
}
// int main()
// {
//     ios::sync_with_stdio(0); cin.tie(0); cout.tie(0);
//     int c, t; cin >> c >> t; while(t -- ) solve();
//     return 0;
// }
```
