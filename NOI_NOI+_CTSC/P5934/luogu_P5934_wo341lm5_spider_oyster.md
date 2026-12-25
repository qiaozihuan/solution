最小割板题。

以最小生成树为例。

考虑一个 kruskal 的过程，先按边权排序，对于当前边 $(u,v,L)$，会用到这条边当且仅当 $u,v$ 不在一个连通块。

那么加入所有 $w<L$ 的边，以 $u$ 为源点，$v$ 为汇点，求最小割即可。

对于最大生成树同理。

两次求最小割加入的边集显然不重，把两次求的答案相加即可。

```cpp
#include<bits/stdc++.h>
using namespace std;

const int N=20005;
int n,m,ans,L,S,T,tot=1,pre[N],lv[N],cur[N];
struct node{int u,v,w;} a[N*10];
struct edge{int to,nxt,w;} e[N*20];

void add(int u,int v)
{
    e[++tot]={v,pre[u],1},pre[u]=tot;
    e[++tot]={u,pre[v],1},pre[v]=tot;
}

int bfs()
{
    memset(lv,0,sizeof(lv));
    memcpy(cur,pre,sizeof(cur));
    queue<int> q;lv[S]=1;q.push(S);
    while(!q.empty())
    {
        int u=q.front();q.pop();
        for(int i=pre[u];i;i=e[i].nxt)
        {
            int v=e[i].to,w=e[i].w;
            if(!lv[v]&&w) lv[v]=lv[u]+1,q.push(v);
        }
    }
    return lv[T];
}

int dfs(int u=S,int flow=1e9)
{
    if(u==T) return flow;
    int lev=flow;
    for(int i=cur[u];i&&lev;i=e[i].nxt)
    {
        cur[u]=i;
        int v=e[i].to,w=e[i].w;
        if(lv[v]==lv[u]+1&&w)
        {
            int out=dfs(v,min(lev,w));
            e[i].w-=out,lev-=out,e[i^1].w+=out;
        }
    }
    return flow-lev;
}

int main()
{
    ios::sync_with_stdio(false);
    cin.tie(0),cout.tie(0);
    cin>>n>>m;
    for(int i=1;i<=m;i++) cin>>a[i].u>>a[i].v>>a[i].w;
    cin>>S>>T>>L;
    for(int i=1;i<=m;i++) if(a[i].w<L) add(a[i].u,a[i].v);
    while(bfs()) ans+=dfs();
    tot=1;
    memset(pre,0,sizeof(pre));
    for(int i=1;i<=m;i++) if(a[i].w>L) add(a[i].u,a[i].v);
    while(bfs()) ans+=dfs();
    cout<<ans<<'\n';
}
```
