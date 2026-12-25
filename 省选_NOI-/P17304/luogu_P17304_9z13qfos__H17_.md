## 题目分析

太不简单了。

首先考虑枚举 $x$，考虑 $x$ 什么时候会被贡献。其实这个类似于一个普通的计数问题，只是我们需要留意**最终我们只关心奇偶性**。

首先这个 $\operatorname{lca}_{u\oplus v}(u,v)$ 看着不太顺眼，就先解决了：这个的意思是对于 $u,v,u\oplus v$ 这个三叉的交点是 $x$。

考虑统计所有的点对 $0\le u<v< 2^n$ 有多少满足上面的情况。把 $x$ 删除后，需要 $u,v,u\oplus v$ 处于三个不同的联通块中，或者位于 $x$。不妨我们改成对 $x$ 和不同连通块间的点对 $(u,v)$ 计数，这样我们只需要讨论 $u\oplus v$。考虑容斥，如果 $u\oplus v$ 和 $u$ 或者和 $v$ 处于一个连通块就不合法了。但是没关系，有 $(u,u\oplus v)$ 在同一个连通块就天然的满足 $u'=u\oplus v,v'=v$ 的时候这个点对也不符合，所以就抵消了。类似地，考虑 $u=x$ 或者 $v=x$ 这个不合法也会抵消。因此计数满足 $u=x,v=x$ 和 $u,v$ 处于两个不同的连通块中满足任何一个条件的点对 $(u,v)$ 数量即可。

这个看似做完了，实则你需要考虑 $u=0$ 的情况。因为这样的话如果不合法根本没办法抵消，此时如果 $v,u\oplus v=v$ 属于一个连通块，所以就倒闭了。不妨从根开始 DFS 统计，这样 $0$ 一定在父亲节点的子树中，所以最后一次乘法直接 $(siz_u-1)\times(2^n-siz_u-1)$ 即可减去这部分贡献。

时间复杂度 $O(2^n)$。

## 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
constexpr int N=21;
int T,n,siz[1<<N],ans;
vector<int>e[1<<N];
void clear(){
    for(int i=0;i<(1<<n);i++)
        e[i].clear();
    ans=0;
    return;
}
void dfs(int u,int fath){
    int cnt=1;
    siz[u]=0;
    for(auto v:e[u]){
        if(v==fath)
            continue;
        dfs(v,u);
        (cnt+=(siz[u]&siz[v]))&=1;
        siz[u]+=siz[v];
    }
    siz[u]++;
    if(u)
        (cnt+=(siz[u]-1)&((1<<n)-siz[u]-1))&=1;
    ans^=(cnt*u);
    return;
}
void task(){
    clear();
    cin>>n;
    for(int i=1,u,v;i<(1<<n);i++){
        cin>>u>>v;
        e[u].push_back(v),e[v].push_back(u);
    }
    dfs(0,-1);
    return println("{}",ans);
}
string program(){
    cin.tie(nullptr)->ios::sync_with_stdio(0);
    for(cin>>T;T;T--)
        task();
    return"H17";
}
string H17=program();
signed main(){
    return 0;
}
```
