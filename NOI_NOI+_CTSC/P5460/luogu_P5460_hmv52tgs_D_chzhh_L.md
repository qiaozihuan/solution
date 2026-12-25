前情提要：模拟赛硬刚区间修改的可持久化线段树，最后遗憾离场，吃完饭回来，$3$ 分钟调完，看洛谷还能写题解，直接加。

考虑对题目给的所有 $\text{IP}$ 地址，直接建一个字典树，假设没有时间区间的限制，考虑该怎么求出来在 $n$ 次操作中，每一个 $\text{IP}$ 地址改变了多少次规则。可以发现，那些长度越长的规则，其影响的优先级越高，换句话说就是一个前缀假设还在这个字典树当中，那么这个前缀的前缀的改变，并不会影响到这个前缀对 $\text{IP}$ 地址的影响，而直到这个前缀消失了后，其前缀的改变才会对 $\text{IP}$ 地址产生影响。

倘若将这些规则都看作成区间的话，则就有 $[l_i,r_i]$ 表示第 $i$ 个规则在时间区间 $[l_i,r_i]$ 存在于字典树上，去存这些区间我们可以对于字典树上的每一个节点都开一个桶，将区间放到该规则所对应的最后一个节点就行了。

由于长度越长的规则，影响的优先级越高，所以我们考虑先枚举深度低的区间，然后再用深度深的区间覆盖深度低的区间。这个时候，我们会发现题目当中求的实际上相当于说是一段区间里面的极长连续段个数减 $1$。这个过程实际上就是从根节点到叶子节点依次操作，我们可以在 $\text{dfs}$ 过程当中直接用可持久化线段树维护这个树上前缀。

以上过程的时间复杂度是 $O(|s|_{max} \times n + n \log n)$，挺快的。

丑陋代码（经过 deepseek 润色）：

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=2e5+10,M=3.2e6+10;
int n,m,tot,trie[M][2],ans[N],vis[M];char s[33];
int now,cnt,root[N<<1];
struct opt{
    int x;char a[33];
}o[N];
struct ele{
    int num,l,r,nxt;
}e[N<<1];
int he[M],etot;
struct qq{
    int l,r,nxt;
}O[N<<1];
int ho[M],otot;
struct tree{
    int lc,rc,sum;
    signed char lcol,rcol,cov;
}tr[N<<6];
void insert(char str[],int num,int l,int r)
{
    int node=0;
    for(int i=1;i<=32;i++)
    {
        int net=str[i]-'0';
        if(!trie[node][net]) trie[node][net]=++tot;
        node=trie[node][net];
    }
    e[++etot]=(ele){num,l,r,he[node]},he[node]=etot;
}
void solve(int x)
{
    int len=strlen(o[x].a+1),node=0;
    for(int i=1;i<=len;i++)
    {
        int net=o[x].a[i]-'0';
        node=trie[node][net];
        if(!node) break;
    }
    if(!node) return;
    if(!vis[node]) vis[node]=x;
    else O[++otot]=(qq){vis[node],x-1,ho[node]},ho[node]=otot,vis[node]=0;
}
    //要注意添加的区间是什么
void pushdown(int k)
{
    if(tr[k].cov==-1) return;
    if(!tr[k].lc) tr[k].lc=++cnt;
    if(!tr[k].rc) tr[k].rc=++cnt;
    int k1=tr[k].lc,k2=tr[k].rc,cov=tr[k].cov;
    tr[k1].sum=1,tr[k1].lcol=tr[k1].rcol=tr[k1].cov=cov;
    tr[k2].sum=1,tr[k2].lcol=tr[k2].rcol=tr[k2].cov=cov;
    tr[k].cov=-1;
}
tree add(tree x,tree y,int lc,int rc)
{
    tree z=(tree){lc,rc,0,-1,-1,-1};
    z.sum=(x.sum+y.sum-(x.rcol==y.lcol));
    z.lcol=x.lcol,z.rcol=y.rcol;
    return z;
}
void change(int k1,int k2,int l,int r,int x,int y,int v)
{
    if(x<=l&&r<=y)
    {
        tr[k1].sum=1,tr[k1].lcol=tr[k1].rcol=tr[k1].cov=v;
        return;
    }
    int mid=(l+r)>>1,lc=tr[k2].lc,rc=tr[k2].rc;
    pushdown(k1);
    if(x<=mid)
    {
        if(!tr[k1].lc)
        {
            tr[k1].lc=++cnt;
            tr[cnt].sum=tr[lc].sum,tr[cnt].lcol=tr[lc].lcol,tr[cnt].rcol=tr[lc].rcol,tr[cnt].cov=tr[lc].cov;
        }
        change(tr[k1].lc,lc,l,mid,x,y,v);
    }
    if(y>mid)
    {
        if(!tr[k1].rc)
        {
            tr[k1].rc=++cnt;
            tr[cnt].sum=tr[rc].sum,tr[cnt].lcol=tr[rc].lcol,tr[cnt].rcol=tr[rc].rcol,tr[cnt].cov=tr[rc].cov;
        }
        change(tr[k1].rc,rc,mid+1,r,x,y,v);
    }
    if(!tr[k1].lc) tr[k1].lc=lc;
    if(!tr[k1].rc) tr[k1].rc=rc;
    lc=tr[k1].lc,rc=tr[k1].rc;
    tr[k1]=add(tr[lc],tr[rc],lc,rc);
}
tree query(int k,int l,int r,int x,int y)
{
    if(x>y) return (tree){0,0,1,-1,-1,-1};
    if(x<=l&&r<=y) return tr[k];
    int mid=(l+r)>>1;
    tree tmp=(tree){0,0,0,-1,-1,-1};
    pushdown(k);
    int k1=tr[k].lc,k2=tr[k].rc;
    if(y<=mid) tmp=query(k1,l,mid,x,y);
    else if(x<=mid) tmp=add(query(k1,l,mid,x,y),query(k2,mid+1,r,x,y),0,0);
    else tmp=query(k2,mid+1,r,x,y);
    return tmp;
}
void dfs(int x,int dep,int num)
{
    for(int ee=ho[x];ee;ee=O[ee].nxt)
    {
        int l=O[ee].l,r=O[ee].r;
        now++,root[now]=++cnt;
        tr[cnt].sum=tr[root[num]].sum,tr[cnt].lcol=tr[root[num]].lcol,tr[cnt].rcol=tr[root[num]].rcol,tr[cnt].cov=tr[root[num]].cov;
        change(root[now],root[num],0,n,l,r,dep),num=now;
    }
    if(dep==32)
      for(int ee=he[x];ee;ee=e[ee].nxt)
        ans[e[ee].num]=query(root[num],0,n,e[ee].l,e[ee].r).sum-1;
    if(trie[x][0]) dfs(trie[x][0],dep+1,num);
    if(trie[x][1]) dfs(trie[x][1],dep+1,num);
}
int main()
{
    scanf("%d%d",&n,&m);
    for(int i=1;i<=n;i++)
    {
        scanf("%s%s",s+1,o[i].a+1);
        if(s[1]=='A') o[i].x=1;
        if(s[1]=='D') o[i].x=-1;
    }
    for(int i=1;i<=m;i++)
    {
        int l,r;
        scanf("%s%d%d",s+1,&l,&r);
        //要注意询问的区间什么
        insert(s,i,l,r);
    }
    for(int i=1;i<=n;i++) solve(i);
    for(int i=1;i<=tot;i++) if(vis[i]) O[++otot]=(qq){vis[i],n,ho[i]},ho[i]=otot;
    tr[0]=(tree){0,0,0,-1,-1,-1};
    root[0]=++cnt,change(root[0],0,0,n,0,n,0);
    dfs(0,0,0);
    for(int i=1;i<=m;i++) printf("%d\n",ans[i]);
    return 0;
}
```
