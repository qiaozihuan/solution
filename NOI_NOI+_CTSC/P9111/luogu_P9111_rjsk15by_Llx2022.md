[P9111 [福建省队集训2019] 最大权独立集问题](https://www.luogu.com.cn/problem/P9111)

## **题意**

给定一颗 $n$ 点的树，点有权值 $d_i$。

有操作：

- 选择一个点 $u$，对于该点所有连边**且之前未被选择过的点** $v$，使得 $d_v\leftarrow d_v+d_u$，然后该点删除，对答案贡献 $d_u$。

确定选择顺序，求 $\max \sum_{i=1}^n d_u$。

注意：对于每次操作 $d_i$ 都继承新的权值 $d_i+x$。其实就是不区分 $d_i$ 和 $d_i'$，即 $d_i$ 每次都是最新的值。

数据范围：保证 $\left|d_i\right| \le 10^9$，$1 \le c_i \lt i$，$1\le n \le 400$。

## **思路**

首先若一个点被选择后，那么他的贡献会具有**传递性**，传递给之后所有还未被选择的点。

那么设 $t_u$ 为点 $u$ 被选择的时间，若 $t_u<t_v$ 我们连 $u\rightarrow v$ 即代表着权值 $d_u$ 流向 $d_v$，注意这里的 $d_u$ 可能也继承着别的点流向 $u$ 的 $d_i$。

**此题因此转化为给每条边定向求得最大权值。**

那我们考虑**拆贡献**，分别考虑每个 $d_i$ 对答案的贡献的数量，那么答案即为 $ans=\sum_{i=1}^n d_i\times cnt_i$，$d$ 为点权，$cnt$ 为点权的贡献次数。

那我们考虑树形 dp 求得答案。

设 $f_{u,i,j}$ 代表已经考虑完点 $u$ 子树内的贡献，**能到**的点有 $i$ 个，其中在其子树（包含自己）内的点有 $j$ 个。

请理解这里的**能到**并非单指连向的边，而是能通过有向边传递到的点的个数。这也正是区别于其他树形 dp 特殊的地方。

初始 $f_{u,i,1}=d_u$，请注意这里的 $i-1$ 个额外贡献还未算入其内，我们在转移的时候更新。

那么我们考虑 $u$ 与 $v$ 的边的方向。

若 $u\rightarrow v$，那么 $f_{u,i,j+k}\stackrel{max}{\longleftarrow}  f_{u,i,j}+f_{v,k,k}+k\times d_u$。

对于该种情况我们发现点 $v$ 的贡献只能流向它的子树中，不会有额外的贡献，因此我们分析得知我们每次定向都会影响点 $v$ 的流量，因此我们要枚举点 $v$ 的指出数量 $k$，将贡献加入其中，即 $f_{v,k,k}+k\times d_u$。

**这个图 $v$ 点不一定都是指出啊，也有可能是 $v$ 的儿子指入。**

![](https://cdn.luogu.com.cn/upload/image_hosting/q340ck71.png)

若 $u\leftarrow v$，那么 $f_{u,i,j} \stackrel{max}{\longleftarrow}f_{u,i,j}+f_{v,i+k,k}$。

这种情况同理，图就不画了。这种情况下，$v$ 的贡献也会同时向外流出 $i\times d_v$，因此是 $f_{v,i+k,k}$。

$f_{u,i,j}=f_{u,i,j}+(i-j)\times d_u$ 这里就是类似于费用提前计算的思想将额外 $(i-j) \times d_u$ 的贡献加入其内。

强调：

- 注意转移不能有后效性，必须得从上一个的去更新，因此就是得临时存一下 $f_{u,i,j}$ 放到 $tmp_{i,j}$。

- 还有对于 $f$ 要初始化为极小值，因为 $\left|d_i\right| \le 10^9$。

时间复杂度为 $O(n^3)$ 易分析。

## **CODE**

```cpp
#include<iostream>
#include<vector>
#define int long long
using namespace std;
template<typename T>inline void read(T &x){
    x=0;T f=1;char ch=getchar();
    while(ch<48||ch>57){if(ch=='-'){f=-1;}ch=getchar();}
    while(ch>=48&&ch<=57){x=x*10+ch-48;ch=getchar();}
    x*=f;
}
template<typename T>inline void write(T x){
    if(x<0) putchar('-'),x=-x;
    if(x>9) write(x/10);
    putchar(x%10+48);
}
const int N=408;
int d[N],c[N];
int n,ans;
vector<int> G[N];
int f[N][N][N];
int sz[N];
int tmp[N][N];
void dfs(int u,int fa){
    sz[u]=1;
    for(int i=1;i<=n;i++){
        for(int j=1;j<=n;j++){
            f[u][i][j]=-1e18;
        }
    }
    for(int i=1;i<=n;i++){
        f[u][i][1]=d[u];
    }
    for(auto v:G[u]){
        if(v==fa) continue;
        dfs(v,u);
        for(int i=1;i<=n;i++){
            for(int j=1;j<=sz[u]&&j<=i;j++){
                tmp[i][j]=f[u][i][j];
                f[u][i][j]=-1e18;
            }
        }
        for(int i=1;i<=n;i++){
            for(int j=1;j<=sz[u]&&j<=i;j++){
                for(int k=1;k<=sz[v]&&j+k<=i;k++){
                    f[u][i][j+k]=max(f[u][i][j+k],tmp[i][j]+f[v][k][k]+k*d[u]);
                }
                for(int k=1;k<=sz[v];k++){
                    f[u][i][j]=max(f[u][i][j],tmp[i][j]+f[v][i+k][k]);
                }
            }
        }
        sz[u]+=sz[v];
    }
    for(int i=1;i<=n;i++){
        for(int j=1;j<=sz[u]&&j<=i;j++){
            f[u][i][j]+=d[u]*(i-j);
        }
    }

signed main(){
    read(n);
    for(int i=1;i<=n;i++){
        read(d[i]);
    }
    for(int i=2;i<=n;i++){
        read(c[i]);
        G[c[i]].push_back(i);
        G[i].push_back(c[i]);
    }
    dfs(1,0);
    ans=-1e18;
    for(int i=1;i<=n;i++){
        ans=max(ans,f[1][i][i]);
    }
    write(ans);
    return 0;
}
```
