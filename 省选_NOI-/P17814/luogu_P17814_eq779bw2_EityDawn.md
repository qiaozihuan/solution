## **Description:**

以 $1$ 为根的树，边权为 $1$，节点 $i$ 点权为 $V_i$，给定一个正整数 $k$。一个有序顶点对 $(x,y)$被称为合法的，当且仅当它满足以下条件：

- $x\neq y$；
- 第 $x$ 个顶点不是第 $y$ 个顶点的祖先；
- 第 $y$ 个顶点不是第 $x$ 个顶点的祖先；
- 两点距离不超过 $k$；
- 取这两个顶点的最近公共祖先的权值，记作 $V_z$。则 $V_x+V_y=2V_z$。

求所有的合法点对。

## **Solution:**

现令一棵以 $u$ 为节点的树，它有 $v_1$ 和 $v_2$ 两棵子树，假设现在我们知道 $v_1$ 中的节点信息，对于子树 $v_2$ 中的任意节点 $x$，与 $v_1$ 中的任意节点 $y$，都有 $\text{LCA}(x,y)=u$。设 $dep_i$ 表示 $i$ 号节点的深度，枚举 $v_2$ 中的点 $x$，那么我们只需要求 $v_1$ 中点权为 $2V_u-V_x$，深度为 $k+2\times dep_u-dep_x$ 的结点个数。

那么一个暴力做法就是统计完这一棵子树后，插入这棵子树所有信息，枚举下一棵子树每个节点继续计算答案。配合权值线段树快速查询，复杂度是 $O(n^2\log n)$ 的级别。

目前问题变成了子树信息统计类问题。

考虑树上启发式合并 DSU。

首先明确几条性质

*   节点为轻儿子时，子树大小不大于父节点子树大小的一半
*   根节点到轻儿子的轻边数列 $\le \log n$

先处理所有轻儿子，递归后信息清空，再处理所有重儿子，递归后信息保留。

每次统计时我们已经包含了重儿子的信息，此时枚举当前节点的轻子树，暴力枚举完轻子树内所有节点，计算贡献后将记录当前轻子树的信息。统计信息时采用权值线段树，点权大小为根序数，将节点深度作为权值插入，便可以 $O(\log n)$ 的查询节点数和更新信息。

最后添加当前节点的信息，我们便得到了当前节点为根的子树的所有信息。

如果当前节点是轻儿子，那么清空该子树信息，后续继续枚举贡献。

每次递归到上一层时，我们包含了所有重儿子信息，只需枚举轻儿子进行计算。根据性质可知，每个节点最多被暴力处理 $O(\log n)$ 次。

复杂度是 $O(n\log^2n)$。

## **Code:**

```
#include<bits/stdc++.h>
#define all(x) x.begin(),x.end()
#define mset(x,y) memset((x),(y),sizeof((x)))
#define mcpy(x,y) memcpy((x),(y),sizeof((y)))
#define FileIn(x) freopen(""#x".in","r",stdin)
#define FileOut(x) freopen(""#x".out","w",stdout)
#define debug(x) cerr<<""#x" = "<<(x)<<'\n'
#define Assert(x) if(!(x)) cerr<<"Failed: "#x" at line "<<__LINE__,exit(1)
using namespace std;
typedef long long ll;
typedef unsigned long long ull;
typedef __int128 Int;
bool StM;
const int N=1e5+10;
int val[N],n,k,dep[N];
int siz[N],son[N],rt[N];
vector<int>G[N];
struct Tree{
    int lc,rc;
    ll sum;
    Tree(){lc=rc=sum=0;}
}t[N<<4];int To=0;
#define lc(x) t[x].lc
#define rc(x) t[x].rc
#define sum(x) t[x].sum
ll Ans=0;
void Add(int x,int op,int l,int r,int &rt)
{
    if(!rt) rt=++To;
    sum(rt)+=op;
    if(l==r) return;
    int mid=(l+r)>>1;
    if(x<=mid) Add(x,op,l,mid,lc(rt));
    else Add(x,op,mid+1,r,rc(rt));
}
ll query(int p,int q,int l,int r,int rt)
{
    if(p<0||q>n) return 0;
    if(!rt) return 0;
    if(p<=l&&q>=r) 
        return sum(rt);
    int mid=(l+r)>>1;
    ll ans=0;
    if(p<=mid) ans+=query(p,q,l,mid,lc(rt));
    if(q>mid) ans+=query(p,q,mid+1,r,rc(rt));
    return ans;
}
void Init(int now)
{
    siz[now]=1;
    for(int to:G[now])
    {
        dep[to]=dep[now]+1;
        Init(to);
        siz[now]+=siz[to];
        if(siz[to]>siz[son[now]]) son[now]=to; 
    }
    return;
}
void Lson(int now,int Fa)
{
    int Tag=2*val[Fa]-val[now];
    int dis=min(n,k+2*dep[Fa]-dep[now]);
    if(dis>0&&Tag>=0&&Tag<=n) Ans+=2*query(1,dis,1,n,rt[Tag]);
    for(int to:G[now]) Lson(to,Fa);
    return;
}
void Update(int now,int op)
{
    Add(dep[now],op,1,n,rt[val[now]]);
    for(int to:G[now])
        Update(to,op);
    return;
}
void Calc(int now,int op)
{
    for(int to:G[now])
    {
        if(son[now]==to) continue;
        Calc(to,0);//轻
    }
    if(son[now]) Calc(son[now],1);//重
    for(int to:G[now])
    {
        if(son[now]==to) continue;
        Lson(to,now);//其他子树已加入，now就是LCA
        Update(to,1);
    }
    Add(dep[now],1,1,n,rt[val[now]]);
    if(!op) Update(now,-1);
}
void Main()
{
    cin>>n>>k;
    for(int i=1;i<=n;i++)
        cin>>val[i];
    for(int y=2,x;y<=n;y++)
    {
        cin>>x;
        G[x].push_back(y);
    }
    dep[1]=1;Init(1);
    Calc(1,1);
    cout<<Ans<<'\n';
}
bool EdM;
int main()
{
    cerr<<fabs(&StM-&EdM)/1024.0/1024.0<<" MB\n";
    ios::sync_with_stdio(false);
    cin.tie(0);cout.tie(0);
    int StT=clock();
    int T=1;
    while(T--) Main();
    int EdT=clock();
    cerr<<1e3*(EdT-StT)/CLOCKS_PER_SEC<<" ms\n";
    return 0;
}
```
