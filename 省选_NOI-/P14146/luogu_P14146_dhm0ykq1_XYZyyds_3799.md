考虑对于每条满足 $u \ne 1,v \ne 1$ 的边 $(u,v)$，选择 $\{1,u,v\}$ 这三个点做一次操作消去这条边，代价为 $9$。

花费至多 $9m$ 的代价操作完后，图中不存在端点不为 $1$ 的边，会得到一个以 $1$ 为中心的菊花图。

容易发现对于 $1$ 的任意 $t\ (t \ge 3)$ 个儿子 $son_1 \sim son_t$ 均可以操作一次 $\{1,son_1\sim son_t\}$ 得到这些儿子的完全图，再对它们操作一次消去所有边。最坏代价为 $((t+1)^2+t^2)\times \lfloor\frac{n-1}{t}\rfloor$。

在此取 $t=3$ 时最坏代价为 $25\lfloor\frac{n-1}{3}\rfloor < 20n$，满足题意。

考虑剩下的儿子数：

- 剩下 $0$ 个，已经消完全图，直接输出即可；
- 剩下 $1$ 个，相当于剩下一条边，可以用样例 2 的方法花费 $88$ 代价消去这条边，总最坏代价为 $9m+25\lfloor\frac{n-1}{3}\rfloor+88 < 20n+10m+100$；
- 剩下 $2$ 个，对这两个儿子和 $1$ 做一次操作，则只剩下一条边，再用样例 2 的方法消去这条边即可。总最坏代价为 $9m+25\lfloor\frac{n-1}{3}\rfloor+79 < 20n+10m+100$，有两次操作可以相互抵消，具体见代码。

:::success[Code]{close}
```cpp
#include <iostream>
#include <vector>
using namespace std;
int n,m,u,v;
vector<pair<int,int>> e;
vector<int> one;//与1有连边的点
bool flag[100001];//每个点与1是否有连边
vector<vector<int>> ans;
void out()//输出
{
    cout<<ans.size()<<'\n';
    for(auto op:ans)
    {
        for(int x:op)
        {
            cout<<x<<' ';
        }
        cout<<'\n';
    }
}
int main()
{
    cin>>n>>m;
    e.resize(m);
    for(int i=0;i<m;i++)
    {
        cin>>u>>v;
        e[i]={u,v};
    }
    for(auto [u,v]:e)
    {
        if(u!=1) flag[u]^=1;
        if(v!=1) flag[v]^=1;
        if(u!=1&&v!=1) ans.push_back({3,1,u,v});//消掉(u,v)这条边
    }
    for(int i=2;i<=n;i++)
    {
        if(flag[i]) one.push_back(i);
    }
    int i=0;
    for(;i+2<one.size();i+=3)//每三个点做一组操作
    {
        int a=one[i],b=one[i+1],c=one[i+2];
        ans.push_back({4,1,a,b,c});
        ans.push_back({3,a,b,c});
    }
    if(i==one.size())//已经消完整张图
    {
        out();
        return 0;
    }
    if(i==one.size()-1)//剩下一条边
    {
        int t=one[i];
        int a=0,b=0,c=0,d=0;
        for(int j=2;j<=n;j++)//寻找四个新点
        {
            if(j!=t)
            {
                if(!a) a=j;
                else if(!b) b=j;
                else if(!c) c=j;
                else if(!d) d=j;
            }
            if(d) break;
        }
        //同样例2
        ans.push_back({6,1,t,a,b,c,d});
        ans.push_back({4,a,b,c,d});
        ans.push_back({3,1,t,a});
        ans.push_back({3,1,t,b});
        ans.push_back({3,1,t,c});
        ans.push_back({3,1,t,d});
        out();
        return 0;
    }
    if(i==one.size()-2)//剩下两条边
    {
        int u=one[i];
        int v=one[i+1];
        //ans.push_back({3,1,u,v});//用一次操作转换成一条边(u,v)
        int a=0,b=0,c=0;
        for(int j=2;j<=n;j++)//寻找三个新点（另一个为1）
        {
            if(j!=u&&j!=v)
            {
                if(!a) a=j;
                else if(!b) b=j;
                else if(!c) c=j;
            }
            if(c) break;
        }
        //同样例2
        ans.push_back({6,1,u,v,a,b,c});
        ans.push_back({4,1,a,b,c});
        //ans.push_back({3,u,v,1});
        ans.push_back({3,u,v,a});
        ans.push_back({3,u,v,b});
        ans.push_back({3,u,v,c});
        //注释的两行可以相互抵消
        out();
    }
    return 0;
}
```
:::
