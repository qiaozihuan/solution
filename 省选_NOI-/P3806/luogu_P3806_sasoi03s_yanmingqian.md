# 算法介绍

通常用于处理在**无根树**上对路径静态统计的题目。

对于一颗树上的路径，设根节点为 $root$，则路径可以分为两类：经过根节点的和不经过根节点的。经过根节点的可以从根节点断开变成两条链，不经过的显然一定在某棵子树中，可以递归求解。

考虑怎么递归。如果你直接往下走复杂度会被卡到 $O(n^2)$。因此我们考虑重心。如果一棵树中将一个点删除后，分开的各个子树中最大的最小，则该点为重心。根据重心的性质，重心分成的各个子树的大小不超过原树大小的一半，因此这样可以做到 $O(n \log n)$。

求重心：

```cpp
int root,siz[N],maxp[N],sum;  //当前根，子树大小，删除当前节点后最大子树大小，当前子树总节点数
void get_root(int u,int fa){  //求根，也就是求重心
    siz[u]=1;maxp[u]=0;
    for(int i=head[u];i;i=nxt[i]){
        int vv=v[i];
        if(vv==fa||vis[vv]) continue;
        get_root(vv,u);
        siz[u]+=siz[vv];
        maxp[u]=max(maxp[u],siz[vv]);
    }
    maxp[u]=max(maxp[u],sum-siz[u]);  //考虑删除u后父亲节点一侧子树的大小
    root=(maxp[root]<maxp[u]?root:u);  //更新重心
}
```

递归各个子树：

```cpp
void work(int u){
    vis[u]=1;
    calc(u);  //计算
    for(int i=head[u];i;i=nxt[i]){  //对每棵子树递归求解
        int vv=v[i];
        if(vis[vv]) continue;
        maxp[root=0]=sum=siz[vv];get_root(vv,0);  //求子树的重心
        work(root);
    }
}
```

`calc()` 函数需要根据题目需要修改。以本题为例：

我们可以通过简单的 dfs 求可能的距离。将它们记录到桶中，假设我们已经知道了长度为 $d_i$ 的路径存在，现在要确定长度为 $k$ 的路径是否存在，显然存在一条长度为 $k-d_i$ 的路径，且这两条路径在同一子树中且可以通过子树的根相连接，长度为 $k$ 的路径就存在。因此在 `calc()` 函数中，我们可以先求出当前子树中各个点到达当前根节点的长度，然后按上面说的判断记录即可。

# 正确性证明

比较显然。时间复杂度前面提了，根据重心的性质，重心分成的各个子树的大小不超过原树大小的一半，是 $O(n \log n)$ 的。

当然，为了保证时间复杂度正确，进行桶的清空时需要额外开一个数组记录桶里面哪些地方需要清空。如果直接 `memset` 的话时间复杂度是假的。以及桶只开到 $10^7$（因为题目中查询的数最大不超过 $10^7$），所以如果当前查询的长度超过了这个值，直接跳过即可。

# 代码实现

放一下完整代码。

```cpp
#include<iostream>
#include<vector>
using namespace std;
const int N=1e4+10;
int head[N],v[N<<1],w[N<<1],nxt[N<<1],idx;
void add(int x,int y,int z){
    v[++idx]=y;
    w[idx]=z;
    nxt[idx]=head[x];
    head[x]=idx;
}
int n,q;
int ask[110];  //询问的数
int root,siz[N],maxp[N],sum;  //当前根，子树大小，删除当前节点后最大子树大小，当前子树总节点数
bool vis[N];
bool ans[N];
void get_root(int u,int fa){  //求根，也就是求重心
    siz[u]=1;maxp[u]=0;
    for(int i=head[u];i;i=nxt[i]){
        int vv=v[i];
        if(vv==fa||vis[vv]) continue;
        get_root(vv,u);
        siz[u]+=siz[vv];
        maxp[u]=max(maxp[u],siz[vv]);
    }
    maxp[u]=max(maxp[u],sum-siz[u]);  //考虑删除u后父亲节点一侧子树的大小
    root=([root]<maxp[u]?root:u);  //更新重心
}
int d[N],dis[N],cnt;
void get_dis(int u,int fa){
    d[++cnt]=dis[u];
    for(int i=head[u];i;i=nxt[i]){
        int vv=v[i];
        if(vv==fa||vis[vv]) continue;
        dis[vv]=dis[u]+w[i];
        get_dis(vv,u);
    }
}
vector<int> vec;  //记录桶中记录的下标，方便后续清空桶
bool t[10000010];  //桶，是否存在该长度的路径
void calc(int u){
    vec.clear();
    t[0]=1;
    for(int i=head[u];i;i=nxt[i]){
        int vv=v[i];
        if(vis[vv]) continue;
        dis[vv]=w[i];
        cnt=0;
        get_dis(vv,0);  //统计以v为根的子树中各个点到达u的路径条数(cnt)和长度(dis[])
        for(int j=1;j<=cnt;j++){
            for(int k=1;k<=q;k++){
                if(ask[k]<d[j]) continue;
                ans[k]|=t[ask[k]-d[j]];  //d[j]存在，若桶中(ask[k]-d[j])也存在，则长度为ask[k]的存在
            }
        }
        for(int j=1;j<=cnt;j++){
            if(d[j]>1e7) continue;
            if(!t[d[j]]){
                t[d[j]]=1;
                vec.push_back(d[j]);  //记录有哪些下标需要清空
            }
        }
    }
    for(int i=0;i<vec.size();i++) t[vec[i]]=0;  //清空桶
}
void work(int u){
    vis[u]=1;
    calc(u);  //计算经过根的路径
    for(int i=head[u];i;i=nxt[i]){  //对每棵子树递归求解
        int vv=v[i];
        if(vis[vv]) continue;
        maxp[root=0]=sum=siz[vv];get_root(vv,0);  //求子树的重心
        work(root);
    }
}
int main(){
    ios::sync_with_stdio(false);
    cin.tie(0);
    cout.tie(0);
    cin>>n>>q;
    for(int i=1;i<n;i++){
        int x,y,z;
        cin>>x>>y>>z;
        add(x,y,z);add(y,x,z);
    }
    for(int i=1;i<=q;i++){
        cin>>ask[i];
    }
    maxp[root]=sum=n;get_root(1,0);  //第一次找整树重心
    work(root);
    for(int i=1;i<=q;i++){
        cout<<(ans[i]?"AYE\n":"NAY\n");
    }
    return 0;
}
```
