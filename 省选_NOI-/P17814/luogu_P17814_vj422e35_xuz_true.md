### 题目大意

求满足下列要求的 $(x,y)$ 个数：\
记 $lca$ 为 $x$ 和 $y$ 的最近公共祖先。

- $lca \neq x$ 且 $lca \neq y$；
- 连接 $x,y$ 的最短路径长度不超过 $k$；
- $v_x+v_y=2v_{lca}$。

### 思路

前置知识：dsu。

看见距离不超过 $k$，主要有两种思路，一种是点分治，一种是 dsu。

刚准备写点分治的时候发现这个题和 $lca$ 的关系很大，那点分治直接倒闭了。考虑 dsu。

下文记 $x$ 节点深度为 $d_x$。

连接 $x,y$ 的最短路径长度不超过 $k$，等价于 $k \ge d_x+d_y-2\times d_{lca}$，移项可得 $d_y\le k+2\times d_{lca}-d_x$。

在 dsu 的过程中，我们可以枚举 $lca$ 和轻子树内的节点 $x$，那么我们要查找的就是点权为 $2\times v_{lca}-v_x$，深度小于等于 $k+2\times d_{lca}-d_x$ 的节点 $y$ 的个数。

有一个显然的思路是对每个点权开一棵动态开点线段树维护。\
到这里这题基本就做出来了。

但是动态开点线段树还是太麻烦了，有没有什么实现简单、易于理解的维护方式呢？

是有的。我们可以离散化之后使用树状数组维护。

具体的，我们对每个点权开一个树状数组，在预处理时对每个点权按深度离散化，然后即可维护。

还有什么地方讲的不详细就看代码吧。\
码风比较抽象，凑合看吧。

:::success[AC code]
```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
#define N 100010
int n,k,w[N],F[N],sz[N],hs[N],d[N],tp[N],pos[N],tot;
ll ans;vector<int>a[N],dep[N];
struct Tree{
    vector<int>c;//节省空间，用多少开多少，空间复杂度O(n)
    inline void add(int x,int k){for(;x<(int)c.size();x+=x&-x)c[x]+=k;}
    inline int ask(int x){int r=0;for(;x;x-=x&-x)r+=c[x];return r;}
}t[N];//树状数组维护不同点权
inline void dfs(int u,int fa){
    sz[u]=1;d[u]=d[fa]+1;F[u]=fa;
    for(int v:a[u]){
        dfs(v,u);sz[u]+=sz[v];
        if(sz[v]>sz[hs[u]])hs[u]=v;
    }
}//预处理深度和重子节点
inline void add(int x,int op){t[w[x]].add(pos[x],op);}//插入/删除这个点
inline void Add(int u,int op){add(u,op);for(int v:a[u])Add(v,op);}
inline void ask(int u){
    int p=2*w[tot]-w[u],T=k+d[tot]*2-d[u];//p为点权，T为深度上限
    if(p>=0 && p<=n && T>0){
        int Pos=upper_bound(dep[p].begin(),dep[p].end(),T)-dep[p].begin();
        ans+=2*t[p].ask(Pos);//题目中(x,y)和(y,x)都要计算
    }
    for(int v:a[u])ask(v);
}//处理对ans的贡献
inline void dsu(int u,bool flag){
    for(int v:a[u])if(v^hs[u])dsu(v,0);if(hs[u])dsu(hs[u],1);
    tot=u;for(int v:a[u])if(v^hs[u]){ask(v);Add(v,1);}add(u,1);
    if(!flag)Add(u,-1);//dsu板子
}
int main(){
    ios::sync_with_stdio(false);
    cin.tie(0),cout.tie(0);
    cin>>n>>k;for(int i=1;i<=n;i++)cin>>w[i];
    for(int i=2;i<=n;i++)cin>>F[i],a[F[i]].push_back(i);
    dfs(1,0);
    for(int i=1;i<=n;i++)dep[w[i]].push_back(d[i]);//按点权分类
    for(int i=0;i<=n;i++){
        sort(dep[i].begin(),dep[i].end());
        dep[i].erase(unique(dep[i].begin(),dep[i].end()),dep[i].end());
        t[i].c.assign(dep[i].size()+1,0);//完成离散化和树状数组构建
    }
    for(int i=1;i<=n;i++)pos[i]=lower_bound(dep[w[i]].begin(),dep[w[i]].end(),d[i])-dep[w[i]].begin()+1;
    //这个pos[i]的用处实际上就是让add短一点
    //在add内二分也是可以的
    dsu(1,1);cout<<ans<<'\n';
    return 0;
}
```
:::
