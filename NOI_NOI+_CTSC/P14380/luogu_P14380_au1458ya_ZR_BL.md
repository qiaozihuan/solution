### 思路：

对于一颗虚树，点 $u$ 是必需保留的点当且仅当 $u$ 是叶子（无根树）。

在有根树上，根 $rt$ 需要保留当且仅当 $rt$ 只有一个子树内存在关键点。

通过以下方式维护：

对每个 $i$ 找到 $i$ 右侧第一个在 $i$ 子树内的点 $nxt_i$，当 $nxt_i$ 加入时 $i$ 不再作为叶子。（树上启发式合并）

当存在两个不在 $i$ 的同一个儿子子树的点时，$i$ 不再作为根。

如果 $nxt_i$ 不等于 $i+1$，那么加入 $nxt_i$ 时 $i$ 不再合法。

如果 $nxt_i = i+1$，找到右侧第一个**不在** $nxt_i$ 所属的 $i$ 的儿子（$nxt_i$ 深度最浅的在 $i$ 子树内的祖先）子树内的点 $x$，加入 $x$ 时 $i$ 不再合法。（线段树二分）

$i$ 左侧同理找到 $lst_i$。

扫描线，历史和，单点修改，区间查。

时间复杂度 $O((n+q)\log n)$。

```cpp
struct tree{
    int mn[M<<2],mx[M<<2],lazy[M<<2];
    void up(int p){
        mn[p]=min(mn[p<<1],mn[p<<1|1]);
        mx[p]=max(mx[p<<1],mx[p<<1|1]);
    }
    void down(int p){
        if(!lazy[p])return;
        mn[p<<1]=mn[p<<1|1]=mx[p<<1]=mx[p<<1|1]=lazy[p<<1]=lazy[p<<1|1]=lazy[p];
        lazy[p]=0;
    }
    void build(int p,int l,int r){
        lazy[p]=0;
        if(l==r){mn[p]=mx[p]=dfn[l];return;}
        build(p<<1,l,mid),build(p<<1|1,mid+1,r);up(p);
    }
    void upd(int p,int l,int r,int x,int y,int val){
        if(x<=l&&r<=y){lazy[p]=mn[p]=mx[p]=val;return;}
        down(p);
        if(x<=mid)upd(p<<1,l,mid,x,y,val);
        if(y>mid)upd(p<<1|1,mid+1,r,x,y,val);
        up(p);
    }
    int askr(int p,int l,int r,int x,int y){
        if(l==r)return l;
        down(p);
        if(x<=mn[p]&&mx[p]<=y)return r+1;
        if(x<=mn[p<<1]&&mx[p<<1]<=y)return askr(p<<1|1,mid+1,r,x,y);
        return askr(p<<1,l,mid,x,y);
    }
    int askl(int p,int l,int r,int x,int y){
        if(l==r)return l;
        down(p);
        if(x<=mn[p]&&mx[p]<=y)return 0;
        if(x<=mn[p<<1|1]&&mx[p<<1|1]<=y)return askl(p<<1,l,mid,x,y);
        return askl(p<<1|1,mid+1,r,x,y);
    }
}tr1;
struct SGT{
    int c[M<<2],lazy[M<<2],sum[M<<2];
    void up(int p){
        c[p]=c[p<<1]+c[p<<1|1];
        sum[p]=sum[p<<1]+sum[p<<1|1];
    }
    void down(int p){
        sum[p<<1]+=c[p<<1]*lazy[p];
        sum[p<<1|1]+=c[p<<1|1]*lazy[p];
        lazy[p<<1]+=lazy[p],lazy[p<<1|1]+=lazy[p];
        lazy[p]=0;
    }
    void add(int p,int l,int r,int x){
        if(l==r){c[p]=1;return;}
        down(p);
        if(x<=mid)add(p<<1,l,mid,x);
        else add(p<<1|1,mid+1,r,x);
        up(p);
    }
    void upd(int p,int l,int r,int x,int y,int val){
        if(x<=l&&r<=y){
            sum[p]+=c[p]*val;
            lazy[p]+=val;
            return;
        }
        down(p);
        if(x<=mid)upd(p<<1,l,mid,x,y,val);
        if(y>mid)upd(p<<1|1,mid+1,r,x,y,val);
        up(p);
    }
    int ask(int p,int l,int r,int x,int y){
        if(x<=l&&r<=y)return sum[p];
        int res=0;down(p);
        if(x<=mid)res+=ask(p<<1,l,mid,x,y);
        if(y>mid)res+=ask(p<<1|1,mid+1,r,x,y);
        return res;
    }
    void del(int p,int l,int r,int x){
        if(l==r){c[p]=0;return;}
        down(p);
        if(x<=mid)del(p<<1,l,mid,x);
        else del(p<<1|1,mid+1,r,x);
        up(p);
    }
}tr2;
void merge(set<int>&st1,set<int>&st2){
    if(st2.size()>st1.size())swap(st1,st2);
    for(int x:st2)st1.insert(x);
}
void dfs_t(int x,int fx){
    siz[x]=1,dfn[x]=++num;mp[num]=x;fa[x][0]=fx;dep[x]=dep[fx]+1;
    for(int y:e[x])if(y^fx)dfs_t(y,x),siz[x]+=siz[y],merge(st[x],st[y]);
    auto it=st[x].lower_bound(x);
    nxt[x]=(it==st[x].end()?inf:(*it));
    lst[x]=(it==st[x].begin()?0:(*(--it)));
    st[x].insert(x);
}
int calc(int x,int fx){
    for(int i=20;~i;i--)if(dep[fa[x][i]]>dep[fx])x=fa[x][i];
    return x;
}
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0);cout.tie(0);
    cin>>n>>q;
    for(int i=1;i<n;i++)cin>>x>>y,e[x].ek(y),e[y].ek(x);
    dfs_t(1,0);tr1.build(1,1,n);
    for(int i=1;i<=20;i++)
        for(int j=1;j<=n;j++)
            fa[j][i]=fa[fa[j][i-1]][i-1];
    for(int i=1;i<n;i++){
        if(nxt[i]==i+1){
            x=calc(nxt[i],i);
            tr1.upd(1,1,n,1,i,dfn[x]);
            nxt[i]=tr1.askr(1,1,n,dfn[x],dfn[x]+siz[x]-1);
        }
        if(nxt[i]<=n)g[nxt[i]].emplace_back(i);
    }
    tr1.build(1,1,n);
    for(int i=n;i>1;i--)
        if(lst[i]==i-1){
            x=calc(lst[i],i);
            tr1.upd(1,1,n,i,n,dfn[x]);
            lst[i]=tr1.askl(1,1,n,dfn[x],dfn[x]+siz[x]-1);
        }
    for(int i=1;i<=q;i++)cin>>x>>y,ask[y].ek(x,i);
    for(int i=1;i<=n;i++){
        tr2.add(1,1,n,i);
        for(int x:g[i])tr2.del(1,1,n,x);
        tr2.upd(1,1,n,lst[i]+1,i,1);
        for(pl x:ask[i])ans[x.se]=tr2.ask(1,1,n,x.fi,i);
    }
    for(int i=1;i<=q;i++)cout<<ans[i]<<"\n";
    return 0;
}

```
