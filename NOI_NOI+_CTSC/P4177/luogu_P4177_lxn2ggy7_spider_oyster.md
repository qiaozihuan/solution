最小割。

定义 $(u,v,w)$ 表示连有向边 $u \rightarrow v$，边权为 $w$。

对于每个工作 $i$，连边 $(S,i,x_i)$，连边 $(i,a_{i,j},b_{i,j})$。

对于每个机器 $j$，连边 $(j,T,y_i)$。

如果割掉 $(S,i)$，代表放弃这个工作。

如果割掉 $(j,T)$，代表购买这个机器，否则不割，显然要割掉所有与 $S$ 连通的 $(i,a_{i,j})$。

可以发现是个二分图，复杂度 $O(n^2\sqrt n)$，随便跑。

```cpp
#include<bits/stdc++.h>
using namespace std;

const int N=2405,M=1e6+5;
int n,m,S,T,ans;
int tot=1,pre[N],lv[N],cur[N];
struct edge{int to,nxt,w;} e[M*4];
void add(int u,int v,int w)
{
    e[++tot]={v,pre[u],w},pre[u]=tot;
    e[++tot]={u,pre[v],0},pre[v]=tot;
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

int dfs(int u=S,int flow=1e10)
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
    S=0,T=n+m+1;
    for(int i=1;i<=n;i++)
    {
        int x,t,a,b;cin>>x>>t;
        add(S,i,x),ans+=x;
        while(t--) cin>>a>>b,add(i,a+n,b);
    }
    for(int i=1,x;i<=m;i++) cin>>x,add(i+n,T,x);
    while(bfs()) ans-=dfs();
    cout<<ans<<'\n';
}
```
