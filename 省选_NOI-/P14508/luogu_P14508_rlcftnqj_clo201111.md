### 思路
赛时的我——哇居然有特殊性质 $a_i$ 均相同，拿了 4pts。~~这场模拟赛分数仅 40+pts，烂得依托，如此状态，如何 PION，FJ 二等奖都拿不到。~~

最短路径+动态规划。

记 $dis_i$ 表示从 $0$ 到 $i$ 所需代价的最小值，那么我们可以用优先队列劣化的 Dijkstra 求最短路径求出。对于每个点都连有 $m\times 2$ 条边 $\left(x,x+a_1\right)$，$\left(x,x-a_1\right)$，$\left(x,x+a_2\right)$，$\left(x,x-a_2\right)$，$...$，$\left(x,x+a_m\right)$，$\left(x,x-a_m\right)$。可以发现我们只需要计算 $dis_0$ 到 $dis_{maxA\times 2}$ 即可，因为实际有用的只有 $dis_1$ 到 $dis_{maxA}$，而 $dis_{maxA+1}$ 到 $dis_{maxA\times 2}$ 只是在最短路径中最为松弛操作的中转点而已，假设你已经走出了 $0$ 至 $maxA$，那么你可以先向右移动 $x$ 再向左移动 $y$，这可能会到达超出 $maxA\times 2$ 的点，但这也相当于先向左移动 $y$ 再向右移动 $x$，对于负数也是如此，这样能够到达的区间范围就是 $\left[0,maxA\times 2\right]$ 了。在 Dijkstra 时判断到达的点是否在该范围内再松弛操作即可。

之后是动态规划。可以发现从 $x$ 到 $x+d$ 与从 $0$ 到 $d$ 最坏情况下胜利所需要的代价相同，于是以区间长度为阶段和状态，设 $f_i$ 为长度为 $i$ 的区间最坏情况下胜利所需要的代价。则 $f_i$ 可以从任意的 $j\in \left[1,\operatorname{min}\left\{i-1,maxA\right\}\right]$ 转移来，分为两部分计算。一部分是从 $0$ 到 $j$ 移动所需代价即 $dis_j$，另一部分是询问 $\left[0,j\right)$ 是否包含目标，若包含则在 $0$ 到 $j-1$ 里继续移动询问，区间长度为 $j$，对结果的贡献是 $f_j$；若不包含则在 $j$ 到 $i-1$ 里继续移动询问（不必知道 $i$ 是否是目标，因为如果知道 $1$ 到 $i-1$ 中都不包含目标，那么 $i$ 就是目标），区间长度为 $i-j$，对结果的贡献是 $f_{i-j}$。但是在最坏情况下，因此要取 $f_i$ 和 $f_{i-j}$ 的较大值。转移时取两部分之和的最小值即可。

如此可得状态转移方程：

$$
f_i=\operatorname{min}_{1≤j≤\operatorname{min}\left\{i-1,maxA\right\}}\left\{\operatorname{max}\left\{f_j,f_{i-j}\right\}+dis_j\right\}
$$

初始 $f_1=0$。

答案即 $f_n$。

### 代码
C++11 with O2：
```cpp
#include<iostream>
#include<stdlib.h>
#include<algorithm>
#include<string.h>
#include<numeric>
#include<vector>
#include<queue>
using namespace std;
int c,T,n,m,maxA;
int a[2005],b[2005],vis[4005];
long long dis[4005],f[20005];
priority_queue<pair<long long,int> > q;
int main() {
  ios::sync_with_stdio(0);
  cout.tie(0);
  cin>>c>>T;
  for(int i_=1;i_<=T;i_++) {
    cin>>n>>m;
    maxA=0;
    for(int i=1;i<=m;i++) {
      cin>>a[i];
      maxA=max(maxA,a[i]);
    }
    for(int i=1;i<=m;i++)
      cin>>b[i];
    memset(dis,0x3F,sizeof dis);
    dis[0]=0;
    memset(vis,0,sizeof vis);
    q.push(make_pair(-dis[0],0));
    while(q.size()) {
      int u=q.top().second;
      q.pop();
      if(vis[u])
        continue;
      vis[u]=true;
      for(int i=1;i<=m;i++) {
        int v1=u+a[i],v2=u-a[i];
        if(v1>=0 && v1<=maxA<<1 && dis[u]+b[i]<dis[v1]) {
          dis[v1]=dis[u]+b[i];
          q.push(make_pair(-dis[v1],v1));
        }
        if(v2>=0 && v2<=maxA<<1 && dis[u]+b[i]<dis[v2]) {
          dis[v2]=dis[u]+b[i];
          q.push(make_pair(-dis[v2],v2));
        }
      }
    }
    memset(f,0x3F,sizeof f);
    f[1]=0;
    for(int i=2;i<=n;i++)
      for(int j=1;j<=min(i-1,maxA);j++) {
        f[i]=min(f[i],max(f[j],f[i-j])+dis[j]);
      }
    cout<<(f[n]<0x3F3F3F3F3F3F3F3Fll?f[n]:-1)<<'\n';
  }
}

```
