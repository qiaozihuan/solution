### 题意：
给定一棵 $n$ 个节点的无根树，你可以做若干次操作，每次操作选择两个**还未选过的**叶子节点，将它们之间的路径上的边清扫，代价为路径上边的个数，求清扫完所有边的最小代价。

### 题目分析：
首先由于需要覆盖所有边，那么每个叶子节点都至少需要选一遍。但由于每个叶子节点只能选一次，要两两配对那么叶子节点数就一定为偶数，否则就无解直接输出 $-1$。我们现在考虑怎么求这个最小代价，我们对于每条边来考虑有多少条路径会经过它。我们考虑一个子树内至少有一个叶子节点连向子树外的叶子节点，不然这个子树的根和其父亲的连边一定不会被经过，这条边被经过的次数即为这棵子树内的叶子节点与子树外的叶子节点的配对数。其它叶子节点一定在子树内两两配对是最优的。那么若子树内叶子节点个数为奇数就会向外配对一个点，子树根与其父亲的边会被经过一次，贡献为 $1$。若为偶数则有两个点向外配对，边被经过两次，贡献为 $2$。

那么我们将边被经过的次数映射到其两端深度更深的点上，即可将问题转化为求除根节点 $1$ 外有多少个点的子树内有奇数个叶子节点有多少个有偶数个叶子节点。初始状态我们直接将叶子节点标记深搜统计一下即可。现在要增加节点，求增加后的答案。

我们考虑增加节点会对奇偶性产生什么影响。由于增加的点一定是叶子节点，新增的边都有一的贡献，我们只需求出答案最后加上 $d$ 即可。那么我们分两类考虑，第一种是它接在原来是叶子节点的点上，第一次接的时候不会增加叶子节点个数就不会修改奇偶性。以后再接的时候就会改变所有包含该点的子树的奇偶性。第二种就是接在非叶子节点上，一定增加叶子节点个数，就会改变奇偶性。我们不难发现改变奇偶性的部分都是根节点到更新点的一条链，我们直接树链剖分维护即可。注意每次修改独立，算完后要将修改过的还原。

### 代码：
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1e5+10;
#define lc p<<1
#define rc p<<1|1
int n,q,dep[N],dfn[N],son[N],siz[N],sum[N],top[N],f[N],id[N],d,cnt=0;
map<int,bool> mp;
vector<int> g[N];
bool vis[N];
inline void dfs1(int now,int fa){
    dep[now]=dep[fa]+1;
    siz[now]=1;
    sum[now]=vis[now];
    f[now]=fa;
    for(auto to:g[now]){
        if(to==fa) continue;
        dfs1(to,now);
        siz[now]+=siz[to];
        sum[now]+=sum[to];
        if(siz[to]>siz[son[now]]) son[now]=to;
    }
}
inline void dfs2(int now,int fa,int tp){
    top[now]=tp;
    dfn[now]=++cnt;
    id[cnt]=now;
    if(son[now]) dfs2(son[now],now,tp);
    for(auto to:g[now]){
        if(to==fa || to==son[now]) continue;
        dfs2(to,now,to);
    }
}
struct node{
    int l,r,sumo,sume,add;
}tree[N*4];
inline void push_up(int p){
    tree[p].sume=tree[lc].sume+tree[rc].sume;
    tree[p].sumo=tree[lc].sumo+tree[rc].sumo;
}
inline void build(int p,int l,int r){
    tree[p]={l,r,0,0,0};
    if(l==r){
        if(id[l]==1) return;
        if(sum[id[l]]%2==1) tree[p].sume=1;
        else tree[p].sumo=1;
        return;
    } 
    int mid=(l+r)>>1;
    build(lc,l,mid);
    build(rc,mid+1,r);
    push_up(p);
}
inline void push_down(int p){
    if(tree[p].add){
        tree[lc].add^=1;
        tree[rc].add^=1;
        swap(tree[lc].sume,tree[lc].sumo);
        swap(tree[rc].sume,tree[rc].sumo);
        tree[p].add=0;
    }
}
inline void update(int p,int l,int r){
    if(l<=tree[p].l && tree[p].r<=r){
        tree[p].add^=1;
        swap(tree[p].sume,tree[p].sumo);
        return;
    }
    push_down(p);
    if(tree[lc].r>=l) update(lc,l,r);
    if(tree[rc].l<=r) update(rc,l,r);
    push_up(p);
}
inline void pathupdate(int u,int v){
    while(top[u]!=top[v]){
        int tu=top[u],tv=top[v];
        if(dep[tu]<dep[tv]) swap(u,v),swap(tu,tv);
        update(1,dfn[tu],dfn[u]);
        u=f[tu];
    }
    if(dep[u]>dep[v]) swap(u,v);
    update(1,dfn[u],dfn[v]);
}
signed main(){
    cin.tie(0);cout.tie(0);
    ios::sync_with_stdio(false);
    cin>>n>>q;
    for(int i=1,u,v;i<=n-1;i++){
        cin>>u>>v;
        g[u].push_back(v);
        g[v].push_back(u);
    }
    int tot=0;
    for(int i=1;i<=n;i++) if(g[i].size()==1) vis[i]=1,tot++;
    dfs1(1,0);dfs2(1,0,1);
    build(1,1,n);
    while(q--){
        cin>>d;
        int dot;
        vector<int> up;
        mp.clear();
        int ntot=tot;
        for(int i=0;i<d;i++){
            cin>>dot;
            if(vis[dot] && !mp[dot]){
                mp[dot]=1;
                continue;
            } 
            ntot++;
            pathupdate(1,dot);
            up.push_back(dot);
        }
        int ans=tree[1].sume+tree[1].sumo*2;
        if(ntot%2==0) cout<<ans+d<<'\n';
        else cout<<-1<<'\n';
        for(auto now:up) pathupdate(1,now);
    }
    return 0;
}
```
