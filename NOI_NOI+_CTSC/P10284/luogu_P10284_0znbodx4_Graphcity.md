我们按照这种方式考虑问题。对于一个询问，我们在时刻 $l$ 放一个棋子在位置 $x$，然后让它不断进行操作，在时刻 $r$ 后将其取出。使用并查集来合并重合的棋子。取出时棋子的位置即为答案。

首先我们可以通过二分的方式快速找到 $x$ 在什么时候落在了 $(-a_i,a_i]$ 这段区间。考虑用平衡树快速模拟这段区间内棋子的变化情况。对于这段区间中的每一个位置，在平衡树上用一个结点维护这个位置上棋子对应的并查集。

假设当前平衡树模拟的区间为 $[L,R]$。模拟的过程分为两步。第一步，把正数和其它数字拆开，变成 $(L,0]$ 和 $(0,R]$。进行变换后，两个区间分别被平移到了 $(L+a_{i+1},a_{i+1}]$ 和 $(-a_{i+1},R-a_{i+1}]$。不难发现两个区间有重合。我们暴力将重合的位置对应的并查集合并。注意到一次重合必然会删掉一个结点，所以总的合并次数是 $O(n)$ 的。

第二步，就是把这两个区间去重后拼起来。这些都是平衡树的基本操作。总时间复杂度 $O(n\log n)$。

```cpp
#include<bits/stdc++.h>
#define ll long long
#define For(i,a,b) for(int i=(a);i<=(b);++i)
#define Rof(i,a,b) for(int i=(a);i>=(b);--i)
using namespace std;
const int Maxn=1e6;

int n,m,rt,a[Maxn+5],fa[Maxn+5],chk[Maxn+5];
int ans[Maxn+5],R[Maxn+5]; ll sum[Maxn+5];
struct Node{int l,r,val,siz,fa;} t[Maxn+5];
mt19937 rnd(time(0));
#define ls(x) t[x].l
#define rs(x) t[x].r

vector<pair<int,int>> v[Maxn+5];
inline int Find(int x) {return fa[x]==x?x:fa[x]=Find(fa[x]);}
inline void push_up(int p)
{
    if(ls(p)) t[ls(p)].fa=p; if(rs(p)) t[rs(p)].fa=p;
    t[p].siz=t[ls(p)].siz+t[rs(p)].siz+1; t[p].fa=0;
}
inline void Split(int p,int k,int &a,int &b)
{
    if(!p) {a=b=0; return;} int w=t[ls(p)].siz+1;
    if(w<=k) a=p,Split(rs(p),k-w,rs(p),b);
    else b=p,Split(ls(p),k,a,ls(p));
    push_up(p);
}
inline int Merge(int x,int y)
{
    if(!x || !y) return x+y;
    if(t[x].val<=t[y].val) {rs(x)=Merge(rs(x),y),push_up(x); return x;}
    else {ls(y)=Merge(x,ls(y)),push_up(y); return y;}
}
inline void Shrink(int &l,int r,int &k)
{
    if(k<=-a[l])
    {
        int p=upper_bound(sum+l,sum+r+1,sum[l-1]-k)-sum;
        if(p>r) k+=(sum[r]-sum[l-1]),l=r+1;
        else k+=(sum[p-1]-sum[l-1]),l=p;
    }
    if(k>a[l])
    {
        int p=lower_bound(sum+l,sum+r+1,sum[l-1]+k)-sum;
        if(p>r) k-=(sum[r]-sum[l-1]),l=r+1;
        else k-=(sum[p-1]-sum[l-1]),l=p;
    }
}
inline void DSU(int x,int y) {x=Find(x),y=Find(y); if(x==y) return; fa[y]=x;}
inline int Get(int p,int x)
{
    while(1)
    {
        if(t[ls(p)].siz>=x) p=ls(p);
        else if(x==t[ls(p)].siz+1) return p;
        else x-=(t[ls(p)].siz+1),p=rs(p);
    }
}
inline int Rank(int x)
{
    int p=t[ls(x)].siz;
    for(int f=t[x].fa;f;x=f,f=t[f].fa)
        if(x==rs(f)) p+=t[ls(f)].siz+1;
    return p+1;
}
inline int Cut(int &k,int l,int r)
{
    int a,b,c; Split(k,r,a,c),Split(a,l-1,a,b);
    k=Merge(a,c); return b;
}

int main()
{
    cin>>n; For(i,1,n) cin>>a[i],sum[i]=sum[i-1]+a[i];
    For(i,1,a[1]*2) {t[i].siz=1,t[i].val=rnd(),rt=Merge(rt,i);}
    cin>>m; For(i,1,a[1]*2+m) fa[i]=i;
    For(i,1,m)
    {
        int l,r,k; cin>>l>>r>>k; R[i]=r,Shrink(l,r,k);
        if(l>r) ans[i]=k,chk[i]=1;
        else
        {
            k=(k<=0?k+a[l]:k-a[l]);
            v[l].emplace_back(k,a[1]*2+i),v[r].emplace_back(0,-i);
        }
    }
    int L=-a[1],R=a[1];
    For(i,1,n)
    {
        for(auto [k,id]:v[i]) if(id>=0) {int p=Get(rt,k-L); DSU(p,id);}
        for(auto [k,id]:v[i]) if(id<0)
        {
            id=-id; if(chk[id]) continue; chk[id]=1;
            ans[id]=Rank(Find(a[1]*2+id))+L;
        }
        if(i==n) break;
        int p=Cut(rt,1,-L),q=rt;
        int l1=L+a[i+1],r1=a[i+1];
        int l2=-a[i+1],r2=R-a[i+1];
        int lx=max(l1,l2),rx=min(r1,r2);
        if(lx<rx)
        {
            int len=min(r1,r2)-max(l1,l2);
            int x=Cut(p,lx-l1+1,rx-l1),y=Cut(q,lx-l2+1,rx-l2);
            For(i,1,len) {int p1=Get(x,i),p2=Get(y,i); DSU(p1,p2);}
            if(l1<=l2) p=Merge(p,x); else p=Merge(x,p);
        }
        if(l1<=l2) rt=Merge(p,q); else rt=Merge(q,p);
        L=min(l1,l2),R=max(r1,r2);
    }
    For(i,1,m) printf("%d\n",ans[i]);
    return 0;
}
```
