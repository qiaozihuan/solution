我们定义 $p_x$ 为 $x$ 到其父亲的边的边权。

首先，每次指令一都会给一棵子树中的点加上它到目标点的路径长度，显然如果直接加是不好加的，所以考虑差分。这时针对指令一，我们可以分类讨论：

 1. $y$ 不在 $x$ 的子树中，那么 $x$ 的子树中除 $x$ 外每个点都会在父亲的增加的值的基础上再加上 $w_x$。因此按照差分，子树中除 $x$ 外每个点要加 $1$。但是我们还要给 $x$ 增加基础值，即 $x$ 到 $y$ 的距离，这个值不可以和差分值混用，所以我们开两个值，一个记录差分，一个记录单点增加。后文定义 $x$ 号点的差分值为 $k_x$，基础值为 $b_x$。

 2. $y$ 在 $x$ 的子树中，那么只有 $y$ 到 $x$ 的路径上的点和第一种情况不同：其增加值相比父亲减少了 $w_x$。那么差分值即为 $-1$。因此只需在第一种情况上稍作改动，额外修改 $y$ 到 $x$ 路径上的点的差分值即可。

然后是统计答案环节，如何统计子树中的答案？

我们设 $x$ 的子树大小为 $siz_x$。

单点 $x$ 的答案即为 $\sum_{i \in L_{1,x}} k_i \times w_i + b_i$。

上式中的 $L_{1,x}$ 代表从 $1$ 到 $x$ 的路径经过的点集。

我们可以发现，计算在 $x$ 的子树中的每个点的答案时，出现在上式中的 $i$ 可以分为两种：

 1. $ i \in L_{1,x}$，此时 $i$ 被计算了 $siz_x$ 次。答案为所有该类型的 $i$ 的 $k_i \times p_i + b_i$ 之和。

 2. $i$ 为 $x$ 的子树中除 $x$ 之外的点，此时 $i$ 被计算了 $siz_i$ 次，该点贡献的答案为：$siz_i \times p_i \times k_i + siz_i \times b_i$。

为了快速统计答案，我们需要维护路径和子树中的答案，考虑树链剖分加线段树实现。那么线段树维护四个值：区间增加的差分值 $k_i$，区间增加的基础值 $b_i$，区间的 $sum_1 = \sum{k_i \times p_i + b_i}$，区间的 $sum_2 = \sum{siz_i \times p_i \times k_i + siz_i \times b_i}$。

显然，通过维护区间的 $\sum{siz_i}$，$\sum{p_i}$ 和 $\sum{p_i \times siz_i}$ 即可在每次进行区间修改时维护区间的 $sum_1,sum_2$。

由此，题目流程就比较清晰了。

```cpp
#include<iostream>
#include<cstdio>
#include<vector>
#define int long long
#define PII pair<int,int>
using namespace std;
struct node{
    int k,b,sum1,sum2;
}tr[2000005];
int n,q,f[500005],len[500005],dep[500005],siz[500005],son[500005],top[500005],dfn[500005],nfd[500005],tot,p[500005],psum[500005],sizsum[500005],psizsum[500005];
vector<PII>s[500005];
void dfs(int x,int fa){
    dep[x]=dep[fa]+1;siz[x]=1;
    for(int i=0;i<s[x].size();i++){
        int y=s[x][i].first,w=s[x][i].second;
        if(y==fa) continue;
        len[y]=len[x]+w;dfs(y,x);siz[x]+=siz[y];
        if(siz[y]>siz[son[x]]) son[x]=y;
    }
}
void dfs2(int x,int fa,int tp){
    top[x]=tp;dfn[x]=++tot;nfd[tot]=x;
    if(son[x]) dfs2(son[x],x,tp);
    for(int i=0;i<s[x].size();i++){
        int y=s[x][i].first,w=s[x][i].second;
        if(y==fa||y==son[x]) continue;
        dfs2(y,x,y);
    }
}
void pushup(node &x,node y,node z){
    x.sum1=y.sum1+z.sum1;
    x.sum2=y.sum2+z.sum2;
}
void pushdown(int k,int l,int r,int mid){
    tr[k*2].k+=tr[k].k;tr[k*2+1].k+=tr[k].k;
    tr[k*2].b+=tr[k].b;tr[k*2+1].b+=tr[k].b;
    tr[k*2].sum1+=(psum[mid]-psum[l-1])*tr[k].k+tr[k].b*(mid-l+1);
    tr[k*2+1].sum1+=(psum[r]-psum[mid])*tr[k].k+tr[k].b*(r-mid);
    tr[k*2].sum2+=(psizsum[mid]-psizsum[l-1])*tr[k].k+tr[k].b*(sizsum[mid]-sizsum[l-1]);
    tr[k*2+1].sum2+=(psizsum[r]-psizsum[mid])*tr[k].k+tr[k].b*(sizsum[r]-sizsum[mid]);
    tr[k].k=0;tr[k].b=0;
}
void update(int k,int l,int r,int x,int y,int v1,int v2){
    if(r<x||l>y) return;
    if(x<=l&&r<=y){
        tr[k].k+=v1;tr[k].b+=v2;
        tr[k].sum1+=(psum[r]-psum[l-1])*v1+v2*(r-l+1);
        tr[k].sum2+=(psizsum[r]-psizsum[l-1])*v1+v2*(sizsum[r]-sizsum[l-1]);
        return;
    }
    int mid=(l+r)/2;
    pushdown(k,l,r,mid);
    update(k*2,l,mid,x,y,v1,v2);update(k*2+1,mid+1,r,x,y,v1,v2);
    pushup(tr[k],tr[k*2],tr[k*2+1]);
}
node query(int k,int l,int r,int x,int y){
    if(r<x||l>y) return {0,0,0,0};
    if(x<=l&&r<=y) return tr[k];
    int mid=(l+r)/2;
    pushdown(k,l,r,mid);
    node res={0,0,0,0};
    pushup(res,query(k*2,l,mid,x,y),query(k*2+1,mid+1,r,x,y));
    return res;
}
int getlca(int x,int y){
    while(top[x]!=top[y]){
        if(dep[top[x]]>dep[top[y]]) x=f[top[x]];
        else y=f[top[y]];
    }
    if(dep[x]>dep[y]) swap(x,y);
    return x;
}
void jump1(int x,int y,int v){
    while(top[y]!=top[x]) update(1,1,n,dfn[top[y]],dfn[y],v,0),y=f[top[y]];
    update(1,1,n,dfn[x],dfn[y],v,0);
}
int jump2(int x,int y){
    int res=0;
    while(top[y]!=top[x]) res+=query(1,1,n,dfn[top[y]],dfn[y]).sum1,y=f[top[y]];
    res+=query(1,1,n,dfn[x],dfn[y]).sum1;
    return res;
}
signed main(){
    ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
    cin>>n>>q;
    for(int i=2;i<=n;i++){
        int w;cin>>f[i]>>w;p[i]=w;
        s[i].push_back({f[i],w});
        s[f[i]].push_back({i,w});
    }
    dfs(1,0);dfs2(1,0,1);
    for(int i=1;i<=n;i++){
        psum[i]=psum[i-1]+p[nfd[i]];
        sizsum[i]=sizsum[i-1]+siz[nfd[i]];
        psizsum[i]=psizsum[i-1]+siz[nfd[i]]*p[nfd[i]];
    }
    while(q--){
        int op,x,y;cin>>op>>x;
        if(op==1){
            cin>>y;
            int k=getlca(x,y),dist=len[x]+len[y]-2*len[k];
            if(dfn[x]<=dfn[y]&&dfn[x]+siz[x]-1>=dfn[y]){
                update(1,1,n,dfn[x],dfn[x]+siz[x]-1,1,0);
                update(1,1,n,dfn[x],dfn[x],1,dist);
                jump1(x,y,-2);
            }else{
                update(1,1,n,dfn[x],dfn[x]+siz[x]-1,1,0);
                update(1,1,n,dfn[x],dfn[x],-1,0);
                update(1,1,n,dfn[x],dfn[x],0,dist);
            }
        }else{
            int u=jump2(1,x),v=query(1,1,n,dfn[x]+1,dfn[x]+siz[x]-1).sum2;
            cout<<u*siz[x]+v<<endl;
        }
    }
    return 0;
}
```
