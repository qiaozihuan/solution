## 题意

给出一棵以 $1$ 为根的树，其中第 $i$ 层有 $i$ 个点，且对于第 $i(1<i\leq n)$ 行，每个节点的父亲分别为上一行的第 $1,2,3...a_i,a_i,a_i+1...i-2,i-1$ 个点，现在仅给出 $n$ 和 $\{a_n\}$ 和多组询问，在线求树上任意两点的 LCA。

## 思路

注意到，任意一组询问的答案只会是两种情况：

1. 两个给出点之一。
2. 一个有两个儿子的点。

所以自然想到把只有一个儿子的点向下合并，会发现形成了一个链状物，而这样的链状物的个数显然是 $O(n)$ 量级的，因为每有一个二叉点，就会阻断一条链。

然后发现，这些链并不影响原来的祖先后代关系，因为不同链上的点只会在链底交汇，同一个链上的点的 LCA 又是确定的，所以可以对链缩点，这样就转化成一个普通的 LCA 问题了。

如何快速缩点？或者说，如何快速判断一个点在哪一条链上？一个自然的想法是设法记录每个点所在的链。我们考虑从下往上扫，则可以发现一行中（相对于下一行）所在链发生变化的点是 $O(1)$ 的，即 $a_i$ 对应的点的两个儿子消失，替换为一个新的链插入原序列中。这样就可以用可持久化线段树维护链序列了，具体地，要支持如下操作：

1. 单点查询，用于处理询问。
2. 单点删除并拼接前后，用于删除一条链。
3. 单点修改，用于把另一条链修改成一个新的编号。

对于每个叶子节点，维护两个值 $cnt,val$，表示该点是否被删去，以及该点的链编号。

对于非叶子节点，$cnt$ 存储区间内有效点的个数，即 $\sum cnt$。

记得处理题目描述中的 $a_i$ 与行相对位置的转化。

时间复杂度 $O((n+q)\log n)$。

:::info[代码]

```cpp
#include<bits/stdc++.h>
using namespace std;
struct node
{
    int cnt,val;
    int ls,rs;
}t[8000010];
int id,rt[400010];
void del(int &p,int q,int l,int r,int i)
{
    t[p=++id]=t[q];
    if(l==r)
    {
        t[p].cnt=0;
        return;
    }
    int mid=(l+r)>>1;
    if(i<=mid) del(t[p].ls,t[q].ls,l,mid,i);
    else del(t[p].rs,t[q].rs,mid+1,r,i);
    t[p].cnt=t[t[p].ls].cnt+t[t[p].rs].cnt;
}
void insert(int &p,int q,int l,int r,int i,int x)
{
    t[p=++id]=t[q];
    if(l==r)
    {
        t[p].val=x;
        return;
    }
    int mid=(l+r)>>1;
    if(i<=mid) insert(t[p].ls,t[q].ls,l,mid,i,x);
    else insert(t[p].rs,t[q].rs,mid+1,r,i,x);
    t[p].cnt=t[t[p].ls].cnt+t[t[p].rs].cnt;
}
int getk(int p,int l,int r,int k)
{
    if(k>t[p].cnt) return -1;
    if(l==r) return l;
    int mid=(l+r)>>1;
    if(k<=t[t[p].ls].cnt) return getk(t[p].ls,l,mid,k);
    else return getk(t[p].rs,mid+1,r,k-t[t[p].ls].cnt);
}
int query(int p,int l,int r,int i)
{
    if(l==r) return t[p].val;
    int mid=(l+r)>>1;
    if(i<=mid) return query(t[p].ls,l,mid,i);
    else return query(t[p].rs,mid+1,r,i);
}
int nd;
long long rep[400010];
int n,q,z;
void build(int &p,int l,int r)
{
    if(!p) p=++id;
    t[p].cnt=r-l+1;
    if(l==r)
    {
        t[p].val=++nd;
        rep[nd]=(long long)n*(long long)(n-1)/2+l;
        return;
    }
    int mid=(l+r)>>1;
    build(t[p].ls,l,mid);
    build(t[p].rs,mid+1,r);
}
int a[200010];
int fa[400010][20];
pair<int,int>getp(long long x)
{
    int l=1,r=n;
    long long ans;
    while(l<=r)
    {
        long long mid=(l+r)>>1;
        if(mid*(mid-1)/2<x) ans=mid,l=mid+1;
        else r=mid-1;
    }
    return {ans,x-ans*(ans-1)/2};
}
vector<int>g[400010];
int dep[400010];
void dfs(int u)
{
    for(auto it:g[u])
        dep[it]=dep[u]+1,dfs(it);
}
main()
{
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    cin>>n>>q>>z;
    n++;
    for(long long i=1,j=0,x;i<n;j+=i,i++) cin>>x,a[i]=x-j;
    build(rt[n],1,n);
    for(int i=n-1,x,y;i;i--)
        x=getk(rt[i+1],1,n,a[i]),
        y=getk(rt[i+1],1,n,a[i]+1),
        del(rt[i+n],rt[i+1],1,n,y),
        insert(rt[i],rt[i+n],1,n,x,++nd),
        x=query(rt[i+1],1,n,x),
        y=query(rt[i+1],1,n,y),
        fa[x][0]=fa[y][0]=nd,
        g[nd].push_back(x),
        g[nd].push_back(y),
        rep[nd]=(long long)i*(i-1)/2+a[i];
    dep[nd]=1,dfs(nd);
    for(int j=1;j<20;j++)
        for(int i=1;i<=nd;i++) fa[i][j]=fa[fa[i][j-1]][j-1];
    long long lastans=0;
    while(q--)
    {
        long long x,y;
        cin>>x>>y;
        x=(x-1+z*lastans)%((long long)(n+1)*n/2)+1;
        y=(y-1+z*lastans)%((long long)(n+1)*n/2)+1;
        auto l1=getp(x),l2=getp(y);
        int d1=query(rt[l1.first],1,n,getk(rt[l1.first],1,n,l1.second));
        int d2=query(rt[l2.first],1,n,getk(rt[l2.first],1,n,l2.second));
        if(d1==d2)
        {
            cout<<(lastans=(l1. first<l2.first?x:y))<<endl;
            continue;
        }
        if(dep[d1]<dep[d2]) swap(d1,d2),swap(x,y);
        for(int i=19;~i;i--)
            if(dep[fa[d1][i]]>=dep[d2]) d1=fa[d1][i];
        if(d1==d2)
        {
            cout<<(lastans=y)<<endl;
            continue;
        }
        for(int i=19;~i;i--)
            if(fa[d1][i]!=fa[d2][i]) d1=fa[d1][i],d2=fa[d2][i];
        cout<<(lastans=rep[fa[d1][0]])<<endl;
    }
}
```

:::
