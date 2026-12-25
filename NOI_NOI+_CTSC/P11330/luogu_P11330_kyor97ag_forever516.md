HLD tirck 题。
# 题意
题目清晰，不再赘述。

# 做法
先不考虑修改边权怎么做。设要问点 $u$，查询到的最近点为 $v$，设 $D_u=dis(1,u)$，则最近距离为：
$$dis(u,v)=D_u+D_v-2D_{lca(u,v)}$$
显然 $dep_u$ 是固定的，所以只需要最小化 $dep_v-2dep_{lca(u,v)}$。分讨一下情况。
## $v$ 在 $u$ 子树内部
用一个线段树一号维护 DFS 序上的区间最小深度即可，因为此时 $lca(u,v)=u$，也是固定的。
## $v$ 不在 $u$ 子树内部
那显然 $lca(u,v)$ 一定在 $u$ 到根的路径上。考虑设这个 $lca(u,v)=w$，设 $Q(w,c)$ 表示 $w$ 子树去掉 $c$ 子树的剩余部分中的启用点的最小深度，$c$ 为 $w$ 指向 $u$ 的路径中对应的 $w$ 的子节点。可以继续在这种情况再分讨一下。
### $w,c$ 之间是重边
那么 $u$ 一定属于 $w$ 的重子树，设为 $son_w$。那么这种情况的查询就是：
$$d_u+(w,son_w)-2d_w$$
可以再用一个线段树二号对每个点都维护这个 $Q(w,son_w)-2d_w$，方便快速查询。
### $w,c$ 之间不是重边
证明 $u$ 一定在 $w$ 轻子树内。而一个叶子到根上至多只有 $O(\log n)$ 条轻边，所以这个可以用一号线段树单独查询（详见代码 144 行）。

翻转一个点的状态，显然只需要更新它到根的路径上的点即可。于是总时间复杂度 $O(n\log^2n)$ 就可以做完所有操作了。

接下来考虑修改。设原本边权是 $old$，新的是 $new$，那这个相当于用一号线段树子树加 $new-old$，二号线段树区间减 $new-old$，懒标记维护，复杂度不变。

口胡较为简单，代码极为难写难调啊啊啊。
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define F(i,a,b) for(int i=(a);i<=(b);i++)
#define DF(i,a,b) for(int i=(a);i>=(b);i--)
#define pt array<int,2>
#define il inline
const int N=1e5+10,inf=1e18;
int n,q,a[N],son[N],d[N],top[N],si[N],f[N],dfn[N],inv[N],val[N],on[N];
vector<pt>g[N];
il void dfs1(int u,int fa){
    f[u]=fa,d[u]=d[fa]+1,si[u]=1;
    for(auto [v,w]:g[u]){
        if(v==fa)continue;
        a[v]=w;val[v]=val[u]+w;dfs1(v,u);si[u]+=si[v];
        if(!son[u]||si[son[u]]<si[v])son[u]=v;
    }
}
il void dfs2(int u,int to){
    top[u]=to;dfn[u]=++dfn[0];inv[dfn[u]]=u;
    if(!son[u])return;
    dfs2(son[u],to);
    for(auto [v,_]:g[u])if(v!=f[u]&&v!=son[u])dfs2(v,v);
}
il int lca(int x,int y){
    while(top[x]!=top[y]){
        if(d[top[x]]<d[top[y]])swap(x,y);
        x=f[top[x]];
    }
    return d[x]<d[y]?x:y;
}
#define ls p<<1
#define rs p<<1|1
struct node1{int dep,id1,tg,Lp,tg2,id2;}t[N<<2];
il pt get1(int p){
    if(t[p].dep>=inf/2)return {inf,0};
    return {t[p].dep+t[p].tg,t[p].id1};
}
il void pp1(int p){
    pt x=get1(ls),y=get1(rs);
    if(x[0]<=y[0])t[p].dep=x[0],t[p].id1=x[1];
    else t[p].dep=y[0],t[p].id1=y[1];
}
il void pp2(int p){
    if(t[ls].Lp>t[rs].Lp)t[p].Lp=t[rs].Lp,t[p].id2=t[rs].id2;
    else t[p].Lp=t[ls].Lp,t[p].id2=t[ls].id2;
}
il void build(int p,int l,int r){
    t[p]={inf,0,0,inf,0,0};
    if(l==r)return t[p].id1=t[p].id2=inv[l],void();
    int mid=(l+r)>>1;
    build(ls,l,mid);build(rs,mid+1,r);
}
il void update1(int p,int l,int r,int ql,int qr,int k){
    if(ql<=l&&r<=qr)return t[p].tg+=k,void();
    int mid=(l+r)>>1;
    if(ql<=mid)update1(ls,l,mid,ql,qr,k);
    if(qr>mid)update1(rs,mid+1,r,ql,qr,k);
    pp1(p);
}
il void flip(int p,int l,int r,int pos,int u){
    if(l==r){
        if(on[u])t[p].dep=inf;
        else t[p].dep=val[u];
        t[p].id1=u;on[u]^=1;
        return;
    }
    int mid=(l+r)>>1;
    if(pos<=mid)flip(ls,l,mid,pos,u);
    else flip(rs,mid+1,r,pos,u);
    pp1(p);
}
il pt query1(int p,int l,int r,int ql,int qr,int add){
    if(qr<l||r<ql)return {inf,0};
    if(ql<=l&&r<=qr){
        pt tmp=get1(p);
        if(tmp[0]<inf)tmp[0]+=add;
        return tmp;
    }
    int mid=(l+r)>>1;add+=t[p].tg;pt ans={inf,0};
    if(ql<=mid)ans=min(ans,query1(ls,l,mid,ql,qr,add));
    if(qr>mid)ans=min(ans,query1(rs,mid+1,r,ql,qr,add));
    return ans;
}
il int gettg(int p,int l,int r,int pos){
    if(l==r)return t[p].tg;
    int mid=(l+r)>>1;
    if(pos<=mid)return t[p].tg+gettg(ls,l,mid,pos);
    else return  t[p].tg+gettg(rs,mid+1,r,pos);
}
#define dis(u) (val[u]+gettg(1,1,n,dfn[u]))
il void add(int p,int k){
    if(t[p].Lp<inf/2)t[p].Lp+=k;
    t[p].tg2+=k;
}
il void pd(int p){
    int&k=t[p].tg2;
    if(!k)return;
    add(ls,k);add(rs,k);k=0;
}
il void update2(int p,int l,int r,int ql,int qr,int k){
    if(ql<=l&&r<=qr)return add(p,k),void();
    int mid=(l+r)>>1;pd(p);
    if(ql<=mid)update2(ls,l,mid,ql,qr,k);
    if(qr>mid)update2(rs,mid+1,r,ql,qr,k);
    pp2(p);
}
il void set2(int p,int l,int r,int pos,int k,int id){
    if(l==r)return t[p].Lp=k,t[p].id2=id,t[p].tg2=0,void();
    int mid=(l+r)>>1;pd(p);
    if(pos<=mid)set2(ls,l,mid,pos,k,id);
    else set2(rs,mid+1,r,pos,k,id);
    pp2(p);
}
il pt query2(int p,int l,int r,int ql,int qr){
    if(ql>qr||qr<l||r<ql)return {inf,0};
    if(ql<=l&&r<=qr)return {t[p].Lp,t[p].id2};
    int mid=(l+r)>>1;pt ans={inf,0};pd(p);
    if(ql<=mid)ans=min(ans,query2(ls,l,mid,ql,qr));
    if(qr>mid)ans=min(ans,query2(rs,mid+1,r,ql,qr));
    return ans;
}
il void rebuild(int u){
    pt tmp={inf,0};int h=son[u];
    if(h)tmp=min(query1(1,1,n,dfn[u],dfn[h]-1,0),query1(1,1,n,dfn[h]+si[h],dfn[u]+si[u]-1,0));
    else tmp=query1(1,1,n,dfn[u],dfn[u]+si[u]-1,0);
    if(tmp[0]>=inf/2)set2(1,1,n,dfn[u],inf,0);
    else set2(1,1,n,dfn[u],tmp[0]-2*dis(u),tmp[1]);
}
il void refresh(int x){
    while(top[x]!=1){
        int h=top[x],p=f[h];pt tmp={inf,0};
        rebuild(p);x=p;
    }
}
il int ask(int x){
    int ans=inf,dx=dis(x);
    pt tmp=query1(1,1,n,dfn[x],dfn[x]+si[x]-1,0);
    if(tmp[0]<inf/2)ans=min(ans,tmp[0]-dx);
    while(top[x]!=1){
        tmp=query2(1,1,n,dfn[top[x]],dfn[x]);
        if(tmp[0]<inf/2)ans=min(ans,tmp[0]+dx);
        int h=top[x],p=f[h];
        tmp=min(query1(1,1,n,dfn[p],dfn[h]-1,0),query1(1,1,n,dfn[h]+si[h],dfn[p]+si[p]-1,0));
        if(tmp[0]<inf)ans=min(ans,dx+tmp[0]-2*dis(p));
        x=f[top[x]];
    }
    tmp=query2(1,1,n,dfn[1],dfn[x]-1);
    if(tmp[0]<inf/2)ans=min(ans,tmp[0]+dx);
    return ans*2>=inf?-1:ans;
}
signed main(){
    ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
    cin>>n>>q;
    F(i,2,n){
        int u,v,w;cin>>u>>v>>w;
        g[u].push_back({v,w});
        g[v].push_back({u,w});
    }
    dfs1(1,0);dfs2(1,1);build(1,1,n);
    for(int op,u,v,w;q--;){
        cin>>op>>u;
        if(op==1){
            cout<<ask(u)<<"\n";
        }else if(op==2){
            flip(1,1,n,dfn[u],u);
            rebuild(u);refresh(u);
        }else{
            cin>>v>>w;
            if(d[u]<d[v])swap(u,v);
            update1(1,1,n,dfn[u],dfn[u]+si[u]-1,w-a[u]);
            update2(1,1,n,dfn[u],dfn[u]+si[u]-1,a[u]-w);
            a[u]=w;refresh(u);
        }
    }
    return 0;
}
```
