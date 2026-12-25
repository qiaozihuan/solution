由于 $n$ 很小，考虑网络流建图。通过点与点间的流量可以刻画移动石子数量的最大上限，转化为费用流问题。

如果暴力建边会 TLE，考虑优化。注意到本题的瓶颈在于暴力建边的边数过多，故可以考虑为每行和每列建立虚拟“中转点”，在普通点与中转点间连边，可以大幅减少图的总边数。

但优化后的建图模式下所有增广路径的费用只有 $1$ 和 $2$ 两种且总石子数为定值，最小化总费用等价于最大化费用为 $1$ 的匹配数量，因此只保留同行和同列的边，跑网络最大流即可得到答案。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int maxn=1000005,maxm=5000005;
int n,m,s,t;
struct point
{
    int nxt,to,w;
    point(){}
    point(int nxt1,int to1,int w1){nxt=nxt1,to=to1,w=w1;}
}mp[maxm];
int head[maxn],cnt=1;
void adde(int u,int v,int w)
{
    mp[++cnt]=point(head[u],v,w);
    head[u]=cnt;
    mp[++cnt]=point(head[v],u,0);
    head[v]=cnt;
}
int dep[maxn],cur[maxn];
int dfs(int s,int t,int flow)
{
    if(s==t) return flow;
    int used=0;
    for(int &i=cur[s];i;i=mp[i].nxt)
    {
        int v=mp[i].to;
        if(mp[i].w>0 && dep[v]==dep[s]+1)
        {
            int k=dfs(v,t,min(mp[i].w,flow-used));
            if(k)
            {
                mp[i].w-=k;
                mp[i^1].w+=k;
                used+=k;
                if(used==flow) return used;
            }
        }
    }
    return used;
}
int bfs(int s,int t)
{
    memset(dep,0,sizeof(dep));
    queue<int> q;q.push(s);
    dep[s]=1;
    while(!q.empty())
    {
        int u=q.front();q.pop();
        for(int i=head[u];i;i=mp[i].nxt)
        {
            int v=mp[i].to;
            if(!dep[v]&&mp[i].w>0)
            {
                dep[v]=dep[u]+1;
                q.push(v);
                if(v==t) return 1;
            }
        }
    }
    return dep[t];
}
int D(int s,int t)
{
    int ans=0;
    while(bfs(s,t))
    {
        memcpy(cur,head,sizeof(head));
        ans+=dfs(s,t,LONG_MAX);
    }
    return ans;
}
int a[505][505],ex_id[505][505],de_id[505][505];
signed main() {
    ios::sync_with_stdio(0);
    cin.tie(0);cout.tie(0);
    int N;cin>>N;
    int zero_cnt=0,ex_num=0,de_num=0;
    for(int i=1;i<=N;i++)
    {
        for(int j=1;j<=N;j++)
        {
            cin>>a[i][j];
            if(a[i][j]==0)
            {
                de_id[i][j]=de_num++;
                zero_cnt++;
            }
            else if(a[i][j]>1)
            {
                ex_id[i][j]=ex_num++;
            }
        }
    }
    int ex_start=3;
    int row_start=ex_start+ex_num;
    int col_start=row_start+N;
    int de_start=col_start+N;
    s=1;t=2;
    for(int i=1;i<=N;++i)
        for(int j=1;j<=N;++j)
        {
            if(a[i][j]>1)
            {
                adde(s,ex_start+ex_id[i][j],a[i][j]-1);
                adde(ex_start+ex_id[i][j],row_start+i-1,1e9);
                adde(ex_start+ex_id[i][j],col_start+j-1,1e9);
            }
            else if(a[i][j]==0)
            {
                adde(de_start+de_id[i][j],t,1);
                adde(row_start+i-1,de_start+de_id[i][j],1e9);
                adde(col_start+j-1,de_start+de_id[i][j],1e9);
            }
        }
    cout<<2*zero_cnt-D(s,t)<<endl;//答案是2倍的原来没有石子的格子数减去最大流的值
    return 0;
}
```
