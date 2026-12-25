应该算是套路题，场上线段树写挂调了 2h。/tuu

如果把新图建出来肯定没前途。我们考虑直接找最大的前 $n-1$ 条边。

假设可以是树的直径端点的点的集合为 $S$，则前 $|S|-1$ 条边一定连接起了这些点。接下来的边一定形如 $(a,x),x\in S$。因为如果有没有连接到 $S$ 内的点的边，那么这个点应该在之前就被更长的边选过了，矛盾。

则我们换根 dp 找出点 $i$ 到其它点的最长距离 $dis_i$，那么答案即为 $\sum_{i=1}^ndis_i-\max_{i=1}^ndis_i$。

考虑在加点时用线段树动态维护。维护树的中心（一或两个点），每次新加入的点 $a$ 连出的最长边如果大于直径则移动树的中心：

* 如果有两个中心 $x,y$，删去远离 $a$ 的那个，并且将删去的点那一侧的子树 $dis$ 加 $1$。
* 如果有一个中心 $x$，加入与 $x$ 相邻且离 $a$ 最近的点，并且将 $x$ 那一侧的子树 $dis$ 加 $1$。

发现相当与子树加或子树外加，可以使用下标为 dfs 序的线段树维护 $dis$ 最大值与和。

实现时先把新的点也算入 dfs 序，在线段树上不修改还没有被加入的点。求 lca 和某个节点在哪个子树均使用倍增。时间复杂度 $O(n\log n)$。

但是确实不是很好写。场上 4.4k 的代码：

```cpp
const int N=400005;
vector<int>e[N];
int n,q,q1[N];
int siz[N],dfn[N],fa[N],dep[N],dc=0,id[N],kfa[20][N];
il void dfs(int x,int f){
    siz[x]=1,fa[x]=f,dep[x]=dep[f]+1,dfn[x]=++dc,id[dc]=x,kfa[0][x]=f;
    for(int y:e[x])if(y!=f)dfs(y,x),siz[x]+=siz[y];
}

il int lca(int x,int y){
    if(dep[x]<dep[y])swap(x,y);
    int c=dep[x]-dep[y];
    forbk(k,19,0)if((1<<k)<=c)c-=1<<k,x=kfa[k][x];
    if(x==y)return x;
    forbk(k,19,0)if(kfa[k][x]!=kfa[k][y])x=kfa[k][x],y=kfa[k][y];
    return fa[x];
}
il int getch(int x,int rt){
    int c=dep[x]-dep[rt]-1;
    forbk(k,19,0)if((1<<k)<=c)c-=1<<k,x=kfa[k][x];
    return x;
}

struct Mx{
    int a1,a2;
    il void add(int x){
        if(x>a1)a2=a1,a1=x;
        else if(x>a2)a2=x;
    }
    il int qry(int x){return (a1==x)?a2:a1;}
}d1[N];
int mxd[N];
il void init1(int x){
    d1[x].a1=d1[x].a2=0;
    for(int y:e[x])if(y!=fa[x]&&y<=n)init1(y),d1[x].add(d1[y].a1+1);
}
il void init2(int x){
    mxd[x]=d1[x].a1;
    for(int y:e[x])if(y!=fa[x]&&y<=n){
        d1[y].add(d1[x].qry(d1[y].a1+1)+1);
        init2(y);
    }
}

struct SegT{
    int mx[N*4],lz[N*4],cnt[N*4];ll sum[N*4];
    il void pup(int x){mx[x]=max(mx[x<<1],mx[x<<1|1]),sum[x]=sum[x<<1]+sum[x<<1|1],cnt[x]=cnt[x<<1]+cnt[x<<1|1];}
    il void pdown(int x){
        if(!lz[x])return;
        lz[x<<1]+=lz[x],lz[x<<1|1]+=lz[x],mx[x<<1]+=lz[x],mx[x<<1|1]+=lz[x];
        if(!cnt[x<<1])mx[x<<1]=0;if(!cnt[x<<1|1])mx[x<<1|1]=0;
        sum[x<<1]+=1ll*lz[x]*cnt[x<<1],sum[x<<1|1]+=1ll*lz[x]*cnt[x<<1|1],lz[x]=0;
    }
    il void build(int x,int l,int r){
        if(l==r)return mx[x]=sum[x]=mxd[id[l]],cnt[x]=id[l]<=n,void();int mid=(l+r)>>1;
        build(x<<1,l,mid),build(x<<1|1,mid+1,r),pup(x);
    }
    il void upd(int x,int l,int r,int bg,int ed,int v){
        if(bg<=l&&r<=ed)return cnt[x]?(mx[x]+=v,sum[x]+=1ll*v*cnt[x]):0,lz[x]+=v,void();int mid=(l+r)>>1;pdown(x);
        if(bg<=mid)upd(x<<1,l,mid,bg,ed,v);if(mid<ed)upd(x<<1|1,mid+1,r,bg,ed,v);pup(x);
    }
    il void open(int x,int l,int r,int p,int v){
        if(l==r)return mx[x]=sum[x]=v,cnt[x]=1,void();int mid=(l+r)>>1;pdown(x);
        p<=mid?open(x<<1,l,mid,p,v):open(x<<1|1,mid+1,r,p,v),pup(x);
    }
    il int qry(int x,int l,int r,int p){
        if(l==r)return sum[x];int mid=(l+r)>>1;pdown(x);
        return p<=mid?qry(x<<1,l,mid,p):qry(x<<1|1,mid+1,r,p);
    }
}ds;
il void addt(int x,int v){ds.upd(1,1,n+q,dfn[x],dfn[x]+siz[x]-1,v);}//,cerr<<"add "<<x<<' '<<dfn[x]<<' '<<dfn[x]+siz[x]-1<<'\n'

signed main(){
    n=read(),q=read();
    int x,y;
    forto(i,2,n)x=read(),y=read(),e[x].eb(y),e[y].eb(x);
    forto(i,1,q)q1[i]=read(),e[n+i].eb(q1[i]),e[q1[i]].eb(n+i);
    dfs(1,0),init1(1),init2(1);
    forto(k,1,19)forto(i,1,n+q)kfa[k][i]=kfa[k-1][kfa[k-1][i]];
    ds.build(1,1,n+q),printf("%lld\n",ds.sum[1]-ds.mx[1]);
    int dia=ds.mx[1],rtv=0x3f3f3f3f;vector<int>rt;
    forto(i,1,n){
        if(mxd[i]<rtv)rtv=mxd[i],rt.clear();
        if(mxd[i]==rtv)rt.eb(i);
    }
    int l,d,z;
    // cerr<<"rt ";for(int x:rt)cerr<<x<<' ';cerr<<'\n';
    // forto(k,1,n+q)cerr<<ds.qry(1,1,n+q,k)<<' ';cerr<<'\n';
    forto(i,1,q){
        if(rt.size()==1){
            x=rt[0],y=n+i,l=lca(x,y);
            d=dep[x]+dep[y]-2*dep[l]+dia/2;
            if(d>dia){
                dia=d;
                if(l==x)z=getch(y,l),addt(1,1),addt(z,-1),rt.eb(z);
                else addt(x,1),rt.eb(fa[x]);
            }
            ds.open(1,1,n+q,dfn[n+i],d);
        }else{
            x=rt[0],y=rt[1],z=n+i;if(dep[x]>dep[y])swap(x,y);
            l=lca(y,z),d=dep[y]+dep[z]-2*dep[l]+dia/2+1;if(l!=y)d--;
            if(d>dia){
                dia=d;
                if(l==y)addt(1,1),addt(y,-1),rt.clear(),rt.eb(y);
                else rt.clear(),rt.eb(x),addt(y,1);
            }
            ds.open(1,1,n+q,dfn[n+i],d);
        }
        // cerr<<"rt "<<dia<<": ";for(int x:rt)cerr<<x<<' ';cerr<<'\n';
        // forto(k,1,n+q)cerr<<ds.qry(1,1,n+q,k)<<' ';cerr<<'\n';
        printf("%lld\n",ds.sum[1]-ds.mx[1]);
    }
    return 0;
}
```
