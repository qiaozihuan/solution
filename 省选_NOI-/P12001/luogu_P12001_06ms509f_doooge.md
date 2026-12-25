看到 $1\le n\le 5\times 10^4$，直接树上莫队。

我们可以按照欧拉序将树压成一个序列，然后变成了区间莫队。

这样，我们只需要跑一个树上莫队板子就行，在添加一个数时，就可以枚举它的每个质因子，然后统计答案。

但是枚举质因子是 $O(\sqrt{V})$ 的，$V$ 是值域，于是我们就可以跑一遍质数筛，求出每个数拥有的最小或最大质因子，然后就可以暴力除掉一个质因子，剩下的继续求即可。

这样时间复杂度就成了 $O(\log_2V)$ 因为一个数每次最少都要除掉一个 $2$。

总时间复杂度 $O(n\sqrt{n}\log_2V)$，最大的点 $2$ 秒不到。

```cpp
#include <bits/stdc++.h>
using namespace std;
int n,q,a[50005],len,dfn[100005],tot,s[100005],t[100005];
int u,v,pa[50005][25],dep[50005];
int cnt[100005],sum,maxn[100005],use[100005],ans[50005];
bool f[100005];
vector<int>g[50005];
struct node
{
    int l,r,lca,id;
}x[50005];
void dfs(int x,int fa)
{
    s[x]=++tot;//欧拉序
    dfn[tot]=x;
    pa[x][0]=fa;
    for(int i=1;i<=20;i++)pa[x][i]=pa[pa[x][i-1]][i-1];
    for(auto i:g[x])
    {
        if(i==fa)continue;
        dep[i]=dep[x]+1;
        dfs(i,x);
    }
    t[x]=++tot;
    dfn[tot]=x;
}
int lca(int x,int y)
{
    if(dep[x]<dep[y])swap(x,y);
    int tmp=dep[x]-dep[y];
    for(int i=20;i>=0;i--)if((tmp>>i)&1)x=pa[x][i];
    if(x==y)return x;
    for(int i=20;i>=0;i--)
    {
        if(pa[x][i]!=pa[y][i])
        {
            x=pa[x][i];
            y=pa[y][i];
        }
    }
    return pa[x][0];
}
bool cmp(node a,node b)
{
    if(a.l/len!=b.l/len)return a.l<b.l;
    else return a.r>b.r;
}
void add(int x)
{
    int u=a[x];
    while(u>1)
    {
        int p=maxn[u];
        if(!cnt[p])sum++;
        cnt[p]++;
        while(u>1&&u%p==0)u/=p;//暴力除掉每个质因子
    }
}
void del(int x)
{
    int u=a[x];
    while(u>1)
    {
        int p=maxn[u];
        cnt[p]--;
        if(!cnt[p])sum--;
        while(u>1&&u%p==0)u/=p;
    }
}
void calc(int x)
{
    int u=dfn[x];
    if(!use[u])add(u);
    else del(u);
    use[u]=!use[u];
}
int main()
{
    memset(f,true,sizeof(f));
    for(int i=2;i<=1e5;i++)
    {
        if(f[i])
        {
            maxn[i]=i;
            for(int j=2;j*i<=1e5;j++)
            {
                f[i*j]=false;
                maxn[i*j]=i;//求每个数最大的质因子
            }
        }
    }
    cin>>n>>q;
    len=sqrt(2*n);
    for(int i=1;i<=n;i++)cin>>a[i];
    for(int i=1;i<n;i++)
    {
        cin>>u>>v;
        g[u].push_back(v);
        g[v].push_back(u);
    }
    dfs(1,0);
    for(int i=1;i<=q;i++)
    {
        cin>>u>>v;
        if(s[u]>s[v])swap(u,v);
        int LCA=lca(u,v);
        if(LCA==u)x[i]={s[u],s[v],0,i};//树上莫队板子
        else x[i]={t[u],s[v],LCA,i};
    }
    sort(x+1,x+q+1,cmp);
    int l=1,r=0;
    for(int i=1;i<=q;i++)
    {
        while(x[i].l<l)calc(--l);
        while(r<x[i].r)calc(++r);
        while(l<x[i].l)calc(l++);
        while(x[i].r<r)calc(r--);
        if(x[i].lca)add(x[i].lca);
        ans[x[i].id]=sum;
        if(x[i].lca)del(x[i].lca);
    }
    for(int i=1;i<=q;i++)cout<<ans[i]<<"\n";
    return 0;
}
```
