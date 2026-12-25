## 题意
给定一棵树，问有多少种方式删除若干边得到一个无根完美二叉树（简写为 $\text{FBT}$）森林。

:::info[无根完美二叉树的定义]
存在一个根节点，使每个节点只有 $0 / 2$ 个儿子，且所有叶子到根节点距离相等。

别问为啥简写不是 $\text{PBT}$，问就是配图的时候配错了懒得改，反正无伤大雅
:::

$1 \le n \le 10^5$。

## 做法
**图例中用绿色三角代表一个小 $\text{FBT}$。**

### 头脑风暴一下

（这一段比较抽象的解释一下整体思路，严格的定义和转移在下文）

首先有一个很麻烦的问题：原树上的父子关系（在原树上任取一个根）不一定等于 $\text{FBT}$ 上的父子关系，例如，遍历时可能出现这样的情况：
:::info[示例 1]
![image.png](https://cdn.luogu.com.cn/upload/image_hosting/flyvdc2w.webp)
:::
甚至更加极端：
:::info[示例 2]
![image.png](https://cdn.luogu.com.cn/upload/image_hosting/1hxutuoe.webp)

其中，最上面的一个节点和两个子树形成一个更大的 $\text{FBT}$，和它左下方的节点和另一颗子树形成一个更大的 $\text{FBT}$，依此类推，最终合并成一个以橙色节点为根的 $\text{FBT}$。
:::

这些情况极难处理，我们也可以从中得到启发。首先从比较简单的，$\text{FBT}$ 方向与遍历方向相同的情况开始。\
这种情况很规整，只有一种情况：
:::info[示例 3]
![image.png](https://cdn.luogu.com.cn/upload/image_hosting/ay8td63b.webp)
:::
记这种一个节点为一个 $\text{FBT}$ 的根的情况为状态 0，其特点是其原树上的父节点可以递归地把这个节点作为子 $\text{FBT}$ 连接。

**树形 DP 是逐个合并子树的过程，我们把复杂的结构逐子树拆解**。把这种情况拆几个子树，也就只有两种前置。单个节点就没必要单独记一个状态了，还有一种是作为根节点下方挂了一个小的 $\text{FBT}$ 的情况，记为状态 2。

:::info[示例 4]
![image.png](https://cdn.luogu.com.cn/upload/image_hosting/bk3qwm96.webp)

记为状态 2。
:::

接下来加大难度，考虑示例 1 中的情况，递归的把小 $\text{FBT}$ 丢进去：
:::info[示例 5]
![image.png](https://cdn.luogu.com.cn/upload/image_hosting/xpjgmwju.webp)

及其前置状态：

![image.png](https://cdn.luogu.com.cn/upload/image_hosting/3661vmge.webp)

:::
最上面的白色点并不是这颗 $\text{FBT}$ 的根，这意味着其原树上父节点不能连接它作为 $\text{FBT}$ 上子节点，记这种状态为状态 1。

记第二张图片这种白色点被当成子树，需要成为一个 $\text{FBT}$ 的根的状态为状态 4。左边橙色点的状态显然是状态 2。

考虑状态 4 的可能后继状态：
:::info[示例 6]
![image.png](https://cdn.luogu.com.cn/upload/image_hosting/sm3msszl.webp)

这种情况夹在状态 1 和状态 4 之间。
:::

这种情况和状态 2 有些类似，但不完全相同。都差半边 $\text{FBT}$，但是如果加入半边 $\text{FBT}$，但状态 2 是作为根节点，这里不是，记为状态 3。

而在状态 2 和 3 中，都有可能再次将其原树上的父节点作为其 $\text{FBT}$ 上的子节点，这种情况下可以发现其原树上父节点是状态 4，可以递归的处理掉示例 2 中的情况。

当然，我们还需要一个维度记录需要的相关的 $\text{FBT}$ 的大小（具体是哪里的大小看下文），可以发现 $\text{FBT}$ 的大小最多有 $\mathcal{O}(\log n)$ 种，因此总状态量是 $\mathcal{O}(n \log n)$ 的。

### 整理起来

通过上文已经得到了一个可行的思路，接下来把式子写出来（注意 $i$ 的含义相似但不完全相同，层数从 $0$ 开始）：
- $f_{u,i,0}$ $u$ 为 $i$ 层 $\text{FBT}$ 的根的方案数。
- $f_{u,0,1}$ $u$ 在一个 $\text{FBT}$ 中但不是根的方案数，因为不能再被原树其他节点作为子 $\text{FBT}$ 连接，记录层数也就没必要了。
- $f_{u,i,2}$ $u$ 再挂一个 $i$ 层 $\text{FBT}$ 就会变成合法状态且 $u$ 为根（或者认为是 $u$ 下面单挂一个 $i$ 层 $\text{FBT}$）的方案数。
- $f_{u,i,3}$ $u$ 再挂一个 $i$ 层 $\text{FBT}$ 就会变成合法状态且 $u$ 不为根的方案数。
- $f_{u,i,4}$ $u$ 自己变成一个 $i$ 层 $\text{FBT}$ 根就会产生合法 $\text{FBT}$ 的方案数（显然这种情况下 $u$ 不能为合并出的大 $\text{FBT}$ 的根）。

:::info[图示]
![image.png](https://cdn.luogu.com.cn/upload/image_hosting/pfmfpihp.webp)

单点可以用 $f_{u,0,0}$ 表示。
:::

接下来写转移。

啥也不接，那无所谓，合法就行。
$$
f_{u,i,k} \gets f_{u,i,k} \times ((\sum_j f_{v,j,0})+ f_{v,0,1})
$$
合法状态且为根，合法的一种：
$$
f_{u,i+1,0}\gets f_{u,i,2}\times f_{v,i,0}
$$
合法状态但不为根，另一种合法状态，注意这里有两种情况，也可以理解为颠倒子树被合并的顺序：
$$
f_{u,0,1}\gets f_{u,i,3} \times f_{v,i,0}+f_{u,i,0}\times (f_{v,i,2}+f_{v,i,3})
$$

:::info[图示]
![image.png](https://cdn.luogu.com.cn/upload/image_hosting/miqatfp3.webp)

对于这类不对称形态，可以考虑镜像的两种情况。
:::

挂一个 $i$ 层才合法且为根，即从单点到缺半边：
$$
f_{u,i,2}\gets f_{u,0,0} \times f_{v,i,0}
$$
挂一个 $i$ 层才合法但不为根，其实是一个中间态，用于衔接 $4$ 状态和 $1$ 状态，即处理 $4$ 状态下又得到了半边 $\text{FBT}$ 的情况（当然也要考虑两种情况）：

$$
f_{u,i,3}\gets f_{u,i+1,4}\times f_{v,i,0}+f_{u,i,2}\times (f_{v,i+1,2}+f_{v,i+1,3})
$$

:::info[图示]
![image.png](https://cdn.luogu.com.cn/upload/image_hosting/j29m5m0k.webp)
:::

自己要变成一个 $i$ 层，用来处理当前节点被挂的情况：
$$
f_{u,i,4}\gets f_{u,0,0} \times (f_{v,i,2}+f_{v,i,3})
$$

答案是合法状态的和：
$$
ans=(\sum_j f_{root,j,0})+f_{root,0,1}
$$

复杂度 $\mathcal{O}(n \log n)$。

## 代码
```cpp line-numbers
#include<iostream>
#include<cstring>
#define LL long long
using namespace std;
const int MAXN=1e5+10,mod=1e9+7;

struct Edge
{
    int to,nxt;
}edge[MAXN<<1];
int idx,h[MAXN];
LL dp[MAXN][20][5];
LL ndp[20][5];
int n;

void add(int u,int v)
{
    edge[++idx]={v,h[u]};
    h[u]=idx;
}

void dfs(int u,int f)
{
    memset(dp[u],0,sizeof dp[u]);
    dp[u][0][0]=1;
    for(int i=h[u];i;i=edge[i].nxt)
    {
        int v=edge[i].to;
        if(v==f)continue;
        dfs(v,u);
        memset(ndp,0,sizeof ndp);
        
        LL sum=0;
        for(int j=0;j<18;j++)sum=(sum+dp[v][j][0]+dp[v][j][1])%mod;
        for(int j=0;j<18;j++)
            for(int k=0;k<5;k++)
                ndp[j][k]=(dp[u][j][k]*sum)%mod;
        
        for(int j=0;j<18;j++)
        {
            ndp[j+1][0]=(ndp[j+1][0]+(dp[u][j][2]*dp[v][j][0])%mod)%mod;
            ndp[0][1]=(ndp[0][1]+((dp[u][j][3]*dp[v][j][0])%mod)+(dp[u][j][0]*((dp[v][j][2]+dp[v][j][3])%mod)%mod))%mod;
            ndp[j][2]=(ndp[j][2]+(dp[u][0][0]*dp[v][j][0])%mod)%mod;
            ndp[j][3]=(ndp[j][3]+(dp[u][j+1][4]*dp[v][j][0])%mod+(dp[u][j][2]*((dp[v][j+1][2]+dp[v][j+1][3])%mod))%mod)%mod;
            ndp[j][4]=(ndp[j][4]+(dp[u][0][0]*((dp[v][j][2]+dp[v][j][3])%mod))%mod)%mod;
        }
        memcpy(dp[u],ndp,sizeof ndp);
    }
}

void solve()
{
    cin>>n;
    idx=0;
    for(int i=1;i<=n;i++)h[i]=0;
    for(int i=1;i<n;i++)
    {
        int u,v;
        cin>>u>>v;
        add(u,v);
        add(v,u);
    }
    dfs(1,0);
    LL ans=0;
    for(int i=0;i<18;i++)
        ans=(ans+dp[1][i][0])%mod;
    ans=(ans+dp[1][0][1])%mod;
    cout<<ans<<'\n';
}

int main()
{
    int t;
    cin>>t;
    for(int rp=1;rp<=t;rp++)
        solve();
    return 0;
}
```
