树剖。有两种移动方式，一种是走到相邻点的同一位置，或者走到当前点的另一位置。那么我们在处理答案的时候，处理 $lmax_i$，$rmax_i$ 和 $dis_{i,j}$ 来分别表示从左侧出发向右走的最大值，从右侧出发向左走的最大值和从左到右，也可以说从右到达左的距离和。

那么用线段树维护时，就可以快速计算，此时向右走有两种走法，一种是直接从 $u$ 走，另一种是从 $u$ 走到 $v$ 再走到目标；向左走同理。距离数组 $dis$ 可以从通过类似全源最短路求解。

这题有很多注意事项，首先在合并时注意不能合并空白节点，所以询问答案的时候合并顺序不能交换。第二，要写一个初始化函数，建树和修改的时候需要用。最后，平时树剖都是同时向上跳，但是我们要求顺序跳，所以还要给左侧翻转一下，具体看代码。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ls(x) (x << 1)
#define rs(x) ((x << 1) | 1)
#define inf 0x3f3f3f3f
int n,m;
struct node{
    int to;
    int next;
}e[200005];
int cnt;
int head[100005];
int dep[100005],top[100005];
int siz[100005],father[100005];
int son[100005];
int tot;
int dfn[100005],id[100005];
int a[100005][2];
struct segment{
    int lmax[2],rmax[2];
    int dis[2][2];
    segment(){
        for(int i=0;i<=1;i++){
            lmax[i] = rmax[i] = 0;
            for(int j=0;j<=1;j++){
                dis[i][j] = 0;
            }
        }
    }
    void create(int l,int r){//创建新节点，传参为左右是否能走
        int d = 2;
        int u = l,v = r;
        if(!l) d = u = -inf;//走不到
        if(!r) d = v = -inf;
        lmax[0] = rmax[0] = max(u,0);
        lmax[1] = rmax[1] = max(v,0);
        dis[0][0] = u;
        dis[1][1] = v;
        dis[0][1] = dis[1][0] = d;
    }
}tree[1600005];
segment merge(segment u,segment v){
    segment ans;
    for(int i=0;i<=1;i++){
        for(int j=0;j<=1;j++){
            ans.lmax[i] = max(ans.lmax[i],max(u.lmax[i],u.dis[i][j] + v.lmax[j]));
            ans.rmax[i] = max(ans.rmax[i],max(v.rmax[i],v.dis[j][i] + u.rmax[j]));
            ans.dis[i][j] = -inf;
            for(int k=0;k<=1;k++){
                ans.dis[i][j] = max(ans.dis[i][j],u.dis[i][k] + v.dis[k][j]);
            }
        }
    }
    return ans;
}
void pushup(int x){
    tree[x] = merge(tree[ls(x)],tree[rs(x)]);
}
void build(int l,int r,int x){
    if(l == r){
        tree[x].create(a[id[l]][0],a[id[l]][1]);
        return ;
    }
    int mid = (l + r) / 2;
    build(l,mid,ls(x));
    build(mid+1,r,rs(x));
    pushup(x);
}
void update(int q,int l,int r,int x,int k1,int k2){
    if(l == r){
        tree[x].create(k1,k2);
        return ;
    }
    int mid = (l + r) / 2;
    if(q <= mid) update(q,l,mid,ls(x),k1,k2);
    else update(q,mid+1,r,rs(x),k1,k2);
    pushup(x);
}
segment query(int ql,int qr,int l,int r,int x){
    if(ql <= l && r <= qr) return tree[x];
    int mid = (l + r) / 2;
    if(qr <= mid) return query(ql,qr,l,mid,ls(x));
    else if(ql > mid) return query(ql,qr,mid+1,r,rs(x));
    else return merge(query(ql,qr,l,mid,ls(x)),query(ql,qr,mid+1,r,rs(x)));
}
void swap_chain(segment &x){
    for(int i=0;i<=1;i++){
        swap(x.lmax[i],x.rmax[i]);
    }
    swap(x.dis[0][1],x.dis[1][0]);
}
int query_chain(int u,int v){
    segment ans1,ans2;
    while(top[u] != top[v]){
        if(dep[top[u]] > dep[top[v]]) ans1 = merge(query(dfn[top[u]],dfn[u],1,n,1),ans1);
        else ans2 = merge(query(dfn[top[v]],dfn[v],1,n,1),ans2);
        if(dep[top[u]] > dep[top[v]]) u = father[top[u]];
        else v = father[top[v]];
    }
    if(dep[u] > dep[v]) ans1 = merge(query(dfn[v],dfn[u],1,n,1),ans1);
    else ans2 = merge(query(dfn[u],dfn[v],1,n,1),ans2);
    swap_chain(ans1);
    segment ans = merge(ans1,ans2);
    return max(ans.lmax[0],ans.lmax[1]);
}
void add(int u,int v){
    e[++ cnt].to = v;
    e[cnt].next = head[u];
    head[u] = cnt;
}
void dfs1(int u,int fa){
    siz[u] = 1;
    dep[u] = dep[fa] + 1;
    father[u] = fa;
    for(int i=head[u];i;i=e[i].next){
        int v = e[i].to;
        if(v == fa) continue;
        dfs1(v,u);
        siz[u] += siz[v];
        if(siz[son[u]] < siz[v]) son[u] = v;
    }
}
void dfs2(int u,int ntop){
    top[u] = ntop;
    dfn[u] = ++ tot;
    id[tot] = u;
    if(son[u]) dfs2(son[u],ntop);
    for(int i=head[u];i;i=e[i].next){
        int v = e[i].to;
        if(v == son[u] || v == father[u]) continue;
        dfs2(v,v);
    }
}
int main(){
    cin >> n >> m;
    for(int i=1;i<n;i++){
        int u,v;
        cin >> u >> v;
        add(u,v);
        add(v,u);
    }
    for(int i=1;i<=n;i++){
        char c1,c2;
        cin >> c1 >> c2;
        if(c1 == '.') a[i][0] = 1;
        else a[i][0] = 0;
        if(c2 == '.') a[i][1] = 1;
        else a[i][1] = 0;
    }
    dfs1(1,0);
    dfs2(1,1);
    build(1,n,1);
    while(m --){
        char op;
        int u;
        cin >> op >> u;
        if(op == 'C'){
            char c1,c2;
            cin >> c1 >> c2;
            if(c1 == '.') a[u][0] = 1;
            else a[u][0] = 0;
            if(c2 == '.') a[u][1] = 1;
            else a[u][1] = 0;
            update(dfn[u],1,n,1,a[u][0],a[u][1]);
        }else{
            int v;
            cin >> v;
            cout << query_chain(u,v) << "\n";
        }
    }
    return 0;
}
```
