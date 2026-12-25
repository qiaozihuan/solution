Borůvka、线段树。

## 题意

给 $n$ 条线段 $[l_i, r_i]$，第 $i$ 条线段有一组权值 $a_i, b_i$。

有一个含 $n$ 点的无向图 $G$。若编号为 $i$ 和 $j$ 的线段相交，则有边权为 $a_i+a_j+|b_i-b_j|$ 的边 $i\leftrightarrow j$。

求 $G$ 最小生成树边权之和。

## 思路

参考 Borůvka 的思想，每次找连通块之间的最小边然后进行合并。在边权都是有规律的完全图中优先想到 Borůvka，因为边数是 $O(n^2)$ 个的，只要我们能快速找出连通块的最小边，那效率就能大大提高。

首先拆绝对值

- 当 $b_i>b_j$ 时，边权为 $(a_i+b_i)+(a_j-b_j)$；
- 当 $b_i<b_j$ 时，边权为 $(a_i-b_i)+(a_j+b_j)$。

容易发现 $a_i\pm b_i$ 是定值，我们真正关心的是 $\min(a_j\pm b_j)$。先来考虑没有颜色的限制。把 $b$ 排序，保证了 $b_i>b_j$，每个线段就是在线段树上查询 $[l_i,r_i]$ 的 $\min$，然后再在 $[l_i,r_i]$ 上赋 $a_i-b_i$ 的 $\min$。至于 $b_i<b_j$ 反过来做一遍就好了。

下面考虑颜色的限制。这个 trick 还是挺经典的，考虑维护最小值 $\min$ 和次小值 $\min'$，并且维护它们两个的颜色一定不同。如此，如果和 $\min$ 异色就直接用，反之则用 $\min'$，一定是异色。

总体思路就是每次都做一遍线段树找连通块的最小边，然后并查集合并它们，如此往复。外层循环为 $O(\log n)$，内层线段树操作为 $O(n\log n)$，故总时间复杂度为 $O(n\log^2 n)$。

::::success[代码]

```cpp line-numbers
#include<iostream>
#include<algorithm>
using namespace std;
const int N=2e5+10,INF=0x3f3f3f3f;
int T,n,tot,p[N*2],color[N],siz[N];
struct node
{
  int x,y,cx,cy;
};
struct edge
{
  long long val;
  int color;
} e[N];
struct segment
{
  int l,r,a,b;
  bool operator<(const segment&x)const
  {
    return b<x.b;
  }
} s[N];
struct segmenttree
{
#define ls u*2
#define rs u*2+1
  node tree[N*4],lazy[N*4];
  node merge(node a,node b)
  {
    if(a.x>b.x)swap(a,b);
    if(a.y>b.x&&a.cx!=b.cx)
    {
      a.y=b.x;
      a.cy=b.cx;
    }
    else if(a.y>b.y&&a.cx!=b.cy)
    {
      a.y=b.y;
      a.cy=b.cy;
    }
    return a;
  }
  void build(int u,int l,int r)
  {
    tree[u]=lazy[u]= {INF,INF,0,0};
    if(l==r)return;
    int mid=l+(r-l)/2;
    build(ls,l,mid);
    build(rs,mid+1,r);
    return;
  }
  void pushup(int u)
  {
    tree[u]=merge(tree[ls],tree[rs]);
    return;
  }
  void pushdown(int u)
  {
    if(lazy[u].cx)
    {
      tree[ls]=merge(tree[ls],lazy[u]);
      lazy[ls]=merge(lazy[ls],lazy[u]);
      tree[rs]=merge(tree[rs],lazy[u]);
      lazy[rs]=merge(lazy[rs],lazy[u]);
      lazy[u]= {INF,INF,0,0};
    }
    return;
  }
  void update(int u,int l,int r,int ql,int qr,int x,int c)
  {
    if(ql<=l&&r<=qr)
    {
      node cur= {x,INF,c,0};
      tree[u]=merge(tree[u],cur);
      lazy[u]=merge(lazy[u],cur);
      return;
    }
    pushdown(u);
    int mid=l+(r-l)/2;
    if(ql<=mid)update(ls,l,mid,ql,qr,x,c);
    if(qr>mid)update(rs,mid+1,r,ql,qr,x,c);
    pushup(u);
    return;
  }
  node query(int u,int l,int r,int ql,int qr)
  {
    if(ql<=l&&r<=qr)return tree[u];
    pushdown(u);
    int mid=l+(r-l)/2;
    node res= {INF,INF,0,0};
    if(ql<=mid)res=merge(res,query(ls,l,mid,ql,qr));
    if(mid<qr)res=merge(res,query(rs,mid+1,r,ql,qr));
    return res;
  }
#undef ls
#undef rs
} t;
int find(int x)
{
  if(color[x]==x)return x;
  return color[x]=find(color[x]);
}
void unionn(int x,int y)
{
  int fx=find(x),fy=find(y);
  if(fx==fy)return;
  if(siz[fx]<siz[fy])swap(fx,fy);
  siz[fx]+=siz[fy];
  color[fy]=color[fx];
  return;
}
signed main()
{
  ios::sync_with_stdio(false);
  cin.tie(nullptr);
  cin>>T;
  while(T--)
  {
    tot=0;
    cin>>n;
    for(int i=1; i<=n; ++i)
    {
      cin>>s[i].l>>s[i].r>>s[i].a>>s[i].b;
      p[++tot]=s[i].l;
      p[++tot]=s[i].r;
      color[i]=i;
      siz[i]=1;
    }
    sort(p+1,p+tot+1);
    tot=unique(p+1,p+tot+1)-p-1;
    for(int i=1; i<=n; ++i)
    {
      s[i].l=lower_bound(p+1,p+tot+1,s[i].l)-p;
      s[i].r=lower_bound(p+1,p+tot+1,s[i].r)-p;
    }
    sort(s+1,s+n+1);
    int blocks=n;
    long long ans=0;
    while(blocks>1)
    {
      int old=blocks;
      for(int i=1; i<=n; ++i)e[i]= {INF,0};
      t.build(1,1,tot);
      for(int i=1; i<=n; ++i)
      {
        int root=find(i);
        node res=t.query(1,1,tot,s[i].l,s[i].r);
        int val=INF,to=0;
        if(res.cx!=root&&res.cx)
        {
          val=res.x;
          to=res.cx;
        }
        else if(res.cy!=root&&res.cy)
        {
          val=res.y;
          to=res.cy;
        }
        if(to)
        {
          long long w=s[i].a+s[i].b+val;
          if(w<e[root].val)e[root]= {w,to};
          if(w<e[to].val)e[to]= {w,root};
        }
        t.update(1,1,tot,s[i].l,s[i].r,s[i].a-s[i].b,root);
      }
      t.build(1,1,tot);
      for(int i=n; i; --i)
      {
        int root=find(i);
        node res=t.query(1,1,tot,s[i].l,s[i].r);
        int val=INF,to=0;
        if(res.cx!=root&&res.cx)
        {
          val=res.x;
          to=res.cx;
        }
        else if(res.cy!=root&&res.cy)
        {
          val=res.y;
          to=res.cy;
        }
        if(to)
        {
          int w=s[i].a-s[i].b+val;
          if(w<e[root].val)e[root]= {w,to};
          if(w<e[to].val)e[to]= {w,root};
        }
        t.update(1,1,tot,s[i].l,s[i].r,s[i].a+s[i].b,root);
      }
      for(int i=1; i<=n; ++i)if(find(i)==i&&e[i].color)
        {
          int fu=i,fv=find(e[i].color);
          if(fu!=fv)
          {
            ans+=e[i].val;
            unionn(fu,fv);
            --blocks;
          }
        }
      if(blocks==old)
      {
        ans=-1;
        break;
      }
    }
    cout<<ans<<'\n';
  }
  return 0;
}
```

::::
