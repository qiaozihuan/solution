### 题意
给你一张有向无环图和一个 $k$，一次行程的费用为经过的前 $k$ 贵的边价格之和。

求从节点 $1$ 到节点 $n$ 的最小费用。
### 思路
首先，如果最短路径的边数不大于 $k$，那么跑一遍 `dijkstra` 求结果。

然后，我们可以先选定一条边，设它为经过的第 $k$ 贵的边。

设这条边的边权为 $p$，将其他所有边的边权设为 $\max ( 0,w_i − p )$，然后跑 `dijkstra`，答案即为 $d_n + p \times k$。

设这条边实际上是路径中的第 $l$ 贵的边，那么：

- 若 $l>k$，实际答案必然大于 $d_n+p \times k$。
- 若 $l=k$，实际答案就是 $d_n+p \times k$。
- 若 $l<k$，实际答案也必然大于 $d_n+p \times k$。

综上，对于每条边，计算得出的答案一定不小于真实答案。

我们可以将每一条边都设为第 $k$ 条边来进行计算，最终的答案就是所有计算结果中的最小值。

别忘了最短路径的边数不大于 $k$ 的情况。
### 代码
```cpp
#include<bits/stdc++.h>
#define int long long
#define endl "\n"
#define pb push_back
#define gc getchar
#define is isdigit
#define dou(___) cout<<fixed<<setprecision(___)
using namespace std;
inline int rd(){int f=1,p=0;char c=gc();while(!is(c)&&c!=45)c=gc();
if(c==45)f=-1,c=gc();while(is(c))p=p*10+(c^48),c=gc();return f*p;}
const int inf=1e18;

int n,m,k,d[3005],ans;
vector<pair<int,int>> e[3005];
vector<int> ww;
bool f[3005];
inline void dijkstra(const int p)
{
    for(int i=1;i<=n;i++)
        d[i]=inf,f[i]=0;
    priority_queue<pair<int,int>,vector<pair<int,int>>,greater<>> q;
    q.push({0,1}),d[1]=0;
    while(!q.empty())
    {
        int u=q.top().second;q.pop();
        if(f[u])continue;f[u]=1;
        for(auto [v,w]:e[u])
        {
            w=max(0ll,w-p);
            if(d[v]>d[u]+w)
            {
                d[v]=d[u]+w;
                if(!f[v])q.push({d[v],v});
            }
        }
    }
}

signed main(){
    ios_base::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    n=rd(),m=rd(),k=rd();
    while(m--){int u=rd(),v=rd(),w=rd();ww.pb(w),e[u].pb({v,w}),e[v].pb({u,w});}
    dijkstra(0),ans=d[n];
    for(auto p:ww)
        dijkstra(p),ans=min(ans,d[n]+p*k);
    cout<<ans;
    return 0;
}
```
