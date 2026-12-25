~~神了，模拟赛考到了，啥也不会~~\
这个题是交互题，去掉交互的部分，就是求一棵树，深度不超过 h，边的权值为两端点坐标之差，树的权值为每条边权平方的和，对于 $1 \le h \lt n$ 求出树的最小可能权值。\
容易发现权值最小的树的每棵子树的节点下标为一个区间，如果不是，交换交叉部分一定不劣。\
这类区间连续的性质提示我们使用 **区间 dp**。\
手玩几个简单的样例可以发现，似乎根两侧的点都向根的一侧连。\
很可惜这是错的。考虑以下数据：
> 8\
1 2 7 19 20 41 70 100
>
其在 $h = 2$ 时的答案为 2983，而错误的办法可以算出 3000 多，说明这个猜想是错误的。\
由于子树是连续区间的性质，考虑 dp 一棵子树。\
记状态为 $dp[h][l][r][rt]$，容易发现它是正确的。又发现由于 rt 两侧的节点不会交叉，左右互不影响，所以可将其分成两部分 $f[h][l][rt]$ 与 $g[h][rt][r]$，不难发现 $f[h][l][rt] + g[h][rt][r] = dp[h][l][r][rt]$。\
考虑 dp 转移，
$$\begin{aligned}
g[h][l][rt] &=\displaystyle\min_{p=l}^{rt-1}({\displaystyle\min_{son=l}^{p-1}({dp[h-1][l][p][son]+g[h][p+1][rt]+(x_{son}-x_{rt})^2})})\\
  &=\displaystyle\min_{p=l}^{rt-1}({\displaystyle\min_{son=l}^{p-1}({g[h-1][l][son] + f[h-1][son][p] +g[h][p+1][rt]+(x_{son}-x_{rt})^2})})\\
\end{aligned}
$$
$f[h][rt][r]$ 同理，复杂度就是 $O(n^5)$ 的。\
由于 $p$ 与贡献无关，考虑将 $p$ 消掉，只枚举 $son$，就可以消去一个 $n$。\
记 $w_g[h][son][rt]=\displaystyle\min_{p=son}^{rt-1}(f[h-1][son][p] + g[h][p+1][rt])$，可得
$$\begin{aligned}
g[h][l][rt] &=\displaystyle\min_{p=l}^{rt-1}({\displaystyle\min_{son=l}^{p-1}({g[h-1][l][son] + f[h-1][son][p] +g[h][p+1][rt]+(x_{son}-x_{rt})^2})})\\&=\displaystyle\min_{son=l}^{rt-1}({g[h-1][l][son] +w_g[h][son][rt]+(x_{son}-x_{rt})^2})\\
\end{aligned}
$$
这样就消掉了一个 $n$ 变成 $O(n^4)$，可过。
### 优化：
$f[h][i][j],g[h][i][j],w_f[h][i][j],w_g[h][i][j]$ 由 $f[h-1][i][j],g[h-1][i][j],w_f[h-1][i][j],w_g[h-1][i][j]$ 转移而来，可以滚掉 $h$ 一维。
::::info[code]
```cpp
#include<bits/stdc++.h>
using namespace std;
typedef unsigned long long ull;
typedef long long ll;
const int N=155;
ull f[N][N][N],g[N][N][N],wl[N][N][N],wr[N][N][N];//f[h][l][r] [l,r]->l,g[h][l][r] [l,r]->r;
ull F(int x){
    return 1ull*x*x;
}
int n;
int x[N];
void answer(std::vector<long long> Ans);
void DP(){
    for(int h=0;h<n;h++){
        for(int i=1;i<=n;i++){
            for(int j=1;j<=n;j++){
                f[h][i][j]=1e18;
                g[h][i][j]=1e18;
                wl[h][i][j]=1e18;
                wr[h][i][j]=1e18;
            }
        }
    }
    vector<ll>an;
    ull ans=0;
    for(int h=0;h<n;h++){
        for(int i=1;i<=n;i++){
            f[h][i][i]=0;
            g[h][i][i]=0;
        }
    }
    for(int h=1;h<n;h++){
        for(int i=1;i<=n;i++){
            f[h][i][i]=0;
            g[h][i][i]=0;
        }
        for(int l=n;l;l--){
            for(int r=l+1;r<=n;r++){
               for(int p=l;p<r;p++){
                    wl[h][l][r]=min(wl[h][l][r],f[h][l][p]+g[h-1][p+1][r]);
                    wr[h][l][r]=min(wr[h][l][r],f[h-1][l][p]+g[h][p+1][r]);
               }
               for(int rt=l;rt<=r;rt++){
                    f[h][l][r]=min(f[h][l][r],wl[h][l][rt]+F(x[rt]-x[l])+f[h-1][rt][r]);
                    g[h][l][r]=min(g[h][l][r],g[h-1][l][rt]+F(x[rt]-x[r])+wr[h][rt][r]);
               }
            }
        }
        ans=1e18;;
        for(int i=1;i<=n;i++){
            ans=min(ans,g[h][1][i]+f[h][i][n]);
        }
        an.push_back(ans);
        //cout<<ans<<' ';
    }
    answer(an);
}
void stations(std::vector<int> X){
    n=X.size();
    for(int i=0;i<n;i++)x[i+1]=X[i];
    DP();
}
/*
1 1
8
1 2 7 19 20 41 70 100
*/

```
::::
