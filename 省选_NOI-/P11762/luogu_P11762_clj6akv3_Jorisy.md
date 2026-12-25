晚上跟同学打完球回机房的时候 zhk 已经在开 t4 了，他说 t3 比较有意思，让我们想想。

好题要点赞。

首先可以容易得到一个上限为 $2m$ 的做法：直接暴力 dfs，搜到一个非树边就返回并清除该边。

这个看起来没什么前途，因为我们的瓶颈在于每条边都要来回走，中间浪费了很多。

但是给了我们启示，发现它是一个欧拉回路。

于是就考虑能否将我们走的路径构成欧拉回路。

但是显然，图中的奇度点较多，如何处理？

考虑一个经典 trick，即 [Some Simple Tricks](https://www.luogu.com.cn/article/cqhi72t6) 中的 $\bm{Trick\ 5}$ ，将在图上的决策转化为生成树上。这样我们可以从叶子开始从下往上给树边加重边。由于一条边会对两个节点的度数贡献，所以最后到根节点的时候根的度数一定是偶数。

然后我们跑欧拉回路即可。

由于每条树边最多被加一次重边，所以最坏路径长度为 $2(n-1)+m-(n-1)=m+n-1$，恰好在限制范围内。

```cpp
#include<bits/stdc++.h>
#define N 1003
#define M 2000005
#define ll long long
#define mod 
using namespace std;

struct node{
    int to,nxt,id;
}e[M];
int n,m,k,st,hd[N],deg[N],col[M],vis[M],tot=1;

void add(int u,int v,int id)
{
    e[++tot]={v,hd[u],id};
    hd[u]=tot;
}

void dfs(int x,int lst=0,int id=0)
{
    vis[x]=1;
    for(int i=hd[x];i;i=e[i].nxt)
    {
        int y=e[i].to;
        if(vis[y]||i>m*2+1) continue;
        col[e[i].id]=1;
        dfs(y,x,e[i].id);
    }
    if(deg[x]&1^1) return;
    add(x,lst,id);
    add(lst,x,id);
    deg[x]++;
    deg[lst]++;
}

vector<pair<int,int>>ans;

void hier(int x,int id)
{
    // cerr<<x<<','<<id<<'\n';
    for(int &i=hd[x];i;i=e[i].nxt)
    {
        int y=e[i].to;
        if(vis[i]) continue;
        vis[i]=vis[i^1]=1;
        hier(y,e[i].id);
    }
    ans.push_back({id,col[id]});
}

int main()
{
    //freopen(".in","r",stdin);
    //freopen(".out","w",stdout);
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    cin>>n>>m>>k>>st;
    for(int i=1;i<=m;i++)
    {
        int u,v;
        cin>>u>>v;
        add(u,v,i);
        add(v,u,i);
        deg[u]++;
        deg[v]++;
    }
    dfs(st);
    memset(vis,0,sizeof(vis));
    hier(st,0);
    ans.pop_back();
    reverse(ans.begin(),ans.end());
    cout<<ans.size()<<'\n';
    for(auto i:ans) cout<<i.first<<' '<<i.second<<'\n';
    return 0;
}
```
