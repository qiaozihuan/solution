首先先离线下来，这样可以提前求出最近公共祖先和距离什么的。对于最远距离考虑直径。那么涉及到这样子合并直径的东西可以考虑直径的一个性质:

>对于两个点集 $S_1,S_2$，$S_1$ 的直径是 $(u_1,v_1)$，$S_2$ 是 $(u_2,v_2)$ 的话直径一定是 $u_1,v_1,u_2,v_2$ 中的两点组成的。证明调整一下即可。


那么我们现在考虑这个不同颜色该如何做。考虑用线段树去维护颜色 $[l,r]$ 之间的不同色直径。那么按照分治，如果是全部在一个子区间就直接赋值，那么对于跨子区间。那么就等价是颜色在 $\{x|c_x\in[l,m]\}$ 和 $\{x|c_x\in [m+1,r]\}$ 的点集选直径。即维护 $[l,r]$ 的普通直径即可。

那么为了维护叶子的直径，我们对于每个颜色开一个动态开点线段树维护这个颜色的直径。

那么对于增加叶子，我们直接在那个颜色的线段树上将 $u$ 表示不再空。对于改颜色我们将原来的颜色的位置设为空，在新的颜色的位置上设为有即可。

那么每次就是再更改一次所有颜色线段树的叶子结点即可。

使用 $\mathcal{O}(n\log n)-\mathcal{O}(1)$ 求 LCA 即可单 $\log$。

:::info[代码]
```cpp
#include <bits/stdc++.h>
#define rep(i,a,b) for(int i=(a);i<=(b);++i)
using namespace std;
typedef long long ll;
const int MAXN=5e5+5;
vector<pair<int,int>>adj[MAXN];
int n,q;
int c[MAXN],dep[MAXN],st[MAXN][19],dfntot,dfn[MAXN];
ll dis[MAXN];
void dfs(int u,int f){
    dep[u]=dep[f]+1;
    st[++dfntot][0]=f;
    dfn[u]=dfntot;
    for(auto eg:adj[u]){
        int v=eg.first,w=eg.second;
        if(v==f){
            continue;
        }
        dis[v]=dis[u]+w;
        dfs(v,u);
        
    }
}
#define gin(u,v) (dfn[u]<dfn[v]?u:v)
int lca(int u,int v){
    if(u==v){return u;}
    if(dfn[u]>dfn[v]){swap(u,v);}
    u=dfn[u]+1,v=dfn[v];
    int j=__lg(v-u+1);
    return gin(st[u][j],st[v-(1<<j)+1][j]);
}
#define dis(x,y) (dis[x]+dis[y]-2*dis[lca(x,y)])
struct node1{
    pair<int,int>v;
    int l,r;
    bool del;
}t[MAXN*20];
int rt[MAXN],del_sta[MAXN*20],sta_tot,tot;
int new_node(){
    int x;
    if(sta_tot){
        x=del_sta[sta_tot];
        sta_tot--;
        if(t[x].l){
            del_sta[++sta_tot]=t[x].l;
        }
        if(t[x].r){
            del_sta[++sta_tot]=t[x].r;
        }
    }else{
        x=++tot;
    }
    t[x].v={-1,-1};
    t[x].l=t[x].r=0;
    t[x].del=false;
    return x;
}
pair<int,int>ckzj(pair<int,int>s1,pair<int,int>s2){
    int x[]={s1.first,s1.second,s2.first,s2.second};
    ll mval=-1;pair<int,int>zj={-1,-1};
    rep(i,0,3){
        rep(j,i,3){
            if(x[i]!=-1&&x[j]!=-1){
                ll d=dis(x[i],x[j]);
                if(mval<d){
                    mval=d;
                    zj={x[i],x[j]};   
                }
            }
        }
    }
    return zj;
}
void del(int &u){
    t[u].del=true;
    del_sta[++sta_tot]=u;
    t[u].l=t[u].r=0;
    t[u].v={-1,-1};
    u=0;
}
void push_up_1(int u){
    int x[]={t[t[u].l].v.first,t[t[u].l].v.second,t[t[u].r].v.first,t[t[u].r].v.second};
    if(t[t[u].l].del){
        x[0]=x[1]=-1;
    }
    if(t[t[u].r].del){
        x[2]=x[3]=-1;
    }
    t[u].v=ckzj({x[0],x[1]},{x[2],x[3]});
}
void setp(int &u,int l,int r,int p,bool tp){
    if(!u||t[u].del){
        u=new_node();
    }
    if(l==r){
        if(tp){
            t[u].v={l,l};
        }else{
            del(u);
        }
        return;
    }
    int mid=(l+r)>>1;
    if(p<=mid){
        setp(t[u].l,l,mid,p,tp);
    }else{
        setp(t[u].r,mid+1,r,p,tp);
    }
    if((t[t[u].l].del||!t[u].l)&&(t[t[u].r].del||!t[u].r)){
        del(u);
        return;
    }
    push_up_1(u);
}
namespace Seg{
    struct node{
        pair<int,int>zj,bzj;
        #define lc(u) (u<<1)
        #define rc(u) (u<<1|1)
    }t1[MAXN*4];
    void push_up(int u){
        t1[u].zj=ckzj(t1[lc(u)].zj,t1[rc(u)].zj);
        t1[u].bzj=t1[lc(u)].bzj;
        if(t1[u].bzj.first==-1||(t1[rc(u)].bzj.first!=-1&&
        dis(t1[u].bzj.first,t1[u].bzj.second)<dis(t1[rc(u)].bzj.first,t1[rc(u)].bzj.second))){
            t1[u].bzj=t1[rc(u)].bzj;
        }
        pair<int,int>bzj={-1,-1};
        int x[]={t1[lc(u)].zj.first,t1[lc(u)].zj.second,t1[rc(u)].zj.first,t1[rc(u)].zj.second};
        ll mval=-1;
        rep(i,0,1){
            rep(j,2,3){
                if(x[i]!=-1&&x[j]!=-1){
                    ll d=dis(x[i],x[j]);
                    if(mval<d){
                        mval=d;
                        bzj={x[i],x[j]};   
                    }
                }
            }
        }
        if(t1[u].bzj.first==-1||(bzj.first!=-1&&dis(t1[u].bzj.first,t1[u].bzj.second)<dis(bzj.first,bzj.second))){
            t1[u].bzj=bzj;
        }
    }
    void ck(int u,int l,int r,int p){
        if(l==r){
            t1[u].zj=t[rt[l]].v;
            t1[u].bzj={-1,-1};
            return;
        }
        int mid=(l+r)>>1;
        if(p<=mid){
            ck(lc(u),l,mid,p);
        }else{
            ck(rc(u),mid+1,r,p);
        }
        push_up(u);
    }
}
void add(int u,int c1){
    setp(rt[c1],1,n,u,1);
    Seg::ck(1,1,q,c1);
    c[u]=c1;
}
void cg(int u,int c1){
    setp(rt[c[u]],1,n,u,0);
    Seg::ck(1,1,q,c[u]);
    c[u]=c1;
    setp(rt[c[u]],1,n,u,1);
    Seg::ck(1,1,q,c[u]);
}
struct Query{
    int op,x,c,d;
}Q[MAXN];
void init(){
    n=1;
    sta_tot=0;
    tot=0;
    rep(i,1,q+1){
        adj[i].clear();
        rt[i]=0;
    }
    rep(i,1,4*q){
        Seg::t1[i].zj=Seg::t1[i].bzj={-1,-1};
    }
}
void Do(int tt){
    cin>>q>>c[1];
    init();
    rep(i,1,q){
        cin>>Q[i].op;
        if(Q[i].op==0){
            cin>>Q[i].x>>Q[i].c>>Q[i].d;
            ++n;
            adj[Q[i].x].push_back({n,Q[i].d});
            adj[n].push_back({Q[i].x,Q[i].d});
        }else{
            cin>>Q[i].x>>Q[i].c;
        }
    }
    
    tot=0;
    dfntot=0;
    dfs(1,0);
    rep(j,1,__lg(n)){
        rep(i,1,n-(1<<j)+1){
            st[i][j]=gin(st[i][j-1],st[i+(1<<(j-1))][j-1]);
        }
    }
    add(1,c[1]);
    int id=1;
    rep(i,1,q){
        if(Q[i].op==0){
            ++id;
            add(id,Q[i].c);
        }else{
            cg(Q[i].x,Q[i].c);
        }
        cout<<(Seg::t1[1].bzj.first==-1?0:dis(Seg::t1[1].bzj.first,Seg::t1[1].bzj.second))<<"\n";
    }
}
int main(){
    ios::sync_with_stdio(false);
    cin.tie(0);cout.tie(0);
    t[0].v={-1,-1};
    int T;
    cin>>T;
    rep(i,1,T){
        Do(i);
    }
    return 0;
}
```
:::
