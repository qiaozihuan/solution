因为不想写平衡树，多花费了 inf 年写。

## solution

可以想到每次更改所影响的肯定与插入的括号内未匹配的括号个数有关，观察样例，应该是两倍，转换为带查区间括号（未）匹配数。

但是我们发现它需要插入，~~直接 rope~~，但是我不想写块链或者平衡树怎么办，其实是可以线段树的。

首先因为要插入，不好处理，考虑把它在所有插入后的位置计算出来。但如何计算呢？考虑倒序处理，线段树维护这个位置现在的相对位置，在线段树上二分值就可以得到它的位置，然后将这个点删除。

```cpp
struct Tree{
    int l,r,mn,mx,f,dl;
}tt[N<<2];

inline void up_(int u){
    tt[u].mn=min(tt[ls].mn,tt[rs].mn);
    tt[u].mx=max(tt[ls].mx,tt[rs].mx);
}

inline void down(int u){
    if(!tt[u].f) return ;
    tt[ls].mn+=tt[u].f;
    tt[ls].mx+=tt[u].f;
    tt[ls].f+=tt[u].f;
    tt[rs].mn+=tt[u].f;
    tt[rs].mx+=tt[u].f;
    tt[rs].f+=tt[u].f;
    tt[u].f=0;
}

void build_(int u,int l,int r){
    t[u].l=l,t[u].r=r;tt[u].l=l,tt[u].r=r;
    if(l==r){
        tt[u].mn=tt[u].mx=l;
        return ;
    }
    int mid=(l+r)>>1;
    build_(ls,l,mid),build_(rs,mid+1,r);
    up_(u);
}

inline void update_(int u,int l,int r,int x){//区间平移
    if(l<=tt[u].l&&tt[u].r<=r){
        tt[u].f+=x;
        tt[u].mn+=x;
        tt[u].mx+=x;
        return ;
    }
    down(u);
    int mid=(tt[u].l+tt[u].r)>>1;
    if(l<=mid) update_(ls,l,r,x);
    if(r>mid) update_(rs,l,r,x);
    up_(u);
}

inline void del(int u,int x){//删除这个点
    if(tt[u].l==tt[u].r){
        tt[u].dl=1;
        tt[u].mn=inf;
        tt[u].mx=-inf;
        return ;
    }
    int mid=(tt[u].l+tt[u].r)>>1;
    if(x<=mid) del(ls,x);
    if(x>mid) del(rs,x);
    up(u);
}

inline int query_(int u,int x){//线段树二分
    if(tt[u].l==tt[u].r) return tt[u].l;
    down(u);
    if(x<=tt[ls].mx) return query_(ls,x);
    else return query_(rs,x);
}
```

我们把它最后的位置计算出来了就再写一棵线段树，维护括号匹配，这个是容易的，不会可以直接看代码，总复杂度是 $O(n\log n)$。

```cpp
#include<bits/stdc++.h>
#define rep(i,l,r) for(int i=(l);i<=(r);i++)
#define dep(i,r,l) for(int i=(r);i>=(l);i--)
#define ls (u<<1)
#define rs (u<<1|1)
using namespace std;
const int N=4e5+15,inf=1e9;
namespace I_O {
//快读
} using namespace I_O;

int n;
struct tree{
    int l,r,kl,kr;//右括号，左括号
}t[N<<2];
int L[N],R[N];

inline void up(int u){
    t[u].kl=t[ls].kl+max(0,t[rs].kl-t[ls].kr);
    t[u].kr=max(0,t[ls].kr-t[rs].kl)+t[rs].kr;
}

inline tree mergy(tree x,tree y){
    return {0,0,x.kl+max(0,y.kl-x.kr),max(0,x.kr-y.kl)+y.kr};
}

inline void update(int u,int x,int v){//0 是加入左括号，1 是加入右括号
    if(t[u].l==t[u].r){
        if(v) t[u].kl=1;
        else t[u].kr=1;
        return ;
    }
    int mid=(t[u].l+t[u].r)>>1;
    if(x<=mid) update(ls,x,v);
    else update(rs,x,v);
    up(u);
}

inline tree query(int u,int l,int r){
    if(l<=t[u].l&&t[u].r<=r) return t[u];
    int mid=(t[u].l+t[u].r)>>1;
    if(r<=mid) return query(ls,l,r);
    if(l>mid) return query(rs,l,r);
    return mergy(query(ls,l,r),query(rs,l,r));
}

struct Tree{
    int l,r,mn,mx,f,dl;
}tt[N<<2];

inline void up_(int u){
    tt[u].mn=min(tt[ls].mn,tt[rs].mn);
    tt[u].mx=max(tt[ls].mx,tt[rs].mx);
}

inline void down(int u){
    if(!tt[u].f) return ;
    tt[ls].mn+=tt[u].f;
    tt[ls].mx+=tt[u].f;
    tt[ls].f+=tt[u].f;
    tt[rs].mn+=tt[u].f;
    tt[rs].mx+=tt[u].f;
    tt[rs].f+=tt[u].f;
    tt[u].f=0;
}

void build_(int u,int l,int r){
    t[u].l=l,t[u].r=r;tt[u].l=l,tt[u].r=r;
    if(l==r){
        tt[u].mn=tt[u].mx=l;
        return ;
    }
    int mid=(l+r)>>1;
    build_(ls,l,mid),build_(rs,mid+1,r);
    up_(u);
}

inline void update_(int u,int l,int r,int x){
    if(l<=tt[u].l&&tt[u].r<=r){
        tt[u].f+=x;
        tt[u].mn+=x;
        tt[u].mx+=x;
        return ;
    }
    down(u);
    int mid=(tt[u].l+tt[u].r)>>1;
    if(l<=mid) update_(ls,l,r,x);
    if(r>mid) update_(rs,l,r,x);
    up_(u);
}

inline void del(int u,int x){
    if(tt[u].l==tt[u].r){
        tt[u].dl=1;
        tt[u].mn=inf;
        tt[u].mx=-inf;
        return ;
    }
    int mid=(tt[u].l+tt[u].r)>>1;
    if(x<=mid) del(ls,x);
    if(x>mid) del(rs,x);
    up(u);
}

inline int query_(int u,int x){
    if(tt[u].l==tt[u].r) return tt[u].l;
    down(u);
    if(x<=tt[ls].mx) return query_(ls,x);
    else return query_(rs,x);
}

signed main(){
    cin>>n;
    rep(i,1,n) cin>>L[i]>>R[i];
    int m=n<<1;
    build_(1,1,m);
    dep(i,n,1){
        int l=L[i],r=R[i];
        L[i]=query_(1,l+1);
        update_(1,L[i],m,-1);
        del(1,L[i]);
        R[i]=query_(1,r+1);
        update_(1,R[i],m,-1);
        del(1,R[i]);
    }
    rep(i,1,n){
        t[0]=query(1,L[i],R[i]);
        cout<<(t[0].kl+t[0].kr)*2<<'\n';
        update(1,L[i],0);
        update(1,R[i],1);
    }
    return 0;
}
```
