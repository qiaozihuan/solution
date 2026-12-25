几周前被扔到了模拟赛 T2，然后被爆了 /ll。

下面记 $\text{dfn}_i$ 表示节点 $i$ 的先序遍历序，$\text{mdn}_i$ 表示节点 $i$ 的中序遍历序，$\text{imdn}_i$ 表示中序遍历序为 $i$ 的节点编号。

对于 BST 内节点 $\text{imdn}_i$ 的权值 $a_{\text{imdn}_i}$，其有最严格的区间限制 $[a_{\text{imdn}_i-1},a_{\text{imdn}_i+1}]$。

就是说如果 $a_{\text{imdn}_{i-1}}>a_{\text{imdn}_i}$，那么 $t=\text{LCA}(\text{imdn}_{i-1},\text{imdn}_{i})$ 及其祖先为根的子树当然都不合法（另一种情况同理），这里 $t$ 给予的贡献就是其深度。

考虑用 set 维护这些不合法的 $t$ 到链的节点并，以 $\text{dfn}_t$ 为关键字。

当要新加入 $t$ 时，在 set 里二分出最大的 $l$，最小的 $r$，满足 $\text{dfn}_l<\text{dfn}_t<\text{dfn}_r$，利用 $l,t,r$ 两两的 LCA 计算贡献即可。删除 $t$ 是同理的。

时间复杂度 $O(n\log^2n+m\log^2n)$。
```cpp
#include<bits/stdc++.h>
#define N 200005
using namespace std;

struct node{
    int lc,rc,x;
}tr[N];
struct info{
    int x;
};
set<info>st;
int n,m,dep[N],fa[N][25],tot,dfn[N],totm,mdn[N],imdn[N],ans,c[N];

bool operator<(info x,info y)
{
    return dfn[x.x]<dfn[y.x];
}

void dfs(int x,int lst=0)
{
    fa[x][0]=lst;
    dep[x]=dep[lst]+1;
    dfn[x]=++tot;
    if(tr[x].lc) dfs(tr[x].lc,x);
    mdn[x]=++totm;
    imdn[totm]=x;
    if(tr[x].rc) dfs(tr[x].rc,x);
}

int lca(int u,int v)
{
    if(dep[u]<dep[v]) swap(u,v);
    for(int i=20;~i;i--)
    {
        if(dep[fa[u][i]]>=dep[v]) u=fa[u][i];
    }
    if(u==v) return u;
    for(int i=20;~i;i--)
    {
        if(fa[u][i]!=fa[v][i])
        {
            u=fa[u][i];
            v=fa[v][i];
        }
    }
    return fa[u][0];
}

void upd(int x,int d)
{
    if(d==-1) c[x]--;
    if(c[x])
    {
        if(d==1) c[x]++;
        return;
    }
    if(d==1) c[x]++;
    ans+=dep[x]*d;
    if(d==-1) st.erase({x});
    auto p=st.lower_bound({x});
    int r=p==st.end()?0:(*p).x,l=p==st.begin()?0:(*--p).x;
    if(l) ans-=dep[lca(l,x)]*d;
    if(r) ans-=dep[lca(r,x)]*d;
    if(l&&r) ans+=dep[lca(l,r)]*d;
    if(d==1) st.insert({x});
}

int main()
{
	//freopen(".in","r",stdin);
	//freopen(".out","w",stdout);
    scanf("%d%d",&n,&m);
    for(int i=1;i<=n;i++) scanf("%d%d",&tr[i].lc,&tr[i].rc);
    dfs(1);
    for(int j=1;j<=20;j++)
    {
        for(int i=1;i<=n;i++)
        {
            fa[i][j]=fa[fa[i][j-1]][j-1];
        }
    }
    for(int i=1;i<=n;i++) scanf("%d",&tr[mdn[i]].x);
    for(int i=1;i<n;i++)
    {
        if(tr[i].x>tr[i+1].x) upd(lca(imdn[i],imdn[i+1]),1);
    }
    while(m--)
    {
        int x,y;
        scanf("%d%d",&x,&y);
        x=mdn[x];
        if(x>1&&tr[x-1].x>tr[x].x) upd(lca(imdn[x-1],imdn[x]),-1);
        if(x<n&&tr[x].x>tr[x+1].x) upd(lca(imdn[x],imdn[x+1]),-1);
        tr[x].x=y;
        if(x>1&&tr[x-1].x>tr[x].x) upd(lca(imdn[x-1],imdn[x]),1);
        if(x<n&&tr[x].x>tr[x+1].x) upd(lca(imdn[x],imdn[x+1]),1);
        printf("%d\n",n-ans);
    }
	return 0;
}
```
