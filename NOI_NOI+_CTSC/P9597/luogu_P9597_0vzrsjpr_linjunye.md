很好的动态 DP 基础练习题。

我们先考虑不带修情况。

首先容易发现：没有很好的贪心策略，所以考虑 DP。

一个简单的想法是：$dp_{u,0/1/2}$ 表示以 $u$ 为根的子树，切断后 $u$ 所在联通块里面没有猫和狗 / 只有猫 / 只有狗的最小代价。

转移是显然的。

此时我们能感觉到，该题是有 DDP 的前途的。

不过就算能做，因为矩阵乘法还带一个 $27$ 倍常数，可能需要其他地方卡卡常。所以我们想缩减一下状态，一来是减小常数，二来是更好写。

不难发现，由贪心想法，我们刻意让一个联通块里面没有猫狗，必然不优。

于是我们考虑 $dp_{u,0/1}$ 表示以 $u$ 为根的子树，切断后 $u$ 所在联通块里面只有猫或者没有 / 只有狗或者没有，最小代价。

如何转移？$dp_{u,0}=\sum_{v}\min\{dp_{v,0},dp_{v,1}+1\}$，$dp_{u,1}=\sum_{v}\min\{dp_{v,0}+1,dp_{v,0}\}$。

细心的读者会发现：我转移中有 $dp_{v,1}+1$ 状物，可是如果此时 $v$ 所在联通块内没有猫和狗怎么办？

分析一下：如果出现这种情况，显然只能是 $v$ 子树内都没有猫和狗（贪心想法），所以有 $dp_{v,0}=dp_{v,1}$。

套路地，设 $g_{u,0}$ 表示：$u$ 的所有轻儿子的 $\min\{dp_{v,0},dp_{v,1}+1\}$ 和。设 $g_{u,1}$ 表示：$u$ 的所有轻儿子的 $\min\{dp_{v,0}+1,dp_{v,1}\}$ 和。

那么显然 $dp_{u,0}=\min\{g_{u,0}+f_{hson_u,0},g_{u,0}+f_{hson_u,1}+1\}$。$dp_{u,1}$ 是对称的不写了。其中 $hson_u$ 表示 $u$ 的重儿子。

显然有：

$$
\begin{bmatrix}
f_{u,0}\\f_{u,1}
\end{bmatrix}
=
\begin{bmatrix}
g_{u,0}&g_{u,0}+1\\
g_{u,1}+1&g_{u,1}
\end{bmatrix}
\times
\begin{bmatrix}
f_{hson_u,0}\\f_{hson_u,1}
\end{bmatrix}
$$

其中的乘号为广义的矩阵乘法。

那么参考动态 DP 模板，直接做即可。

有一个点需要注意：如果强制了一个屋子的状态怎么办？不难发现如果该屋子有猫，转移矩阵为 $\begin{bmatrix}g_{u,0}&g_{u,0}+1\\\infty&\infty\end{bmatrix}$，狗的情况是对称的。

```cpp
#include "catdog.h"
#include<bits/stdc++.h>
// #define int long long
using namespace std;
constexpr int N=100010;
constexpr int INF=0x3f3f3f3f;
int n;
int a[N];
vector<int>G[N];
int dep[N],siz[N],son[N],top[N],ed[N],fa[N];
int dfn[N],_t;
namespace Matrix{
	typedef array<int,4> Mat;//注意这里将二维矩阵拍成一维了
	Mat operator * (Mat a,Mat b){
		Mat z={INF,INF,INF,INF};
        z[0]=min(a[0]+b[0],a[1]+b[2]);
        z[1]=min(a[0]+b[1],a[1]+b[3]);
        z[2]=min(a[2]+b[0],a[3]+b[2]);
        z[3]=min(a[2]+b[1],a[3]+b[3]);
		return z;
	}
}
using namespace Matrix;
namespace SegmentTree{
    Mat t[N<<2];
    inline int ls(int p){return p<<1;}
    inline int rs(int p){return p<<1|1;}
    inline void push_up(int p){t[p]=t[ls(p)]*t[rs(p)];return;}
    void Init(int n){
        for(int i=1;i<=4*n;i++)t[i]={INF,INF,INF,INF};
        return;
    }
    void update(int D,Mat x,int l,int r,int p){
        if(l==r){t[p]=x;return;}
        int mid=(l+r)>>1;
        if(D<=mid)update(D,x,l,mid,ls(p));
        else update(D,x,mid+1,r,rs(p));
        push_up(p);
        return;
    }
    Mat query(int L,int R,int l,int r,int p){
        if(L<=l&&r<=R)return t[p];
        int mid=(l+r)>>1;
        if(R<=mid)return query(L,R,l,mid,ls(p));
        else if(L>mid)return query(L,R,mid+1,r,rs(p));
        return query(L,R,l,mid,ls(p))*query(L,R,mid+1,r,rs(p));
    }
}
using namespace SegmentTree;
int f[N][2],g[N][2];
Mat Make(int id){
    if(a[id]==0)return {g[id][0],g[id][0]+1,g[id][1]+1,g[id][1]};
    if(a[id]==1)return {g[id][0],g[id][0]+1,INF,INF};
    return {INF,INF,g[id][1]+1,g[id][1]};
}
void dfs1(int u,int fa){
    dep[u]=dep[fa]+1;
    siz[u]=1;
    ::fa[u]=fa;
    for(auto &v:G[u]){
        if(v==fa)continue;
        dfs1(v,u);
        siz[u]+=siz[v];
        if(siz[son[u]]<siz[v])son[u]=v;
        f[u][0]+=min(f[v][0],f[v][0]+1);
        f[u][1]+=min(f[v][0]+1,f[v][1]);
    }
    return;
}
void dfs2(int u,int t){
    top[u]=t;
    dfn[u]=++_t;
    if(son[u])dfs2(son[u],t),ed[u]=ed[son[u]];
    else ed[u]=u;
    for(auto &v:G[u]){
        if(v==fa[u]||v==son[u])continue;
        dfs2(v,v);
        g[u][0]+=min(f[v][0],f[v][1]+1);
        g[u][1]+=min(f[v][0]+1,f[v][1]);
    }
    return;
}
int update(int x,int y){
    //求任意一个DP值的逻辑是什么？
    //我们注意到最后似乎没有一个2*1的矩阵
    //如果拿叶子的DP值来当这个矩阵看似可行，但是可能不会很好写
    //不难想到建一个虚拟点做2*1矩阵。显然该矩阵的元素全是0
    //也不难证明，我这样加是对的
    //所以下面的一堆min，读者可以写一写，体会一下
    a[x]=y;
    while(top[x]!=1){
        Mat res=query(dfn[top[x]],dfn[ed[x]],1,n,1);
        g[fa[top[x]]][0]-=min(min(res[0],res[1]),min(res[2],res[3])+1);
        g[fa[top[x]]][1]-=min(min(res[0],res[1])+1,min(res[2],res[3]));
        update(dfn[x],Make(x),1,n,1);
        res=query(dfn[top[x]],dfn[ed[x]],1,n,1);
        g[fa[top[x]]][0]+=min(min(res[0],res[1]),min(res[2],res[3])+1);
        g[fa[top[x]]][1]+=min(min(res[0],res[1])+1,min(res[2],res[3]));
        x=fa[top[x]];
    }
    update(dfn[x],Make(x),1,n,1);
    Mat res=query(1,dfn[ed[1]],1,n,1);
    return min({res[0],res[1],res[2],res[3]});
}
void initialize(int N, std::vector<int> A, std::vector<int> B){
    n=N;
    for(int i=0;i<n-1;i++)G[A[i]].push_back(B[i]),G[B[i]].push_back(A[i]);
    dfs1(1,0);dfs2(1,1);
    Init(n);
    for(int i=1;i<=n;i++)update(dfn[i],Make(i),1,n,1);
    return;
}
int cat(int v){return update(v,1);}
int dog(int v){return update(v,2);}
int neighbor(int v){return update(v,0);}
/*

*/
```

注意到这题没有 grader，交上去的代码在本地无法测试，很麻烦。

于是我来造福后人了：

```cpp
#include <bits/stdc++.h>
#include "catdog.h"

signed main() {
    int n,q;
    std::cin>>n;
    std::vector<int>a(n-1,0),b(n-1,0);
    for(int i=0;i<n-1;i++)std::cin>>a[i]>>b[i];
    initialize(n,a,b);
    std::cin>>q;
    while(q--){
        int T,v;
        std::cin>>T>>v;
        if(T==1)std::cout<<cat(v)<<"\n";
        if(T==2)std::cout<<dog(v)<<"\n";
        if(T==3)std::cout<<neighbor(v)<<"\n";
    }
    return 0;
}
```

把这份代码复制粘贴到本地一个 cpp 文件中，假设文件名叫 grader.cpp 好了。

那么你可以使用如下命令编译得到可执行文件（假设你的程序名字叫 catdog.cpp）：

```
g++ grader.cpp catdog.cpp -o catdog -O2 -std=c++14 -static
```

如果你用的是 Dev-C++ 这种？~~对不起，我不知道怎么编译，你问问 AI 好了。~~
