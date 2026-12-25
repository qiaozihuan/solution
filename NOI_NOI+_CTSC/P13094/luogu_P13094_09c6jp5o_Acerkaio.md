不存在 $l\leq k\leq r, k\neq j$，使得 $x_k\geq x_j$ 且 $y_k\geq y_j$，那么就考虑三元组 $(i,x_i,y_i)$ 可以给哪些询问贡献，容易发现，只需要找到最大的区间 $[L_i,R_i]$ 满足题目的式子，就可以给 $l\in [L_i,i],r\in[i,R_i]$ 的询问贡献。

按照 $x_i$ 从大到小加点，线段树上记录 $y_i$ 的区间 $\max$，就可以在线段树上二分找到该区间。

以找区间左端点为例，具体地，找只需要在区间 $[1,i-1]$ 找最大的 $j$ 使得 $x_j\ge x_i$，此时 $L_i=j+1$，实现上，其实就是先进入右子树，找到就退出。找区间右端点，把序列 `reverse` 一遍再去做一样的事情就好了。

$l\in [L_i,i],r\in[i,R_i]$ 这个可以二维数点。时间复杂度 $O(n\log n)$

```cpp
#pragma GCC target("avx,avx2,fma")
#include<bits/stdc++.h>
#define reg register
#define ll long long
#define int ll
#define rep(i,a,b) for(reg ll (i)=(a);(i)<=(b);++(i))
#define drep(i,a,b) for(reg ll (i)=(a);(i)>=(b);--(i))
#define il inline
#define pb push_back
#define ins insert
inline void cer_impl(){std::cerr<<'\n';}
template<typename T,typename... Args>
void cer_impl(T&& first, Args&&... rest){
    std::cerr<<std::forward<T>(first);
    if constexpr(sizeof...(rest)>0)
        std::cerr<<' ',cer_impl(std::forward<Args>(rest)...);
    else std::cerr<<'\n';
}
#define cer(...) cer_impl(__VA_ARGS__)
using namespace std;
const int N=1e6+10;
struct Segnet{
    int maxn,lz;
}t[N<<2];
struct node{
    int x,y,id,L,R;
}a[N];
int n,q;
#define ls p<<1
#define rs p<<1|1
void bd(int p,int l,int r){
    t[p].maxn=-1;t[p].lz=0;
    if(l==r)return ;
    int mid=(l+r)>>1;
    bd(ls,l,mid);
    bd(rs,mid+1,r);
}
void cg(int p,int l,int r,int w,int v){
    t[p].maxn=max(t[p].maxn,v);
    if(l==r)return;
    int mid=(l+r)>>1;
    if(w<=mid)cg(ls,l,mid,w,v);
    else cg(rs,mid+1,r,w,v);
}
int searchRes;
void sch(int p,int l,int r,int L,int R,int v){
    if(searchRes)return ;
    int mid=l+r>>1;
    if(L<=l&&r<=R){
        if(t[p].maxn<v)return ;
        if(l==r){
            searchRes=l;
            return ;
        }
        if(t[rs].maxn>=v)sch(rs,mid+1,r,L,R,v);
        else sch(ls,l,mid,L,R,v);
        return ;
    }
    if(mid<R)sch(rs,mid+1,r,L,R,v);
    if(L<=mid)sch(ls,l,mid,L,R,v);
}
int qry(int i){
    if(i==1||a[i].id==1)return 0;
    searchRes=0;
    sch(1,1,n,1,a[i].id-1,a[i].y);
    return searchRes;
}
vector<tuple<int,int,int>>ad[N];
vector<pair<int,int>>qu[N];
void push(int p,int l,int r,int v){
    t[p].maxn+=(r-l+1)*v;
    t[p].lz+=v;
}
void pushdown(int p,int l,int r){
    if(!t[p].lz)return ;
    int mid=l+r>>1;
    push(ls,l,mid,t[p].lz);
    push(rs,mid+1,r,t[p].lz);
    t[p].lz=0;
}
void pushup(int p){
    t[p].maxn=t[ls].maxn+t[rs].maxn;
}
void add(int p,int l,int r,int L,int R,int v){
    if(L<=l&&r<=R){
        push(p,l,r,v);
        return ;
    }
    pushdown(p,l,r);
    int mid=l+r>>1;
    if(L<=mid)add(ls,l,mid,L,R,v);
    if(mid<R)add(rs,mid+1,r,L,R,v);
    pushup(p);
}
int sumt(int p,int l,int r,int L,int R){
    if(L<=l&&r<=R)return t[p].maxn;
    int sum=0,mid=l+r>>1;
    pushdown(p,l,r);
    if(L<=mid)sum=sumt(ls,l,mid,L,R);
    if(mid<R)sum+=sumt(rs,mid+1,r,L,R);
    return sum;
}
int answer[N];
signed main(){
    ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
    cin>>n>>q;
    rep(i,1,n)cin>>a[i].x,a[i].id=i;
    rep(i,1,n)cin>>a[i].y;
    sort(a+1,a+n+1,[&](node X,node Y){
        if(X.x!=Y.x)return X.x>Y.x;
        if(X.y!=Y.y)return X.y>Y.y;
        return X.id<Y.id;
    });
    bd(1,1,n);
    rep(i,1,n){
        a[i].L=qry(i)+1;
        cg(1,1,n,a[i].id,a[i].y);
    }
    bd(1,1,n);
    rep(i,1,n)a[i].id=n-a[i].id+1; //reverse
    sort(a+1,a+n+1,[&](node X,node Y){
        if(X.x!=Y.x)return X.x>Y.x;
        if(X.y!=Y.y)return X.y>Y.y;
        return X.id<Y.id;
    });
    rep(i,1,n){
        a[i].R=n-(qry(i)+1)+1;
        cg(1,1,n,a[i].id,a[i].y);
    }
    rep(i,1,n)a[i].id=n-a[i].id+1;
    rep(i,1,n){
        ad[a[i].id].pb({a[i].L,a[i].id,1});
        ad[a[i].R+1].pb({a[i].L,a[i].id,-1});
    }
    rep(i,1,q){
        int l,r;cin>>l>>r;
        qu[r].pb({l,i});
    }
    memset(t,0,sizeof t);
    rep(i,1,n){
        for(auto [l,r,v]:ad[i])add(1,1,n,l,r,v);
        for(auto [y,id]:qu[i])answer[id]=sumt(1,1,n,y,y);
    }
    rep(i,1,q)cout<<answer[i]<<'\n';
    return 0;
}
```
