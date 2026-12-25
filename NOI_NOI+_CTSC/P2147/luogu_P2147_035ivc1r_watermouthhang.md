题解区似乎不是线段树分治就是 LCT，那我提供一种分块做法。

把 $q$ 个询问每 $B$ 个划为一块。每一块有只有不超过 $2B$ 个有意义的点。对其建虚树（本文使用 $O(n) $ 建法，虽然可以优化到 $O(B\log n)$ 但没必要），考虑所有操作：

- 判连通：DFS 即可，时间复杂度 $O(B)$；
- 加边：塞邻接表里即可（出于某些原因我写了判连通），时间复杂度 $O(1)$（代码是 $O(B)$）；
- 删边：暴力查询邻接表，直接删除，时间复杂度 $O(B)$。

还有一部分要考虑：加边和删边对树本身的影响。这一部分直接拆掉整张树重建，通过基数排序取重、离散化并标记哪些边存在，时间复杂度 $O(n)$。

总时间复杂度 $O(\dfrac{nq}{B}+qB)\le O(q\sqrt{n})$，在 $B=O(\sqrt{n})$ 处取最小值。

参考代码：

```cpp
#include <bits/stdc++.h>
using namespace std;
constexpr int maxn=1e5+10;
constexpr int maxq=3e5+10;
constexpr int B=300;
char buf[1 << 20], *p1, *p2;
#define gc()                                                               \
  (p1 == p2 && (p2 = (p1 = buf) + fread(buf, 1, 1 << 20, stdin), p1 == p2) \
       ? EOF                                                               \
       : *p1++)
int rd()
{
    int x=0;
    char ch;
    do
    {
        ch=getchar();
    }while(ch>'9'||ch<'0');
    while(ch>='0'&&ch<='9')
    {
        x=(x<<3)+(x<<1)+(ch^48);
        ch=getchar();
    }
    return x;
}
int n,m;
struct que
{
    int x,y,md;
}qs[maxq];
bool used[maxq];
vector<int> mp[maxn];
namespace realTree
{
    vector<int> rmp[maxn];
    int vvis[maxn],vis[maxn],dfn[maxn],is_bck[maxn];
    int vcnt=0,dcnt;
    int fa[maxn];
    int sk[maxn],tp;

    struct edge
    {
        int u,v,id;
        bool operator!=(const edge& o) const
        {
            return u!=o.u||v!=o.v;
        }
    };
    vector<edge> trmp;
    vector<edge> rov[2][maxn];
    bool Z[maxq];
    int T[maxq];
    void dfs1(int np,int fp)
    {
        dfn[np]=++dcnt;
        fa[np]=fp;
        is_bck[np]=vvis[np];
        vis[np]=vcnt;
        int bc=0;
        for(int nt:rmp[np])
        {
            if(nt==fp)continue;
            dfs1(nt,np);
            if(is_bck[nt]==vcnt)is_bck[np]=vcnt,++bc;
        }
        if(bc>1)vvis[np]=vcnt;
    }
    void dfs2(int np,int fp)
    {
        if(vvis[np]==vcnt)
        {
            if(tp)
            {
                mp[np].push_back(sk[tp]);
                mp[sk[tp]].push_back(np);
            }
            sk[++tp]=np;
        }
        for(int nt:rmp[np])
        {
            if(nt==fp)continue;
            dfs2(nt,np);
        }
        if(vvis[np]==vcnt)--tp;
    }
    void init_block(int l,int r)
    {
        ++vcnt;
        dcnt=0;
        for(int i=l;i<=r;++i)
        {
            vvis[qs[i].x]=vcnt;
            vvis[qs[i].y]=vcnt;
        }
        for(int i=1;i<=n;++i)
        {
            if(vis[i]!=vcnt)
            {
                dfs1(i,0);
                tp=0;
                dfs2(i,0);
            }
        }
    }
    void finish_block(int l,int r)
    {
        trmp.clear();
        for(int i=1;i<=n;++i)
        {
            rov[0][i].clear();
            rov[1][i].clear();
            for(int t:rmp[i])
            {
                if(i<t)trmp.push_back({i,t,0});
            }
            rmp[i].clear();
            mp[i].clear();
        }
        for(int i=l;i<=r;++i)
        {
            if(used[i])
            {
                if(qs[i].x>qs[i].y)swap(qs[i].x,qs[i].y);
                trmp.push_back({qs[i].x,qs[i].y,i});
            }
        }
        for(edge g:trmp)
        {
            rov[0][g.v].push_back(g);
        }
        trmp.clear();
        trmp.reserve(n+m);
        for(int i=1;i<=n;++i)
        {
            for(edge g:rov[0][i])
            {
                rov[1][g.u].push_back(g);
            }
        }
        for(int i=1;i<=n;++i)
        {
            for(edge g:rov[1][i])
            {
                if(!trmp.size()||*trmp.rbegin()!=g)trmp.push_back(g);
                T[g.id]=(int)trmp.size()-1;
            }
        }
        for(int i=0;i<(int)trmp.size();++i)
        {
            Z[i]=1;
        }
        for(int i=l;i<=r;++i)
        {
            if(used[i])
            {
                if(qs[i].md==1)Z[T[i]]=1;
                else Z[T[i]]=0;
            }
        }
        for(int i=0;i<(int)trmp.size();++i)
        {
            if(Z[i])
            {
                rmp[trmp[i].u].push_back(trmp[i].v);
                rmp[trmp[i].v].push_back(trmp[i].u);
            }
        }
    }
}
using realTree::init_block;
using realTree::finish_block;
void solve(int l,int r);

int ans[maxq];
int dfs_gm0(int np,int p,int fp);
int main()
{
    n=rd(),m=rd();
    for(int i=1;i<=m;++i)
    {
        char t[100];
        scanf("%s",t);
        if(t[0]=='Q')qs[i].md=0;
        else if(t[0]=='C')qs[i].md=1;
        else qs[i].md=2;
        qs[i].x=rd(),qs[i].y=rd();
    }
    for(int i=1;i<=m;i+=B)
    {
        init_block(i,min(m,i+B-1));
        solve(i,min(m,i+B-1));
        finish_block(i,min(m,i+B-1));
    }
    for(int i=1;i<=m;++i)
    {
        if(qs[i].md==0)
        {
            if(ans[i])printf("Yes\n");
            else printf("No\n");
        }
    }
    return 0;
}
void solve(int l,int r)
{
    for(int i=l;i<=r;++i)
    {
        int u=qs[i].x;
        int v=qs[i].y;
        if(qs[i].md==0) ans[i]=dfs_gm0(u,v,0);
        else if(qs[i].md==1)
        {
            if(dfs_gm0(u,v,0)==0)
            {
                mp[u].push_back(v);
                mp[v].push_back(u);
                used[i]=1;
            }
        }
        else if(qs[i].md==2)
        {
            for(auto it=mp[u].begin();it!=mp[u].end();++it)
            {
                if(*it==v)
                {
                    mp[u].erase(it);
                    used[i]=1;
                    break;
                }
            }
            for(auto it=mp[v].begin();it!=mp[v].end();++it)
            {
                if(*it==u)
                {
                    mp[v].erase(it);
                    break;
                }
            }
        }
    }
}
int dfs_gm0(int np,int p,int fp)
{
    if(np==p)return 1;
    for(int pr:mp[np])
    {
        if(pr==fp)continue;
        int y=dfs_gm0(pr,p,np);
        if(y)return 1;
    }
    return 0;
}

```
