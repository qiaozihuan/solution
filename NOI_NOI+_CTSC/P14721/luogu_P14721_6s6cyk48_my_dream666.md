## 前言

困难结论题，[题目传送门](https://www.luogu.com.cn/problem/P14721)。

## 做法

结论题，而且感觉不是很好想。结论是：**一个配置安全，当且仅当可以将整棵树划分成若干个大小不超过 $2$ 的连通块，并且每个连通块至少有一只水豚。**

那么水豚的移动方式是，仅在所在连通块内移动，这样一定是合法的，充分性易证。至于必要性，在大脑里模拟以下发现只有这样才能合法，感觉不好证明，也不好猜出来。

剩下的就很简单了，树上背包即可。一种水豚分配方式，可能会有多种连通块划分方式。因此令每个连通块都只有一个水豚，并且自下往上，如果有多余的水豚，且它的父节点没有水豚，且它没有和水豚匹配，强制将它们在一个连通块中。

$f_{i,j,0/1/2}$ 表示节点 $i$ 子树内选了 $j$ 个水豚，$i$ 没有水豚且和子节点匹配了 / $i$ 没有水豚且没有匹配，预留给父节点 / $i$ 有水豚且可以与父节点合并 / $i$ 有水豚并和一个子节点匹配的方案数。

转移是简单套路的，稍微搞搞可以得出，注意要开 C++ 20 交，不然可能会出现神秘错误：

:::info[code]

```cpp
#include<cstdio>
#include<vector>
using namespace std;
const int N=6e3+10;
const int mod=998244353;

int f[N][N][4],siz[N],g[N][4];
vector <int> ans,e[N];

std::vector<int> solve(int N, std::vector<int> U, std::vector<int> V);

inline int MOD(int x) {return x>=mod?x-=mod:x;}

void dfs(int x,int before)
{
    f[x][0][1]=1;  f[x][1][2]=1;  siz[x]=1;
    for(int i:e[x])
    {
        if(i==before) continue;
        dfs(i,x);
        for(int j=0;j<=siz[x];j++)
            for(int k=0;k<=siz[i];k++)
            {
                g[j+k][0]=(1llu*f[x][j][1]*f[i][k][2]+1llu*f[x][j][0]*(0llu+f[i][k][0]+f[i][k][2]+f[i][k][3])+g[j+k][0])%mod;
                g[j+k][1]=(1llu*f[x][j][1]*(f[i][k][0]+f[i][k][3])+g[j+k][1])%mod;
                g[j+k][2]=(1llu*f[x][j][2]*(0llu+f[i][k][0]+f[i][k][2]+f[i][k][3])+g[j+k][2])%mod;
                g[j+k][3]=(1llu*f[x][j][2]*f[i][k][1]+1llu*f[x][j][3]*(0llu+f[i][k][0]+f[i][k][2]+f[i][k][3])+g[j+k][3])%mod;
            }
        siz[x]+=siz[i];
        for(int j=0;j<=siz[x];j++)
            f[x][j][0]=g[j][0],f[x][j][1]=g[j][1],f[x][j][2]=g[j][2],f[x][j][3]=g[j][3],g[j][0]=g[j][1]=g[j][2]=g[j][3]=0;
    }
}

vector <int> solve(int n,vector <int> a,vector <int> b)
{
    ans.resize(n+1);  int x,y;
    for(int i=1;i<n;i++) x=a[i-1]+1,y=b[i-1]+1,e[x].emplace_back(y),e[y].emplace_back(x);
    dfs(1,0);  for(int i=1;i<=n;i++) ans[i]=MOD(MOD(f[1][i][0]+f[1][i][2])+f[1][i][3]);
    return ans;
}
```

:::
