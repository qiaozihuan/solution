来介绍一下把所有询问放到一起处理的整体 DP 做法。

首先写出朴素转移方程，记 $dp_{i,0/1}$ 为子树 $i$ 中，钦定不选/选 $i$ 的最小代价，有如下转移：

$$ 
dp_{i,0} = \sum_{u\in son(i)} dp_{u,1}
$$
$$
dp_{i,1} = \sum_{u\in son(i)} \min(dp_{u,0},dp_{u,1})
$$

我们尝试将这个转移写成更易于使用数据结构维护的过程，可以写成如下几步：

- 对于 $i$ 的每一个儿子 $u$，执行 $dp_{u,0} \gets \min(dp_{u,0},dp_{u,1})$。
- 对于 $i$ 的每一个儿子 $u$，执行 $dp_{i,0} \gets dp_{i,0} + dp_{u,0},dp_{i,1} \gets dp_{i,1} + dp_{u,1}$。
- 交换 $dp_{i,0},dp_{i,1}$。
- 执行 $dp_{i,1} \gets dp_{i,1}+p_i$。

将其拓展到需要同时处理所有询问的情况，发现操作 $1,3,4$ 都可以使用线段树维护，操作 $2$ 可以使用线段树合并。对于限制，我们只需要在线段树上进行单点更新即可。

另外，这颗线段树是不需要合并子结点信息的。因为我们没有任何区间询问，所以只需要保证叶子节点的信息正确即可。

没有任何限制时的答案可以简单算出，所以我们只在对询问有限制的情况下新建节点。那么线段树上节点总数是 $O(m\log m)$ 的，线段树合并的总复杂度也就是 $O(m\log m)$。

那么我们就在 $O((n+m)\log m)$ 的时间复杂度内解决了这个问题。

实现细节不多，注意线段树合并过程中空节点也是有值的。我的实现中使用了 $(\min,+)$ 矩阵作为标记来维护线段树信息。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1e5+6;
typedef long long i64;
const i64 inf=1e18;
int n,m,a[N];
vector<int> f[N],g[N][2];
struct node{
    i64 d0,d1; //列向量，分别表示 dp_0,dp_1
    node(i64 a=0,i64 b=0){d0=a,d1=b;}
}; 
struct tag{
    i64 d00,d01,d10,d11;
    tag(i64 a=0,i64 b=inf,i64 c=inf,i64 d=0){
        d00=a; d01=b; d10=c; d11=d;
    }
    tag operator * (tag b){
        return tag(min(d00+b.d00,d01+b.d10),min(d00+b.d01,d01+b.d11),min(d10+b.d00,d11+b.d10),min(d10+b.d01,d11+b.d11));
    }
    node operator * (node b){
        return node(min(d00+b.d0,d01+b.d1),min(d10+b.d0,d11+b.d1));
    }
};
struct sgt{
    int l,r; node v; tag lz;
}t[N<<5]; int rt[N],idx;
void add(int pos,tag x){
    if(pos) t[pos].v=x*t[pos].v,t[pos].lz=x*t[pos].lz;
}
void pd(int pos){
    add(t[pos].l,t[pos].lz); add(t[pos].r,t[pos].lz);
    t[pos].lz=tag();
}
#define mid (L+R>>1)
void merge(int &x,int y,int L,int R,i64 ld0,i64 ld1,i64 rd0,i64 rd1){
    if(!x) return x+=y,add(x,tag(ld0,inf,inf,ld1));
    if(!y) return add(x,tag(rd0,inf,inf,rd1));
    if(L==R) return t[x].v.d0+=t[y].v.d0,t[x].v.d1+=t[y].v.d1,void();
    pd(x); pd(y);
    merge(t[x].l,t[y].l,L,mid,ld0,ld1,rd0,rd1); 
    merge(t[x].r,t[y].r,mid+1,R,ld0,ld1,rd0,rd1);
}
void upd(int &pos,int L,int R,int x,int y,i64 z){
    int flag=0;
    if(!pos) pos=++idx,flag=1;
    if(L==R) {
        if(y==0) t[pos].v.d0=inf;
        else t[pos].v.d1=inf;
        if(flag) (y==0?t[pos].v.d1:t[pos].v.d0)=z;
        return;
    }
    pd(pos);
    if(x<=mid) upd(t[pos].l,L,mid,x,y,z);
    else upd(t[pos].r,mid+1,R,x,y,z);
}
i64 dp[N][2];
void dfs(int x,int y){
    for(int u:f[x]){
        if(u==y) continue;
        dfs(u,x); add(rt[u],tag(0,0,inf,0)); //dp_0 = min(dp_0,dp_1)
        merge(rt[x],rt[u],1,m,dp[x][0],dp[x][1],min(dp[u][0],dp[u][1]),dp[u][1]); //后面的这些参数是空节点的值
        dp[x][1]+=dp[u][1],dp[x][0]+=min(dp[u][0],dp[u][1]);
    }
    swap(dp[x][0],dp[x][1]);
    dp[x][1]+=a[x];
    add(rt[x],tag(inf,0,0,inf)); //swap(dp_0,dp_1)
    add(rt[x],tag(0,inf,inf,a[x])); //dp_1 += a[x] 
    for(int u:g[x][0]) upd(rt[x],1,m,u,0,dp[x][1]);
    for(int u:g[x][1]) upd(rt[x],1,m,u,1,dp[x][0]);
}
void print(int pos,int L,int R){
    if(L==R) {
        i64 ans=min(t[pos].v.d0,t[pos].v.d1);
        if(ans>=inf) cout<<"-1\n";
        else cout<<ans<<'\n';
        return;
    }
    pd(pos);
    print(t[pos].l,L,mid); print(t[pos].r,mid+1,R);
}
int main(){
    ios_base::sync_with_stdio(false);
    cin.tie(0); cout.tie(0);
    cin>>n>>m; string type; cin>>type;
    for(int i=1;i<=n;++i) cin>>a[i];
    for(int x,y,i=1;i<n;++i) {
        cin>>x>>y;
        f[x].push_back(y);
        f[y].push_back(x);
    }
    for(int x,y,x2,y2,i=1;i<=m;++i) {
        cin>>x>>y>>x2>>y2;
        g[x][y^1].push_back(i); 
        g[x2][y2^1].push_back(i);
    } 
    dfs(1,0);
    print(rt[1],1,m);
    return 0;
}
```

希望这篇题解能够帮到你！
