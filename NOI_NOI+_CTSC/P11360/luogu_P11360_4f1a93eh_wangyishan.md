摘自我的 [Xor Hashing 学习笔记](https://www.luogu.com.cn/article/vlaoj9ee)。虽然没写完。

这里我们只讨论图连通时的情况，不连通的话对每个连通块跑一遍就好。

首先这个数据范围明显就不想让我们把图全部存下来。

所以直接跑 Tarjan 是不行的。

现在让我们分析一下日常的 Tarjan 算法求桥到底是在干什么。

Tarjan 算法流程是，首先跑出一颗 DFS 生成树，然后注意到生成树上只有树边和返祖边。我们记录只通过返祖边所能返回的深度最浅的祖先是什么，然后如果一个儿子能通过返祖边返回的最浅的祖先比自己还深，那么这条边就一定是割边（桥）。

路人甲：。。。这好像不能优化啊？

作者：。。。。谔谔确实。不过你的生成树不一定必须是 DFS 生成树啊！

考虑对原图任意建一颗生成树。不难发现割边只可能是生成树上的边。

观察一条非树边对答案贡献了什么。容易发现，一条非树边 $(u,v)$ 就是把树上从 $u$ 到 $v$ 的路径全部设为非割边。就像这样：

![](https://cdn.luogu.com.cn/upload/image_hosting/zf6zfdna.png)

下面我们的问题就变成了如何快速覆盖一条树上的路径。

考虑 xor hashing:

对于每一条非树边，我们在这条非树边的两个端点的点权同时异或上一个随机值。

输入完成后我们 DFS 一遍这棵生成树，让节点的点权变成这棵子树内点权的异或和。如果 DFS 时发现儿子的点权是 0，那么这条边我们就认为是割边。

为什么呢？

注意到我们异或运算的第一个性质：$x\oplus x = 0$。这意味着如果一个数在区间内出现了 2 次（或者说偶数次），那么它对异或和的贡献一定为 $0$。那么对于一个子树，如果它的异或和等于 0，那么我们就可以认为每条边都出现了偶数次。

Code:

```cpp
#include<bits/stdc++.h>
using namespace std;
int n,m;
int fa[100010],d[100010];
vector<int>e[100010];
int find(int x){
    if(x==fa[x])return x;
    return fa[x]=find(fa[x]);
}
void dfs(int x,int pre){
    for(auto i:e[x]){
        if(i==pre)continue;
        dfs(i,x);
        if(!d[i])cout<<x<<" "<<i<<endl;
        d[x]^=d[i];
    }
}
int main(){
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    cin>>n>>m;
    for(int i=1;i<=n;i++)fa[i]=i;
    for(int i=1;i<=m;i++){
        int u,v;
        cin>>u>>v;
        if(find(u)==find(v)){
            int r=rand();
            d[u]^=r,d[v]^=r;
        }else{
            fa[find(u)]=find(v);
            e[u].push_back(v);
            e[v].push_back(u);
        }
    }
    for(int i=1;i<=n;i++){
        if(find(i)==i)dfs(i,i);
    }
    return 0;
}
```
