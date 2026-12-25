验题人题解。

### 题面展示

有一张 $n$ 个点，$m$ 条边的无向**连通图**，点有点权。

接下来有 $t$ 个事件发生，每个事件是以下三个中的一个：

- 给定 $q$ 个关键点，你需要删掉一个非关键点使得 $q$ 个关键点之间不连通。问删除的这个点的点权最小是多少。如果不存在这样的点，回答 `-1`。

- 给定 $q$ 个关键点，你需要删掉一个非关键点使得 $q$ 个关键点之间不连通。问所有可以删除的点的点权之和。如果不存在这样的点，回答 `-1`。

- 改变某个点的点权。

询问之间互相独立，询问不改变图的结构。

> 一张图的给定若干个点之间不连通，当且仅当给定的某两个点之间不存在路径。

### 解题思路

前置知识：圆方树、树链剖分。

推荐阅读：[【算法学习】圆方树](https://blog.csdn.net/weixin\_30525825/article/details/99786999)。

对于原图，求出所有的点双连通分量。对于每个点双建立一个“方点”，删除原有的边，让所有的点连向它所在的**所有点双对应的“方点”**。原本的点称为“原点”，这样建立出来的树称为“圆方树”。

**性质 1** 对于一次询问，在圆方树上找到包含所有关键点的最小连通块，这个连通块中的所有非关键的圆点就是原图中可以删除的点。

令圆点的权值为它们在原图上的权值，方点的权值为 $(\infty,0)$（在第一问中为 $\infty$，在第二问中为 $0$）。则题目变为在一棵树上：

- 求若干个点所在最小连通块的点权最小值。
- 求若干个点所在最小连通块的点权和。
- 修改某个点的权值。

**性质 2** 将树上的 $k$ 个关键点按照 dfs 序排序，那么 $(a_1,a_2),(a_2,a_3),\dots,(a_{k-1},a_k),(a_k,a_1)$ 这 $k$ 条路径会覆盖这 $k$ 个关键点所在最小连通块的每条边至少两次。

因此考虑上树链剖分维护。单点修改随便做。在询问时，先将所有关键点的权值变为 $(\infty,0)$，**询问完再恢复原状**。然后，如果询问的是最小值，分别询问那 $k$ 条路径的最小值取较小的即可；如果询问的是和，分别询问那 $k$ 条路径的点权和加起来除以二即可，算重的点权值都是 $0$。

### 代码展示

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int n,m,a[200005];
struct Graph{
    int h[1000005],e[1000005],ne[1000005],idx;
    void add(int u,int v){
        e[++idx]=v;
        ne[idx]=h[u];
        h[u]=idx;
    }
}G,T;
int dfn[200005],low[200005],tim;
int stk[200005],stktop;
int sdn,bel[200005];
void tarjan(int u){
    dfn[u]=low[u]=++tim;
    stk[++stktop]=u;
    for (int i=G.h[u];i;i=G.ne[i]){
        int v=G.e[i];
        if (!dfn[v]){
            tarjan(v);
            if (low[v]==dfn[u]){
                ++sdn;
                while (stktop&&stk[stktop]!=v){
                    T.add(stk[stktop],sdn);
                    T.add(sdn,stk[stktop]);
                    --stktop;
                }
                --stktop;
                T.add(v,sdn);
                T.add(sdn,v);
                T.add(u,sdn);
                T.add(sdn,u);
            }
            else low[u]=min(low[u],low[v]);
        }
        else{
            low[u]=min(low[u],dfn[v]);
        }
    }
}
int dep[1000005],son[1000005],siz[1000005],f[1000005];
void dfs1(int u,int fa){
    siz[u]=1;dep[u]=dep[fa]+1;f[u]=fa;
    for (int i=T.h[u];i;i=T.ne[i]){
        int v=T.e[i];
        if (v==fa)continue;
        dfs1(v,u);
        siz[u]+=siz[v];
        if (siz[v]>siz[son[u]])son[u]=v;
    }
}
int top[1000005],DFN[1000005],ID[1000005],TIM;
void dfs2(int u,int t){
    top[u]=t;
    DFN[++TIM]=u;ID[u]=TIM;
    if (son[u])dfs2(son[u],t);
    for (int i=T.h[u];i;i=T.ne[i]){
        int v=T.e[i];
        if (v==f[u])continue;
        if (v==son[u])continue;
        dfs2(v,v);
    }
}
struct node{
    int l,r,mn,sum;
}t[4000005];
void build(int rt,int l,int r){
    t[rt].l=l,t[rt].r=r;t[rt].mn=1e18,t[rt].sum=0;
    if (l==r){
        return;
    }
    int mid=(l+r)/2;
    build(rt*2,l,mid);
    build(rt*2+1,mid+1,r);
}
void modify(int rt,int k,int x,int y){
    if (t[rt].l>k||t[rt].r<k)return;
    if (t[rt].l==t[rt].r){
        t[rt].mn=x;
        t[rt].sum=y;
        return;
    }
    modify(rt*2,k,x,y);
    modify(rt*2+1,k,x,y);
    t[rt].mn=min(t[rt*2].mn,t[rt*2+1].mn);
    t[rt].sum=t[rt*2].sum+t[rt*2+1].sum;
}
int sum(int rt,int l,int r){
    if (t[rt].l>r||t[rt].r<l)return 0;
    if (t[rt].l>=l&&t[rt].r<=r)return t[rt].sum;
    return sum(rt*2,l,r)+sum(rt*2+1,l,r);
}
int getmin(int rt,int l,int r){
    if (t[rt].l>r||t[rt].r<l)return 1e18;
    if (t[rt].l>=l&&t[rt].r<=r)return t[rt].mn;
    return min(getmin(rt*2,l,r),getmin(rt*2+1,l,r));
}
int A[1000005],temp[1000005];
bool CMP(int a,int b){
    return ID[a]<ID[b];
}
int pathmin(int u,int v){
    int ans=1e18;
    while (top[u]!=top[v]){
        if (dep[top[u]]<dep[top[v]])swap(u,v);
        ans=min(ans,getmin(1,ID[top[u]],ID[u]));
        u=f[top[u]];
        
    }
    if (dep[u]>dep[v])swap(u,v);
    ans=min(ans,getmin(1,ID[u],ID[v]));
    return ans;
}

int pathsum(int u,int v,int flag){
    int ans=0;
    while (top[u]!=top[v]){
        if (dep[top[u]]<dep[top[v]])swap(u,v);
        ans+=sum(1,ID[top[u]],ID[u]);
        u=f[top[u]];
    }
    if (dep[u]>dep[v])swap(u,v);
    if (u==v&&!flag)return ans;
    ans+=sum(1,ID[u]+1,ID[v]);
    if (flag)ans+=2*sum(1,ID[u],ID[u]);
    return ans;
}
signed main(){
    cin>>n>>m;
    for (int i=1;i<=n;i++){
        cin>>a[i];
    }
    for (int i=1;i<=m;i++){
        int u,v;cin>>u>>v;
        G.add(u,v),G.add(v,u);
    }
    sdn=n;
    tarjan(1);
    dfs1(1,0);
    dfs2(1,1);
    int Q;cin>>Q;
    build(1,1,sdn);
    for (int i=1;i<=n;i++){
        modify(1,ID[i],a[i],a[i]);
    }
    int Sum=0;
    while (Q--){
        int op;cin>>op;
        if (op==1){
            int q;cin>>q;
            Sum+=q;
            for (int i=1;i<=q;i++)cin>>A[i];
            sort(A+1,A+1+q,CMP);
            int ans=1e18;
            for (int i=1;i<=q;i++){
                temp[i]=sum(1,ID[A[i]],ID[A[i]]);
                modify(1,ID[A[i]],1e18,0);
            }
            for (int i=1;i<q;i++){
                ans=min(ans,pathmin(A[i],A[i+1]));
            }
            ans=min(ans,pathmin(A[1],A[q]));
            for (int i=1;i<=q;i++){
                modify(1,ID[A[i]],temp[i],temp[i]);
            }
            if (ans==1e18){
                cout<<"-1\n";
            }
            else cout<<ans<<"\n";
        }
        else if (op==2){
            int q;cin>>q;
            Sum+=q;
            for (int i=1;i<=q;i++)cin>>A[i];
            sort(A+1,A+1+q,CMP);
            int ans=0;
            for (int i=1;i<=q;i++){
                temp[i]=sum(1,ID[A[i]],ID[A[i]]);
                modify(1,ID[A[i]],1e18,0);
                
            }
            for (int i=1;i<q;i++){
                ans+=pathsum(A[i],A[i+1],0);
            }
            ans+=pathsum(A[1],A[q],1);
            for (int i=1;i<=q;i++){
                modify(1,ID[A[i]],temp[i],temp[i]);
            }
            if (ans==0){
                cout<<"-1\n";
            }
            else cout<<ans/2<<"\n";
        }
        else{
            int x,v;cin>>x>>v;
            modify(1,ID[x],v,v);
        }
    }
    return 0;
}
```
