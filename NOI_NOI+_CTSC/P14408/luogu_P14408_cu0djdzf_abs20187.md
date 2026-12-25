## 思路

设一个序列 $b$。$b_i=1$ 表示第 $i$ 张卡牌与前一张相同，$b_i=0$ 同理。特别地，我们认为 $b_1=1$。

一次翻转操作相当于花费 $r-l+1$ 的代价将 $b_l$、$b_{r+1}$ 从 $0$ 变成 $1$，$1$ 变成 $0$。

于是目标就变成了将整个 $b$ 数组全部变为 $1$。

容易发现只有 $b_{A+1}$、$b_{A+B+1}$、$b_{A+B+C+1}$、$b_{A+B+C+D+1}$ 为 $0$。以下分别将这四个点简记为 $p_1$、$p_2$、$p_3$、$p_4$。

考虑建图，将一种操作转化为一条连接 $l$ 和 $r+1$，权值为 $r-l+1$ 的边。经过一次这条边相当于执行一次反转操作。可以自行尝试举例理解。

此时在图上从 $x$ 走到 $y$ 的一条路径即是将 $b_x$、$b_y$ 都反转一次的一种方案。

由于我们要求最少时间，所以分别从 $p_1$、$p_2$、$p_3$、$p_4$ 开始跑一次最短路。设 $x$ 到 $y$ 的最短路为 $d_{x,y}$。

四个 $0$，一条连接四个点其中两个的路径可消除两个，仅需两条路径即可全部消除。

则答案为：


$$\min(d_{p_1,p_2}+d_{p_3,p_4},d_{p_1,p_3}+d_{p_2,p_4},d_{p_1,p_4}+d_{p_2,p_3})$$

容易证明其他情况都被这三种包含。

## 代码

代码实现比较容易，注意差分 $r$ 要加一。

:::success[Code]

```cpp
#include<bits/stdc++.h>
using namespace std;
namespace RST
{
    vector<pair<int,int> >eg[500005];
    long long d[500005],nd[15][15];
    long long ans;
    void bfs(int x)
    {
        priority_queue<pair<long long,int>>q;
        q.push({0,x});
        d[x]=0;
        while(!q.empty())
        {
            auto p=q.top().second;
            q.pop();
            for(auto i:eg[p])
            {
                if(d[i.first]>d[p]+i.second)
                {
                    d[i.first]=d[p]+i.second;
                    q.push({-d[i.first],i.first});
                }
            }
        }
    }
    void solve()
    {
        int A,B,C,D,E;
        cin>>A>>B>>C>>D>>E;
        int m;
        cin>>m;
        B+=A;
        C+=B;
        D+=C;
        E+=D;
        for(int i=1;i<=m;i++)
        {
            int l,r;
            cin>>l>>r;
            r++;
            eg[r].emplace_back(l,r-l);
            eg[l].emplace_back(r,r-l);
        }
        A++,B++,C++,D++;
        memset(nd,0x3f,sizeof(nd));
        memset(d,0x3f,sizeof(d));
        bfs(A);
        nd[1][2]=d[B],nd[1][3]=d[C],nd[1][4]=d[D];
        memset(d,0x3f,sizeof(d));
        bfs(B);
        nd[2][1]=d[A],nd[2][3]=d[C],nd[2][4]=d[D];
        memset(d,0x3f,sizeof(d));
        bfs(C);
        nd[3][1]=d[A],nd[3][2]=d[B],nd[3][4]=d[D];
        memset(d,0x3f,sizeof(d));
        bfs(D);
        nd[4][1]=d[A],nd[4][2]=d[B],nd[4][3]=d[C];
        ans=min({nd[1][2]+nd[3][4],nd[1][3]+nd[2][4],nd[1][4]+nd[2][3]});
        if(ans>1e18)
        {
            cout<<-1;
        }
        else
        {
            cout<<ans;
        }
        return ;

    }
};
int main()
{
    ios::sync_with_stdio(false);    
    cin.tie(nullptr);
    int t=1;
    //cin>>t;
    while(t--)
    {
        RST::solve();
    }
    return 0;
}
```

:::

本文使用 DeepSeek 润色生成。
