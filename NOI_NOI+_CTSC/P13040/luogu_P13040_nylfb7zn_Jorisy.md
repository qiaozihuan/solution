首先一个必要条件是，忽略正方形这个要求，我们有一个符合个数要求的方案。

对于行列上的这类东西，一个经典 trick 是对每行每列各开一个点建图跑网络流。

假设行上的点 $i$ 连向了列上的点 $j$，边权为 $1$，如果被流了，则表示选择将 $(i,j)$ 的格子画上正斜杠。

那么将源点连向每个行上的点，边权为 $S_i$，将每个列上的点连向汇点，边权为 $D_i$。

如果存在合法方案，那么该图的最大流就恰好是 $\sum S_i=\sum D_i$。

那么假设现在已经填了一种方案，其中可能存在正方形。

考虑一个正方形，其左右两侧是 $\begin{aligned}\tt/\\[-6px]\tt\backslash\end{aligned}$ 和 $\begin{aligned}\tt\backslash\\[-6px]\tt/\end{aligned}$。也就是说，如果图内存在四个点是这种情形，那么就有可能存在正方形。我们将其变为 $\begin{aligned}\tt\backslash\\[-6px]\tt/\end{aligned}$ 和 $\begin{aligned}\tt/\\[-6px]\tt\backslash\end{aligned}$ 就好了。

数据范围很小，每次暴力找即可。

单个测试数据时间复杂度 $O(\text{MaxFlow}+R^2C^2)$。

```cpp
#include<bits/stdc++.h>
#define N 405
#define M 1005
#define ll long long
#define mod 
using namespace std;

struct edge{
    int fr,to,nxt,w;
}e[M];
int hd[N],tot=1;
void add(int u,int v,int w){e[++tot]={u,v,hd[u],w};hd[u]=tot;}
struct flows{
    int n,m,st,ed,hd[N],cur[N],dep[N];
    edge e[M];

    auto edges()
    {
        vector<edge>vec;
        for(int i=2;i<=m;i+=2) vec.push_back({e[i]});
        return vec;
    }

    void init(int p,int q,int x,int *a,int y,edge *b)
    {
        st=p,ed=q,n=x,m=y;
        for(int i=1;i<=x;i++) hd[i]=a[i];
        for(int i=1;i<=y;i++) e[i]=b[i];
    }

    bool bfs()
    {
        memset(dep,0,sizeof(dep));
        queue<int>q;
        dep[st]=1;
        q.push(st);
        while(!q.empty())
        {
            int x=q.front();
            q.pop();
            for(int i=hd[x];i;i=e[i].nxt)
            {
                auto [fr,y,nxt,w]=e[i];
                if(dep[y]||!w) continue;
                dep[y]=dep[x]+1;
                q.push(y);
                if(y==ed) return 1;
            }
        }
        return 0;
    }

    int dinic(int x,int flow)
    {
        if(x==ed||!flow) return flow;
        int rst=flow;
        for(int &i=cur[x];i;i=e[i].nxt)
        {
            auto [fr,y,nxt,w]=e[i];
            if(w&&dep[x]+1==dep[y])
            {
                int k=dinic(y,min(rst,w));
                if(!k) dep[y]=0;
                e[i].w-=k;
                e[i^1].w+=k;
                rst-=k;
            }
            if(!rst) break;
        }
        return flow-rst;
    }

    int flow()
    {
        int res=0,flow;
        while(bfs())
        {
            for(int i=1;i<=n;i++) cur[i]=hd[i];
            while(flow=dinic(st,1e9)) res+=flow;
        }
        return res;
    }
}flow;
int n,m,a[N],b[N];
char ans[N][N];

void sol()
{
    static int cas=0;
    cout<<"Case #"<<++cas<<": ";
    cin>>n>>m;
    tot=1;
    memset(hd,0,sizeof(hd));
    for(int i=1;i<=n;i++)
    {
        for(int j=1;j<=m;j++)
        {
            add(i,j+n,1);
            add(j+n,i,0);
        }
    }
    int st=n+m+1,ed=n+m+2,sa=0,sb=0;
    for(int i=1;i<=n;i++)
    {
        cin>>a[i];
        sa+=a[i];
        add(st,i,a[i]);
        add(i,st,0);
    }
    for(int i=1;i<=m;i++)
    {
        cin>>b[i];
        sb+=b[i];
        add(i+n,ed,b[i]);
        add(ed,i+n,0);
    }
    flow.init(st,ed,n+m+2,hd,tot,e);
    int flw=flow.flow();
    // cerr<<"Flow = "<<flw<<'\n';
    if(flw!=sa||flw!=sb)
    {
        cout<<"IMPOSSIBLE\n";
        return;
    }
    auto e=flow.edges();
    for(int i=1;i<=n;i++)
    {
        for(int j=1;j<=m;j++)
        {
            ans[i][j]="/\\"[e[(i-1)*m+j-1].w>0];
        }
    }
    while(1)
    {
        for(int i=1;i<n;i++)
        {
            for(int j=1;j<=m;j++)
            {
                int k=i+1;
                for(int l=j+1;l<=m;l++)
                {
                    if(ans[i][j]=='/'&&ans[i][l]=='\\'&&ans[k][j]=='\\'&&ans[k][l]=='/')
                    {
                        ans[i][j]='\\';
                        ans[i][l]='/';
                        ans[k][j]='/';
                        ans[k][l]='\\';
                        goto lab;
                    }
                }
            }
        }
        break;
        lab:;
    }
    cout<<"POSSIBLE\n";
    for(int i=1;i<=n;i++)
    {
        for(int j=1;j<=m;j++)
        {
            cout<<ans[i][j];
        }
        cout<<'\n';
    }
}

int main()
{
    //freopen(".in","r",stdin);
    //freopen(".out","w",stdout);
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    int t;
    cin>>t;
    while(t--) sol();
    return 0;
}
```
