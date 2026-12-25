# NOI 2008 设计路线

拿到题首先看题目限制：

> 非常神奇的是 Z 国的每个城市所处的经度都不相同，并且最多只和一个位于它东边的城市直接通过公路相连。

说明了给定的路径图是森林，众所周知，树是一种特殊的森林，题意要求原图必须连通，即 $|V|=|E|+1$，故可以判掉无解情况。

然后我们考虑剩下的情况。根据题意，一个节点 $u$ 最多只能向子树连两条边。

然后又考虑最小不便利值，发现轻重链剖分后最多只有 $\log_2 n$ 个轻边，如果把重边看做是一条规划路径，则 $\log_2 n$ 为不便利值，可以证明，最小不便利值的上界是 $\log_2 n$。

然后我们考虑树上 dp。由于我们知道了答案的上界是 $\log_2 n$，所以我们把这个值放进 dp 数组里。

定义 $f_{u,i,0/1/2}$ 表示当前的最小不便利值为 $i-1$，点 $u$ 向子节点连接了**不超过** $0/1/2$ 条边（注意不是子树）。

根据题意，我们可以在每次遍历完 $u$ 的子节点 $v$ 后进行转移：

```cpp
for(int i=1;i<=ans+1;i++){
    f[u][i][2]=(f[u][i][2]*f[v][i-1][2]+f[u][i][1]*f[v][i][1]-1)%q+1;
    f[u][i][1]=(f[u][i][1]*f[v][i-1][2]+f[u][i][0]*f[v][i][1]-1)%q+1;
    f[u][i][0]=(f[u][i][0]*f[v][i-1][2]-1)%q+1;
}
```

其中 `f[u][i][x=0/1/2]*f[v][i-1][2]` 表示当前遍历到 $v$ 结点已经连了 $x$ 条边，无法再从 $u$ 连接到 $v$，所以在 $v$ 子树中可以随意的进行连边。`f[u][i][x-1]*f[v][i][1]` 表示当前遍历到 $v$ 结点已经连了 $x-1$ 条边，可以向 $v$ 连边，然后可推得 $v$ 最多连 $1$ 条边。

由于转移时 $f_{u,i,2}$ 需要用到 $f_{u,i,1}$ 且 $f_{u,i,1}$ 需要用到 $f_{u,i,0}$，所以要按照上面代码块的顺序进行转移。

对于取模，由于我们要统计的是对于满足 $f_{1,i,2}\not=0$ 最小的 $i$，如果你直接取模，会导致取模后方案数可能是 $0$ 但实际上这种方案是可行的，于是我们改变取模方式以保证答案的正确性。

由于我们的状态定义的是 $f_{u,i,0/1/2}$ 表示当前的最小不便利值为 $i$，点 $u$ 向子节点连接了**不超过** $0/1/2$ 条边，所以我们要在转移后对其进行前缀和（$0/1/2$ 一维）。

最后我们统计答案输出即可。

附 AC 代码：

```cpp
#include<iostream>
#include<algorithm>
#include<vector>
const int sz=1e5+10;
const int lgsz=std::__lg(sz)+1;
std::vector<int>graph[sz];
int size[sz],hson[sz],ans,n,m,q;
long long f[sz][lgsz][3];
void buildDFS(int u,int fau){
    size[u]=1;
    for(int v:graph[u]){
        if(v==fau)continue;
        buildDFS(v,u);
        size[u]+=size[v];
        if(size[v]>size[hson[u]])hson[u]=v;
    }
}
void chainDFS(int u,int fau,int d){
    ans=std::max(ans,d);
    if(hson[u]==0)return;
    chainDFS(hson[u],u,d);
    for(int v:graph[u]){
        if(v==fau||v==hson[u])continue;
        chainDFS(v,u,d+1);
    }
}
void dpDFS(int u,int fau){
    for(int i=1;i<=ans+1;i++)f[u][i][0]=1;
    for(int v:graph[u]){
        if(v==fau)continue;
        dpDFS(v,u);
        for(int i=1;i<=ans+1;i++){
            f[u][i][2]=(f[u][i][2]*f[v][i-1][2]+f[u][i][1]*f[v][i][1]-1)%q+1;
            f[u][i][1]=(f[u][i][1]*f[v][i-1][2]+f[u][i][0]*f[v][i][1]-1)%q+1;
            f[u][i][0]=(f[u][i][0]*f[v][i-1][2]-1)%q+1;
        }
    }
    for(int i=1;i<=ans+1;i++){
        f[u][i][1]=(f[u][i][1]+f[u][i][0]-1)%q+1;
        f[u][i][2]=(f[u][i][2]+f[u][i][1]-1)%q+1;
    }
}
int main(){
    std::ios::sync_with_stdio(false);
    std::cin.tie(nullptr);
    std::cin>>n>>m>>q;
    if(m<n-1)std::cout<<"-1\n-1",exit(0);
    for(int i=1,u,v;i<=m;i++)
        std::cin>>u>>v,graph[u].push_back(v),graph[v].push_back(u);
    buildDFS(1,0);
    chainDFS(1,0,0);
    // 树剖求答案上限
    dpDFS(1,0);
    // dp 求解
    for(int i=1;i<=ans+1;i++){
        if(f[1][i][2]!=0){
            std::cout<<i-1<<"\n"<<f[1][i][2]%q<<"\n";
            break;
            // 统计答案
        }
    }
    return 0;
}
```

后记：本题码量不算太大，只是具有一些思维难度，可以好好的想一想。
