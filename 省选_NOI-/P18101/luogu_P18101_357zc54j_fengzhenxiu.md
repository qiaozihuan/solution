::::info[一些性质]

1. $\forall (i,j),\ 1 \le i < j \le m$，操作 $i$ 对颜色 $j$ 的存在没有影响；
2. $\forall i,\ 1 \le i \le m$，颜色 $i$ 若仍存在，则必然有一个极长的连续段中的所有格子的都是 $i$。

::::

::::info[思路]

由性质 $1$ 可以想到：可以离线处理，维护每次完成一个操作后仍然存在的颜色，编号为 $i$ 的询问在操作 $r_i$ 完成后，即可求解，答案即 $l_i$ 和 $r_i$ 之间仍存在的颜色数。

由性质 $2$ 可以想到：可以维护颜色区间的左右端点和每个点的对应颜色，每次操作暴力更新。

维护 $l_i$ 和 $r_i$ 之间仍存在的颜色数可以用树状数组；维护每个点的对应颜色可以用线段树，端点暴力更新即可，具体可见代码。

::::

::::success[Code]

```
#include <iostream>
#include <vector>
using namespace std;
const int M=5e5+5;
int n,m,q;
struct Operator {
  bool t;
  int x;
  int l,r;
} o[M];
struct Query {
  int l,r,ans;
} que[M];
vector<int> vec[M];
struct SegmentTree {
#define ls ST[u].lc
#define rs ST[u].rc
#define mid (l+r>>1)
  struct Node {
    int lc,rc;
    int col;
  } ST[M*160];
  int root,sz;
  void push_up(int u) {
    if(ST[ls].col==ST[rs].col) ST[u].col=ST[ls].col;
    else ST[u].col=-1;
  }
  void push_down(int u) {
    if(ST[u].col!=-1) {
      if(!ls) ls=++sz;
      if(!rs) rs=++sz;
      ST[ls].col=ST[u].col;
      ST[rs].col=ST[u].col;
    }
  }
  int update(int u,int l,int r,int L,int R,int x) {
    if(!u) u=++sz;
    if(L<=l and r<=R) return ST[u].col=x,u;
    push_down(u);
    if(L<=mid) ls=update(ls,l,mid,L,R,x);
    if(mid<R) rs=update(rs,mid+1,r,L,R,x);
    return push_up(u),u;
  }
  int query(int u,int l,int r,int p) {
    if(!u) return 0;
    if(ST[u].col!=-1) return ST[u].col;
    push_down(u);
    if(p<=mid) return query(ls,l,mid,p);
    else return query(rs,mid+1,r,p);
  }
#undef ls
#undef rs
#undef mid
} sgt;
struct BiTree {
  int a[M];
  void add(int i,int x) {if(i==0) return ;for(;i<=m;i+=i&-i) a[i]+=x;}
  int ask(int i) {int res=0;for(;i;i-=i&-i) res+=a[i];return res;}
} BiT;
void solve() {
  cin>>n>>m>>q;
  for(int i=1;i<=m;i++) cin>>o[i].t>>o[i].x;
  for(int i=1;i<=q;i++) cin>>que[i].l>>que[i].r,vec[que[i].r].push_back(i);
  o[0].l=1,o[0].r=n;
  sgt.root=sgt.update(sgt.root,1,n,1,n,0);
  for(int i=1,cur,p;i<=m;i++) {
    cur=sgt.query(sgt.root,1,n,o[i].x);
    if(o[i].t==0) {
      p=o[cur].l-1;
      if(o[cur].r>o[i].x) o[cur].l=o[i].x+1;
      else o[cur].l=o[cur].r=0,BiT.add(cur,-1);
      while(p>=1) {
        cur=sgt.query(sgt.root,1,n,p);
        p=o[cur].l-1;
        o[cur].l=o[cur].r=0;
        BiT.add(cur,-1);
      }
      sgt.root=sgt.update(sgt.root,1,n,1,o[i].x,i);
      o[i].l=1; o[i].r=o[i].x;
    }
    if(o[i].t==1) {
      p=o[cur].r+1;
      if(o[cur].l<o[i].x) o[cur].r=o[i].x-1;
      else o[cur].l=o[cur].r=0,BiT.add(cur,-1);
      while(p<=n) {
        cur=sgt.query(sgt.root,1,n,p);
        p=o[cur].r+1;
        o[cur].l=o[cur].r=0;
        BiT.add(cur,-1);
      }
      sgt.root=sgt.update(sgt.root,1,n,o[i].x,n,i);
      o[i].l=o[i].x; o[i].r=n;
    }
    BiT.add(i,1);
    for(int qid:vec[i]) que[qid].ans=BiT.ask(i)-BiT.ask(que[qid].l-1);
  }
  for(int i=1;i<=q;i++) cout<<que[i].ans<<'\n';
}
int main() {
  ios::sync_with_stdio(0);
  cin.tie(0); cout.tie(0);
  int t=1;
  while(t--) solve();
  return 0;
}
```

::::
