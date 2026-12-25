# Solution

简单数据结构，但是比赛时以为维护的是一条链，还剩 5 min 写完后发现题目读错了……

看到点权的翻转，考虑用文艺平衡树维护对应权值的节点。

修改操作是简单的，然后考虑如何维护这个神秘的三叉结构。

对于平衡树的一个节点，维护子树内所有点所能构成的三叉结构，但是由于合并的时候可能会在这个三叉内加入节点。所以我们只考虑整个三叉的一个框架，不考虑内部的点是否都有。

合并两个三叉结构也是不难的，就是分讨有点多。判断可以计算这个三叉内的所有点的个数是否等于 $r-l+1$。

最后要注意一下常数。使用 $\mathcal{O}(n\log n)-\mathcal{O}(1)$ 的 LCA，时间复杂度 $\mathcal{O}(n\log n)$。

# Code

~~代码写的一坨。~~

```cpp
#include<bits/stdc++.h>
#define IOS cin.tie(0),cout.tie(0),ios::sync_with_stdio(0)
#define ll long long
#define db double
#define pb push_back
#define eb emplace_back
#define MS(x,y) memset(x,y,sizeof(x))
#define MC(x,y) memcpy(x,y,sizeof(x))
#define PLL pair<ll,ll>
#define PII pair<int,int>
#define Tp template<typename T>
#define Ts template<typename T,typename ...args>
#define lb(x) ((x)&(-x))
using namespace std;
const int N=1e5+20,M=1e5+20;
const ll INF=1ll<<60,mod=998244353;
namespace H_H_READ{
    char Buf[1<<23],*P1=Buf,*P2=Buf;
    #define gc() (P1==P2&&(P2=(P1=Buf)+fread(Buf,1,1<<23,stdin),P1==P2)?EOF:*P1++)
    Tp inline void read(T &o){
        bool f=0;o=0;int ch=gc();
        while(!isdigit(ch)) f=ch=='-',ch=gc();
        while(isdigit(ch)) o=(o<<1)+(o<<3)+(ch^48),ch=gc();
        if(f) o=-o;
    }
    Tp inline void Write(T o){
        if(o<0) putchar('-'),o=-o;
        if(o>9) Write(o/10);
        putchar(o%10+'0');
    }
    Tp inline void write(T o,char ch='\n'){Write(o);putchar(ch);}
    Ts inline void read(T &x,args&... y){read(x),read(y...);}
    Ts inline void write(T x,args... y){write(x,' '),write(y...);}  
}using H_H_READ::read;using H_H_READ::write;
int n;
vector<int> to[N];
int a[N],b[N];
namespace Lca{
    int num,dfn[N],f[18][N],dep[N];
    inline int get(int u,int v){
        return dfn[u]<dfn[v]?u:v;
    }
    inline void dfs1(int u,int fa){
        f[0][dfn[u]=++num]=fa;
        dep[u]=dep[fa]+1;
        for(int v:to[u]) if(v^fa) dfs1(v,u);
    }
    inline void ST(){
        for(int i=1;(1<<i)<=n;i++){
            for(int j=1;j+(1<<i)-1<=n;j++){
                f[i][j]=get(f[i-1][j],f[i-1][j+(1<<(i-1))]);
            }
        }
    }
    inline int lca(int u,int v){
        if(!u || !v) return u|v;
        if(u==v) return u;
        int du=dfn[u],dv=dfn[v];
        if(du>dv) swap(du,dv);
        int tk=__lg(dv-du);
        return get(f[tk][du+1],f[tk][dv-(1<<tk)+1]);
    }
    inline int dis(int u,int v){
        return dep[u]+dep[v]-2*dep[lca(u,v)];
    }
    inline void build(){
        num=0;
        dfs1(1,0);ST();
    }
}
struct node{
    int x,y,z,fl;//z:F
    node(){ x=y=z=fl=0;}
    node(int _x,int _y,int _z,int _fl=1){
        x=_x,y=_y,z=_z,fl=_fl;
    }
};
inline node add(node t,int u){
    if(t.fl==-1 || !u) return t;
    if(!t.fl) return node(u,u,u,1);
    int nz=Lca::dep[u]<Lca::dep[t.z]?u:t.z;
    int x=t.x,y=t.y;
    if(x==y){
        int l=Lca::lca(u,x);
        if(l==u) return node(x,x,nz,1);
        if(l==x) return node(u,u,nz,1);
        return node(x,u,nz,1);
    }
    int lx=Lca::lca(u,x);
    if(lx==x) return node(u,y,nz,1);
    if(lx==u) return node(x,y,nz,1);
    int m=Lca::lca(x,y);
    if(lx!=m) return node(0,0,0,-1);
    int ly=Lca::lca(u,y);
    if(ly==y) return node(x,u,nz,1);
    if(ly==u) return node(x,y,nz,1);
    return node(0,0,0,-1);
}
inline node operator + (const node &x,const node &y){
    if(x.fl==-1 || y.fl==-1) return node(0,0,0,-1);
    if(!x.fl) return y;
    if(!y.fl) return x;
    node tp=x;
    tp=add(tp,y.x);if(tp.fl==-1) return tp;
    if(y.y^y.x){ tp=add(tp,y.y);if(tp.fl==-1) return tp;}
    if(y.z^y.x && y.z^y.y){ tp=add(tp,y.z);if(tp.fl==-1) return tp;}
    if(y.x^y.y) tp=add(tp,Lca::lca(y.x,y.y));
    return tp;
}
namespace FHQ{
    struct Tree{
        int l,r;
        int rev,siz,pri,ff;
        node pre,val;
        #define l(p) t[p].l
        #define r(p) t[p].r
        #define rev(p) t[p].rev
        #define siz(p) t[p].siz
        #define pri(p) t[p].pri
        #define ff(p) t[p].ff
        #define pre(p) t[p].pre
        #define val(p) t[p].val
    }t[N];
    int tot,root,roota,rootb,rootc;
    inline void up(int p){
        int lp=l(p),rp=r(p);
        if(!lp && !rp){
            siz(p)=1,pre(p)=val(p);
            return;
        }
        if(!lp){
            siz(p)=siz(rp)+1,ff(rp)=p;
            pre(p)=add(pre(rp),val(p).x);
            return;
        }
        if(!rp){
            siz(p)=siz(lp)+1,ff(lp)=p;
            pre(p)=add(pre(lp),val(p).x);
            return;
        }
        siz(p)=siz(lp)+siz(rp)+1;
        ff(lp)=ff(rp)=p;
        pre(p)=add(pre(lp),val(p).x)+pre(rp);
    }
    inline void down(int p){
        if(rev(p)){
            swap(l(p),r(p));
            if(l(p)) rev(l(p))^=1;
            if(r(p)) rev(r(p))^=1;
            rev(p)=0;
        }
    }
    inline int newnode(int x){
        t[++tot]={0,0,0,1,rand(),0,node(x,x,x),node(x,x,x)};
        return tot;
    }
    inline void split(int p,int x,int &L,int &R){
        if(!p) return L=R=0,void();
        down(p);
        if(siz(l(p))<x) L=p,split(r(p),x-siz(l(p))-1,r(p),R);
        else R=p,split(l(p),x,L,l(p));
        up(p);
        if(L) ff(L)=0;
        if(R) ff(R)=0;
    }
    inline int merge(int x,int y){
        if(!x || !y) return x|y;
        down(x),down(y);
        if(pri(x)<pri(y)) return r(x)=merge(r(x),y),up(x),x;
        else return l(y)=merge(x,l(y)),up(y),y;
    }
    inline void update(int l,int r){
        split(root,r,roota,rootb);
        split(roota,l-1,roota,rootc);
        rev(rootc)^=1;
        roota=merge(roota,rootc);
        root=merge(roota,rootb);
    }
    inline int query(int l,int r){
        split(root,r,roota,rootb);
        split(roota,l-1,roota,rootc);
        node res=pre(rootc);
        roota=merge(roota,rootc);
        root=merge(roota,rootb);
        if(res.fl==-1) return 0;
        int m=Lca::lca(res.x,res.y);
        if(Lca::lca(res.z,m)!=res.z) return 0;
        int len=Lca::dep[res.x]+Lca::dep[res.y]-Lca::dep[m]-Lca::dep[res.z]+1;
        return len==r-l+1;
    }
    inline void insert(int x){ 
        root=merge(root,newnode(x));
    }
    inline int getval(int x){
        int now=x,top=0,tp[60];
        while(now) tp[++top]=now,now=ff(now);
        while(top) down(tp[top--]);
        int ans=siz(l(x))+1;
        now=x;
        while(ff(now)){
            if(now==r(ff(now))) ans+=siz(l(ff(now)))+1;
            now=ff(now);
        }
        return ans;
    }
}
namespace H_H{
    int q;
    inline void init(){
        for(int i=1;i<=n;i++) to[i].clear();
        FHQ::root=0,FHQ::tot=0;
    }
    int id[N];
    void solve(){
        read(n,q);
        init();
        for(int i=1,u,v;i<n;i++){
            read(u,v);
            to[u].pb(v);
            to[v].pb(u);
        }
        Lca::build();
        for(int i=1;i<=n;i++) read(a[i]),b[a[i]]=i;
        for(int i=1;i<=n;i++) FHQ::insert(b[i]),id[b[i]]=i;
        for(int i=1,op,x,y;i<=q;i++){
            read(op,x,y);
            if(op==1){
                x=FHQ::getval(id[x]);y=FHQ::getval(id[y]);
                if(x>y) swap(x,y);
                FHQ::update(x,y);
                if(x+1<y-1) FHQ::update(x+1,y-1);
            }
            if(op==2){
                FHQ::update(x,y);
            }
            if(op==3){
                int ans=FHQ::query(x,y);
                if(ans==1) puts("YES");
                else puts("NO");
            }
        }
    }
    int main(){
        int T=1;read(T);
        while(T--) solve();
        return 0;
    }
}
int main(){ 
    freopen("1.in","r",stdin);
    freopen("1.out","w",stdout);
    srand(time(0));
    // IOS;
    H_H::main();
    return 0;
}
```
