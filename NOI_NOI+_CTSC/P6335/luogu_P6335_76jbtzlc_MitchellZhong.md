# Solution

貌似没人把圆方树的板子直接套上来硬刚。

回归正题，题面的意思大概是说给你个图，求结尾为节点 $1$ 的路径的最长长度，使得每条边最多经过一次。

根据题面的一个性质：

> 交通系统中的每条道路最多是一个环的一部分。

这提醒我们这颗图是仙人掌，而圆方树正可以解决此类问题。

考虑进行圆方树上 dp。

我们可以分圆点与方点设计状态：

:::info[圆点]
1. $cg[u]$ 表示以 $u$ 为根的子树内从 $u$ 开始走一个环（最后要回到 $u$）的最大长度。
2. $cf[u]$ 表示以 $u$ 为根的子树内从任意一点开始，终点为 $u$ 的最大单项路径的长度。
:::

:::info[方点]
1. $sg[u]$ 表示方点 $u$ 代表的子树内绕一圈闭环回到 $u$ 的最大长度。
2. $sf[u]$ 表示方点 $u$ 代表的子树内从任意一点开始，终点为 $u$ 的最大单项路径的长度。
:::

转移比较复杂。

:::info[圆点 $cg$ 转移]
由于不是广义圆方树，所以圆点点必定连着方点。

只要想回到 $u$，就只能在子方树内部转圈，不同子方树的边是不重叠的。

所以，直接把所有子方树的闭环贡献累加起来：$cg[u]=\sum_{v \in sons(u)}sg[v]$
:::

:::info[圆点 $cf$ 转移]
单向路径的终点必须在 $u$。

1. 起点就在 $u$。我们只做闭环，此时 $cf[u]=cg[u]$。
2. 起点在 $u$ 的某一个子方树 $v$ 的深处。我们从 $v$ 的深处走到 $u$ 的贡献为 $sf[v]$。到达 $u$ 后，我们不能再进入 $v$ 内部（因为 $v$ 里的边已经被单向路用掉了）。但是，我们可以把 $u$ 的其他所有子方树的闭环全部走一遍（贡献为 $cg[u] - sg[v]$）。

因此，我们在所有子方点中取一个最大值：$cf[u]=\max\Big(cg[u],\max_{v \in sons(u)}\{sf[v]+cg[u]-sg[v]\}\Big)$
:::

::::info[方点转移]
设方点 $s$ 的父亲为圆点 $u$，$s$ 的子节点为 $v_1,v_2,\dots,v_k$（全部是圆点）。
我们将环中节点排好序，形式为：$\{u,v_1,v_2,\dots,v_k\}$。

有两种情况：

:::info[桥边]
1. 桥边无法形成环。如果你从 $u$ 沿桥边走到 $v$，再想回 $u$ 就必须走重复边，这不符合题目要求。所以 $sg[s]=0$
2. 起点在 $v$ 的子树内，走到 $v$（长度为 $cf[v]$），然后跨过桥边 $(v,u)$ 走到 $u$（长度 $+1$）。所以 $sf[s]=cf[v]+1$
:::

:::info[非桥边]
考虑到无法继续嵌套（其实是不想被封号），这里可能会没那么好看。

- `sg[s]`：

  我们从 $u$ 出发，顺着环走一圈回到 $u$：

  - 环本身的长度为 $k+1$。
  - 在经过环上的每一个节点 $v_i$ 时，我们都可以顺便把 $v_i$ 子树里的所有闭环 $cg[v_i]$ 走一遍。
    所以贡献为：$sg[s]=(k+1)+\sum_{i=1}^k cg[v_i]$

- `sf[s]`：

  假设起点在环上某个节点 $v_i$ 的子树深处：

  - 首先，从 $v_i$ 子树内走到 $v_i$，贡献为 $cf[v_i]$。
  - 从 $v_i$ 出发走到 $u$，在环上有顺时针（向左）和逆时针（向右）两种走法：

    1. 向左走（经过 $v_{i-1},\dots,v_1$ 到 $u$）：
       - 走过的边数：$i$。
       - 沿途可以顺便把 $v_{i-1},\dots,v_1$ 的闭环走完。
       - 贡献 $L=cf[v_i]+i+\sum_{j=1}^{i-1} cg[v_j]$。
    2. 向右走（经过 $v_{i+1},\dots,v_k$ 到 $u$）：
       - 走过的边数：$k+1-i$。
       - 沿途可以顺便把 $v_{i+1},\dots,v_k$ 的闭环走完。
       - 贡献 $R = cf[v_i]+(k+1-i)+\sum_{j=i+1}^{k} cg[v_j]$。

    为了在 $O(k)$ 的时间复杂度内计算完毕，我们先对环上各点的 $cg[v]$ 维护一个前缀和：

    - $sum[i]=\sum_{j=1}^i cg[v_j]$。

    那么：

    $$L=cf[v_i]+i+sum[i-1]$$
    $$R=cf[v_i]+(k+1-i)+(sum[k]-sum[i])$$

    最后，$sf[s]$ 就是所有可能起点 $v_i$ 的 $\max(L,R)$。
:::
::::

答案非常简单，最优的话就是 $cf[1]$。

## 代码

已省略快读。

```cpp
#include <bits/stdc++.h>
#define endl '\n'
using namespace std;
int n,m;
vector<int> G[400005],g[400005];
int dfn[400005],low[400005],cntdfn;
stack<int> st;
int cnt=0;
void tarjan(int u,int fa){
    dfn[u]=low[u]=++cntdfn;
    st.push(u);
    for(auto v : G[u]){
        if(v==fa){
            continue;
        }
        if(!dfn[v]){
            tarjan(v,u);
            low[u]=min(low[u],low[v]);
            if(low[v]>=dfn[u]){
                cnt++;
                while(1){
                    int x=st.top();
                    st.pop();
                    g[cnt].push_back(x);
                    g[x].push_back(cnt);
                    if(v==x){
                        break;
                    }
                }
                g[u].push_back(cnt);
                g[cnt].push_back(u);
            }
        }else{
            low[u]=min(low[u],dfn[v]);
        }
    }
}
int cg[400005],cf[400005];//circle
int sg[400005],sf[400005];//square
void dfs(int u,int fa){
    if(u<=n){
        cg[u]=0;
        for(auto v : g[u]){
            if(v==fa){
                continue;
            }
            dfs(v,u);
            cg[u]+=sg[v];
        }
        cf[u]=cg[u];
        for(auto v : g[u]){
            if(v==fa){
                continue;
            }
            cf[u]=max(cf[u],cg[u]+sf[v]-sg[v]);
        }
    }else{
        for(auto v : g[u]){
            if(v==fa){
                continue;
            }
            dfs(v,u);
        }
        vector<int> v;
        int p=-1;
        for(int i=0;i<g[u].size();i++){
            if(g[u][i]==fa){
                p=i;
                break;
            }
        }
        for(int i=0;i<g[u].size();i++){
            v.push_back(g[u][(p+i)%g[u].size()]);
        }
        //v[0]=fa
        if(v.size()==2){
            int vv=v[1];
            sg[u]=0;
            sf[u]=cf[vv]+1;
        }else{
            int k=v.size()-1;
            int sumg=0;
            for(int i=1;i<=k;i++){
                sumg+=cg[v[i]];
            }
            sg[u]=k+1+sumg;
            vector<int> sum(k+1,0);
            for(int i=1;i<=k;i++){
                sum[i]=sum[i-1]+cg[v[i]];
            }
            sf[u]=0;
            for(int i=1;i<=k;i++){
                int vv=v[i];
                int L=cf[vv]+i+sum[i-1];
                int R=cf[vv]+k+1-i+sum[k]-sum[i];
                sf[u]=max(sf[u],L);
                sf[u]=max(sf[u],R);
            }
        }
    }
}
    int main(){
    cin>>n>>m;
    cnt=n;
    for(int i=1;i<=m;i++){
        int u,v;
        cin>>u>>v;
        G[u].push_back(v);
        G[v].push_back(u);
    }
    tarjan(1,0);
    dfs(1,0);
    // return 0;
    cout<<cf[1]<<endl;
    return 0;
}
```
