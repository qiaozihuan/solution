考虑倒序操作，这样在一次操作中确定的数到后面就不会再改变了。

我们把一组操作 $(l,r,x,y)$ 设为 $l,r$ 之间权值为 $(x,y)$ 的一条边。

对于权值为 $(2,2)$ 的边，肯定能选则选。对于权值为 $(1,2)$ 或 $(2,1)$ 的边，我们给它定向，方向为权值为 1 的一端连向权值为 2 的一端。对于权值为 $(1,1)$ 的边，肯定最后再选，可以先把它们删掉。

我们给当前已经确定点权为 2 的点打上标记。如果一条 $(1,2)$ 的边 1 那一端打上了标记，这条边连了肯定最优，同时给 2 那一端的点打上标记。依次类推，可以用类似 dfs 的方式把所有权值能够为 2 的点都打上标记。

接下来把这些点删掉。剩下的边肯定只有 $(1,2)$ 组成的有向边。我们可以以 **让一个点权值为 1 的代价** 使得从它出去能够到达的点权值都变成 2。将这张图缩点，我们肯定选择所有入度为 0 的点最优。

至于剩下的边，想怎么连怎么连。根据操作序列可以推出最终的答案。时间复杂度 $O(n+m)$。

```cpp
#include<bits/stdc++.h>
#define For(i,a,b) for(int i=(a);i<=(b);++i)
#define Rof(i,a,b) for(int i=(a);i>=(b);--i)
using namespace std;
const int Maxn=5e5;

inline int read()
{
    int x=0,f=1;
    char ch=getchar();
    while(ch<'0' || ch>'9')
    {
        if(ch=='-') f=-1;
        ch=getchar();
    }
    while(ch>='0' && ch<='9')
    {
        x=x*10+ch-'0';
        ch=getchar();
    }
    return x*f;
}

int T,n,m,vis[Maxn+5],col[Maxn+5],deg[Maxn+5],tmp,cur,all;
int dfn[Maxn+5],low[Maxn+5],st[Maxn+5],a[Maxn+5],chk[Maxn+5],top;
struct Link{int l,x,r,y;} h[Maxn+5];
vector<pair<int,int>> v[Maxn+5];
vector<int> ans;

inline void dfs0(int x)
{
    for(auto [y,id]:v[x]) if(!vis[y])
        vis[y]=1,ans.push_back(id),dfs0(y);
}
inline void Tarjan(int x)
{
    dfn[x]=low[x]=++cur,chk[x]=1,st[++top]=x;
    for(auto [y,id]:v[x])
    {
        if(!dfn[y]) Tarjan(y),low[x]=min(low[x],low[y]);
        else if(chk[y]) low[x]=min(low[x],dfn[y]);
    }
    if(dfn[x]==low[x]) {++tmp; while(1) {int y=st[top--];
        chk[y]=0,col[y]=tmp; if(x==y) break;}}
}
inline void Clear()
{
    vector<int>().swap(ans);
    For(i,1,n) vector<pair<int,int>>().swap(v[i]);
    For(i,1,n) dfn[i]=low[i]=a[i]=vis[i]=col[i]=deg[i]=0;
    For(i,1,m) chk[i]=0;
    tmp=cur=all=top=0;
}
inline void Solve()
{
    n=read(),m=read();
    For(i,1,m) h[i].l=read(),h[i].x=read(),h[i].r=read(),h[i].y=read();
    For(i,1,m)
    {
        int l=h[i].l,r=h[i].r,x=h[i].x,y=h[i].y;
        if(x==1 && y==2) v[l].emplace_back(r,i);
        if(x==2 && y==1) v[r].emplace_back(l,i);
    }
    For(i,1,m) if(h[i].x==2 && h[i].y==2)
    {
        ans.push_back(i); int x=h[i].l,y=h[i].r;
        if(!vis[x]) vis[x]=1,dfs0(x);
        if(!vis[y]) vis[y]=1,dfs0(y);
    }
    For(i,1,n) vector<pair<int,int>>().swap(v[i]);
    For(i,1,m)
    {
        int l=h[i].l,r=h[i].r,x=h[i].x,y=h[i].y;
        if(vis[l] || vis[r]) continue;
        if(x==1 && y==2) v[l].emplace_back(r,i);
        if(x==2 && y==1) v[r].emplace_back(l,i);
    }
    For(i,1,n) if(!vis[i] && !dfn[i]) Tarjan(i);
    For(i,1,n) for(auto [j,id]:v[i]) if(col[i]!=col[j]) deg[col[j]]++;
    For(i,1,n) if(!vis[i] && deg[col[i]]==0) vis[i]=1,dfs0(i);
    For(i,1,n) chk[i]=0;
    for(auto i:ans) chk[i]=1;
    For(i,1,m) if(!chk[i]) ans.push_back(i);
    reverse(ans.begin(),ans.end());
    for(auto id:ans)
    {
        int x=h[id].x,y=h[id].y,l=h[id].l,r=h[id].r;
        a[l]=x,a[r]=y;
    }
    For(i,1,n) all+=a[i]; printf("%d\n",all);
    for(auto i:ans) printf("%d ",i); printf("\n");
    Clear();
}

int main()
{
    T=read();
    while(T--) Solve();
    return 0;
}
```
