爆搜即可。

考虑抽象一下电信网络，可以建出来一个有向图，每个点有可正可负的点权，选了一个节点就要选它的所有后继节点。

首先预处理一下对于每个点，如果它被选了，那么最终会选上哪些点。

然后大力爆搜，枚举每个点，如果选，那就可以利用之前预处理的结果标记上所有选了的点。等到枚举完所有点之后，计算收益，更新最大值。

一些剪枝和优化细节：

首先对于一个权值为负数的点，我们一定不会主动地去选择它，所以当枚举到这些点的时候直接跳过去。

其次，当我们选了一个正数权值的点 $u$，我们就会更新选了的点的集合，这个时候我们可以直接把 $u$ 跳到下一个没有选过的点的位置，进行接下来的枚举。

最后，使用 `bitset` 维护预处理结果以及搜索中选了的点，这样可以大大减少常数。

代码跑得飞快：


```cpp
#include<bits/stdc++.h>
#define ll long long
#define N 2005
using namespace std;
int n;
struct node{
    int x,y,r,val;
    void input()
    {
        scanf("%d%d%d%d",&x,&y,&r,&val);
    }
}a[N];

double gtdis(const node &x,const node &y)
{
    double dx = x.x-y.x;
    double dy = x.y-y.y;
    return sqrt(dx*dx+dy*dy);
}

vector<int> vc[N];//存图
bitset<505> bt[N];//预处理每个点如果被选，最终会导致哪些点被选

bool vis[N];
ll ans;//最终答案
void dfs(int u)
{
    vis[u] = true;
    for(int v : vc[u])
    {
        if(!vis[v]) dfs(v);
    }
}

bitset<505> now;//当前状况
void serch(int u)
{
    if(u == n+1)
    {
        ll stp = 0;
        for(int i = 1;i<=n;++i) if(now.test(i)) stp += a[i].val;
        ans = max(ans,stp);
        return ;
    }
    bitset<505> lst;
    lst = now;
    serch(u+1);
    now = lst;
    if(a[u].val > 0)
    {
        now |= bt[u];
        for(;u<=n;++u) if(!now.test(u)) break;//直接把 u 跳到下一个没有选过的位置
        serch(u);
        now = lst;
    }
}

int main(){
    cin>>n;
    for(int i = 1;i<=n;++i)
    {
        a[i].input();
    }
    for(int i = 1;i<=n;++i)
    {
        for(int j = 1;j<=n;++j)
        {
            if(i == j) continue;
            if(gtdis(a[i],a[j]) <= a[i].r)
            {
                vc[i].push_back(j);
            }
        }
    }
    for(int i = 1;i<=n;++i)//预处理
    {
        memset(vis,false,sizeof(vis));
        dfs(i);
        for(int j = 1;j<=n;++j) if(vis[j]) bt[i].set(j);
    }
    serch(1);
    cout<<ans;
    return 0;
}
```
