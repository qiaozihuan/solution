[题目传送门](https://www.luogu.com.cn/problem/P8694)
### 思路
这个题意太复杂了，它本质上上就是求最小路径覆盖数。

现在我们想它的路径怎么弄。

若点 $u_{i,j}$ 且 $mp[i][j]=1$，则连边 $s \to u \to t$。

如果一个点 $u$ 能到另一个点 $v$ 的话，那我们就连一条边 $u\to v$。

然后对于连出来的图，我们求最小路径覆盖数即可。

### 代码
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1e3+5,M=4e6+5;
int head[N],val[M],to[M],nxt[M],cnt=1;
void add(int u,int v,int c)
{
    to[++cnt]=v;
    nxt[cnt]=head[u];
    head[u]=cnt;
    val[cnt]=c;

    to[++cnt]=u;
    nxt[cnt]=head[v];
    head[v]=cnt;
    val[cnt]=0;
}
char mp[25][25];
int id[25][25];
int n,m,s,t,u,v,ff,flag,num;
priority_queue<pair<int,int> >pq;
int high[N],ex[N],gap[N];
void push(int u,int i)
{
    v=to[i];
    ff=min(val[i],ex[u]);
    if(ff)
    {
        val[i]-=ff;
        val[i^1]+=ff;
        ex[u]-=ff;
        ex[v]+=ff;
        if(ex[v])
        {
            if(v!=t && v!=s)
            {
                pq.push({high[v],v});
            }
        }
    }
}
void refresh(int u)
{
    ff=2*t+1;
    for(int i=head[u];i;i=nxt[i])
    {
        if(val[i])
        {
            ff=min(ff,high[to[i]]);
        }
    }
    high[u]=ff+1;
}
int max_flow()
{
    memset(high,-1,sizeof(high));
    queue<int>q;
    q.push(t);
    high[t]=0;
    while(!q.empty())
    {
        u=q.front();
        q.pop();
        for(int i=head[u];i;i=nxt[i])
        {
            if(val[i^1] && high[to[i]]==-1)
            {
                high[to[i]]=high[u]+1;
                q.push(to[i]);
            }
        }
    }
    high[s]=t+1;
    for(int i=1;i<=t;i++)
    {
        if(high[i]>=0)
        {
            gap[high[i]]++;
        }
    }
    for(int i=head[s];i;i=nxt[i])
    {
        if(val[i])
        {
            v=to[i];
            ex[s]-=val[i];
            ex[v]+=val[i];
            val[i^1]+=val[i];
            val[i]=0;
            if(ex[v])
            {
                pq.push({high[v],v});
            }
        }
    }
    while(!pq.empty())
    {
        u=pq.top().second;
        pq.pop();
        if(ex[u]<=0)
        {
            continue;
        }
        for(int i=head[u];i;i=nxt[i])
        {
            if(val[i] && high[to[i]]+1==high[u])
            {
                push(u,i);
                if(ex[u]==0)
                {
                    break;
                }
            }
        }
        if(ex[u]<=0)
        {
            continue;
        }     
        if(--gap[high[u]]==0)
        {
            for(int i=0;i<=t;i++)
            {
                if(high[i]>high[u] && high[i]<t+2)
                {
                    high[i]=t+2;
                }
            }
        }
        refresh(u);
        gap[high[u]]++;
        for(int i=head[u];i;i=nxt[i])
        {
            if(val[i] && high[to[i]]+1==high[u])
            {
                push(u,i);
                if(ex[u]==0)
                {
                    break;
                }
            }
        }
        if(ex[u])
        {
            pq.push({high[u],u});
        }
    }
    return ex[t];
}
int dx[] = {0, 1},nx;
int dy[] = {1, 0},ny;
bool vis[25][25];
bool can_reach(int sx, int sy, int tx, int ty) {
    if (mp[sx][sy] != '1' || mp[tx][ty] != '1') 
    {
        return 0;
    }
    memset(vis, 0, sizeof(vis));
    queue<pair<int,int>> q;
    q.push({sx, sy});
    vis[sx][sy] = 1;
    while(!q.empty())
    {
        auto [x, y] = q.front(); 
        q.pop();
        if (x == tx && y == ty)
        {
            return 1;
        }
        for (int k = 0; k < 2; k++) 
        {
            nx = x + dx[k];
            ny = y + dy[k];
            if (nx >= 1 && nx <= n && ny >= 1 && ny <= m) 
            {
                if (!vis[nx][ny] && mp[nx][ny] == '1')
                {
                    vis[nx][ny] = 1;
                    q.push({nx, ny});
                }
            }
        }
    }
    return 0;
}
int main()
{
    ios::sync_with_stdio(0);
    cin>>n>>m;
    s=0;
    for(int i=1;i<=n;i++)
    {
        for(int j=1;j<=m;j++)
        {
            cin>>mp[i][j];
            if(mp[i][j]=='1')
            {
                id[i][j]=++num;
            }
        }
    }
    t=num*2+1;
    if(num==0)
    {
        cout<<0;
        return 0;
    }
    for(int i=1;i<=n;i++)
    {
        for(int j=1;j<=m;j++)
        {
            if(mp[i][j]=='1')
            {
                add(s,id[i][j],1);
                add(id[i][j]+num,t,1);
                for (int x = 1; x <= n; x++)
                {
                    for (int y = 1; y <= m; y++) 
                    {
                        if (id[x][y] == 0) 
                        {
                            continue;
                        }
                        if (i == x && j == y) 
                        {
                            continue;
                        }
                        if(i>x || j>y)
                        {
                            continue;
                        }
                        int v = id[x][y];
                        if (can_reach(i, j, x, y))
                        {
                            add(id[i][j], v + num, 1);
                        }
                    }
                }
            }
        }
    }
    cout<<num-max_flow();
    return 0;
}
```
