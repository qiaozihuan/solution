### 分析

斜率优化 DP 入门题。我们先处理 $t _ {i} = \sum _ {j = 1} ^ {i} T _ {i},c _ i = \sum _ {j = 1} ^ {i} C _ {i}$。

我们设 $dp _ {i}$ 为考虑前 $i$ 个任务，方案最优时的最小总费用。$dp _ {i}$ 从子任务 $dp _ {j}$ 转移而来，$[j + 1,i]$ 对答案的贡献为 $t _ {i}(c _ {i} - c _ {j + 1 - 1}) = t _ {i}(c _ {i} - c_ {j})$。然后 $[j + 1,n]$ 会因为启动时间而受到影响，所以会有 $s(c _ {n} - c _ {j})$ 的贡献。

因为我们要取最小值，所以汇总得到转移方程：

$$
dp _ {i} = \min _ {j = 0} ^ {i - 1} \{dp _ {j} + t _ {i}(c _ {i} - c_ {j}) + s(c _ {n} - c _ {j})\}
$$

考虑优化，先把式子展开，得到如下式子：

$$
\begin{aligned}
dp _ {i} &= \min \{ dp _ {j} + t _ {i} c _ {i} - t _ {i} c _ {j} + s \times c _ {n} - s \times c _ {j} \} \\
&= \min \{dp _ {j} - t _ {i} c _ {j} - s \times c _ {j} \} + t _ {i} c _ {i} + s \times c _ {n}
\end{aligned} \\
$$

因为 $t _ {i}$ 已知，可以代入求值，所以我们考虑设 $y = dp _ {i} - t _ {i} c _ {i} - s \times c _ {n},k = -c _ {j},x = t _ {i},b = dp _ {j} - s \times c _ {j}$，则我们需要求的就是 $\min \{ kx + b \}$，这个可以用李超线段树维护。

初始值为 $dp _ {0} = 0,k _ {0} = -c _ {0} = 0,b _ {0} = dp _ {0} - s \times c _ {0} = 0$，所以我们要先插入一条 $k = 0,b = 0$ 的线段。

### Code

```cpp
#include <bits/stdc++.h>
#define int long long
#define pii pair<int,int>
using namespace std;

constexpr int MAXN = 3e5 + 24;
namespace LiChaoSGT
{
    #ifdef QUERY_MAX
    #define min max
    #define inf LONG_LONG_MIN
    #else
    #define inf LONG_LONG_MAX
    #endif
    struct Rukkhadevata
    {
        int ls,rs;
        pii seg;
    }tree[MAXN];
    inline int F(pii &id,int x)
    {return id.first * x + id.second;}
    int cnt,root;
    inline void insert(int &rt,int l,int r,pii S)
    {
        if(!rt)
            tree[rt = ++cnt].seg = S;
        else
        {
            int mid = (l + r) >> 1;
            if(F(S,mid) < F(tree[rt].seg,mid))
                swap(S,tree[rt].seg);
            if(S.first > tree[rt].seg.first)
                insert(tree[rt].ls,l,mid,S);
            else
                insert(tree[rt].rs,mid + 1,r,S);
        }
    }
    inline int query(int rt,int l,int r,int p)
    {
        if(!rt)
            return inf;
        int mid = (l + r) >> 1;
        return min(F(tree[rt].seg,p),(p <= mid) ? query(tree[rt].ls,l,mid,p) : query(tree[rt].rs,mid + 1,r,p));;
    }
}
int n,S,t[MAXN],c[MAXN],dp[MAXN];
signed main()
{
    ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
    cin >> n >> S;
    for(int i = 1;i <= n;i++)
    {
        cin >> t[i] >> c[i];
        t[i] += t[i - 1];
        c[i] += c[i - 1];
    }
    int V = t[n];
    using namespace LiChaoSGT;
    insert(root,0,V,{0,0});
    for(int i = 1;i <= n;i++)
    {
        dp[i] = query(root,0,V,t[i]) + S * c[n] + t[i] * c[i];
        insert(root,0,V,{-c[i],dp[i] - S * c[i]});
    }
    cout << dp[n];
}
```
