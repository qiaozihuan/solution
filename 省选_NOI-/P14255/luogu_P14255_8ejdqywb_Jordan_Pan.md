## 0

询问看成只有 $x$ 了，我们要选一趟最短的火车从 $x$ 到 $x$。

chy：T3 的思维难度严格小于 T2。

## 1

询问相当于是求一个最短的覆盖 $[x,y]$ 的区间，这个区间不是任何被修改过不合法的区间的子区间。

记这个区间为 $[l,r]$，发现如果 $l$ 递增 $r$ 也递增，类似于一个双指针的过程。可以想到对每个 $l$ 找到最近的可以到达的 $r$。

记 $f_i$ 为从 $i$ 出发最小能到的点，那么 $f_i$ 是单调递增的。

我们可以找到 $f_i\ge r$ 的最小 $i$，记它为 $p$。

那么在 $i<p$ 的位置全部都可以直接走到 $y$（由 $f_i$ 的定义），其中 $a_{p-1}$ 是最大的，这一部分的答案就是 $a_y-a_{p-1}$。

在 $i\ge p$ 的位置（并且需要保证 $x$ 在区间里，即 $i\le x$），不能直接走到 $y$，最优选择是以最近的 $f_i$ 为右端点坐 $[i,f_i]$ 这辆车，这一部分的答案就是在区间 $[p,x]$ 里最小的 $a_{f_i}-a_i$。

可能还有一种情况是 $p>x$，此时从 $x$ 直接就能走到 $y$ 了，答案为 $a_y-a_{x-1}$。

使用线段树维护它。

修改操作就相当于对区间 $[l,r]$ 里的 $f_i$ 对 $r+1$ 取 $\max$。因为 $f_i$ 有单调性，我用了一个类似陈亮舟线段树的东西，记录节点左端点和右端点的 $f$ 值，如果全部需要修改就打 tag，全部不用修改就返回，否则递归下去。

赛时因为写法很奇怪还以为这个是两个 $\log$ 的，实际上满足需要递归的区间只有 $\log$ 个。

如果禁用了$[1,n]$ 就无解。

时间复杂度 $O(n\log n)$，最慢的点 448ms。怎么劣完了啊。

## 2

:::info[代码]
```cpp
#include<bits/stdc++.h>
constexpr int rSiz=1<<21;
char rBuf[rSiz],*p1=rBuf,*p2=rBuf;
#define gc() (p1==p2&&(p2=(p1=rBuf)+fread(rBuf,1,rSiz,stdin),p1==p2)?EOF:*p1++)
template<class T>void rd(T&x){
    char ch=gc();
    for(;ch<'0'||ch>'9';ch=gc());
    for(x=0;ch>='0'&&ch<='9';ch=gc())
        x=(x<<1)+(x<<3)+(ch^48);
}
constexpr int _=1e5+5,inf=1e9;
int n,q,a[_];
#define mid ((l+r)>>1)
struct node{int fl,fr,tag,val;}t[_<<2];
void Pup(int x){
    t[x].fl=t[x<<1].fl;
    t[x].fr=t[x<<1|1].fr;
    t[x].val=std::min(t[x<<1].val,t[x<<1|1].val);
}
void Add(int x,int l,int r,int v){
    t[x].fl=t[x].fr=t[x].tag=v;
    t[x].val=a[v]-a[r];
}
void Upd(int x,int l,int r,int v){
    if(t[x].fl>v)return;
    if(t[x].fr<=v)return Add(x,l,r,v),void();
    Upd(x<<1,l,mid,v);Upd(x<<1|1,mid+1,r,v);
    Pup(x);
}
void Pdn(int x,int l,int r){
    if(t[x].tag){
        Add(x<<1,l,mid,t[x].tag);
        Add(x<<1|1,mid+1,r,t[x].tag);
        t[x].tag=0;
    }
}
void Bld(int x,int l,int r){
    t[x]={l,r,0,0};if(l==r)return;
    Bld(x<<1,l,mid);Bld(x<<1|1,mid+1,r);
}
int AskL(int x,int l,int r,int v){
    if(l==r)return l;
    Pdn(x,l,r);
    if(t[x<<1].fr>=v)return AskL(x<<1,l,mid,v);
    else return AskL(x<<1|1,mid+1,r,v);
}
int AskR(int x,int l,int r,int v){
    if(l==r)return l;
    Pdn(x,l,r);
    if(t[x<<1|1].fl<=v)return AskR(x<<1|1,mid+1,r,v);
    else return AskR(x<<1,l,mid,v);
}
void Chg(int x,int l,int r,int L,int R,int v){
    if(L<=l&&r<=R)return Upd(x,l,r,v),void();
    Pdn(x,l,r);
    if(L<=mid)Chg(x<<1,l,mid,L,R,v);
    if(R>mid)Chg(x<<1|1,mid+1,r,L,R,v);
    Pup(x);
}
int Qry(int x,int l,int r,int L,int R){
    // printf("%d %d %d %d %d %d %d %d\n",x,l,r,L,R,t[x].fl,t[x].fr,t[x].val);
    if(L<=l&&r<=R)return t[x].val;
    Pdn(x,l,r);int val=inf;
    if(L<=mid)val=Qry(x<<1,l,mid,L,R);
    if(R>mid)val=std::min(val,Qry(x<<1|1,mid+1,r,L,R));
    return val;
}
void solve(){
    rd(n),rd(q);
    for(int i=1;i<=n;++i)rd(a[i]);
    a[n+1]=inf+inf;a[0]=-inf;
    Bld(1,1,n);
    bool ok=1;
    for(int op,x,y;q;--q){
        rd(op),rd(x),rd(y);
        if(op&1){
            if(x==1&&y==n)ok=0;
            Chg(1,1,n,x,y,y+1);
        }
        else{
            if(!ok){printf("-1\n");continue;}
            int p=AskL(1,1,n,y),val=a[y]-a[p-1];
            // printf("%d %d %d %d\n",x,y,p,val);
            if(p<=x)val=std::min(val,Qry(1,1,n,p,x));
            else val=a[y]-a[x];
            // val=std::min(val,a[y+1]-a[x]);
            printf("%d\n",val);
        }
    }
}
int main(){
    int T;rd(T);
    for(;T;--T)solve();
}
```
:::
