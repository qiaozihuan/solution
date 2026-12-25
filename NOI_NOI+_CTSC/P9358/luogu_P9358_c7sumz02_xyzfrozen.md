Fhq 做法

本题的关键在于每个点只会有一个桥。

## idea

我们首先有一个显然的想法，就是连一个桥相当于修改一些国家为 $a$ 的点的最终目的地。我们进一步思考，我们可以将这个修改一些数 $\to$ 修改一个数的后继，即交换 $(a,b),(a+1,b)$ 的后继**边**，这里看看扶苏的图会更加清晰。

但是每个国家建 $m+1$ 个点显然是不切实际的，继续考察这个后继边的影响，实际上是对于**一段连续区间** $[l,b]$ 进行修改，在 $l-1$ 处某个国家连了一条边到 $(a,l)$ 来。我们发现这样的区间段至多只有 $O(n+q)$ 种，于是想到维护这个段的信息，想到 [P3960 [NOIP2017 提高组] 列队](https://www.luogu.com.cn/problem/P3960)，考虑用裂点 `Fhq` 实现。

## 操作

首先我们每个国家建一个段 $[1,m+1]$。

1. 连桥

我们找到 $(a,b)$ 所在的 $[l,r]$ 区间，满足 $l \leq b \leq r$，然后找到这个段所属的平衡树，分裂出 $[b+1,m+1]$，然后同理操作 $(a+1,b)$，交换这两个后继。

如何实现找区间？

想到 [P3285 [SCOI2014] 方伯伯的OJ](https://www.luogu.com.cn/problem/P3285) 我们用 `map` 实现，对每个国家维护每个段的左端点，查询时类似 `ODT` 的找即可。

写的时候一定要注意修改的是后继边，所以是不含 $b$ 本身的！

2. 跑路（误）

对于每棵树我们在进行操作 1 的时候维护一下它的段头颜色（国家），然后找的时候直接访问这可树的根，向右儿子跳即可，最右节点的颜色即为答案。


```cpp
#include<bits/stdc++.h>
#define pt putchar(' ')
#define nl puts("")
#define pi pair<int,int>
#define fi first
#define se second
#define pb push_back
#define go(it) for(auto &it:as[x])
using namespace std;

const int N=8e5+10;
int n,m,q,idx,a,b,u,v;
int rt[N],col[N];
mt19937 Rnd(time(0)^99994919);
struct node{
    int ls,rs;
    int heap;
    int ql,qr,c,s,fa;
    node(){}
    node(int ls,int rs,int heap,int ql,int qr,int c,int s,int fa):
        ls(ls),rs(rs),heap(heap),ql(ql),qr(qr),c(c),s(s),fa(fa){}
}tr[N];
map<int,int> id[N];

int fr(){
    int x=0,flag=1;
    char ch=getchar();
    while(ch<'0' || ch>'9'){
        if(ch=='-') flag=-1;
        ch=getchar();
    }
    while(ch>='0' && ch<='9'){
        x=x*10+(ch-'0');
        ch=getchar();
    }
    return x*flag;
}
void fw(int x){
    if(x<0) putchar('-'),x=-x;
    if(x>9) fw(x/10);
    putchar(x%10+'0');
}
int max(int a,int b){return a>b?a:b;}
int min(int a,int b){return a<b?a:b;}

#define Ls(p) tr[tr[p].ls]
#define Rs(p) tr[tr[p].rs]
#define Fa(p) tr[p].fa
#define L(p) tr[p].ql
#define R(p) tr[p].qr

int add(int ql,int qr,int col)
{
    idx++,tr[idx]=node(0,0,Rnd(),ql,qr,col,1,idx);
    return id[col][ql]=idx;
}
void chf(int now)
{
    tr[now].s=Ls(now).s+Rs(now).s+R(now)-L(now)+1;
    Ls(now).fa=Rs(now).fa=Fa(now)=now;
}

int merge(int l,int r)
{
    if(!l || !r) return l|r;
    if(tr[l].heap>tr[r].heap) return tr[l].rs=merge(tr[l].rs,r),chf(l),l;
    else return tr[r].ls=merge(l,tr[r].ls),chf(r),r;
}

void split_node(int now,int sz)
{
    if(sz>=R(now)-L(now)+1) return;
    int r=R(now);
    R(now)=L(now)+sz-1;
    tr[now].rs=merge(add(L(now)+sz,r,tr[now].c),tr[now].rs);
    chf(now);
}

void split(int now,int size,int &l,int &r)
{
    if(!now) return void(l=r=0);
    if(size<=Ls(now).s) r=now,split(tr[now].ls,size,l,tr[now].ls);
    else
    {
        split_node(now,size-Ls(now).s);
        l=now,split(tr[now].rs,size-Ls(now).s-(R(now)-L(now)+1),tr[now].rs,r);
    }
    chf(now);
}

int l,mid,r;
void make_tr(int x,int y,int &t,int &T,int &pos)
{
    auto res=id[x].lower_bound(y);
    if(res==id[x].end() || res->first>y) res--;
    int now=res->second;
    while(Fa(now)!=now) now=Fa(now);
    pos=col[now];
    split(now,y,l,r);
    T=l,t=r;
}

void modify(int x,int y)
{
    int t1,t2,Tx,Ty,bx,by;
    make_tr(x,y,t1,Tx,bx),make_tr(x+1,y,t2,Ty,by);
    col[rt[bx]=merge(Tx,t2)]=bx;
    col[rt[by]=merge(Ty,t1)]=by;
}

int query(int nat)
{
    int now=col[nat];
    while(Fa(now)!=now) now=Fa(now);
    while(tr[now].rs) now=tr[now].rs;
    return tr[now].c;
}

int main()
{
    n=fr(),m=fr(),q=fr();
    for(int i=1;i<=n;i++) col[rt[i]=add(1,m+1,i)]=i;
    while(q--)
    {
        if(fr()&1) a=fr(),b=fr(),modify(a,b);
        else fw(query(fr())),nl;
    }
    return 0;
}
```
