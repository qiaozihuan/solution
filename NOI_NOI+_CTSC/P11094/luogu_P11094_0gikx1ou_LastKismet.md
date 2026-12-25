直接做很难做。考虑发掘性质。

考虑一棵树往左倒，首先最近连续的一段 $x_j+h_j\le x_i$ 均可向右倒下，直到第一个不满足的，他要向左倒下，那么就可以递归为子问题。那么我们发现每个树向左倒下均存在一个左边界 $l_b$，转移的话就找那个不满足点继承或者就是自己能压倒的所有树即可。向右倒同理。

然后还要判断会不会倒出 $x_1,x_n$ 外面，调一上午这个奶龙东西。

这样每个点都有了一个 $l_i,r_i$，然后就是对 $[L,R]$ 区间内的所有点查询满足 $l_i\ge L\lor r_i\le R$ 的个数。容斥一下离线扫描线即可。

```cpp
const int N=5e5+5;

int n,q;
int x[N],h[N],lb[N],rb[N],lt[N],rt[N];
vec<int> qs[N];

namespace seg1{
    int dat[N<<2];
    void build(int x=1,int l=1,int r=n){
        dat[x]=n+1;
        if(l==r)return;
        int m=l+r>>1;
        build(x<<1,l,m);
        build(x<<1|1,m+1,r);
    }
    void modify(int k,int v,int x=1,int l=1,int r=n){
        if(l==r)return dat[x]=v,void();
        int m=l+r>>1;
        if(k<=m)modify(k,v,x<<1,l,m);
        else modify(k,v,x<<1|1,m+1,r);
        dat[x]=min(dat[x<<1],dat[x<<1|1]);
    }
    int query(int lq,int rq,int x=1,int l=1,int r=n){
        if(lq>rq)return n+1;
        if(lq<=l&&r<=rq)return dat[x];
        int m=l+r>>1,res=n+1;
        if(lq<=m)chmin(res,query(lq,rq,x<<1,l,m));
        if(m<rq)chmin(res,query(lq,rq,x<<1|1,m+1,r));
        return res;
    }
}
namespace seg2{
    int dat[N<<2];
    void build(int x=1,int l=1,int r=n){
        dat[x]=-1;
        if(l==r)return;
        int m=l+r>>1;
        build(x<<1,l,m);
        build(x<<1|1,m+1,r);
    }
    void modify(int k,int v,int x=1,int l=1,int r=n){
        if(l==r)return dat[x]=v,void();
        int m=l+r>>1;
        if(k<=m)modify(k,v,x<<1,l,m);
        else modify(k,v,x<<1|1,m+1,r);
        dat[x]=max(dat[x<<1],dat[x<<1|1]);
    }
    int query(int lq,int rq,int x=1,int l=1,int r=n){
        if(lq>rq)return -1;
        if(lq<=l&&r<=rq)return dat[x];
        int m=l+r>>1,res=-1;
        if(lq<=m)chmax(res,query(lq,rq,x<<1,l,m));
        if(m<rq)chmax(res,query(lq,rq,x<<1|1,m+1,r));
        return res;
    }
}
namespace seg3{
    int dat[N];
    inline void modify(int x,int v){for(;x<=n;x+=x&-x)dat[x]+=v;}
    inline int query(int x){int v=0;for(;x;x-=x&-x)v+=dat[x];return v;}
}

inline void Main(){
    cin>>n>>q;
    rep(i,1,n)cin>>x[i]>>h[i];
    rep(i,1,n)lb[i]=upper_bound(x+1,x+n+1,x[i]-h[i])-x,rb[i]=lower_bound(x+1,x+n+1,x[i]+h[i])-x-1;
    rep(i,1,n)qs[rb[i]+1].pub(i);
    seg1::build(),seg1::modify(1,0);
    rep(i,2,n){
        for(auto j:qs[i])seg1::modify(j,n+1);
        lt[i]=seg1::query(lb[i],i-1);
        chmin(lt[i],lb[i]);
        if(x[i]-h[i]<x[1])lt[i]=0;
        seg1::modify(i,lt[i]);
    }
    rep(i,1,n)qs[i].clear();
    rep(i,1,n)qs[lb[i]-1].pub(i);
    seg2::build(),rt[n]=n+1,seg2::modify(n,n+1);
    per(i,n-1,1){
        for(auto j:qs[i])seg2::modify(j,-1);
        rt[i]=seg2::query(i+1,rb[i]);
        chmax(rt[i],rb[i]);
        if(x[i]+h[i]>x[n])rt[i]=n+1;
        seg2::modify(i,rt[i]);
    }
    static vec<pii> qs[N],vm[N];
    rep(i,1,n)vm[i].pub({lt[i],1}),vm[rt[i]].pub({i,1}),vm[rt[i]].pub({lt[i],-1});
    rep(i,1,q){
        int l,r;cin>>l>>r;
        qs[r].pub({l,i});
    }
    static int ans[N];
    rep(i,1,n){
        for(auto [x,v]:vm[i])seg3::modify(n-x+1,v);
        for(auto [x,v]:qs[i])ans[v]=seg3::query(n-x+1);
    }
    rep(i,1,q)put(ans[i]);
}
```
