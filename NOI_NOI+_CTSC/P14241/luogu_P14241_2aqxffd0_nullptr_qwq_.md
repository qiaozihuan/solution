来个抽象做法。

注意到一个被别的区间包含的区间的删除时间一定更晚，因此现在可以只维护当前不被包含的区间，此时是双单调的，可以对这些区间排序。每个单点的贡献就是一维的，容易维护。

每次找到被删除的区间，然后加入被它包含的小区间即可。时间复杂度 $\mathcal O(n\log n)$。

``` cpp
#include<bits/stdc++.h>
#define ull unsigned long long
#define ll long long
#define pb push_back
#define mkp make_pair
#define fi first
#define se second
#define inf 1000000000
#define infll 1000000000000000000ll
#define pii pair<int,int>
#define rep(i,a,b,c) for(int i=(a);i<=(b);i+=(c))
#define per(i,a,b,c) for(int i=(a);i>=(b);i-=(c))
#define F(i,a,b) for(int i=a,i##end=b;i<=i##end;i++)
#define dF(i,a,b) for(int i=a,i##end=b;i>=i##end;i--)
#define cmh(sjy) while(sjy--)
#define lowbit(x) ((x)&(-(x)))
#define HH printf("\n")
#define eb emplace_back
#define poly vector<int>
#define SZ(x) ((int)x.size())
using namespace std;
template<typename T>inline void chkmax(T &x,const T &y){ x=std::max(x,y); }
template<typename T>inline void chkmin(T &x,const T &y){ x=std::min(x,y); }
const int mod=998244353,maxn=500005;
int n,m;
struct Intervals{
    int l,r,id;
    inline bool operator<(const Intervals &rhs)const{
        if(l^rhs.l)return l<rhs.l;
        return r>rhs.r;
    }
}a[maxn];
int rem[maxn],rk[maxn];
#define ls (o<<1)
#define rs (o<<1|1)
namespace irris{
    ll ans=0;
    priority_queue<pii>q[maxn];
    pii t[maxn<<2];
    int leaf[maxn];
    inline void build(int o,int l,int r){
        t[o]=mkp(0,0);
        if(l==r)return leaf[l]=o,void();
        int mid=(l+r)>>1;
        build(ls,l,mid),build(rs,mid+1,r);
    }
    inline void init(){
        ans=0,build(1,1,n);
        F(i,1,n)while(!q[i].empty())q[i].pop();
    }
    inline pii query(int o,int l,int r,int qr){
        if(r<=qr)return t[o];
        int mid=(l+r)>>1;
        if(qr<=mid)return query(ls,l,mid,qr);
        return max(t[ls],query(rs,mid+1,r,qr));
    }
    inline void del(int l){
        int o=leaf[l]; const int k=q[l].top().se; q[l].pop();
        if(q[l].empty())t[o]=mkp(0,0); else t[o]=q[l].top();
        for(o>>=1;o;o>>=1)t[o]=max(t[ls],t[rs]);
        ans-=1ll*k*k;
    }
    inline void update(int pos){
        for(;;){
            const pii tmp=query(1,1,n,pos);
            if(!tmp.fi||tmp.fi<pos)break;
            del(a[rk[tmp.se]].l);
        }
    }
    inline void ins(int p){
        const int l=a[p].l;
        int o=leaf[l]; ans+=1ll*a[p].id*a[p].id;
        q[l].push(mkp(a[p].r,a[p].id)); t[o]=q[l].top();
        for(o>>=1;o;o>>=1)t[o]=max(t[ls],t[rs]);
    }
}
namespace seg2{
    int arg[maxn<<2];
    inline int gmn(int x,int y){ return rem[x]<rem[y]?x:y; }
    inline void build(int o,int l,int r){
        if(l==r)return arg[o]=l,void();
        int mid=(l+r)>>1; build(ls,l,mid),build(rs,mid+1,r);
        arg[o]=gmn(arg[ls],arg[rs]);
    }
    inline void update(int o,int l,int r,int pos){
        if(l==r)return;
        int mid=(l+r)>>1;
        (pos<=mid)?update(ls,l,mid,pos):update(rs,mid+1,r,pos);
        arg[o]=gmn(arg[ls],arg[rs]);
    }
    inline int query(int o,int l,int r,int pos){
        if(pos<=l)return arg[o];
        int mid=(l+r)>>1;
        if(pos>mid)return query(rs,mid+1,r,pos);
        return gmn(query(ls,l,mid,pos),arg[rs]);
    }
}
namespace seg1{
    int arg[maxn<<2],t[maxn<<2],tag[maxn<<2];
    inline void maketag(int o,int val){ tag[o]+=val,t[o]+=val; }
    inline void pushdown(int o){ if(tag[o])maketag(ls,tag[o]),maketag(rs,tag[o]),tag[o]=0; }
    inline void build(int o,int l,int r){
        t[o]=inf,tag[o]=0;
        if(l==r)return arg[o]=a[l].id,void();
        int mid=(l+r)>>1; build(ls,l,mid),build(rs,mid+1,r);
    }
    inline void change(int o,int l,int r,int pos,int val){
        if(l==r)return t[o]=val,void();
        int mid=(l+r)>>1; pushdown(o);
        (pos<=mid)?change(ls,l,mid,pos,val):change(rs,mid+1,r,pos,val);
        t[o]=min(t[ls],t[rs]);
        if(t[ls]<t[rs])arg[o]=arg[ls];
        else if(t[ls]>t[rs])arg[o]=arg[rs];
        else arg[o]=min(arg[ls],arg[rs]);
    }
    inline void update(int o,int l,int r,int ql,int qr,int val){
        if(ql<=l&&qr>=r)return maketag(o,val),void();
        int mid=(l+r)>>1; pushdown(o);
        if(ql<=mid)update(ls,l,mid,ql,qr,val);
        if(qr>mid)update(rs,mid+1,r,ql,qr,val);
        t[o]=min(t[ls],t[rs]);
        if(t[ls]<t[rs])arg[o]=arg[ls];
        else if(t[ls]>t[rs])arg[o]=arg[rs];
        else arg[o]=min(arg[ls],arg[rs]);
    }
}
namespace BIT{
    int t[maxn];
    inline void init(){ F(i,1,n)t[i]=0; }
    inline void add(int x,int y){ for(;x<=n;x+=lowbit(x))t[x]+=y; }
    inline int query(int x){int R=0;for(;x;x^=lowbit(x))R+=t[x];return R;}
    inline int query(int l,int r){ return l>r?0:query(r)-query(l-1); }
}
void solve(){
    cin>>n>>m,BIT::init();
    F(i,1,n)BIT::add(i,1);
    F(i,1,m)cin>>a[i].l>>a[i].r,++a[i].l,++a[i].r,a[i].id=i;
    sort(a+1,a+m+1);
    irris::init();
    int mnr=inf;
    set<pii>st,sl;
    seg1::build(1,1,m);
    dF(i,m,1){
        const int r=a[i].r,id=a[i].id,l=a[i].l;
        rk[id]=i;
        if(r>=mnr)rem[i]=r;
        else{
            mnr=r,st.insert(mkp(r,i)),rem[i]=inf;
            sl.insert(mkp(l,i));
            seg1::change(1,1,m,i,r-l+1);
        }
    } seg2::build(1,1,m);
    auto del=[&](int u){
        seg1::change(1,1,m,u,inf);
        st.erase(mkp(a[u].r,u));
        sl.erase(mkp(a[u].l,u));
        auto it=st.upper_bound(mkp(a[u].r,u));
        int v=(it==st.begin())?1:(prev(it)->se)+1;
        int lim=(it==st.end())?inf:(it->fi);
        for(;;){
            v=seg2::query(1,1,m,v);
            if(rem[v]>=lim)break;
            seg1::change(1,1,m,v,BIT::query(a[v].l,a[v].r));
            st.insert(mkp(a[v].r,v));
            sl.insert(mkp(a[v].l,v));
            rem[v]=inf,seg2::update(1,1,m,v);
        }
    };
    auto Fresh=[&](){
        if(seg1::t[1]>1)return;
        while(seg1::t[1]<=1){
            const int u=seg1::arg[1];
            del(rk[u]);
            irris::ins(rk[u]);
        }
    };
    sl.insert(mkp(0,inf));
    Fresh();
    ll ans=irris::ans; cout<<ans<<' ';
    F(i,1,n){
        int x; cin>>x,x=(x+ans)%n+1;
        irris::update(x),BIT::add(x,-1);
        int r=prev(sl.upper_bound(mkp(x,inf)))->se;
        int l=st.lower_bound(mkp(x,0))->se;
        if(l&&r<=m&&l<=r)seg1::update(1,1,m,l,r,-1);
        Fresh();
        ans=irris::ans,cout<<ans<<' ';
    } cout<<'\n';
}
signed main(){
    ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
    int zsy=1; cin>>zsy;
    F(____,1,zsy)solve();
}
```
