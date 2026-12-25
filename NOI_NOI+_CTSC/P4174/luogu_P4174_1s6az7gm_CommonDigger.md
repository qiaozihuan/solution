前置知识：**网络流最小割**。

其实用最大权闭合子图来写属实有点复杂了，而最小割的做法却少之又少。

计算净利润最大值，可以转换成先满足所有用户群的需求，再舍弃一些太费钱的用户群，从而净利润最大。所以要求的就是使利润增加的基础上能舍弃的最多中转站费用。

最小割建模：  
- 将源点连向所有中转站，将所有用户连向汇点。
- 源点与中转站之间的边权表示建立中转站的费用。割掉这条边意味着花掉这个钱来**建立**中转站。
- 用户与汇点之间的边权表示用户群带来的利润。割掉这条边表示不要这个利润，即**舍弃**这个用户群。
- 如果中转站 $i$ 与用户 $j$ 存在使用关系，那么只有两种情况：第一种，建立中转站（对应的是割掉中转站边）并满足该用户群；第二种，不建立中转站（对应的是保留中转站边）并不满足该用户群（割掉用户边）。如果中转站边与用户边都不割，意思就是不建立中转站但满足用户需求，是矛盾的；都割掉意味着建立中转站但舍弃用户，纯浪费钱。注意到两种正常的情况都把这条路径断了，并且每种依赖关系都要断边，于是计算最小割即可。
- 因为只会割中转站边与用户边，所以表示中转站与用户的依赖关系的边权设为 $inf$，确保不会割到关系边。

最小割等于最大流，这里我使用的是 Dinic 算法。

算出来的结果是净利润最大的情况下需要舍弃的用户群总收入，要计算最大利润就用所有用户群的获利之和减去结果即可。

```cpp
/*
Luogu P4174 最大获利
https://www.luogu.com.cn/problem/P4174
*/
#include <iostream>
#include <cstring>
#include <cstdio>
#include <queue>
#define INF 2147483647
#define int long long
using namespace std;
const int PORTAL=5005, USER=500005, N=505005, M=505005+1000005;
int S, T, portal, user, head[N], dep[N], cur[N], idx=1, ans;
int cost[PORTAL], inCome[USER];
int temp1, temp2, temp3;
struct edge
{
    int to, nxt, w;
}e[2*M];
void add_edge(int u, int v, int w)
{
    e[++idx].to=v;
    e[idx].w=w;
    e[idx].nxt=head[u];
    head[u]=idx;
    e[++idx].to=u;
    e[idx].w=0;
    e[idx].nxt=head[v];
    head[v]=idx;
}
int min2(int x, int y)
{
    return x<y ? x : y;
}
bool bfs()
{
    memset(dep, 0, sizeof(dep));
    dep[S]=1;
    queue<int>q;
    q.push(S);
    while (!q.empty())
    {
        int x=q.front();
        q.pop();
        for (int i=head[x]; i; i=e[i].nxt)
        {
            int to=e[i].to;
            if (!dep[to] && e[i].w)
            {
                dep[to] = dep[x]+1;
                q.push(to);
            }
        }
    }
    return dep[T];
}
int dfs(int x, int min_flow)
{
    if (x==T) return min_flow;
    for (int& i=cur[x]; i; i=e[i].nxt)
    {
        int to=e[i].to;
        if (dep[to]==dep[x]+1 && e[i].w)
        {
            int r = dfs(to, min2(min_flow, e[i].w));
            if (r)
            {
                e[i].w -= r;
                e[i^1].w += r;
                return r;
            }
        }
    }
    return 0;
}
void dinic()
{
    while (bfs())
    {
        for (int i=1;i<=T;i++) cur[i]=head[i];
        while (int r=dfs(S, INF)) ans-=r;
    }
}
signed main()
{
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    cin >> portal >> user;
    S=portal+user+1, T=portal+user+2;
    for (int i=1;i<=portal;i++)
    {
        cin >> cost[i];
        add_edge(S, i, cost[i]);
    }
    for (int i=1;i<=user;i++)
    {
        cin >> temp1 >> temp2 >> temp3;
        ans += temp3;
        add_edge(temp1, portal+i, INF);
        add_edge(temp2, portal+i, INF);
        add_edge(portal+i, T, temp3);
    }
    dinic();
    cout << ans;
}
```
