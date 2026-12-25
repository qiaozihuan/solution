### [Link](https://www.luogu.com.cn/problem/P9481)

题目大意：给你一颗完全二叉树，每个非根节点到其父亲节点都有一条有向有权边，另外还有 $m$ 条从祖先连向孙子的边。求所有点之间的距离之和。

直接跑最短路显然不现实，需要找一些性质。

对于 $u$ 到 $v$，容易发现，若存在一条路径，则必定经过 $lca(u,v)$。

对于 $u$ 到 $lca$，显然只能往上走，不可能走往下的边。

再考虑从 $lca$ 到 $v$ 到路径，也不难发现最短路不会经过 $lca$ 到根以及 $v$ 所在 $lca$ 子树的所有点。

换句话说，从 $lca$ 到 $v$，不可能到 $lca$ 的祖先和孙子以外的所有点。

那怎么求 $lca$ 到其子树节点到最短路呢？

直接把子树节点和其祖先全部加入，然后跑 Dijkstra 就行了。

对于每个节点都为起点跑一遍最短路，设总节点数为 $n$，那么每个节点被跑最短路的图包括的数为 $\mathcal{O}(\log n)$ 级别的。虽然跑了 $n$ 遍最短路，但是复杂度是对的。

注意要开 long long。

代码如下：

```cpp
#include<bits/stdc++.h>
#define ll long long
#define mod 998244353
using namespace std;
inline int read()
{
    int s=0;char c=getchar();
    for(;!isdigit(c);c=getchar());
    for(;isdigit(c);c=getchar())
        s=s*10+c-'0';
    return s;
}
const int N=(1<<18);
int n,m;
int head[N],tot;
struct edge
{
    int to,dis,nxt;
}e[N*20];
ll len[N];
vector<pair<int,int> >to[N];
inline void add(int u,int v,int w)
{
    e[++tot].to=v;
    e[tot].nxt=head[u];
    e[tot].dis=w;
    head[u]=tot;
}

vector<int>s[N];
ll dis[N],ans;
bool vis[N];
void dfs(int u,int dep)
{
    s[u].push_back(u);
    if(dep==n)return;
    dfs(u*2,dep+1),dfs(u*2+1,dep+1);

    dis[u]=vis[u]=0;
    for(int i=0;i<s[u*2].size();i++)
    {
        int temp=s[u*2][i];
        s[u].push_back(temp);
        dis[temp]=1e18,vis[temp]=0;
    }
    for(int i=0;i<s[u*2+1].size();i++)
    {
        int temp=s[u*2+1][i];
        s[u].push_back(temp);
        dis[temp]=1e18,vis[temp]=0;
    }

    priority_queue<pair<ll,int> >q;
    q.push(make_pair(0,u));
    for(int i=0;i<s[u].size();i++)
    {
        int v=s[u][i];
        for(int j=0;j<to[v].size();j++)
        {
            int fa=to[v][j].first,w=to[v][j].second;
            if(fa>u)continue;
            if(dis[v]>len[u]-len[fa]+w)
            {
                dis[v]=len[u]-len[fa]+w;
                q.push(make_pair(-dis[v],v));
            }
        }
    }

    while(!q.empty())
    {
        int uu=q.top().second;q.pop();
        if(vis[uu])continue;
        vis[uu]=1;
        for(int i=head[uu];i;i=e[i].nxt)
        {
            int v=e[i].to;
            if(dis[v]>dis[uu]+e[i].dis&&v>u)
            {
                dis[v]=dis[uu]+e[i].dis;
                q.push(make_pair(-dis[v],v));
            }
        }
    }

    ll cnt1=0,cnt2=0,sum1=0,sum2=0,sum3=0,sum4=0;
    for(int i=0;i<s[u*2].size();i++)
    {
        int v=s[u*2][i];
        sum3+=len[v]-len[u];
        if(dis[v]==1e18)continue;
        cnt1++,sum1+=dis[v];
    }
    for(int i=0;i<s[u*2+1].size();i++)
    {
        int v=s[u*2+1][i];
        sum4+=len[v]-len[u];
        if(dis[v]==1e18)continue;
        cnt2++,sum2+=dis[v];
    }
    int cnt3=s[u*2].size(),cnt4=s[u*2+1].size();
    sum1%=mod,sum2%=mod,sum3%=mod,sum4%=mod;
    ans=(ans+sum1+sum2+sum3+sum4+ sum1*cnt4%mod + sum2*cnt3%mod + sum3*cnt2%mod + sum4*cnt1%mod)%mod;
}

int main()
{
    //freopen("a.in","r",stdin);
    n=read(),m=read();
    for(int u=2;u<(1<<n);u++)
    {
        int w=read();
        add(u,u/2,w),len[u]=len[u/2]+w;
    }
    for(int i=1;i<=m;i++)
    {
        int u=read(),v=read(),w=read();
        add(u,v,w);
        to[v].push_back(make_pair(u,w));
    }
    dfs(1,1);
    printf("%lld\n",ans);
    return 0;
}
```

题解思路来源于 [Gaode_Sean](https://www.luogu.com.cn/user/486484)，代码也非常相似。不过他写得比较混乱（感觉），就又写了一篇题解。如果感觉被冒犯，可以将本题解撤下。

写于 2024.3.1 十点，联合省选前一天，希望攒攒 RP。

NOIP 只有 244，比队线少了 80+，进队的概率不亚于考段一。

虽然我才高一，但是我已经高一了，对前途的迷茫已经愈来愈多。

或许，也该说再见了。
