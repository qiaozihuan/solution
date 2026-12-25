网络流建模、[最小路径覆盖问题](https://www.luogu.com.cn/problem/P2764)。
## 思路

考虑两支股票什么时候可以放在同一张图表中。

为了保证曲线不相交，必须满足两支股票在所有时刻的价格始终保持严格的大小关系。所以若股票 $i$ 在所有时刻都严格低于股票 $j$，就认为 $i$ 可以接在 $j$ 前面。

建立一个有向图，每支股票对应一个节点。如果股票 $i$ 可以接在股票 $j$ 前面，就连边 $i\to j$。关系显然无环，因此得到一个 DAG。

此时问题变成：最少需要多少条互不相交的路径，才能覆盖 DAG 中的所有节点？即 DAG 最小路径覆盖问题。

本题数据较小，跑匈牙利即可。

---
如果你像我一样忘了怎么求 DAG 最小路径覆盖问题，可以和我一起复习一下。
### DAG 最小路径覆盖问题

将原图中的每个节点拆成左右两个点，分别放入二分图的左部和右部。可以将左部点理解为该节点作为路径前驱的情况，右部点理解为该节点作为路径后继的情况。

对于原图中的每条边 $i\to j$，在二分图中连边 $L_i\to R_j$。

然后求二分图最大匹配。

每成功匹配一条边，就相当于将两个原本独立的路径片段连接起来，使路径数量减少 $1$。

初始有 $n$ 条独立路径，记最大匹配数为 $k$，因此答案为：

$$n-k$$

## 代码
```cpp
#include <bits/stdc++.h>
using namespace std;

const int N=105;
vector<int>g[N];
bool vis[N];
int match[N];

bool dfs(int u)
{
    for(int v:g[u])
    {
        if(vis[v])continue;
        vis[v]=1;
        if(!match[v] or dfs(match[v]))
        {
            match[v]=u;
            return true;
        }
    }return false;
}
void solve(int T)
{
    int n,k;cin>>n>>k;
    for(int i=1;i<=n;i++)
        g[i].clear(),match[i]=0;

    vector<vector<int>>p(n,vector<int>(k));
    for(auto &a:p)
        for(auto &val:a)
            cin>>val;

    for(int i=0;i<n;i++)
    {
        for(int j=0;j<n;j++)
        {
            bool f=1;
            for(int t=0;t<k;t++)
            {
                if(p[i][t]>=p[j][t])
                {
                    f=0; break;
                }
            }
            if(f)
                g[i+1].push_back(j+1);
        }
    }

    int cnt=0;
    for(int i=1;i<=n;i++)
    {
        for(int j=1;j<=n;j++)vis[j]=0;
        if(dfs(i))cnt++;
    }
    cout<<"Case #"<<T<<": "<<n-cnt<<"\n";
}
int main()
{
    cin.tie(0)->sync_with_stdio(0);
    int T;cin>>T;
    for(int t=1;t<=T;t++)
        solve(t);
    return 0;
}
```
