### 分析

首先，我们可以观察到这个边权很小，$k$ 又很大，所以考虑拆点跑矩阵快速幂。将一个点 $u$ 拆成 $( u _ {1},u _ {2},u _ {3} )$，并且 $\forall i \in [1,2],u _ {i + 1}$ 向 $u _ {i}$ 连边。题目中给我们的 $(u,v,w)$ 的边，可以转化为 $(u _ {1},v _ {w},1)$ 的边。

但是，我们需要统计的是经过小于等于 $t$ 条边的方案数，矩阵快速幂算出来的是恰好 $t$ 条边的方案数，所以，我们可以建立一个超级汇点，$i$ 向 $0$ 连边，并且 $0$ 也向 $0$ 连一个自环，这样我们就可以统计小于等于 $t$ 的方案数了。但是，这样会统计到留在汇点的，所以我们再建立一个矩阵 $B$，令 $B _ {0,i} = 1$，在计算方案数的时候原矩阵左乘 $B$ 并减去 $n$，以此保证起点和终点都是原来的点且方案数不会变多。

因为 $k$ 很大，所以我们考虑倍增优化。因为 $2 ^ {65} \gt 10 ^ {18}$，所以在第 $65$ 次倍增还没有答案那就无解。

有些细节，具体见代码。

### Code

```cpp
#include <bits/stdc++.h>
#define int long long
#define getID(u,d) (u + ((d - 1) * n))
using namespace std;

constexpr int MAXN = 200;
int n,m,k,u,v,w,N;
struct Matrix
{
    unsigned int val[MAXN][MAXN]; // 答案可能爆 long long
    Matrix()
    {
        memset(val,0,sizeof(val));
    };
    Matrix operator*(const Matrix &a) const
    {
        Matrix res;
        for(int i = 0;i <= N;i++)
        {
            for(int j = 0;j <= N;j++)
            {
                for(int k = 0;k <= N;k++)
                    res.val[i][j] = (res.val[i][j] + val[i][k] * a.val[k][j]);
            }
        }
        return res;
    }
}g[70],base;
signed main()
{
    ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
    cin >> n >> m >> k;
    N = n * 3;
    for(int i = 1;i <= m;i++)
    {
        cin >> u >> v >> w;
        ++g[0].val[u][getID(v,w)];
    }
    for(int i = 1;i <= n;i++)
        g[0].val[getID(i,2)][i] = g[0].val[getID(i,3)][getID(i,2)] = g[0].val[i][0] = base.val[0][i] = 1;
    g[0].val[0][0] = 1;
    int p = 1;
    for(;;++p)
    {
        if(p >= 65)
        {
            cout << "-1";
            exit(0);
        }
        g[p] = g[p - 1] * g[p - 1];
        Matrix tmp = base * g[p];
        if((tmp.val[0][0] - n) >= k)
            break;
    }
    int ans = 0;
    for(;p >= 0;--p)
    {
        Matrix tmp = base * g[p];
        if(tmp.val[0][0] - n < k)
            base = tmp,ans += (1ll << p); // 如果只用 1 << p 会爆
    }
    cout << ans;
}
```
